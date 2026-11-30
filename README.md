# 트럼프 1기 무역 트윗과 글로벌 자산 반응

**Trump 1.0 Trade Tweets & Global Asset Reactions**  
*무역 갈등이 고조된 트윗 발생일의 자산별 시장 반응 및 지속 기간 실증 분석*

**글로벌금융자산관리 1조:** 강석준 · 유광현 · 전왕륜 · 찡(Chinh Nguyen)

---

## 연구 질문 및 핵심 결론

> *트럼프 1기 무역 트윗도 실제 관세 부과처럼 시장을 움직였을까? 미국 대표 지수(S&P 500)의 당일 하락은 다음 날 되돌려졌고, 실제 반응은 중국 노출 자산, 미국 국채 금리, 위안화에 집중되었다.*

트럼프 1기 임기(2017년 1월 20일 ~ 2021년 1월 20일) 동안의 **미국 정규 거래일 1,007일**과 Trump Twitter Archive 전체 26,239건 중 추출·문맥 분류한 **무역 관련 트윗 792건**을 대상으로, 무역 갈등 부정 트윗만 나온 날(순수 부정일)과 무역 트윗이 없는 대조일(656일)을 4개 시계(`당일 T`, `익일 T+1`, `CAR[0,+1]`, `CAR[0,+2]`)에 걸쳐 Welch's $t$-test로 비교했습니다.

| 자산 / 분석 시계 | 대조일 대비 평균 차이 | Welch $p$ | 강건성 및 해석 |
| :--- | :---: | :---: | :--- |
| **S&P 500** (`당일 T` → `익일 T+1` → `CAR[0,+1]`) | `−0.25%p` → `+0.26%p` → `+0.01%p` | `0.030` / `0.019` / `0.961` | 당일 하락분이 익일 반등으로 상쇄됨 |
| **VIX** (`당일 T`, 순수 부정일 / 소음일) | `+2.97%p` / `+2.36%p` | `0.004` / `0.008` | 무역과 무관한 소음 트윗일에도 급등 (동시적 시장 불안 반영) |
| **보잉 (`BA`)** (`당일 T`) | `−0.79%p` | `0.002` | 월 고정효과 및 시장 베타 조정 후에도 유지 (`−0.47%p`, `p = 0.010`) |
| **애플 (`AAPL`) / 반도체 ETF (`SOXX`)** (`당일 T`) | `−0.48%p` / `−0.43%p` | `0.015` / `0.016` | 시장 베타 조정 시 유의성 약화 (`p = 0.159` / `p = 0.238`) |
| **미국 10년물 국채 금리 (`^TNX`)** (`당일 T`) | `−1.25 bp` (`−0.74%p` 변화율) | `0.003` (`0.009`) | 월 고정효과, 코로나 급락기 제외, 원형 이동 위약 검정 모두 통과 |
| **달러/위안 환율 (`CNY=X`)** (`당일 T` → `CAR[0,+1]` → `CAR[0,+2]`) | `+0.06%p` → `+0.10%p` → `+0.15%p` | `0.017` / `0.009` / `0.001` | 같은 달 내 비교에서는 유의성 약화 (`p = 0.472`) |
| **한국 시장 부록** (`KOSPI`, `삼성전자`, `SK하이닉스`, `현대차`, `POSCO홀딩스`, `EWY`, `USD/KRW`) | BH 보정 `0 / 140` 통과 | — | 일별 반복 전이는 제한적이나, 주요 관세 발표 국면에서 변동성 확대 |

---

## 데이터 및 분석 방법론

1. **트윗 분류 (`data/trade_tweets_792.csv`)**
   - 원천: Trump Twitter Archive (2017년 1월 20일 ~ 2021년 1월 20일, 총 26,239건)
   - 단순 키워드 매칭이 아닌, 무역 정책 불확실성에 미치는 방향을 기준으로 **무역 관련 트윗 792건**을 문맥 분류:
     - **긍정 (`Positive`, 193건):** 협상 진전, 관세 부과 유예, 무역 긴장 완화
     - **부정 (`Negative`, 309건):** 관세 인상 위협, 강경 기조 유지
     - **소음 (`Noise`, 290건):** 키워드만 포함되고 무역 정책과 무관한 발언
