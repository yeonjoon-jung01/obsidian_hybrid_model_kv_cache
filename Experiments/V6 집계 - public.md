# V6 집계 — public

[[Decisions/014 같은 읽기량에서 gate 배분을 판정하는 확대 실험]] · [[Decisions/015 미검증 가설의 대조 실험 목록]]

**질문:** 외부 장문맥 과제에서도 같은 경향인가?

**관측:**


### qa1
| 정책 | correct | n | generated_tokens_mean |
|---|---|---|---|
| dense | 45 | 64 | 11.625 |
| fixed | 27 | 64 | 11.65625 |
| lag | 35 | 64 | 11.78125 |
| floor | 32 | 64 | 11.609375 |
| author-balanced | 37 | 64 | 11.609375 |

### qa2
| 정책 | correct | n | generated_tokens_mean |
|---|---|---|---|
| dense | 29 | 64 | 8.9375 |
| fixed | 15 | 64 | 8.046875 |
| lag | 17 | 64 | 8.015625 |
| floor | 15 | 64 | 8.015625 |
| author-balanced | 16 | 64 | 8.03125 |

### qa3
| 정책 | correct | n | generated_tokens_mean |
|---|---|---|---|
| dense | 17 | 64 | 11 |
| fixed | 17 | 64 | 11 |
| lag | 16 | 64 | 11 |
| floor | 18 | 64 | 11 |
| author-balanced | 18 | 64 | 11 |

### qa4
| 정책 | correct | n | generated_tokens_mean |
|---|---|---|---|
| dense | 38 | 64 | 2.953125 |
| fixed | 38 | 64 | 2.953125 |
| lag | 38 | 64 | 2.953125 |
| floor | 38 | 64 | 2.953125 |
| author-balanced | 38 | 64 | 2.953125 |

### qa5
| 정책 | correct | n | generated_tokens_mean |
|---|---|---|---|
| dense | 53 | 64 | 2.046875 |
| fixed | 53 | 64 | 2.046875 |
| lag | 53 | 64 | 2.046875 |
| floor | 53 | 64 | 2.046875 |
| author-balanced | 53 | 64 | 2.046875 |

**해석의 한계:** 원래 실험 채점기의 기술통계이며 독립 재채점이나 우월성 검정은 아니다. 밀도·작업·표본·예산이 다른 표를 합산하지 않는다. 논리적 페이지/바이트는 실측 HBM 트래픽이 아니다. 다른 미완료·기술 보류 조건은 미채점이다.

**다음 결정:** 원 설계의 비용 일치 대조 및 불확실성과 함께 해석한다.

<!-- source-summary-sha256: 135203eccd477cde604d6ba8329f5a9e77a947a4ec41037010ac63034f634443 -->
