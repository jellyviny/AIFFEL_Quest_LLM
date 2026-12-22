# AIFFEL_Quest_LLM
아이펠 LLM 엔지니어 과정에서 수행한 퀘스트를 모듈별로 정리한 레포지토리입니다.

## 레포지토리 구조
```bash
AIFFEL_Quest_LLM
├── DL                  # 머신러닝과 딥러닝(Deep Learning) 기초 모듈의 퀘스트
│   └── DL01
│       └── README.md
├── NLP                 # 자연어 처리(Natural Language Processing) 기초 모듈의 퀘스트
│   ├── NLP01
│   │   └── README.md
│   ├── NLP02
│   │   └── README.md
│   ├── NLP03
│   │   └── README.md
│   ├── NLP04
│   │   └── README.md
│   └── NLP05
│       └── README.md
├── LLM                 # LLM(Large Language Model) 모듈의 퀘스트
│   ├── LLM01
│   │   └── README.md
│   ├── LLM02
│   │   └── README.md
│   └── LLM03
│       └── README.md
└── Python              # 파이썬 모듈의 퀘스트
    └── README.md
```


# AIFFEL Peer Review

- 리뷰어: 최준호
- 작성자: 홍주희
- 리뷰 파일: `DL/자전거_대여량_예측_프로젝트.ipynb`

### 잘한 점 / 핵심 내용
1. **프로젝트 1 (당뇨병 수치 선형회귀)**
   - 가중치(`W`), 편향(`b`), 손실함수(MSE), 기울기(`gradient`)를 직접 구현해 학습 진행
   - `LEARNING_RATE = 0.1`, 10,000회 학습으로 **test MSE `2880.23`** 달성 (기준 3000 이하 통과)
   - 정답 데이터와 예측값 산점도 시각화 완료

2. **프로젝트 2 (자전거 대여량 예측)**
   - `datetime`을 연·월·일·시·분·초로 분리해 `countplot`으로 데이터 분포 확인
   - `casual`, `registered` 등 불필요한 컬럼을 제외하고 7개 피처(`year`, `month`, `day`, `hour`, `temp`, `humidity`, `windspeed`)만 선택
   - `LinearRegression` 학습 결과 **MSE `19961.90` / RMSE `141.29`** 달성 (기준 150 이하 통과)
   - 온도(`temp`), 습도(`humidity`)별 실제값·예측값 시각화 완료

### 한줄 피드백
두 프로젝트 모두 루브릭 기준(MSE 3000 이하, RMSE 150 이하)을 깔끔하게 통과했고, 시각화와 피처 선택 근거도 명확해서 보기 좋았습니다!

