# 🏆 LG Aimers 9기 해커톤 — 야구 투구 제구 성공 확률 예측

> **LG AI연구원 주최 온라인 AI 해커톤 (2026.08 ~ 2026.09)**  
> **최종 성적**: 🚀 **상위 22.7% 달성 (248 / 1,090팀)** · 팀 `제구되는김서현` (이준형 · 전병윤 · 오현기)

<p align="left">
  <img src="https://img.shields.io/badge/Rank-Top_22.7%25_(248%2F1,090_Teams)-10b981?style=flat-square" alt="Rank" />
  <img src="https://img.shields.io/badge/Task-Tabular_Probability_Calibration-2563eb?style=flat-square" alt="Task" />
  <img src="https://img.shields.io/badge/Models-LightGBM_%7C_CatBoost_%7C_XGBoost-7c3aed?style=flat-square" alt="Models" />
  <img src="https://img.shields.io/badge/Metric-Brier_Skill_Score_(BSS)-f59e0b?style=flat-square" alt="Metric" />
  <a href="./LG%20Aimers%20%EC%B0%B8%EC%97%AC%20%ED%99%95%EC%9D%B8%EC%A6%9D.pdf"><img src="https://img.shields.io/badge/Certificate-PDF-dc2626?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Certificate" /></a>
</p>

---

## 🏆 Final Solution & Pipeline Summary

1. **도메인 피처 엔지니어링 (`engineer_features`)**:
   - 투수의 최근 등판 흐름(`prev1` / `prev3` / `prev5` 게임 성공률 기반 가중 이동 폼 및 추세 편차)
   - 미들 존 투구율 추세(`middle_trend`) 및 투수-타자 매치업 격차 피처
2. **모델링 & 누수 방지 (`scripts/train_local_v2.py`, `scripts/train_local_v3.py`)**:
   - 5-Fold `StratifiedKFold` 기반 학습 및 ID 기반 Target Encoding 누수 제거
   - `LightGBM (45%) + CatBoost (55%)` 앙상블 (Brier Skill Score 검증 기반으로 음의 기여를 보인 XGBoost 제외)
3. **확률 보정 (Calibration)**:
   - Out-of-fold(OOF) 예측 확률에 대한 `Isotonic Regression` / `Platt Scaling` 보정 적용으로 Brier Skill Score(BSS) 최적화
4. **공식 참여 확인증**:
   - [📄 LG Aimers 참여 확인증.pdf](./LG%20Aimers%20%EC%B0%B8%EC%97%AC%20%ED%99%95%EC%9D%B8%EC%A6%9D.pdf) | [📄 LG Aimers 해커톤 참여 확인증.pdf](./LG%20Aimers%20%ED%95%B4%EC%BB%A4%ED%86%A4%20%EC%B0%B8%EC%97%AC%20%ED%99%95%EC%9D%B8%EC%A6%9D.pdf)

---

## 📌 대회 개요

| 항목 | 내용 |
|------|------|
| **주최** | LG AI연구원 |
| **태스크** | 야구 투구의 **제구 성공 확률** 예측 (이진 분류 → 0~1 확률 출력) |
| **Target** | `control_success` — 제구 성공 여부 (1: 성공, 0: 실패) |
| **데이터** | KBO 리그 실제 투구 데이터 + Trackman 측정 시스템 |
| **제출 형식** | `row_id`, `control_success` (확률값) CSV → zip 압축 후 리더보드 업로드 |

---

## 📁 디렉토리 구조

