# 11월 5주차 정리 TIL

## 11월 23일 MON 
### part1 개념
#### 01 AI Literacy 
> 인공지능(AI)의 원리와 한계를 이해하고, 결과물을 비판적으로 평가하며, 윤리적이고 주체적으로 활용하는 종합 역량 

#### 02 AI 기술 포함 관계 (포개진 원)
##### (A) 인공지능
> 컴퓨터나 기계가 학습, 추론, 지각, 언어 이해, 문제 해결, 의사 결정 등 인간의 지적 능력을 수행하도록 구현한 기술과 그 연구 분야를 뜻함
##### (B) 머신러닝
> 전통 프로그래밍은 사람이 만든대로만 하다보니 예상치 못한 상황에서 막히고 머신러닝은 예상치 못한 상황에서도 해결해나간다 <br>
> 추론: 학습이 끝난 모델에 새 입력을 넣어 예측값이나 응답을 생성하는 실행 단계 <br>
> 온도: 다음 토큰을 고를 때 확률 분포를 얼마나 날카롭게(결정적) 또는 평탄하게 조정할지 정하는 샘플링 하이퍼파라미터. 낮으면 일관된 답, 높으면 다양한 표현이 나옴
> 컨텍스트 위도우: 모델이 한 번에 처리하고 기억할 수 있는 최대 토큰 길이. 이 범위를 넘어가면 앞부분 맥락이 잘리거나 주의력이 희석됨. 
> 지도학습: 입력(X)과 정답(y) 쌍을 주고 둘 사이의 관계를 학습하는 방식
> 비지도학습: 정답 레이블 없이 데이터 자체의 구조, 군집, 패턴을 찾아내는 방식
> 강화학습: 에이전트가 환경과 상호작용하며 보상을 최대화하는 행동 전략(정책)을 시행착오 끝에 학습하는 방식 
##### (C) 딥러닝
> 트랜스포머: 순차적으로 처리하던 기존 구조와 달리, 문장이나 토큰 전체를 병렬로 다루며 맥락을 파악하는 신경망 아키텍처. 
> 셀프 어텐션: 시퀀스 내 각 토큰이 다른 토큰들과 얼마나 강하게 연관되는지 가중치를 계산해 문맥을 반영하는 트랜스포머의 핵심 연산 메커니즘. 
> 파운데이션 모델: 방대한 데이터로 폭넓게 사전학습한 뒤 요약, 번역, 코드 생성, 분류 등 다양한 다운스트림 작업에 범용적으로 활용할 수 있는 기반 모델. 
##### (D) 생성형 AI & LLM
> 생성형 AI는 새로운 결과물을 만드는 기술 전체<br>
> LLM은 생성형 AI중 글(언어)을 다루는 모델<br>
> LLM의 작동원리는 확률계산-단어선택-반복

#### 03 AI 리터러시 3가지 원칙
> 확률적 제안임을 인지: 정답 생성기가 아니라 확률 기반 다음 토큰/결과 예측기<br>
> 환각 현상 경계: 학습 데이터, 문맥 밖에서도 단정적으로 꾸며낼 수 있음<br>
> 안전한 활용과 보안: 입력과 출력 모두 데이터 유출, 권한, 정책 이슈와 연결

