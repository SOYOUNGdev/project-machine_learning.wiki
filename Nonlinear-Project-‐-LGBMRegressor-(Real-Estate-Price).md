### 부동산 가격 예측
<img src="https://cdn.woodkorea.co.kr/news/photo/202307/74235_84692_1423.jpg">

- 부동산 특성을 회귀분석하여, 부동산 가격을 예측한다. (비선형)

1. transaction date: 거래 날짜
2. house age: 현재년도 - 준공년도
3. distance to the nearest MRT station: 역까지의 거리
4. number of convenience stores: 주변 편의점 수
5. latitude: 위도
6. longitude: 경도
7. house price of unit area: 단위 면적 당 가격

---

### 🆕 [1 Cycle]
0. 데이터 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/8c4d4b71-cb5b-420c-bfa6-20ec0ec23337)

1. 결측치 및 중복행 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/3adec1d8-7d4d-4bfa-8792-0d67564ccad6)

2. 선형 vs 비선형 판단
- 타겟 데이터와 feature의 상관관계를 통해 알아보고자 하였다.

<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/649e2f55-b50d-41fd-9929-05bec49974d1" width="450px"> <img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/a050e16f-d6a4-4bb3-8a16-2948c12046b5" width="450px">

- 상관관계가 높은 두 feature에 대한 산점도 그래프를 확인해보았으나, 정확히 비선형/선형에 대한 판단을 내리기 힘들었다.
- 우선 둘 다 훈련을 진행해 보기로 하였다.  

| Model                    | R2 |
|--------------------------|-----------|
| 선형 회귀    | 0.5716    |
| 선형(다항) 회귀  | 0.6489    |  

👉 선형회귀로 훈련한 모델의 R2 score가 0.57정도로 높지않았기 때문에 다항회귀를 사용하였더니, 더 높은 수치를 볼 수 있었다.  
따라서 비선형이라 판단하고 트리모델로 훈련을 진행해보았다.  

| Model                    | R2 (전) |
|--------------------------|-----------|
| DecisionTreeRegressor    | 0.6028    |
| RandomForestRegressor    | 0.7255    |
| GradientBoostingRegressor| 0.6852    |
| XGBRegressor             | 0.6884    |
| LGBMRegressor            | 0.6631    |

- 비선형(RandomForest)방식으로 훈련을 진행했을 때의 R2 score가 가장 높았다. 
- RF모델로 훈련을 진행해보고자 하였다.  
**[결과]**
MSE: 55.3091, RMSE: 7.4370, MSLE: 0.0335, RMSLE: 0.1830, R2: 0.7425

#### 과적합 유무 판단을 위한 과정

- 훈련 데이터의 실제값과 예측값 산점도 그래프
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/e665440a-1333-4a05-8dfa-5b4365cbc462">

- 테스트 데이터의 실제값과 예측값 산점도 그래프
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/3c3bc14c-6901-47ad-a019-94b5fac454e4">


👉 두 데이터의 R2 score의 차이가 0.2정도로 과적합이 의심되는 결과를 볼 수 있었다.  

- 교차 검증을 통한 R2 score  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/7d0828cf-559a-4b5f-83a1-1f091960e0d2)
   
📍**1 Cycle 결과**   
- 교차 검증을 통한 R2 score가 감소와 증가를 반복하는 양상을 보이고, 최소와 최대값의 차이가 0.55정도이다.
- 두 데이터의 R2 score의 차이가 0.2정도로 과적합이 의심되는 결과를 볼 수 있었다.    
- 따라서 과적합이 발생한 것이라 판단된다.  
- pytorch를 통해 수치도 함께 확인해보고자 한다.

---

### 🆕 [2 Cycle: pytorch이용]
- 두 번째 사이클의 데이터 전처리 방식과 같이 전처리를 진행하고 pytorch 방식을 사용하여 loss값을 측정해보았다.
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/2444683b-474f-40ab-8870-c8e636bd0d0f">

- 90만번째 epoch가 가장 낮은 loss값을 보였으며, 이후부터는 점차 다시 증가하는 것을 확인했다.
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/e66d8622-67fe-42da-a911-73d650deb2bc"> 

📍**2 Cycle 결과**   
- 90만번째 이후 손실값이 올라가는것으로 보아 과적합이 발생했다는 것을 확인했다.
- 이를 해결하기 위해 Lasso/Ridge를 사용해보고자 하였다.  

---

### 🤔 Lasso vs Ridge
 OLS를 통해 다중 공산성을 확인해본 뒤, Lasso와 Ridge 중 어떤 방법을 사용할지 선택하고자 한다.  
- 특성 선택이 필요한 경우: 다중공선성이 심한 특성들 중에서 특정 특성을 선택하여 모델을 더 간단하게 만들어야 한다면 Lasso 회귀를 사용합니다.  
- 모든 특성을 보존하면서 규제가 필요한 경우: 모든 특성을 유지하면서 다중공선성을 줄이고 모델의 일반화 성능을 향상시키고자 한다면 Ridge 회귀를 사용합니다.

1. OLS 확인  

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/35cf26fb-a544-44bd-8d8f-719fc36083c5)

2. 다중 공산성 확인   

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/52a33cb2-005b-4e5e-a0b2-ca6218635e1b)

#### 다중공산성이 매우 큰 feature들이 존재함을 확인했다. 
우선 상관관계와 VIF 수치를 확인해보고 상관관계는 비교적 낮고, 다중 공산성이 높은 feature를 먼저 삭제해보고자 한다.    

- 규제 없이(alpha=1, max_iter=10000000)  
MSE: 27.5930, RMSE: 5.2529, MSLE: 0.0192, RMSLE: 0.1385, R2: 0.7322  

- 규제 적용(alpha=10, max_iter=10000000)  
MSE: 29.4940, RMSE: 5.4308, MSLE: 0.0198, RMSLE: 0.1409, R2: 0.7137

#### 과적합 판단을 위한 과정
1. 훈련 데이터의 실제값과 예측값 산점도 그래프

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/e3db21f9-f37b-46d8-9136-db6ed304393e)  

2. 테스트 데이터의 실제값과 예측값 산점도 그래프

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/b7115136-b330-4b5d-8292-c69b55c07de7)


### 📍 규제를 강화하기 전과 후의 R2 score를 비교해보았을 때, 강화 후 과적합이 비교적 많이 해소된 것을 볼 수 있었다.  
Lasso를 통해 과적합이 해소되고 더 일반화되었다고 판단하였다.  

---



#### 📍pytorch를 통해 훈련한 모델의 loss값이 sklearn을 이용하여 훈련한 모델보다 더 높고, 훈련 데이터의 R2값이 더 낮았다.  
이 데이터 세트는 RandomForest 모델을 이용한 비선형 회귀 방식이 가장 적합하다고 판단하였다. 
