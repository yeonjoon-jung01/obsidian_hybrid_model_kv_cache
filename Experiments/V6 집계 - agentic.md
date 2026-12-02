# V6 집계 — agentic

[[Decisions/014 같은 읽기량에서 gate 배분을 판정하는 확대 실험]] · [[Decisions/015 미검증 가설의 대조 실험 목록]]

**질문:** 도구 업데이트 직후 시계 전환이 단일 행동에 유리한가?

**관측:**

| 정책 | update_both_correct | placebo_both_correct | parents | mean_len |
|---|---|---|---|---|
| dense | 25 | 25 | 32 | 7 |
| uniform | 21 | 16 | 32 | 7 |
| lag-floor | 21 | 16 | 32 | 7 |
| current-floor | 23 | 15 | 32 | 7 |
| boundary-current | 22 | 15 | 32 | 7 |
| late-current | 23 | 16 | 32 | 7 |

**해석의 한계:** 원래 실험 채점기의 기술통계이며 독립 재채점이나 우월성 검정은 아니다. 밀도·작업·표본·예산이 다른 표를 합산하지 않는다. 논리적 페이지/바이트는 실측 HBM 트래픽이 아니다. 다른 미완료·기술 보류 조건은 미채점이다.

**다음 결정:** 원 설계의 비용 일치 대조 및 불확실성과 함께 해석한다.

<!-- source-summary-sha256: d38d306a94b6d431e5719203c30ebf79ef73f8592859b5fee48a829cd1bdd401 -->