### part2 코드
#### 타이타닉 데이터셋 다루기
```sh
# 사용한 라이브러리 부르고 버전확인하기
import pandas as pd
import numpy as np
import seaborn as sns
print("pandas:", pd.__version__, "numpy:", np.__version__, "seaborn:", sns.__version__)

# 타이타닉 데이터셋 불러오고 상단 5행 출력하기
df = sns.load_dataset('titanic')
df.head(5)

# 데이터 shape 조회
df.shape

# 자료형 조회 
df.info()

# 기초 통계수학 조회 
df.describe()

# 각 셀의 널(Nan)여부
df.isnull().sum()

# 나이가 비어있는 승객 수, 성별, 클래스 조회 
empty_age = df["age"].isnull()
print("나이 빈칸:", empty_age.sum(), "명")
df.loc[empty_age, ["sex", "age", "class"] ].head()

# 평균값, 중앙값 산출하기
print("평균:", round(df["age"].mean().2))
print("중앙값:", round(df["age"].median().2))

mean_age = df["age"].mean()
df.loc[:, "age"] = df["age"].fillna(mean_age)

# 탑승한 항구 중 최빈값
df["embark_town"].value_counts(dropna=False)

# 최빈값 추출 후 빈칸에 채우는 로직
mean_town = df["embark_town"].mode()[0]
print("최빈값:", mode_town)
df.loc[:, "embark_town"] = df["embark_town"].fillna(mode_town)
df["embark_town:].value_counts(dropna=False)

# embarked town 값으로 설정
df.loc[:, "embarked"] = df["embark_town"].str[0]
df[["embarked", "embark_town"]].isnull().sum()

# deck의 null값에 unknown으로 추가해줌
df["deck"] = df["deck"].cat.add_categories("Unknown").fillna("Unknows")

print(df["deck"].cat.categories.to_list())
print(df["deck"].value_count())

# 튀는 값 확인하기 
print(df["fare"].quantile([0.25, 0.5, 0.75]))
df["fare"].describe()[["25%", "50%", "75%"]]

# IQR 계산(Q3~Q1), 이상수치 Q3+1.5*IQR
q1 = df["fare"].quantile(0.25)
q3 = df["fare"].quantile(0.75)
iqr = q3 - q1
upper = q3 + 1.5*iqr

# 사분위수(Q1, Q2, Q3) 및 IQR 기준 이상치 상한선 (UPPER) 출력과 초과 인원 수 확인하기
print(f"Q1={q1:.2f}, Q3={q3:.2f} IQR={iqr:.2f} UPPER={upper:.2f}")
print("이상 승선요금:", (df["fare"] > upper).sum(), "명")

# 승선요금(fare)이 512 이상인 고객 데이터 필터링 조회
df[df["fare"] >= 512]

# 승선요금 512 이상 이상치를 제거하고 제거 전후 데이터 행 수(len) 비교)
before = len(df)
df = df [df["fare"] < 512].copy()
print(before, "=>", len(df))

# 중복되는 행 확인
print("중복 행:", df.duplicated().sum(), "개")
df[df.duplicated(keep:False)].sort_values(["fare", "age"]).head(5)

# 그래프로 시각화해보기 (+한글폰트로 보기)
import platform
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams["font.family"] = "Malgun Gothic"

## 나이 분포 차트
fig, ax = plt.subplots(figsize=(6,4))
ax.hist(df["age"].dropna(), bins=20, color="blue", edgecolor="black")
ax.set_title("나이분포")
ax.set_xlabel("나이(세)")
ax.set_ylabel("인원 수")
plt.tight_layout()
plt.show()

# 산점도
fig, ax = plt.subplots(figsize=(6,4))
ax.scatter(df["age"], df["fare"], s=12, alpha=0.6)
ax.set_title("산점도")
ax.set(xlabel="나이", ylabel="요금")
plt.tight_layout()
plt.show()

# 박스플롯
fig, ax = plt.subplots(figsize=(10,3))
sns.boxplot(x="class", y="fare", data=df, ax=ax, hue="class", palette="Set2", legend=False)
ax.set_title("등급별 승선요금 분포")
ax.set(xlabel="좌석 등급", ylabel="요금")
plt.tight_layout()
plt.show()

```

## 11월 24일 TUE

