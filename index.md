# Hybrid LLM KV 연구 색인

- [[Findings/최종 판정 물리적 생략과 정책 선택]] — 외부 800건, H1–H8 근거, 종단 주장 한계와 정산.
- [[Lessons/동적 KV 생략을 다시 시험할 조건]] — 정적 기준·달성 바이트·실제 노출·독립 불확실성에서 시작하는 재실험 기준.

- [[Research Overview]] — 연구 질문, 검증 순서와 주장 가능한 범위
- [[Methods/읽기 생략과 출력 마스킹]] — 두 구현이 같은 품질 질문에 답해도 같은 속도 질문에 답하지 못하는 이유
- [[Decisions/001 파일럿 우선]] — 첫 실험 규모와 144 GPU·h 예산에서의 투자 기준
- [[Sources/제안서 v1.2]] — 제안서와 승인한 계획의 지문 및 사용 범위
- [[Schema]] — 측정값을 검증 가능한 노트로 승격하는 규칙
- [[log]] — 변경과 근거를 날짜순으로 찾는 이력

- [[Experiments/G001 CPU 사전검증]] — CPU 22개 테스트, 4개 입력과 첫 GPU 예약 시뮬레이션의 근거
- [[Experiments/G002 E0 및 비용 파일럿]] — L40S 상태 보존 17개 검사와 4요청 비용·horizon 관측 결과.
- [[Experiments/G003 S8 학습 스크린]] — 4K/16K 학습 요청의 비용, 시점 선택 대조와 24개 추가 측정 결정.
- [[Experiments/G003 H200 비용 진단]] — B32×32K에서 실제 mask 커널을 우선 검증할 근거와 해석 한계.
- [[Experiments/G003 32요청 학습 스크린]] — 고정 S8 threshold로 추가 24개 요청을 검사한 위치·원천 parent 민감도.
- [[Decisions/002 보정과 최종평가 분리]] — Q8 후보 선택 규칙과 봉인된 paired 최종 평가 설계.
- [[Experiments/G005 H200 실제 mask 커널]] — 6개 조건의 라우팅 포함 attention 시간과 mask·계측 한계.
- [[Findings/즉시 KL과 gate 타이밍의 한계]] — 보정에서 H1은 정적에 유리, H2의 시점 대조는 불확정.
- [[Findings/지연 손상과 물리 그룹 단위]] — 고정 경로의 지연 손상과 공동 closure로 줄어드는 논리적 절감.
- [[Experiments/G005 실제 모델 마지막 층 검증]] — 동일 mask logits·KV append/reopen 일치와 첫 profiler 시도 실패.
- [[Experiments/G005 H200 장치 DRAM 읽기]] — 두 커널에서 gate mask와 같은 수 무작위 mask가 비슷하게 줄인 장치 읽기.
- [[Decisions/003 Q8 탈락과 음성 대조 고정]] — 세 native 후보의 보정 탈락과 24건 확장·held-out 평가의 제한된 역할.
- [[Findings/숨은 상태와 gate 특징의 탐색 대조]] — 같은 명목 q에서 달라진 실제 비용 때문에 gate 고유 이점은 판정할 수 없음.
- [[Decisions/004 최종 음성 대조 실행본 고정]] — 원래 E4의 불변 소스·요청 예산과 R16·H200 보충 실험의 분리.
- [[Experiments/G004 보정 32건과 외부 음성 대조 봉인]] — Q8·새 Q24·합산 진단과 E4의 실제 음성 전용 lock.
- [[Findings/R16 고정 예산에서 gate로 그룹 바꾸기]] — 290회 교체에서 비용을 맞춰도 정적 대비 품질 개선은 불확정.