2. **뉴욕 거래일 시점 정렬 (`data/trump_market_analysis_input.csv`)**
   - 모든 트윗 시각을 뉴욕 현지 시각(`America/New_York`, ET)으로 변환한 뒤, **16:00 ET 이후 및 주말·공휴일 트윗은 다음 미국 거래일(`T+1`)로 매핑**하여 미래 정보 참조 편향(Look-ahead bias)을 방지했습니다.
   - 1,007개 미국 정규 거래일 기준 16개 주요 자산·지표 시계열을 Yahoo Finance(`yfinance`)로 수집했습니다.
3. **통계 검정 및 강건성 점검**
   - 무역 트윗이 없는 대조일(`656일`) 대비 이분산성을 허용한 Welch's $t$-test 적용.
   - 강건성 검증: 월 고정효과(Month FE), 2020년 및 코로나 급락기(2020-02-20 ~ 2020-06-30) 제외, 사전 20일 변동성 표준화, Mann-Whitney $U$ 비모수 검정, Benjamini–Hochberg FDR 다중검정 보정(비교 묶음별 64개 검정 및 5개 핵심 가설군), 1,000회 무작위·원형 이동 위약 검정, 고정/롤링 베타 시장모형 조정, Newey-West HAC 시차 회귀.
4. **도입 사례 및 한국 시장 부록 데이터**
   - `data/tariff_2025_04_prices.csv`: 2025년 4월 2일~7일 상호관세 발표 전후 3거래일 누적 수익률 비교 (`^GSPC`, `AAPL`, `^KS11`, `005930.KS`, `000660.KS`).
   - `data/korea_market_data.csv`: 2016년 12월~2021년 2월 한국 증시·환율 종가(미국 거래일 `T` 이후 첫 KRX 개장일 기준 정렬).

---

## 저장소 구조

```text
├── data/
│   ├── trump_market_analysis_input.csv                # 1,007 미국 거래일 × 16개 시장 지표 및 Merged_* 이벤트 변수
│   ├── trade_tweets_792.csv                           # 문맥 분류된 무역 관련 트윗 792건 (긍정 193 / 부정 309 / 소음 290)
│   ├── trump_omission_candidates_138_classified.csv   # 추가 검토 후 Merged_* 변수에 병합된 138건 분류표
│   ├── korea_market_data.csv                          # 한국 시장 전이 분석(부록)용 KRX 및 KRW/EWY 시계열
│   └── tariff_2025_04_prices.csv                      # 2025년 4월 상호관세 발표 비교용 종가 데이터
├── docs/
│   ├── reanalysis_2026-11-10/                         # 전체 t-검정, 월 FE·코로나 강건성, BH 다중검정, 위약·혼재일 점검 결과표
│   ├── korea_spillover_2026-11-11/                    # 한국 시장 전이 검정 및 주요 관세 사건 스냅숏 결과표
│   └── qa_2026-11-27/                                 # 시장 베타 조정, Newey-West 시차 회귀, 금리 bp, 원형 이동 위약 결과표
├── presentation_charts/                               # 발표 슬라이드에 사용된 고해상도(300 DPI) 차트 이미지
├── scripts/                                           # 실증 분석·강건성 점검·차트 생성 재현 스크립트
└── requirements.txt
```

---

## 재현 방법

필수 패키지 설치 (Python 3.10+):

```bash
pip install -r requirements.txt
```

실증 분석 및 강건성 점검 스크립트 실행:

```bash
python scripts/reanalysis_merged_omissions.py
python scripts/multiple_testing_placebo.py
python scripts/mixed_day_robustness.py
python scripts/korea_spillover_analysis.py
python scripts/qa_supplementary_checks.py
```

발표용 차트 재생성:

```bash
python scripts/generate_tariff_2025_intro_chart.py
python scripts/generate_sp500_rebound_chart.py
python scripts/generate_vix_noise_chart.py
python scripts/generate_boeing_comparison_chart.py
python scripts/generate_treasury_yield_chart.py
python scripts/generate_yuan_return_path_chart.py
python scripts/generate_korea_tariff_cases_chart.py
python scripts/generate_robustness_matrix_chart.py
python scripts/generate_robustness_scorecard.py
```

---

## 자료 출처 및 선행 연구

- **트윗 아카이브:** Trump Twitter Archive (2017–2021)
- **금융시장 데이터:** Yahoo Finance (`yfinance`)
- **참고 선행 연구:**
  - Born, J. A., Myers, D. H., & Clark, W. J. (2017). *Trump Tweets and the Efficient Market Hypothesis.* Algorithmic Finance, 6(3–4), 103–109.
  - Wolff, L. (2020). *Financial Anomalies in Social Media: Analyzing Potential Effects of Donald Trump’s Tweets on the Stock Market.* Lund University.