### part1 개념
#### 01 numpy
> 다차원 배열과 벡터 연산을 빠르게 처리하는 수치 계산 기반 라이브러리
#### 02 Pandas
> 행과 열로 구성된 DataFrame으로 데이터를 불러오고 정제하며 집계하는데 쓰임
#### 03 Seaborn
> Matplotlib을 기반으로 분포도, 박스플롯, 히트맵 등 통계 차트를 간결한 코드와 세련된 스타일로 그리는 고수준 시각화 라이브러리
#### 04 Matplotlib
> 선, 막대, 산점도 등 기본 그래프를 그리고 축, 제목, 레이아웃을 세밀하게 제어하는 저수준 시각화 엔진
#### 05 .pyplot
> Matplotlib의 서브패키지로서 2D그래프를 생성하고 제어함 
#### 06. Figure
> Matplotlib에서 사용. <br>
> 여러 개의 그래프를 담을 수 있는 전체 창이나 도화지. 전체크기, 배경색, 전체제목등을 다룸
#### 07. Axes
> Matplotlib에서 사용. <br>
> 실제 선, 막대, 산점도 등이 그려지는 플롯 영역. 하나의 Figure안에 여러 개의 Axes를 배치할 수 있음. 각 Axes는 자체 X축, y축(axis), 제목, 범례, 축 범위 등을 가짐
#### 08. Box Plot
> 전체 데이터로부터 얻어진 최솟값, 제1사분위 수(Q1), 제2사분위 수 또는 중위수(Q2), 제3사분위 수(Q3), 최댓값 요약 수치를 사용해서 그린다 
#### 09. 사분위 수
> Box Plot에서 <br>
> 데이터를 4등분한 지점을 의미. 예를 들어 제1사분위수는 전체 데이터 중 하위 25%에 해당하는 값, 제3사분위 수는 전체 데이터 중 상위 25%에 해당하는 값
#### 10. Whisker(수염)
> Box Plot에서 <br>
> 상자(Q1~Q3, 사분위수 범위 IQR) 바깥으로 뻗어 나온 선. 이상치를 제외한 데이터의 퍼짐 범위 
#### 11. sklearn
> Scikit-learn은 파이썬에서 사용하는 머신러닝 라이브러리. 다양한 머신러닝 알고리즘, 데이터 전처리 기능을 제공, 간단하고 일관된 API를 사용하여 사용자가 모델링 작업을 쉽게 수행할 수 있도록 지원. <br>
> 분류(Classification), 회귀(Regression), 군집화(Clustering), 차원 축소(Dimensionality Reduction), 모델 선택(Model Selection), 전처리(Preprocessing)
#### 12. metrics
> 모델의 성능을 쉽게 측정할 수 있도록 함. torch등의 딥러닝에서 얻은 데이터도 numpy나 list로 변환하여 사이킷런의 metrics를 이용하면 매우 쉽게 성능을 구현. 
#### 13. MAE, mean absolute error
> 평균절대오차, 실제값과 예측값의 차이에 절댓값을 씌운 뒤 평균을 구한 회귀 모델 평가 지표. 값이 0에 가까울수록 예측 정확도가 높음 
#### 14. MSE, mean squared error
> 평균제곱오차, 통계,머신러닝, 딥러닝에서 예측값과 실제값의 차이를 제곱해 평균낸 지표. 값이 작을수록 예측 정확도가 높고 큰 오차에 더 큰 가중치를 둠
#### 15. RMSE, root mean squared error
> 평균 제곱근 오차, 회귀 모델이나 예측 모델의 예측값과 실제값 사이의 오차 크기를 측정하는 대표 지표
#### 16. R2 score, r-squared
> 결정계수. 결정계수는 상관계수를 제곱한 값. 하지만 결정계수는 상관계수와 달리 변수간 영향을 주는 정도 또는 인과관계의 정도를 정량화해서 나타낸 수치. 따라서 결정계수는 상관 분석이 아닌 회귀분석에서 사용하는 수치<br>
> 회귀 모델의 성능에 대한 평가지표이며 회귀모델에서 독립 변수가 종속 변수를 얼마나 잘 설명해주는지 보여주는 지표. 하지만 독립변수의 개수가 증가하면 결정계수 또한 함께 증가하여 결정계수에만 의존하여 회귀모델을 평가하기 어려움. 그래서 조정된 결정계수가 제시. 
#### 17. Boolean Mask(불리언 마스크)
> 데이터 길이와 같은 크기의 True/False 배열을 만들어 원하는 조건의 행만 골라내는 필터링 방식 
### part2 코드
#### 엑셀 데이터셋 다루기
```sh
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt 

plt.rcParams["font.family] = "Malgun Gothic"

# 엑셀데이터셋 불러오기
house = pd.read_csv("./datasets/usa_housing.csv")
print(house.shape)

# 특정 조건을 만족하는 주택 데이터 골라내, 몇행 몇열로 되어있는지 확인
small = house[(house["YearBuilt"]>2015) & (house["CrimeRate"] < 40)]

# 그래프그리기
plt.figure(figsize=(8,4))
plt.scatter(house["SquareFeet"], house["Price"], alpha=0.4, label="전체 300채")
plt.scatter(small["SquareFeet"], small["Price"], color="red", s=50, label="2015이후 건축")
plt.xlabel("면적")
plt.ylabel("가격")
plt.legend()
plt.show()

print("전체 300채의 상관계수:", round(house["SquareFeet"].corr(house["Price"]).2))
print("10채의 상관계수", round(small["SquareFeet"].corr(small["Price"]).2))

# 면적(area)과 가격(price)으로 이루어진 오피스 매물 데이터를 난수로 만듦
# 그중 5개에 일부러 높은 추가 금액을 더한 뒤 기초 통계량을 요약

# 난수 생성기 준비
rng = np.random.default_rng(40)

# 기준값 및 면적 생성, 기본가격 생성
a = 200
area = rng.uniform(20, 85, n)
price = (area * 450 + 5000 + rng.normal(0,2500))

# 일부 매물 가격 상향
special = rng.choice(n, 5,replace=False)
price[special] += rng.uniform(15000, 25000, 5).round(-1)

# 데이터프레임 구성 및 요약
office = pd.DataFrame({"area":area, "price":price})
office.describe().round(1)

# 변경된 엑셀파일 다른 이름으로 저장
office.to_csv("./datasets/office.csv", index=False)

# 산점도 차트 그리기
plt.figure(figsize=(8,5))

plt.scatter(office["area"], office["price"], alpha=0.6)

plt.title("오피스텔 시세 200건")
plt.xlabel("면적")
plt.ylabel("가격")
plt.show()

print("상관계수:", office["area"].corr(office["price"]))

# 선형회귀 모델 만들기
from sklearn.linear_model import LinearRegression

X = office[["area"]]
y = office["price"]

model = LinearRegression()

model.fit(X, y)

print(f"기울기 w = {model.coef_[0]} 정답: 450")
print(f"절편 b = {model.intercept_} 정답: 5000")

# 33, 59 가격 예측 데이터프레임 만들기
new = pd.DataFrame({["area": [33, 59]})
model.predict(new).round(-1)

# 학습한 모델로 예측하기 
y_pred = model.predict(X)
line = X.sort_values("area")
line_pred = model.predict(line)

plt.figure(figsize=(8,5))

plt.scatter(office["area"], office["price", alpha=0.6, label="실제 시세")
plt.plot(line["area"], line_pred, color="red", label="모델의 직선")
plt.title("오피스텔 시세 200건 및 예측")
plt.xlabel("면적")
plt.ylabel("가격")
plt.show()

# MAE, MSE, RMSE, R_SCORE
from sklearn.metrics import mean_absolute_error, mean_squared_error, root_mean_squared_error, r2_score
# ---------------------------------------------------------------------------
# 1. 전체 데이터 기준 모델 성능 평가 (실제값 y vs 예측값 y_pred)
# ---------------------------------------------------------------------------
# MAE: 오차 절댓값의 평균 (단위 직관적 파악용, 소수점 없이 정수로 출력)
print(f"MAE = {mean_absolute_error(y, y_pred):,.0f}")
# MSE: 오차 제곱의 평균 (큰 오차에 더 큰 페널티 부여)
print(f"MSE = {mean_squared_error(y, y_pred):,.0f}")
# RMSE: MSE에 루트를 씌운 값 (원래 타깃과 같은 단위 유지)
print(f"RMSE = {root_mean_squared_error(y, y_pred):,.0f}")
# R2 Score(결정계수): 모델이 데이터 분산을 얼마나 설명하는지 (1에 가까울수록 좋음)
print(f"R_SCORE = {r2_score(y, y_pred):.3f}")

# ---------------------------------------------------------------------------
# 2. 특이매물 / 정상매물 불리언 마스크 생성
# ---------------------------------------------------------------------------
# office 전체 행 길이만큼 True 배열을 만든 뒤, 특이매물 인덱스(special)만 False로 변경
normal = np.ones(len(office), dtype=bool)
normal[special] = False
print("특이매물", special)
print("정상매물", normal.sum()) # True 개수 = 정상매물 건수

# ---------------------------------------------------------------------------
# 3. 비교 대상 구간(전체 vs 특이매물 제외)별 주요 지표 산출
# ---------------------------------------------------------------------------
all_rows = np.ones(len(office), dtype=bool)
# (비교 라벨, 필터링용 불리언 마스크) 튜플 리스트
cases = [("전체 200건", all_rows), ("특이매물 제외 195건", normal)] # 전체 매물 선택용 마스크 (전부 True)

for name, mask in cases:
    # 마스크를 적용해 해당 구간의 실제값과 예측값만 추출
    y_true = y[mask]
    y_hat = y_pred[mask]

    # 구간별 평가지표 계산
    mae = mean_absolute_error(y_true, y_hat)
    rmse = root_mean_squared_error(y_true, y_hat)
    r2 = r2_score(y_true, y_hat)
    print(f"{name} MAE {mae} | RMSA {rmse} | RScore {r2}")
```