```
lg aimers 관련/
│
├── 📁 scripts/                          ← ✅ 최종 앙상블 학습·전처리·제출 패키징 코드
│   ├── train_local_v2.py                  # LGBM+CatBoost+XGBoost & Platt Scaling 파이프라인
│   ├── train_local_v3.py                  # 최종 LightGBM + CatBoost 앙상블 & Isotonic 보정
│   ├── colab_full_pipeline.py             # Colab 통합 학습/추론 스크립트
│   └── make_pitcher_agg.py                # 투수 이력 집계 피처 생성기
│
├── 📁 docs/                              ← 팀 문서 모음
│   ├── README.md                          # 문서 인덱스 + 진행 체크리스트
│   ├── 01_trackman_history_columns.md    # 데이터 컬럼 30개 상세 분석
│   ├── 02_대회_방향성_및_목표.md           # 대회 목표·공략 로드맵·주의사항
│   └── 환경설정_트러블슈팅.md             # 환경 설정 에러 해결 기록
│
├── 📁 submissions/                       ← 제출 산출물 보관
│   └── 📁 by_submitter/                  ← ✅ 실제 제출 작업의 단일 기준 위치
│       ├── README.md                     # 담당 모델·점수·제출 시각 기록
│       ├── 전병윤_RF_기준선/
│       │   ├── submit.zip                # 전병윤이 그대로 업로드
│       │   └── 설명.md
│       ├── 이준형_안정형/
│       │   ├── submit.zip                # 이준형이 그대로 업로드
│       │   └── 설명.md
│       └── 오현기_보정형/
│           ├── submit.zip                # 오현기가 그대로 업로드
│           └── 설명.md
│
├── 📁 공모전 dataset/
│   └── open/
│       ├── 📁 data/                      ← ✅ 원본 데이터 (git 제외, 직접 배치)
│       │   ├── train.csv                  # 학습 데이터 (약 1,475,092행 × 49컬럼)
│       │   ├── test.csv                   # 예측 대상 데이터
│       │   ├── trackman_history.csv       # 2019~ Trackman 투구 물리 로그
│       │   └── sample_submission.csv      # 제출 형식 예시
│       ├── 📁 baseline_submit/           ← ✅ 베이스라인 실행 폴더
│       │   ├── script.py                  # 추론 스크립트 (여기서 실행)
│       │   ├── requirements.txt           # 패키지 목록
│       │   ├── data → (심볼릭 링크 → ../data)
│       │   ├── model/
│       │   │   └── rf.pkl                 # 베이스라인 Random Forest 모델
│       │   └── output/
│       │       └── submission.csv         # 실행 후 생성되는 제출 파일
│       └── data_description.md            # 공식 컬럼 설명서
│
├── 📁 output/                            ← 모델 출력 결과
│   └── submission.csv
│
├── 환경설정_트러블슈팅.md                  # (docs/에 동일 파일 있음)
├── README.md                              # 이 파일
│
└── 📁 강의자료/
    ├── 『LG AI연구원 해커톤 문제 소개』.pdf
    ├── 『지도학습』.pdf
    ├── 『딥러닝 자연어처리 기초와 LLM Agent』.pdf
    ├── 『LLM Application & Evaluation』.pdf
    ├── 『Mathematics for ML』.pdf
    ├── 『Tabular ML: From Classical to Foundation Models』/
    └── 『Optimization & Time-Series Analysis』/
```

> ⚠️ `train.csv`, `trackman_history.csv`는 100MB 이상으로 GitHub에 올라가지 않습니다.  
> 팀원은 아래 **팀원 온보딩** 섹션을 참고해 직접 데이터를 배치하세요.

---

## 📊 데이터 설명

### 피처 구성 (48개 입력 컬럼)

| 그룹 | 컬럼 수 | 주요 내용 |
|------|--------|----------|
| 기본 식별자 · 경기 정보 | 7 | season, game_month, inning, top_bottom 등 |
| 투구 직전 카운트 · 점수 | 8 | balls/strikes/outs_before, score_diff 등 |
| 주자 상황 · 중요도 | 7 | runner_on_1b/2b/3b, base_state, li, win_expectancy |
| 선수 · 팀 정보 | 6 | pitcher_id, batter_id, pitcher/batter_hand, team_id |
| 과거 이력 피처 (`asof_*`) | 20+ | 투수 성공률, 구종 비율, 최근 N경기 성적 등 |

### 핵심 제약사항

- `test.csv` 내부 행 간 통계/rolling/target encoding **금지**
- 현재 투구 **이후** 확정되는 정보 사용 **금지** (Trackman 측정값, 실제 판정 등)
- `trackman_history.csv`는 1:1 join 불가 — 피처 엔지니어링 보조 자료로만 활용

---

## 👋 팀원 온보딩 (레포 처음 받았을 때)

### Step 1. 문서 먼저 읽기

| 순서 | 파일 | 내용 |
|------|------|------|
| 1️⃣ | [docs/README.md](docs/README.md) | 전체 인덱스 + 진행 체크리스트 |
| 2️⃣ | [docs/02_대회_방향성_및_목표.md](docs/02_대회_방향성_및_목표.md) | 대회 목표, Target 변수, 공략법 |
| 3️⃣ | [docs/01_trackman_history_columns.md](docs/01_trackman_history_columns.md) | 데이터 컬럼 상세 설명 |
| 4️⃣ | [docs/환경설정_트러블슈팅.md](docs/환경설정_트러블슈팅.md) | 환경 설정 에러 대처법 |

### Step 2. 대용량 데이터 배치

레포를 받으면 아래 파일들이 없습니다. **LG Aimers 대회 페이지**에서 직접 다운받아 경로에 배치하세요.

```bash
# 아래 경로에 파일을 직접 넣어주세요
공모전 dataset/open/data/
├── train.csv                ← 대회 사이트에서 다운로드
├── test.csv                 ← 대회 사이트에서 다운로드
├── trackman_history.csv     ← 대회 사이트에서 다운로드
└── sample_submission.csv    ← 대회 사이트에서 다운로드
```

### Step 3. 심볼릭 링크 설정 후 베이스라인 실행

```bash
cd "공모전 dataset/open/baseline_submit"
ln -sf "../data" "./data"   # 심볼릭 링크 생성
```

---

## 🚀 빠른 시작 (베이스라인 실행)

### 1. 환경 설정

```bash
# conda 가상환경 생성 (Python 3.11 권장)
conda create -n lgaimers python=3.11 -y
conda activate lgaimers

# 패키지 설치
pip install scikit-learn==1.8.0 joblib==1.5.3 pandas==2.3.3 "numpy<2"
```

