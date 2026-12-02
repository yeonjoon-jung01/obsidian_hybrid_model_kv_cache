# V6 집계 — serving

[[Decisions/014 같은 읽기량에서 gate 배분을 판정하는 확대 실험]] · [[Decisions/015 미검증 가설의 대조 실험 목록]]

**질문:** 입력 길이에 따라 B1 decode 실측 시간이 역전되는가?

**관측:**

고정 길이 생성, 워밍업 후 B1 계측. 수치는 post-first ms/token; 두 장치 블록은 독립 표기한다.

### 블록 0, 입력 4096
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 27.373385 |
| fixed | 32.488842 |
| uniform | 36.336304 |
| lag | 36.602819 |

### 블록 0, 입력 32768
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 27.224113 |
| fixed | 32.283478 |
| uniform | 36.149958 |
| lag | 36.61505 |

### 블록 0, 입력 65536
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 27.335261 |
| fixed | 32.47729 |
| uniform | 36.144277 |
| lag | 36.552972 |

### 블록 0, 입력 131072
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 27.625732 |
| fixed | 32.441466 |
| uniform | 36.898239 |
| lag | 36.679305 |

### 블록 1, 입력 4096
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 26.030139 |
| fixed | 31.000887 |
| uniform | 35.123362 |
| lag | 35.628401 |

### 블록 1, 입력 32768
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 26.136358 |
| fixed | 30.98558 |
| uniform | 34.928405 |
| lag | 35.963759 |

### 블록 1, 입력 65536
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 26.010022 |
| fixed | 30.990095 |
| uniform | 34.990929 |
| lag | 35.973097 |

### 블록 1, 입력 131072
| 정책 | postfirst_ms_per_token |
|---|---|
| dense | 26.6045 |
| fixed | 31.12487 |
| uniform | 35.250711 |
| lag | 35.860609 |

**해석의 한계:** 원래 실험 채점기의 기술통계이며 독립 재채점이나 우월성 검정은 아니다. 밀도·작업·표본·예산이 다른 표를 합산하지 않는다. 논리적 페이지/바이트는 실측 HBM 트래픽이 아니다. 다른 미완료·기술 보류 조건은 미채점이다.

**다음 결정:** 원 설계의 비용 일치 대조 및 불확실성과 함께 해석한다.

<!-- source-summary-sha256: b1fbd92a865d7ab5ae74b24149b734375b78f81cbee898d1e407b64401d6bb46 -->