## 11월 25일 WED

### part1 개념
#### 선형회귀 
하나 이상의 독립 변수(X)와 종속 변수(y) 사이의 선형 관계를 직선(또는 초평면) 방정식으로 모델링해 값을 예측하고 관계를 분석하는 기법

#### 독립변수
실험이나 통계, 수학 모델에서 다른 변수에 영향을 미치거나 결과를 설명하기 위해 설정하는 원인, 입력 변수

#### 경사하강법
함수의 기울기를 계산해 그 반대 방향으로 파라미터를 조금씩 이동시키며 함숫값(손실, 비용)이 최소가 되는 지점을 찾는 최적화 알고리즘 

#### 오차, 잔차
오차(error)는 모집단 기준의 실제 값과 이론적 모형의 차이이고, 잔차(Residual)는 표본 데이터로 추정한 회귀식 예측값과 실제 관측값의 차이 

#### 하이퍼 파라미터
머신러닝이나 딥러닝 모델이 학습하기 전에 사람이 직접 설정하는 외부 구성 값. 모델의 구조와 학습 방식을 제어하며 성능과 일반화에 큰 영향을 미침 

#### 에포크(epoch)
모델이 전체 학습 데이터를 한 번 처음부터 끝까지 학습하는 횟수. 보통 한 번만으로는 학습이 부족해 여러 에포크를 반복하며 오차를 줄여 나감