> 💡 Anaconda base 환경의 NumPy가 2.x인 경우 충돌 발생 → 반드시 새 환경에서 실행  
> 자세한 내용은 [환경설정_트러블슈팅.md](환경설정_트러블슈팅.md) 참고

### 2. 데이터 연결 (심볼릭 링크)

```bash
cd "공모전 dataset/open/baseline_submit"
ln -s "../data" "./data"
```

### 3. 추론 실행

```bash
conda activate lgaimers
cd "공모전 dataset/open/baseline_submit"
python script.py
```

**실행 성공 시 출력:**
```
Load model...      OK. n_features=47
Load test data...  test=5  submission=5
Build features...  features=47
Inference model... preds=5
Build submission...
✅ Saved: ./output/submission.csv (rows=5)
```

### 4. 제출 파일 생성

```bash
cd baseline_submit
zip -r submission.zip script.py requirements.txt model/ output/
```

---

## 📋 제출 방법

> ⚠️ **팀 구성 전 팀원당 1회 개인 제출 필수**

앞으로 모든 제출 준비와 관리는 `submissions/by_submitter/`에서 수행합니다.
루트나 `submissions/` 바로 아래의 과거 ZIP은 새 제출에 사용하지 않습니다.

1. 새 모델을 학습하고 로컬 시간순 검증 결과를 기록합니다.
2. 평가 서버 방식으로 스모크 테스트와 ZIP 무결성 검사를 수행합니다.
3. 담당자 폴더의 기존 `submit.zip`을 검증된 새 파일로 교체합니다.
4. 담당자는 자기 폴더 안의 `submit.zip`을 이름 변경이나 재압축 없이 그대로 업로드합니다.
5. 제출 직후 `submissions/by_submitter/README.md`에 Public Score, 제출 시각, 정상 실행 여부를 기록합니다.

현재 담당은 전병윤=RF 기준선, 이준형=안정형, 오현기=보정형입니다. 모델 배정을
바꾸면 ZIP 파일뿐 아니라 각 폴더의 `설명.md`와 배정표도 함께 갱신합니다.

**각 `submit.zip`의 내부 구조:**
```
submission.zip
├── script.py
├── requirements.txt
├── model/
│   └── rf.pkl
└── output/
    └── submission.csv
```

---

## 📈 개발 및 실험 진행 내역

### Phase 1 — 베이스라인 제출 ✅
- [x] Random Forest 베이스라인 (`rf.pkl`) 실행
- [x] `submission.csv` 생성 완료
- [x] 리더보드 제출용 zip 생성

### Phase 2 — 피처 엔지니어링 ✅
- [x] 투수 최근 1/3/5경기 폼 추세 및 가중 평균 피처 (`feat_weighted_form`, `feat_form_trend_*`)
- [x] `trackman_history` 기반 투수별 집계 피처 (`scripts/make_pitcher_agg.py`)
- [x] 투수-타자 매치업 및 결측치 처리 전략

### Phase 3 — 모델 실험 및 앙상블 ✅
- [x] LightGBM / XGBoost / CatBoost 비교 실험 (`train_local_v2.py`, `colab_full_pipeline.py`)
- [x] BSS 기반 모델 선별 및 `LightGBM + CatBoost` 앙상블 (`train_local_v3.py`)

### Phase 4 — 확률 보정 & 최종 제출 ✅
- [x] Stratified 5-Fold OOF 검증 및 Platt Scaling / Isotonic Calibration 적용
- [x] 최종 리더보드 상위 22.7% (248 / 1,090팀) 달성

---

## 📚 강의자료 활용 매핑

| 단계 | 관련 강의자료 |
|------|-------------|
| EDA + Feature Engineering | Tabular ML 01~02 |
| 트리 기반 모델 | Tabular ML 02, 지도학습 |
| 딥러닝 Tabular 모델 | Tabular ML 03~04 |
| TabPFN | Tabular ML 06 |
| 시계열 피처 | 이용재 교수 Time Series (4~6강) |
| 최적화 | 이용재 교수 Opt & DFL (1~3강) |
| LLM 피처 아이디어 | LLM Application & Evaluation |

---

## ⚙️ 기술 스택

![Python](https://img.shields.io/badge/Python-3.11-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-orange)
![pandas](https://img.shields.io/badge/pandas-2.3.3-lightblue)
![numpy](https://img.shields.io/badge/numpy-1.26.4-yellow)

---

---

## 📝 문서 기여 가이드

- 분석 결과, 실험 노트 등 새 문서는 **`docs/` 폴더**에 `03_`, `04_` 번호 붙여 저장
- 제출 파일은 **`submissions/` 폴더**에 `submission_v버전_날짜.zip` 형식으로 저장
- 새 문서 추가 시 [docs/README.md](docs/README.md)의 문서 목록 표에 추가

---

*LG Aimers 9기 해커톤 아카이브 | 팀 제구되는김서현 (이준형 · 전병윤 · 오현기) · [@leejunhyeong-02](https://github.com/leejunhyeong-02)*
