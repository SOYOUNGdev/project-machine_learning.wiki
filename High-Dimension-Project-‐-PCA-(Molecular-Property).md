### 원자 수준 시뮬레이션 데이터베이스에서 분자 특성 예측
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FOJ77j%2FbtroAA5hsZP%2FwcluiGPbZ0kLKEk6lCgLe0%2Fimg.jpg" width="600px">

- 1275개의 분자 특징을 회귀분석하여, 원자화 에너지를 예측한다. (고차원 데이터 - PCA 차원축소)
- 첫  번째 열(X1): 데이터 인덱스
- 처음 1275개의 열: 분자 특징으로 작용하는 쿨롱 행렬의 항목
- 1276번째 열: 분자 구조가 얻어지는 Pubchem Id
- 1277번째 열: Quantum Espresso 패키지를 사용한 시뮬레이션을 통해 계산된 원자화 에너지

---

### 🆕 [1 Cycle]
0. 데이터 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/14b9bc6a-2609-443f-ab91-c3f970e9795b)

1. 데이터 전처리
- 불필요한 feature 삭제
- 결측치 및 중복행 확인 후 처리  

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/91f1fc83-3314-4800-a591-66e47a6e80bb)


2. 회귀이므로 PCA 사용하여 차원 축소 진행
- 2차원 먼저 진행 후, 훈련 및 테스트 데이터 프레임 확인  (pca_train_df | pca_test_df)  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/b2264ac2-a674-4895-9773-ef14feed6a9b"> <img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/94b9c1b3-38e1-4f3b-821b-fd4c2f441ecd">

- 보존율 확인
: 0.7720  
(괜찮다고 판단하여 산점도 그려보고자 하였다.)  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/c9391a70-215e-43cf-9efa-2dc7cda5d742">  

-> 2차원 특성 상, 겹쳐져서 보이는 부분이 존재함을 확인했다.
- 3차원으로 차원 축소 진행, 훈련 및 테스트 데이터 프레임 확인  (pca_train_df | pca_test_df)  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/18bdf787-f779-4630-abe3-41bd800e0e6e"><img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/73071ce9-eda5-4bdf-ab3d-8e6b400bd4b1">

- 보존율 확인
: 0.8744

- 3차원 산점도 그래프 확인
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/8acb6aaf-583e-40e9-8f82-2bd38bcb1cd1">

- 3차원으로 확인하니 겹침이 이전보다 나아진 것을 확인하였다. 이후, 파이프라인을 구축하여 모델을 훈련하였다.
- 과적합 유무 판단 과정
   - 훈련 데이터의 예측값과 실제값 산점도 그래프
   <img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/4c302ed6-6f6c-414a-92df-8c7fa2d95030">

   - 테스트 데이터의 예측값과 실제값 산점도 그래프
   <img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/75d133b8-b85f-4be8-a7be-e3a94cc73f45">

   - 교차 검증을 통한 R2 score
   <img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/bbf9d9ef-0827-4d7c-b707-454f252945f3">

#### 📍1275개의 feature들을 PCA 차원축소를 통해 2차원 및 3차원으로 축소해보았다.
- 2차원만 되어도 0.77 정도의 높은 보존율을 보였지만 산점도 그래프에서 겹치는 부분들이 조금 보였기에 차원을 늘려보았다.
- 훈련 데이터와 검증 데이터의 점수차가 크게 나지 않고 교차검증을 통해 출력한 R2 score도 0.78~0.83정도로 큰 차이가 없는 것으로 보아 과적합된 모델은 아닌 것이라 판단된다. 
- 준수한 수준의 모델이 훈련되었음을 확인했다.

| 점수           | 훈련 데이터 | 검증 데이터 |
|------------------|-----------|----------------|
| MSE              | 2.4740    | 2.3659         |
| R2       | 0.8142    | 0.8248         |

---

### 🆕 [2 Cycle: pytorch 이용]

1. 첫번째 사이클과 동일한 전처리 후, 3차원으로 차원 축소 진행
2. pytorch이용하여 훈련 진행
- [결과]  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/48067a42-1984-47a2-9a1c-92d2da51d73b" width="850px">

- [훈련 데이터 손실값| 테스트 데이터 손실값]

<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/8ef33422-adab-4892-9e7a-60408c034df7" width="450px"><img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/9d9df61c-f4d1-479f-9e16-6fa11bc1eac5" width="450px">


#### 📍2 Cycle
- pytorch를 이용하여 훈련한 모델의 손실값이 sklearn으로 훈련한 모델보다 조금 더 높았다.  

| 데이터 세트 | 훈련 데이터 | 테스트 데이터 |
|-------------|------------|--------------|
|  PyTorch    | 3.8641     | 3.4460      |
| scikit-learn | 2.4740    | 2.3659   |  

### 📍 결론: 해당 데이터 세트는 PCA를 이용하여 3차원으로 차원 축소를 진행하고 sklearn으로 훈련한 모델이 가장 적합하다고 판단했다.  