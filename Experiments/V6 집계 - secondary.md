# V6 집계 — secondary

[[Decisions/014 같은 읽기량에서 gate 배분을 판정하는 확대 실험]] · [[Decisions/015 미검증 가설의 대조 실험 목록]]

**질문:** 같은 그룹의 gate 시간 순서를 섞으면 달라지는가?

**관측:**

| 정책 | both_worlds_correct | parents | fallback_steps |
|---|---|---|---|
| replay-floor | 54 | 128 | 12 |
| replay-floor-time | 54 | 128 | 22 |

**해석의 한계:** 원래 실험 채점기의 기술통계이며 독립 재채점이나 우월성 검정은 아니다. 밀도·작업·표본·예산이 다른 표를 합산하지 않는다. 논리적 페이지/바이트는 실측 HBM 트래픽이 아니다. 다른 미완료·기술 보류 조건은 미채점이다.

**다음 결정:** 원 설계의 비용 일치 대조 및 불확실성과 함께 해석한다.

<!-- source-summary-sha256: 0f4dbfc8ae6412f274f67fbf7b2b049759e8bf1f47bcc5f8ceb5134aceb9d725 -->
