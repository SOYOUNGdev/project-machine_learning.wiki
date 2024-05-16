### 항공편 가격 예측
<img src="https://images.chosun.com/resizer/sk7c2RqKSC-I7sHhqtwn0wB6JWs=/616x0/smart/cloudfront-ap-northeast-1.images.arcpublishing.com/chosun/CP2YZVF3O4CH6QK4LAWJUES4ZE.jpg">

- 항공의 특성을 회귀분석하여, 항공편의 가격을 예측한다. (선형)

1) airline: 항공사 이름. 6개의 서로 다른 항공사가 있는 범주형  
2) flight: 비행기의 항공편 코드에 관한 정보를 저장. 범주형  
3) Source City: 항공편이 이륙하는 도시. 6개의 도시를 갖는 범주형  
4) Departure Time: 시간대를 그룹화하여 생성된 범주형. 출발 시간에 대한 정보를 저장. 6개의 고유한 시간 라벨.  
5) departure_time: 출발지와 목적지 도시 사이의 정류장 수를 저장하는 3개의 고유한 값을 갖는 범주형.  
6) Arrival Time: 시간 간격을 그룹화하여 생성된 범주형. 6개의 고유한 시간 레이블. 도착 시간에 대한 정보.  
7) destination_city: 항공편이 착륙할 도시. 6개의 도시를 갖는 범주형.  
8) class: 좌석 클래스에 대한 정보를 포함하는 범주형. bussiness / economy  
9) duration: 도시간 이동에 소요되는 전체 시간을 시간 단위로 표시하는 연속형 변수  
10) days_left: 예약일 - 여행일  
11) price: 티켓 가격  


### 🆕 [1 Cycle]
0. 데이터 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/09269d04-9988-42ef-bdbc-c20aa25bf95f)

1. 데이터 중복행 및 결측치 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/f3257373-5f7d-4e4e-b26f-889d7f7e876a)

2. 불필요한 feature삭제 (flight, destination_city, source_city), 라벨 인코딩 진행  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/2a019bee-3e44-429f-a3b2-9a25588fecc4)

3. Linear Regression으로 훈련 진행  
MSE: 48204787.4606, RMSE: 6942.9668, R2: 0.9062

- train 데이터 세트의 실제값과 예측값을 나타낸 산점도 그래프  
MSE: 48205137.3360, RMSE: 6942.9920, R2: 0.9065
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/43a51ff5-2bf4-4026-ad2f-b30d32c998d4">

- test 데이터 세트의 실제값과 예측값을 나타낸 산점도 그래프  
MSE: 48204787.4606, RMSE: 6942.9668, R2: 0.9062
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/10c1db70-0c9a-4d4d-be7b-c5c4d19289cb">

### 📍 대각선에서 멀리 떨어진 데이터의 분포가 많은 것으로 보아 예측성능이 높지 않다고 판단하였다.  
다음 cycle에서 이상치 제거 및 타겟 데이터의 분포 확인을 통한 전처리를 다시 하고자 한다.  

### 🆕 [2 Cycle]
1. 데이터 중복행 및 결측치 확인
2. 불필요한 feature삭제 (flight, destination_city, source_city)
3. 라벨인코딩 (feature: class, departure_time, arrival_time, stop) 진행  
4. 다중 공산성 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/07e09f2a-67c0-41b3-a1f6-b5af6f665f23)

5. 원핫 인코딩 (feature: airline)

<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/c1515a95-4768-4aab-9371-fbf84e642d94">


6. 예측 정확도를 높이기 위한 이상치 제거 및 타겟 데이터에 로그 적용

<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/0b7cd5fd-a78d-4386-9db6-7fc4dd89066f"><img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/1fd0f3ae-6633-4f98-8670-83eefaf8df36">

[훈련 진행]
1. Linear Regression으로 훈련 진행  
MSE: 0.1148, RMSE: 0.3388, MSLE: 0.0012, RMSLE: 0.0343, R2: 0.8997  

2. 트리 모델로 훈련 진행  
DecisionTreeRegressor  
R2: 0.8422  
RandomForestRegressor  
R2: 0.8562  
GradientBoostingRegressor  
R2: 0.8467  
XGBRegressor  
R2: 0.8617  
LGBMRegressor  
R2: 0.8563  

#### 👍Linear Regression 적합하다고 판단.  


- train 데이터 세트의 실제값과 예측값을 나타낸 산점도 그래프
   - MSE: 0.1143, RMSE: 0.3380, MSLE: 0.0012, RMSLE: 0.0342, R2: 0.9003
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/e403552c-5515-448e-85ec-1d37284ea578">

- test 데이터 세트의 실제값과 예측값을 나타낸 산점도 그래프
   - MSE: 0.1148, RMSE: 0.3388, MSLE: 0.0012, RMSLE: 0.0343, R2: 0.8997
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/ffa2e597-c930-43a5-beba-f61e92e08c4b">

- 교차 검증을 통한 R2
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/0f32dd38-1450-4985-99ca-d5576f516662">

- 훈련 데이터세트의 MSE평균: 0.11426600318016386
- 테스트 데이터세트의 MSE평균: 0.11480501124997729

- 훈련 데이터세트의 r2평균 : 0.9064781146065988
- 검증 데이터세트의 r2평균 : 0.9057634142258774
- 테스트 데이터세트의 r2평균 : 0.9061732579595706


#### 📍 여러 데이터 전처리를 한 뒤, 다시 훈련을 진행한 결과 MSE값의 차이가 적고 훈련/검증/테스트 데이터 세트의 R2 score차이도 작은 것을 확인했다. 
과적합이 없는 준수한 성능의 모델이 훈련되었다고 판단했다.    

---

### 🆕 [3 Cycle: pytorch 이용]

1. 두번째 사이클과 동일한 전처리 후, pytorch를 이용하여 훈련 진행
- epoch = 100000까지 / learning rate = 0.0001  

- [결과]
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/5459252c-e595-4c88-8f28-d9c595fcd045" width="850px">

- [훈련 데이터의 손실값 | 테스트 데이터의 손실값]

<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/13dc9e23-2377-4896-8485-cfe8c6ef9363" width="450px"><img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/632d176e-8156-4dd3-a523-fd163cc5aa57" width=450px>



| 사용 라이브러리 | 훈련 데이터 | 테스트 데이터 |
|-------------|------------|--------------|
|  PyTorch    | 0.1143     | 0.1148       |
| scikit-learn | 0.11426   | 0.11480      |
#### 📍 60000번째 이후, 더 이상 손실값이 줄어들지 않는 것을 확인했다. 각 손실 값은 sklearn을 통해 훈련을 진행한 모델의 손실값과 거의 동일하였다.  

### 📍 최종 결론: 항공편 예측 데이터 세트는 linear regression 모델이 가장 적합하다고 판단했다. 