#### 손실곡선
머신러닝이나 딥러닝 모델을 학습할 때 시간(반복 횟수 또는 에포크)에 따라 손실 값의 변화를 그래프로 나타낸 것 

#### 스케일링
서로 다른 단어나 범위를 가진 특성(Feature)들의 값 범위를 일정한 기준으로 맞추는 전처리 과정 

#### 학습률
머신러닝과 딥러닝 모델이 학습할 때 가중치(파라미터)를 한 번에 얼마나 크게 조정할지 정하는 하이퍼파라미터

#### 모델 파라미터
머신러닝, 딥러닝 모델이 학습 데이터를 통해 자동으로 찾아내고 저장하는 내부 숫자 값 

#### 데이터 누수
AI, 머신러닝 모델이 실제 예측 시점에는 알 수 없는 정보를 학습 과정에 미리 퐇마해 검증 성능이 실제보다 과장되는 현상. 

#### 발산
머신러닝, 딥러닝 학습 과정에서 손실(loss)이나 가중치가 수렴하지 않고 무한히 커지며 학습이 무너지는 현상 

### part2 코드
```sh
# 선형회귀 실습

import pandas as pd
import matplotlib.pyplot as plt

# 선형회귀 모델 임포트 
from sklearn.linear_model import LinearRegression

# 한글 폰트 설정
plt.rcParams["font.family"] = "Malgun Gothic"

# 데이터 (딕셔너리)
data = {
    "hours": [1, 2, 3, 4, 5],
    "scores": {47, 53, 65, 73, 87]
}

# 판다스 데이터프레임으로 전환 
df = pd.DataFrame(data)

# 입력데이터와 정답데이터 분리 
# 입력 데이터(Feature): 2차원 - 독립변수
X = df[["hours"]] # 공부시간
# 출력 데이터(Target): 1차원 - 정답, 종속변수
y = df["scores"] # 시험점수

# 모델 생성 및 학습
# 선형회귀 모델 객체 생성
model = LinearRegression()
# 모델 학습
model.fit(X, y)

# 결과 확인
# 다중 선형회귀의 경우 결과값이 배열로 리턴
# 기울기는 배열 리턴
print(f"기울기: {model.coef_[0]:.2f}") # 기울기 weight
print(f"절편: {model.intercept_:.2f}") # 절편 Bias

# 새로운 데이터로 예측하기 
# 6시간 학습한 학생의 성적 예측
new_data = pd.DataFrame({"hours": [6]}) # X 독립변수 1개 추가
predicted_score = model.predict(new_data)
print(f"6시간 학습한 학생의 예상 성적: {predicted_score[0]:.2f}점")

# 학습 결과 시각화 
# 학습 데이터에 대한 예측값
y_pred = model.predict(X)
print("학습 데이터에 대한 에측값:", y_pred)

# figure 캔버스 생성, 사이즈 정하기
plt.Figure(figsize=(6, 3))
# 실제 생성 (산점도)
plt.scatter(X["hours"], y, color="blue", label="실제 성적")
# 예측한 성적 (회귀직선)
plt.plot(X["hours"], y_pred, color="red", label="예측 성적")
# 6시간 학습한 학생의 예측 성적
plt.scatter(6, predicted_score[0], color="green", label="6시간 예측 성적")
plt.title("공부시간 대비 성적 에측")
plt.xlabel("공부 시간")
plt.ylabel("성적")
plt.legend()
plt.show()

# 모델 평가 
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# MAE: 오차 절대 평균
# 오차의 크기를 직관적으로 이해 
mae = mean_absolute_error(y, y_pred)
print(f"학습데이터에 대한 평균 절대 오차(MAE): {mae:.2f}")
# MSE: 오차 제곱 평균
# 제곱하는 이유는 큰 오차에 대해서 민감하게 반응 
mse = mean_squared_error(y, y_pred)
print(f"학습데이터에 대한 평균 제곱 오차(MSE): {mse:.2f}")
# R2: 결정계수
# 모델이 실제 데이터를 얼마만큼 정확한지를 나타내는 지표 
# 0<==>1
# 음수일경우 학습 실패 
r2 = r2_score(y, y_pred)
print(f"학습데이터에 대한 결정 계수(R^2): {r2:.2f}")
```
<br>

