<div align="center">

# 🧭 Statistics Literacy Distilled

**"숫자는 거짓말하지 않는다 — 분모와 빠진 표본이 거짓말한다"**

<br/>

> *"통계를 배운 것과, 데이터 앞에서 '분모가 뭐지? 누가 빠졌지? 우연일 확률은?'을 반사적으로 묻는 것은 다르다"*

상관과 인과의 사다리부터 심슨의 역설, p값의 정확한 정의, 보이지 않는 생존 편향까지
**이 결론을 바꿀 수 있는가** 라는 질문으로 데이터 주장의 안쪽을 끝까지 해부합니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-iq--phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/iq-phronesis-lab)
[![Phronesis](https://img.shields.io/badge/🧭_Phronesis-Series-C9A227?style=flat-square)](https://github.com/iq-phronesis-lab)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![NumPy](https://img.shields.io/badge/NumPy-pandas-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org)
[![Docs](https://img.shields.io/badge/Docs-33개-C9A227?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

통계 자료는 넘쳐납니다. 하지만 대부분은 **"용어를 설명하는 것"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "상관관계는 인과관계가 아닙니다" | 역인과·교란·우연이라는 *세 가지 대안 설명*을 항상 통과시키고, 인과 사다리에서 *언제 인과를 주장할 수 있는지*(RCT·자연실험)까지 |
| "심슨의 역설을 주의하세요" | 집계가 결론을 뒤집는 조건을 작은 숫자 표로 *직접 뒤집어 본다* — 교란변수의 분포 차이가 어느 임계점에서 역전을 만드는지 |
| "p값은 0.05보다 작아야 합니다" | p값이 "가설이 참일 확률"이 *아니라는* 것, p-해킹이 *왜 쉬운지*를 '자유도의 정원'으로 |
| "표본은 대표성이 있어야 합니다" | 생존·선택 편향은 분석 기법이 아니라 *"표본이 어떻게 만들어졌나"* 라는 단 하나의 질문임 |
| "검진에서 양성이 나왔습니다" | 거짓 양성의 수학 — 희귀할수록 양성이 *못 믿을 신호*가 되는 구조를 자연 빈도로 |
| "그래프가 가파르게 올랐습니다" | 축 절단·면적 착시·체리피킹 구간 — 시각화로 거짓말하는 기법을 먼저 배우고 해독한다 |
| 이론 나열 | 실행 가능한 Python 시뮬레이션 + 손계산 표 + **실제 기사·지표를 직접 해부** |

> **포지셔닝**: 시험용 통계가 아니라 **방어용 통계**. 남의 숫자에 안 속고, 내 대시보드 지표를 바르게 읽기 위한 레포입니다.

> **선행 학습 권장**: [Probabilistic Thinking Distilled](https://github.com/iq-phronesis-lab/probabilistic-thinking-distilled) — 조건부 확률·base rate가 이 레포의 토대입니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Ch1](https://img.shields.io/badge/🧭_Ch1-통계라는_렌즈-C9A227?style=for-the-badge)](./statistics-as-a-lens/01-descriptive-vs-inferential.md)
[![Ch2](https://img.shields.io/badge/🧭_Ch2-상관과_인과-B8860B?style=for-the-badge)](./correlation-and-causation/01-correlation-is-not-causation.md)
[![Ch3](https://img.shields.io/badge/🧭_Ch3-표본과_편향-A0522D?style=for-the-badge)](./sampling-and-bias/01-how-was-the-sample-made.md)
[![Ch4](https://img.shields.io/badge/🧭_Ch4-검정과_유의성-8B4513?style=for-the-badge)](./testing-and-significance/01-what-p-value-means.md)
[![Ch5](https://img.shields.io/badge/🧭_Ch5-기저율과_조건부-CD853F?style=for-the-badge)](./base-rate-and-conditional/01-base-rate-neglect.md)
[![Ch6](https://img.shields.io/badge/🧭_Ch6-실무_통계_읽기-D2691E?style=for-the-badge)](./reading-real-world-stats/01-dissecting-news-stats.md)
[![Ch7](https://img.shields.io/badge/🧭_Ch7-실전-996515?style=for-the-badge)](./practice/01-ab-test-statistics.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 통계라는 렌즈

> **핵심 질문:** 같은 데이터가 어떻게 다른 결론을 만드는가 — 요약하기와 일반화하기는 각각 무엇이 위험한가?

<details>
<summary><b>기술 vs 추론, 질문 설계, 분포 읽기, 요약 통계의 함정까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 기술 vs 추론](./statistics-as-a-lens/01-descriptive-vs-inferential.md) | 요약하기(기술)와 일반화하기(추론), 각각이 *어디서 거짓말하는가* — 표본을 모집단으로 확장하는 순간 생기는 위험 |
| [02. 데이터는 말하지 않는다](./statistics-as-a-lens/02-data-does-not-speak.md) | 같은 데이터·다른 질문·다른 결론, *질문 설계가 분석의 절반* — 무엇을 묻느냐가 답을 미리 정한다 |
| [03. 분포 읽기](./statistics-as-a-lens/03-reading-distributions.md) | 평균·중앙값·최빈값이 갈라지는 분포, 어떤 대표값을 언제 써야 하는가 (mental-models 연결) |
| [04. 요약 통계의 함정](./statistics-as-a-lens/04-summary-stat-traps.md) | Anscombe 콰르텟 — 같은 통계량, 전혀 다른 데이터. 요약값만 보면 놓치는 것을 시각화로 확인 |

</details>

<br/>

### 🧭 Chapter 2: 상관과 인과

> **핵심 질문:** 상관≠인과에서 멈추지 않고, *언제 인과를 주장할 수 있는가*?

<details>
<summary><b>상관과 인과, 교란변수, 심슨의 역설, 인과 사다리, RCT, 회귀의 한계까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 상관 ≠ 인과](./correlation-and-causation/01-correlation-is-not-causation.md) | 역인과·교란·우연 — 세 가지 대안 설명을 *항상 통과시키는* 절차. 단, 목적이 예측이면 상관으로 충분하다는 반례 경계 |
| [02. 교란변수](./correlation-and-causation/02-confounders.md) | 숨은 제3변수의 메커니즘, 아이스크림과 익사 너머의 *실전 식별* — 교란을 의심해야 하는 신호들 |
| [03. 심슨의 역설](./correlation-and-causation/03-simpsons-paradox.md) | 집계가 결론을 뒤집는 조건을 작은 표로 직접 재현, 분할/통합 *어느 쪽이 맞는지* 정하는 기준(처치 이전 정해진 변수) |
| [04. 인과 추론의 사다리](./correlation-and-causation/04-ladder-of-causation.md) | 관찰→개입→반사실(Pearl), 각 층에서 가능한 주장. 관찰 데이터로 개입을 주장하는 것이 *모든 통계 사기의 원형* |
| [05. RCT와 자연실험](./correlation-and-causation/05-rct-and-natural-experiments.md) | 무작위화가 교란을 끊는 원리, 실험이 불가능할 때의 차선들(자연실험·도구변수·이중차분) |
| [06. 회귀의 의미와 한계](./correlation-and-causation/06-regression-limits.md) | "통제했다"의 실제 의미, 통제 변수가 *새 왜곡을 만드는* 충돌부 변수(collider)의 함정 |

</details>

<br/>

### 🧭 Chapter 3: 표본과 편향

> **핵심 질문:** 모든 분석에 앞서는 단 하나의 질문 — *이 표본은 어떻게 만들어졌는가*?

<details>
<summary><b>표본 생성 과정, 생존 편향, 선택 편향, 소표본, 평균 회귀까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 표본은 어떻게 만들어졌나](./sampling-and-bias/01-how-was-the-sample-made.md) | 모든 분석에 *앞서는 단 하나의 질문* — "여기 못 들어온 케이스는 누구인가"를 반사적으로 묻기 |
| [02. 생존 편향](./sampling-and-bias/02-survivorship-bias.md) | 돌아온 폭격기의 탄흔, 성공학·백테스트·후기 데이터의 공통 구멍 — 실패자가 분모에 빠지면 모든 특성이 무정보 |
| [03. 선택 편향](./sampling-and-bias/03-selection-bias.md) | 자기선택·탈락·응답 편향 — 표본이 *스스로를 고르는* 경로들과 각각의 교정 가능성 |
| [04. 작은 표본의 법칙](./sampling-and-bias/04-law-of-small-numbers.md) | 소표본의 극단값, "최고 성과 지점"이 대부분 소표본인 이유 (probabilistic-thinking 연결) |
| [05. 평균 회귀](./sampling-and-bias/05-regression-to-the-mean.md) | 극단 다음은 평균 — 개입 효과 착각(혼낸 뒤 잘하는 이유)의 정체를 시뮬레이션으로 |

</details>

<br/>

### 🧭 Chapter 4: 검정과 유의성

> **핵심 질문:** p값은 정확히 무엇을 말하고 무엇을 말하지 않는가 — 그리고 p-해킹은 *왜 쉬운가*?

<details>
<summary><b>p값의 정의, p-해킹, 다중비교, 검정력, 효과 크기, 신뢰구간까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. p값의 정확한 정의](./testing-and-significance/01-what-p-value-means.md) | "H0가 참일 때 이 정도 데이터가 나올 확률", *p값이 아닌 것 5가지* — 가설이 참일 확률이 결코 아니다 |
| [02. p-해킹](./testing-and-significance/02-p-hacking.md) | 자유도의 정원(분기하는 길) — 멈춤 규칙·하위집단·지표 교체가 만드는 가짜 발견, 방어는 사전 등록 |
| [03. 다중비교](./testing-and-significance/03-multiple-comparisons.md) | 20개 지표를 보면 1개는 우연히 유의 — 본페로니·FDR 보정의 원리와 한계 |
| [04. 검정력과 표본 크기](./testing-and-significance/04-power-and-sample-size.md) | 못 찾은 것≠없는 것, 검정력 부족 실험의 *양방향 위험*(거짓 음성 + 부풀려진 효과) |
| [05. 효과 크기 vs 유의성](./testing-and-significance/05-effect-size-vs-significance.md) | 유의하지만 무의미한 차이, n이 크면 *모든 것이 유의해지는* 함정 — 신뢰구간으로 읽기 |
| [06. 신뢰구간과 베이즈](./testing-and-significance/06-confidence-interval-and-bayes.md) | 구간 읽기, 빈도주의 vs 베이즈 관점의 *실용적 차이* (probabilistic-thinking 연결) |

</details>

<br/>

### 🧭 Chapter 5: 기저율과 조건부

> **핵심 질문:** P(A|B)와 P(B|A)의 혼동은 실전에서 *얼마나 비싼가*?

<details>
<summary><b>기저율 무시, 검진의 역설, 스크리닝 설계, 베이즈 직관 훈련까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 기저율 무시](./base-rate-and-conditional/01-base-rate-neglect.md) | P(A\|B)와 P(B\|A)의 혼동이 채용·진단·법정에서 비싼 결정을 만드는 장면들 |
| [02. 검진의 역설](./base-rate-and-conditional/02-screening-paradox.md) | 거짓 양성의 수학 — 희귀할수록 양성이 *못 믿을 신호*가 되는 구조를 자연 빈도로 |
| [03. 스크리닝 설계](./base-rate-and-conditional/03-screening-design.md) | 채용·사기 탐지·이상 감지에 같은 수학, *임계값의 트레이드오프*(민감도 vs 특이도) |
| [04. 베이즈 직관 훈련](./base-rate-and-conditional/04-bayesian-intuition.md) | 자연 빈도로 변환하는 습관, 조건부 문제 *반사신경* 만들기 |

</details>

<br/>

### 🧭 Chapter 6: 실무 통계 읽기

> **핵심 질문:** 뉴스 헤드라인과 그래프는 어떤 기법으로 속이는가 — 그리고 어떻게 해독하는가?

<details>
<summary><b>뉴스 통계 해부, 그래프 왜곡, 지표 정의, 백분율의 함정까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 뉴스 통계 해부](./reading-real-world-stats/01-dissecting-news-stats.md) | 상대 위험 vs 절대 위험("30% 증가"의 분모), 헤드라인을 *원 논문까지 역추적*하는 절차 |
| [02. 그래프 왜곡](./reading-real-world-stats/02-graph-distortion.md) | 축 절단·면적 착시·체리피킹 구간 — *시각화 거짓말 카탈로그*와 해독법 |
| [03. 지표 정의의 함정](./reading-real-world-stats/03-metric-definition-traps.md) | 분모가 뭔가, *정의 변경이 만드는 가짜 추세*(실업률·전환율 정의 바꾸기) |
| [04. 백분율의 함정](./reading-real-world-stats/04-percentage-traps.md) | %p vs %, 성장률의 비대칭(−50% 후 +50%는 원점이 아니다), *작은 분모의 폭주* |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** 배운 모든 것을 *하나의 실제 데이터 주장*에 적용하면 어디까지 해부되는가?

<details>
<summary><b>A/B 테스트 통계, 사업 지표의 함정, 공격→방어, 종합 케이스까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. A/B 테스트의 통계](./practice/01-ab-test-statistics.md) | 표본 크기 사전 계산·멈춤 규칙·novelty 효과 — 올바른 실험 절차 (funnel-growth L2 직결) |
| [02. 사업 지표의 통계적 함정](./practice/02-business-metric-traps.md) | 코호트 혼합·계절성·평균 회귀가 만드는 *가짜 신호*를 대시보드에서 걸러내기 |
| [03. 숫자로 거짓말하는 법](./practice/03-how-to-lie-with-numbers.md) | 공격 기법 전체를 역으로 정리한 *방어 체크리스트* — 속이는 법을 알아야 안 속는다 |
| [04. 종합 — 데이터 주장 끝까지 해부](./practice/04-capstone-dissection.md) | 실제 데이터 주장 하나를 표본→교란→검정→효과 크기로 *끝까지* 해부하는 통합 케이스 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "p값과 A/B 테스트에 안 속고 싶다" — 출시 결정을 우연에 걸지 않기 (2주)</b></summary>

<br/>

**Week 1 — 검정이 무엇을 말하고 말하지 않는가**
```
Ch4-01  p값의 정확한 정의
Ch4-02  p-해킹  (시뮬레이션으로 직접 확인)
Ch4-04  검정력과 표본 크기
Ch4-05  효과 크기 vs 유의성
```

**Week 2 — 실전 A/B 테스트와 지표**
```
Ch7-01  A/B 테스트의 통계
Ch3-05  평균 회귀
Ch7-02  사업 지표의 통계적 함정
Ch7-03  숫자로 거짓말하는 법
```

</details>

<details>
<summary><b>🔵 통계 리터러시를 원리로 다지고 싶은 독자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 통계라는 렌즈
Week 2  Chapter 2 전체 — 상관과 인과 (인과 사다리)
Week 3  Chapter 3 전체 — 표본과 편향
Week 4  Chapter 4 전체 — 검정과 유의성
Week 5  Chapter 5 전체 — 기저율과 조건부
Week 6  Chapter 6 전체 — 실무 통계 읽기
Week 7  Chapter 7 전체 — 실전·종합 해부
```

</details>

<details>
<summary><b>🔴 "남의 숫자에 안 속는 것"이 목표인 실무자 (집중 코스)</b></summary>

<br/>

```
방어 경로 (공격 기법을 먼저 배우고 해독 절차를 손에 익힌다)

Step 1  Ch3-01     표본은 어떻게 만들어졌나 — 첫 질문
Step 2  Ch3-02     생존 편향 — 보이는 것이 표본이 아니다
Step 3  Ch2-01     상관 ≠ 인과 — 세 가지 대안 설명
Step 4  Ch2-03     심슨의 역설 — 집계가 뒤집는 조건
Step 5  Ch6-01     뉴스 통계 해부 — 절대 위험과 분모
Step 6  Ch6-02     그래프 왜곡 — 시각화 거짓말 카탈로그
Step 7  Ch7-03     숫자로 거짓말하는 법 — 방어 체크리스트

각 문서의 "⚙️ 메커니즘" 섹션에서 손계산 표로 역설을 직접 뒤집어 보세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 phronesis 표준 10섹션 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 *바꾸려는 결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 — 손계산 가능한 수치 예제(심슨은 실제 표로 뒤집는다) |
| 📜 **사례** | 실제 세계에서 검증된 기록 |
| 🔨 **반례** | 깨지는 조건 — "상관만으로 충분한 경우" 같은 *반대 방향의 경계* |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule (데이터 주장을 만났을 때의 질문 체크리스트) |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 📌 모든 문서 하단에는 **이전 · 🏠 홈 · 다음** 네비게이션이 있어, 33개 문서를 챕터 경계를 넘어 *순서대로* 읽을 수 있습니다. 마지막 문서(`practice/04`)는 5단계 통합 해부로 전체를 한 번에 묶습니다.

---

## 📁 디렉토리 구조

```
statistics-literacy-distilled/
├── statistics-as-a-lens/            # Ch1 통계라는 렌즈 (4)
│   ├── 01-descriptive-vs-inferential.md
│   ├── 02-data-does-not-speak.md
│   ├── 03-reading-distributions.md
│   └── 04-summary-stat-traps.md
├── correlation-and-causation/       # Ch2 상관과 인과 (6)
│   ├── 01-correlation-is-not-causation.md
│   ├── 02-confounders.md
│   ├── 03-simpsons-paradox.md
│   ├── 04-ladder-of-causation.md
│   ├── 05-rct-and-natural-experiments.md
│   └── 06-regression-limits.md
├── sampling-and-bias/               # Ch3 표본과 편향 (5)
│   ├── 01-how-was-the-sample-made.md
│   ├── 02-survivorship-bias.md
│   ├── 03-selection-bias.md
│   ├── 04-law-of-small-numbers.md
│   └── 05-regression-to-the-mean.md
├── testing-and-significance/        # Ch4 검정과 유의성 (6)
│   ├── 01-what-p-value-means.md
│   ├── 02-p-hacking.md
│   ├── 03-multiple-comparisons.md
│   ├── 04-power-and-sample-size.md
│   ├── 05-effect-size-vs-significance.md
│   └── 06-confidence-interval-and-bayes.md
├── base-rate-and-conditional/       # Ch5 기저율과 조건부 (4)
│   ├── 01-base-rate-neglect.md
│   ├── 02-screening-paradox.md
│   ├── 03-screening-design.md
│   └── 04-bayesian-intuition.md
├── reading-real-world-stats/        # Ch6 실무 통계 읽기 (4)
│   ├── 01-dissecting-news-stats.md
│   ├── 02-graph-distortion.md
│   ├── 03-metric-definition-traps.md
│   └── 04-percentage-traps.md
├── practice/                        # Ch7 실전 (4)
│   ├── 01-ab-test-statistics.md
│   ├── 02-business-metric-traps.md
│   ├── 03-how-to-lie-with-numbers.md
│   └── 04-capstone-dissection.md
├── README.md
├── LICENSE
└── .gitignore

→ 총 33개 문서
```

---

## 🔬 검증 프로토콜

> Python 시뮬레이션 + 손계산 표 + 실제 기사·지표 해부. 모든 역설은 코드로 재현해 눈으로 확인합니다.

```python
# 환경: Python 3 + numpy / pandas

# 1) p-해킹 재현 (자유도의 정원)
#    효과 0의 완전 무작위 데이터, 변수 20개 × 하위집단 3개 분석
#    → p<0.05 "발견" 개수 집계 → 우연만으로 발견이 쏟아짐을 확인
#    → 멈춤 규칙 해킹: p<0.05 되는 순간 멈추기 → 거짓 양성률 측정

# 2) 심슨의 역설 손계산 + 재현
#    버클리 입학 데이터 구조 재현: 학과별 합격률 vs 전체 합격률 역전
#    → 교란변수(지원 학과 분포)가 어느 임계 비율에서 역전을 만드는지 탐색

# 3) 생존 편향 시뮬레이션
#    펀드 1000개, 실력 0(순수 운), 5년 후 하위 50% 청산 반복
#    → 생존 펀드의 평균 수익률이 만들어내는 가짜 알파 측정

# 4) 평균 회귀 재현
#    실력 + 노이즈 모델로 성과 생성 → 1차 상위 10%의 2차 성과 추적
#    → "개입 없이도" 하락하는 폭 = 개입 효과 착각의 크기

# 5) 검정력 계산
#    전환율 5% vs 5.5% 차이를 80% 검정력으로 잡는 데 필요한 n 계산
#    → 흔한 A/B 테스트 표본이 얼마나 부족한지 수치로

# 6) 기사 해부 (주 1회 루틴)
#    "X가 Y를 30% 높인다" 류 기사 → 원 논문 추적
#    → 절대 위험·표본·설계(관찰/실험)·이해관계 4점 채점표 기록
```

---

## 💡 핵심 분석 대상

```
심슨의 역설 (집계가 결론을 뒤집는다):
            치료 A           치료 B
  경증   │ 81/87 (93%)  >  234/270 (87%)
  중증   │ 192/263 (73%) >  55/80 (69%)
  ─────────────────────────────────────
  전체   │ 273/350 (78%) <  289/350 (83%)  ← 역전!
  → A가 두 그룹 모두에서 이기는데 전체에선 진다
  → 원인: A에 중증 환자가 몰림 (교란변수의 분포 차이)
  → 판정 기준: 교란변수(중증도)가 처치 "이전"에 정해졌다면 분할이 정답

인과 추론의 사다리 (Pearl):
  3층 반사실  : "그때 안 했더라면?"     ← 모델 필요
  2층 개입    : "하면 어떻게 되나?"     ← 실험(RCT) 필요
  1층 관찰    : "함께 움직이나?"        ← 데이터만으로 가능
  → 관찰 데이터(1층)로 개입 주장(2층)을 하는 것이 모든 통계 사기의 원형
  → 단, 목적이 예측이면 1층으로 충분 (반례 경계)

p-해킹: 자유도의 정원
  지표 선택 × 하위집단 × 공변량 조합 × 멈춤 시점 × 이상치 처리
  = 수백 갈래의 분석 경로
  → 효과가 0이어도 어느 경로 하나는 p<0.05에 도달
  → 방어: 사전 등록(경로를 미리 고정), 모든 분석 경로 공개
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  probabilistic-thinking-distilled  → 조건부 확률·base rate (이 레포의 토대)

🤝 시너지
  cognitive-bias-distilled          → 생존 편향·평균 회귀 오독은 편향이자 통계 문맹
  mental-models-distilled           → 분포 세계관·평균의 함정 공유

🧬 수렴 (다른 레이어에서 통계가 착지하는 곳)
  funnel-growth-distilled           → L2 — A/B 테스트 통계가 직접 착지
  markets-investing-distilled       → L1 — 백테스트 과적합·운과 실력
  economic-history-distilled        → L4 — 역사 데이터 읽기의 함정
```

---

## 🙏 Reference

- *The Art of Statistics* — David Spiegelhalter (현대 통계 리터러시의 표준)
- *How to Lie with Statistics* — Darrell Huff (고전, 공격 기법 카탈로그)
- *The Book of Why* — Judea Pearl (인과 추론의 사다리)
- *Naked Statistics* — Charles Wheelan (직관적 해설)
- *Calling Bullshit* — Carl Bergstrom & Jevin West (데이터 헛소리 탐지)
- Simmons, Nelson & Simonsohn, ["False-Positive Psychology" (2011)](https://journals.sagepub.com/doi/10.1177/0956797611417632) — p-해킹 원전

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [IQ Phronesis Lab](https://github.com/iq-phronesis-lab)

<br/>

**"통계를 배운 것과, 남의 숫자에 안 속고 내 지표를 바르게 읽는 것은 다르다"**

</div>
