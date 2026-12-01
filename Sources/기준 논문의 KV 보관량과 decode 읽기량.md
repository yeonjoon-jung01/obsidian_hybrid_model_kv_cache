# 기준 논문의 KV 보관량과 decode 읽기량

**질문:** 50–90% 생략은 높은 목표인가? 삭제한 KV 항목, 한 번의 attention이 읽는 토큰 위치, Full 대신 Local을 실행한 스텝은 서로 다른 분모다. 아래는 2026-12-01 원논문 v1 및 저자 공개 구현 확인 결과이며, 우리 모델의 새 실측이 아니다.

## Batista: 저장은 그대로 두고 읽을 위치를 고름

Qwen3.5-4B에서 dense prefill 및 전체 KV 상주를 유지하고 8개 full-attention 층의 decode만 바꾼다. 21개 데이터셋의 평균 점수와 별도 A100 한 장·배치 4 처리량이다. 속도 벤치는 입력 128토큰에서 EOS를 무시하고 64K/256K를 생성하므로, 긴 도구 출력 뒤 짧은 답을 내는 상황의 응답시간과 같지 않다. [논문 표 4·5, 부록 표 6](https://arxiv.org/html/2611.06133v1#S4.SS2)

| 설정 | KV 그룹당 명목 대상 위치 | 64K / 256K 시점에 건너뛴 위치 비율¹ | 과제 평균 | 64K / 256K 처리량 배수 |
|---|---:|---|---:|---|
| Dense | 전체 | 0% / 0% | 48.8 | 1 / 1 |
| Best Speed | 창 256 + 선택 예산 512 | 98.83% / 99.71% | 47.7 | 1.26 / 2.22 |
| Uniform R32 | 창 256 + 선택 예산 1,024 | 98.05% / 99.51% | 48.4 | 1.25 / 2.20 |
| Best Accuracy | 층별 비균등, 층 19는 full | 단일 희소층 비율 적용 불가 | 48.5 | 1.19 / 1.87 |

¹ 우리가 계산한 명목값: 1 − (창 + 선택 예산)/문맥 길이. 현재 [저자 코드의 prefix 처리](https://github.com/jespb/CombinedSparseAttention/blob/63502ca150caf943fa162e371d4f28554dad979f/swa_bench/quest_kernels.py#L336-L359)에서 prefix는 선택 예산 안에 포함된다. 예산 512는 prefix 256 + 원거리 256이며, 창 256은 별도다. [갱신 사이 창 확장](https://github.com/jespb/CombinedSparseAttention/blob/63502ca150caf943fa162e371d4f28554dad979f/swa_bench/quest_kernels.py#L544-L555), 페이지 정렬, 요약 메타데이터 때문에 위 비율은 실측 DRAM 바이트나 한 요청의 평균 절감률이 아니다. Best Speed에서 TREC는 64.0 → 56.0이므로 평균 하락만으로 과제별 보존을 주장할 수 없다.

## GateSight: 다음 질문이 오기 전에 무엇을 보관할지 정함

Dense prefill 후 최대 256토큰의 instruction prefix를 보호하고, 나머지 문맥의 full-attention KV 항목 중 p를 남겨 물리적으로 축출·압축한다. 학습된 점수로 항목을 고르고 gate로 층별 예산을 나눈다. 메인 sweep은 p=0.1–0.9. recurrent state나 모델 가중치를 줄이는 실험이 아니다. 공유 문맥에 여러 질문을 던지는 SCBench는 최대 262K, 메인 RULER는 4K다. [정의·방법·표 3](https://arxiv.org/html/2610.14754v1#S5.SS5)

| Qwen3.8-27B 과제 평균 점수 | 30% 제거 | 60% 제거 | 90% 제거 |
|---|---:|---:|---:|
| RULER-4K (13개) | 97.4 | 91.9 | 76.6 |
| SCBench (12개) | 63.3 | 51.7 | 37.4 |

SCBench에서 90% 제거 시 dense 점수의 98%가 남았다는 진술은 12개 중 7개 과제의 평균에만 해당한다. 위 표는 dense 대비 비율이 아닌 절대 점수다. [과제별 분석](https://arxiv.org/html/2610.14754v1#A5)

## ODA: 전역 attention을 얼마나 자주 호출하는가

Qwen3.5-2B, RULER 16K: 44.3%의 decode 스텝만 Full을 호출하고 평균 점수는 dense 94.35 → 94.08. Full을 호출하지 않은 55.7%의 스텝도 최근 2,048개와 첫 4토큰을 읽으며 KV는 전체 보관한다. 호출률을 바이트 절감률로 바꿔 인용하지 않는다. [ODA 원논문](https://arxiv.org/html/2609.20734v1)

## 하이브리드에서 이미 검증한 라우팅과의 차이

- [GateSight 부록 D](https://arxiv.org/html/2610.14754v1#A4): Qwen3.8-27B에서 보정 평균 gate가 가장 작은 query head 48/384개를 고정하여 출력을 0으로 놓으면 무작위 48개보다 다음 토큰 정확도 손실이 작았다. 같은 부록에서 **KV head별 gate 비례 보관 예산**도 층별 보관 예산과 비교했다. 따라서 native gate로 head를 비교하거나 예산을 나누는 발상 자체는 새롭지 않다. 보정 후 정적 축출과 decode마다 원거리 읽기 예산을 바꾸는 일은 다르다.
- [SpotAttention §2–4](https://arxiv.org/html/2606.22874): Qwen3.5-4B/9B의 full-attention 층에 학습한 블록 선택기를 붙여 prefix·최근 블록을 보호하고 query·층별 원거리 읽기 예산도 조절한다. [ODA](https://arxiv.org/html/2609.20734v1)는 Qwen3.5-2B에서 학습한 recall head로 스텝 단위 Full 호출을 결정했다. 반면 [AHA §3 및 한계](https://arxiv.org/html/2512.22562v1)는 별도 router로 토큰·head 단위 Full/Local을 택했으나 원논문 실험은 full-attention OLMo-2였다.

**8/24의 출처:** 우리 재현 페이지 하나는 한 물리 KV 그룹의 연속 16토큰 위치에 대응한다. Batista 속도 우선 설정을 재현한 원거리 기준은 그룹당 16페이지. 8/24는 그 기준에서 8페이지를 빼고 더한 **설계값**이며 논문의 권장값이나 탐색 최적값이 아니다. 한 층 4그룹에 [16,16,16,16]과 [8,8,24,24]는 모두 64 group-pages이고 공통 prefix/최근 창은 별도다. 두 정책의 후보 목록 폭을 맞춘 대조를 두며, 같은 페이지 수만으로 실측 바이트·속도가 같다고 단정하지 않는다. [[Decisions/010 직전 gate로 전 층 예산을 한 번에 배분하기]]는 다르게, 32그룹 전체를 16개씩 나누어 합만 512로 고정한다. 두 설계 모두 이 설명 자체는 품질 검증이 아니다.

## 우리 실험의 판단 기준

Batista형 고정 선택과 gate 배분의 **실제 읽기량을 맞춘 뒤**, 최종 정답률·도구 호출 성공률·생성 길이·종단 시간을 비교한다. 모든 과거를 잃는 물리 그룹과 모든 그룹이 최소한의 prefix·창을 유지하는 페이지 선택은 명목 생략률이 같아도 개입이 다르다. GateSight와의 비교는 동일 상주 예산에서 축출하는 연구로 확장할 때 별도로 한다.

연결: [[Experiments/V4 64K 원거리 읽기와 다중 턴 도구 파일럿]] · [[Decisions/012 다음 GPU 실험의 순서와 필수 대조군]]