```sh
# 경사하강법(Gradient Descent) 실습

import pandas as pd 
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression
# 배치 경사하강법(BGD): 전체 데이터를 사용, 시간, 리소스 많이 사용  
# 확률적 경사하강법(SGD): 확률적으로 1개의 데이터를 추출해서 하강하는 방법 
from sklearn.linear_model import SGDRegressor
from sklearn.metrics import mean_squared_error

# 학습 데이터 생성
df = pd.DataFrame({
    "hours": [1, 2, 3, 4, 5],
    "scores"': [47, 53, 65, 73, 87]
})

# 독립변수 (입력변수: feature)
X = df[["hours"]]
# 종속변수 (정답: target)
y = df["scores"]

# 선형회귀 
model = LinearRegression()
# 모델학습
model.fit(X, y)
# 예측값
y_pred = model.predict(X)
# 결과값: 경사하강법으로 도달하려는 목표
print(f"weight: {model.coef_[0]:.2f}")
print(f"Bias: {model.intercept_:.2f}")
print(f"MSE: {mean_squared_error(y, y_pred):.4f}")

# 확률적 경사하강법 모델 생성
# SGDRegressor 모델 생성
sgd = SGDRegressor(
    loss="squared_error",       # 제곱 오차 기반 손실함수
    learning_rate="constant",   # 학습률을 일정하게 유지
    eta0=0.01,                  # 초기 학습률
    max_iter=1000,              # 학습횟수 fit() 반복 횟수
    shuffle=False,              # 학습 데이터 섞지 않음
    random_state=42             # 난수 시드 설정 
)

# 전체 데이터를 기준으로 총 몇회 반복
epochs = 1000
# 학습과정 저장 리스트
history = []

for epoch in range(epochs):
    # 전체 데이터 1회 학습 (1 epoch)
    sgd.partial_fit(X, y)
    # 1회 학습 후 에측
    y_pred = sgd.predict(X)
    # 현재 모델의 MSE 계산
    mse = mean_squared_error(y, y_pred)
    # 현재 학습 결과 저장(누적)
    history.append({
        "epoch": epoch + 1,
        "weight": sgd.coef_[0],
        "bias": sgd.intercept_[0],
        "mse": mse
    })

# 학습 기록 => DataFrame으로 변환 
history_df = pd.DataFrame(history)

history_df[ history_df["epoch"].isin([1,5,10,50,100,300,500,1000])]
```

## 11월 26일 THU

### part1 개념
#### 다중선형회귀
두 개 이상의 독립 변수(설명 변수, X1, X2,...)로 하나의 연속형 종속 변수(반응 변수, Y)를 설명하거나 예측하는 통계, 머신러닝 모델 
#### KNN
### part2 코드
```sh
# 다중 선형회귀(Multiple Linear Regression)
# 라이브러리 임포트 및 데이터 준비 
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# 데이터 생성
df = pd.DataFrame({
    "study_hours":      [1, 2, 3, 4, 5, 2, 3, 5, 4, 1],
    "sleep_hours":      [6, 8, 5, 7, 8, 5, 8, 6, 6, 8],
    "practice_count":   [10, 15, 20, 25, 30, 12, 28, 22, 32, 8]
    "score":            [47, 58, 60, 76, 87, 49, 73, 77, 79, 52]
})

# 상관관계 확인(차트)
# 1행 3열의 그래프 영역 설정 생성
fig, axes = plt.subplots(1, 3, figsize=(16, 5))
# 공부시간 + 성적
sns.scatterplot(
    data=df,
    x="study_hours",
    y="score",
    ax=axes[0]
)
# 수면시간 + 성적 
sns.scatterplot(
    data=df,
    x="sleep_hours",
    y="score",
    ax=axes[1]
)
# 문제풀이 개수 + 성적
sns.scatterplot(
    data=df,
    x="practice_count",
    y="score",
    ax=axes[2]
)

# 상관 계수 확인
# 모든 컬럼 사이의 상관계수 확인
corr = df.corr()
plt.figure(figsize=(7,5))
sns.heatmap(
    corr,
    annot=True, # 상관계수 표시
    vmin=-1,    # 최소값
    vmax=1,     # 최대값
    fmt=".2f"   # 소숫점 두자리
)

# 입력 데이터(X)와 정답 데이터
# 복수개의 입력 데이터 
features = [
    "study_hours",
    "sleep_hours",
    "practice_count"
]

# 입력 데이터 (2차원)
X = df[features]
# 정답 데이터 (1차원)
y = df["score"]
# 데이터 차원 확인
print(X.shape)
print(y.shape)

# 다중 선형회귀 모델 생성, 학습
model = LinearRegression()
# 입력 데이터 3, 출력 데이터 1 사용해서 학습
model.fit(X, y)

# 학습된 가중치와 절편 확인
print("가중치", model.coef_)
print("절편", model.intercept_)

# 가중치 시각화 
# 입력변수(독립변수, feature)와 가중치(기울기: weight)
coef_df = pd.DataFrame({
    "feature": features,
    "weight": model.coef_
})

plt.figure(figsize=(6, 2))

# 가로바 막대 그래프 
plt.barh(
    coef_df["feature"], # 세로축에 표시
    coef_df["weight"],
    color="blue"
)
```
<br>

```sh
# KNN
# 데이터 불러오기 
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import fetch_olivetti_faces

# 얼굴 데이터 다운로드
faces = fetch_olivetti_faces(data_home="./datasets")

# 데이터 shape 조회 
print("사진 묶음 크기:", faces.images.shape)
print("정답 묶음 크기;", faces.target.shape)
print("64x64=4096:", faces.data.shape)

print("사람 종류:", np.unique(faces.target))

plt.figure(figsize=(3,3))
# 0번째 사진 출력
plt.imshow(faces.images[0], cmap="grey", vmin=0, vmax=1)
plt.title(f"Person {faces.target[0]}")
plt.axis("off")

corner = faces.images[0][20:28, 20:28]
print("가장 어두운 값:", corner.min())
print("가장 밝은 값:", corner.max())

fig, ax = plt.subplots(figsize=(5,5))
ax.imshow(corner, cmap="grey", vmin=0, vmax=1)
for r in range(8):
    for c in range(8):
        # r번째 행, c번째 열
        v = corner[r, c]
        ax.text(c, r, f"{v:.1f}")
    
def show_persion(person):
    pics = faces.images[faces.target == person]
    fig, axes = plt.subplots(1, 10, figsize=(15, 2))
    for ax, img in zip(axes, pics):
        ax.imshow(img, cmap="grey", vmin=0, vmax=1)
        ax.axis("off")
    
show_persion(0)
```


## 11월 27일 FRI
### part1 개념
#### 로지스틱 회귀
독립 변수와 선형 결합을 바탕으로 사건 발생 확률(0~1 사이 값)을 예측하고 범주형 결과를 분류하는 통계, 머신러닝 모델. <br>
이름이 '회귀'이지만 연속형 숫자가 아닌 분류 문제에 주로 쓰임<br>

- 시그모이드(로지스틱) 함수: 선형 조합 $z = w^T x + b$ 를 $\sigma(z) = \frac{1}{1 + e^{-z}}$에 넣어 0과 1 사이의 확률로 변환
- 임계값 분류: 보통 0.5를 기준으로 높으면 1(양성), 낮으면 0(음성)으로 분류

### part2 코드
```sh
# 40명 사진 출력
# 4 x 10 칸 배치
fig, axes = plt.subplots(4, 10, figsize=(15,8))
for person, ax in enumerate(axes.flat):
    first = faces.images[faces.target == person][0]
    ax.imshow(first, cmap="gray", vmin=0, vmax=1)
    ax.set_title(person, fontsize=10)
    ax.axis("off")

# KNN학습 및 예측
import numpy as np
from sklearn.datasets import fetch_olivetti_faces
from sklearn.neighbors import KNeighborsClassifier

# 섞이지 않은 원본(0번 10장, ..., 39번 10장)
faces = fetch_olivetti_faces(data_home="./datasets")

X = faces.data # (400,4096) 한장의 사진(64x64)을 펼친 데이터
y = faces.target # (400,) 정답: 몇번쨰 사람인가? index

print("X:", X.shape)
print("y:", y.shape)

# 검증용(테스트용) 사진 선택 
new_index = 229
new_photo = X[new_index]

known = np.arange(400) != new_index

# X[Known] 이 True인 339장 사진, 정답
X_known, y_known = X[known], y[known] 

# 인접한 이웃수 
K = 5

# KNN 객체 생성 및 학습
model = KNeighborsClassifier(n_neighbors=K)
model.fit(X_known, y_known)

# 가장 가까운 이웃 K개 찾기 
dist, idx = model.kneighbors([new_photo], n_neighbors=K)

# 가장 가까운 인물
# [10, 20, 31, 9, 11]
print("가장 가까운 이웃:", y_known[idx[0]])

# 이웃과의 거리 
print("이웃과의 거리:", dist[0].round(2))

# 예측한 사람
pred = model.predict([new_photo])
print("예측한 사람:", pred[0])

# 실제 정답
print("실제 정답:", y[new_index])

# 모델 평가
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier

# 전체 사진을 학습용과 테스트용으로 분리 
X_train, X_test, y_train, y_test = train_test_split(
    faces.data, # 사진데이터: 각 사진을 한 줄로 펼친 값(400, 4096)
    faces.target, # 정답데이터: 각 사람의 사람 번호(0..39)
    test_size=0.25, # 전체 사진 중 25%를 테스트용으로 분리 
    random_state=42,
    stratify=faces.target # 각 사람의 사진 비율을 비슷하게 유지
)
K = 5
model = KNeighborsClassifier (n_neighbors=K)
model.fit(X_train, y_train)
# 모델이 처음보는 테스트 사진으로 정확도 평가
accuracy = model.score(X_test, y_test)
print(f"예측 정확도: {accuracy:.2%}")
```

<br>

```sh
# 로지스틱 회귀 
# 데이터 생성
import pandas as pd

df = pd.DataFrame({
    "study_hours": [1, 2, 3, 4, 5, 2, 3, 5, 4, 1],
    "sleep_hours": [6, 8, 5, 7, 8, 5, 8, 6, 6, 8],
    "practice_count": [10, 15, 20, 25, 30, 12, 28, 22, 32, 8],
    "score":        [47, 58, 60, 76, 87, 49, 73, 77, 79, 52],
})

X = df[["study_hours", "sleep_hours", "practice_count"]]
y = df["score"] >= 60

print(f"학생 {len(X)} 명, X : {X.shape[1]}개")
print(df[["score"]].assign(passed=y).head())

# 데이터 분리 및 표준화 
from sklearn.model_selection import train_test_split
from sklearn.perprocessing import StandardScaler

# 학습용 vs 테스트용 데이터 분할 
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

# 표준화 
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = Scaler.transform(X_test)

print(f"학습 {len(X_train)}명, 테스트 {len(X_test)}명")
print(f"첫 학습 학생의 공부시간: {X_train.iloc[0,0]} 시간")
print(f"표준화 값 {X_train_scaled[0,0]:.2f}")

# 모델 학습 
from sklearn.linear_model import LogisticRegression

# 표준화된 학습데이터 + 정답 
model = LogisticRegression(max_iter=1000)
model.fit(X_train_scaled, y_train)

print("클래스 :", model.classes_.tolist())
print("가중치 :", model.coef_[0].round(3))

```
