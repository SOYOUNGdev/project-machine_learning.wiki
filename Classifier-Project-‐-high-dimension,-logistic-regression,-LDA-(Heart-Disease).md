### 심장병 예측
<img src="https://www.hkn24.com/news/photo/202110/322253_189701_341.jpg" width="600px">

- 심장병의 특성을 회귀분석하여, 향후 10년간 심장병의 발병을 예측한다. (분류-logistic regression / 차원 축소)

1. male: 성별
2. age: 나이
3. education: 교육 수준
4. currentSmoker: 현재 흡연자 여부
5. cigsPerDay: 하루에 흡연하는 평균 담배 개수
6. BPMeds: 혈압약 복용 여부
7. prevalentStroke: 뇌졸중 여부
8. prevalentHyp: 고혈압 여부
9. diabetes: 당뇨병 여부
10. totChol: 총 콜레스테롤 수치
11. sysBP: 수축기 혈압
12. diaBP: 확장기 혈압
13. BMI: body mass 지수
14. heartRate: 심박수
15. glucose: 포도당 수치
16. TenYearCHD: 타겟 데이터

---

### 🆕 [1 Cycle]
0. 데이터 확인  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/070bd12d-ef89-4878-96c1-114085526624)

1. 데이터 전처리
- 불필요한 feature 삭제(education 삭제)
- 결측치 및 중복행 처리(dropna 사용하여 결측치 제거)  

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/bccb82fc-ed4b-450a-9eda-57ffdb000f16)

![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/d2b0b9f9-e22b-45cf-89b2-3ebb44f543a6)

2. LDA 차원 축소
- 이진 분류이므로 1차로 진행  
3. 파이프라인 구축하여 모델 훈련진행
4. 훈련 결과 확인
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/81027d3e-bdf7-4f04-beb5-67a1b23d0518">

#### 🤔 현재 모델에서의 정밀도 vs 재현율

>True Positive (TP): 모델이 심장병을 심장병으로 올바르게 분류한 경우   
False Positive (FP): 모델이 정상을 심장병으로 잘못 분류한 경우(error I)  
True Negative (TN): 모델이 정상을 정상으로 올바르게 분류한 경우  
False Negative (FN): 모델이 심장병을 정상으로 잘못 분류한 경우(error II)   

>정밀도 (Precision): 모델이 심장병으로 예측했을 때, 실제로 심장병인 비율을 나타낸다.   
재현율 (Recall): 실제 심장병인 환자 중에서 모델이 심장병을 정확히 예측한 환자의 비율을 나타낸다. 즉, 모델이 심장병을 얼마나 놓치지 않고 예측했는지를 의미한다.
>> 👉 error II이 error I보다 훨씬 나쁘다! 따라서, Threshold(임계치)를 낮춰 재현율(Recall)을 높이는 것이 적합하다.

- 임계치 조정 전, 정밀도/재현율 그래프 확인
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/e8065254-a0cb-43c0-b020-f95e13d1f316" width="600px;">

- 가장 적절한 임계치 확인 
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/ed79f008-e201-46a6-bd2d-00c64af9064c">  

- 해당 값으로 임계값 조절 후 결과 재확인
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/ff256841-bece-4cb4-a8c5-945335613e3f">

### 📍 1 Cycle
- 임계치를 조정하여 재현율을 올려보았지만, 정확도에 비해서 여전히 낮은 정밀도와 재현율을 보였다.
- 훈련 데이터와 검증 데이터 사이의 정확도 등의 평가 점수에 큰 차이가 없는 것으로 보아 과적합 문제는 아닌 것 같다.  

| 점수         | 훈련 데이터 | 검증 데이터 | 테스트 데이터 |
|----------------|--------------|----------------|----------------|
| Accuracy       | 0.9863       | 0.9867         | 0.9853         |
| Precision      | 0.9556       | 0.9167         | 0.9000         |
| Recall         | 0.5244       | 0.4500         | 0.4736        |
| F1 Score       | 0.7022       | 0.6185         | 0.6206         |

- 타겟 데이터의 비중이 한쪽으로 쏠려있어서 이러한 문제가 발생한 것 같다.  
![image](https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/ef94ffaa-8543-47a3-973b-ee6916d5f5d0)

- 다음 사이클에서는 오버 샘플링을 통해 타겟 데이터의 비중을 맞춘 뒤, 차원 축소 및 회귀 훈련을 진행해보고자 한다.  

---

### 🆕 [2 Cycle: 타겟데이터 오버 샘플링]

1. 첫번째 사이클과 같은 데이터 전처리 + 오버 샘플링  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/bee2c10b-2eb3-4a7c-8384-7100ca8cb7ff"><img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/845b61ed-61a7-4106-a59e-7d7c82e65362" width="350px">

2. LDA 차원 축소 진행, 파이프라인 구축하여 훈련 진행 후 결과 확인  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/33dbeb2e-f021-4c7a-9bf3-44292d79f567">

#### 📍 정밀도와 F1 score의 수치가 많이 낮은 것을 확인했다. 
임계치 조정을 통해 성능을 조정해보기로 한다.  


3. 임계치 조정 전, 임계치에 따른 정밀도/재현율 그래프 확인  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/c034d268-f0a6-412d-9c8c-5d75e301c18c" width="600px"> 

4. 가장 적절한 임계값 찾기  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/bd1ce897-dd32-44d6-be1f-0a65bcbdbb1a">

5. 해당 값으로 임계값 조절 후 결과 재확인
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/8708f4a8-8bbf-4c4b-851a-5144dd6cbbff">

### 📍 2 Cycle
- 타겟 데이터의 비중을 맞춰 보고자 오버샘플링을 하였으나 재현율을 높이면 정밀도가 현저히 낮아지며 모델의 성능이 많이 저하되는 것을 볼 수 있었다.
- 과적합 유무를 알아보기 위해 훈련 데이터와 검증 데이터를 나누어 정확도 등의 평가 지표를 통해 수치를 비교하였더니 차이가 크게 나타났다.  

| 점수         | 훈련 데이터 | 검증 데이터 |
|----------------|--------------|----------------|
| Accuracy       | 0.8445       | 0.8840         |
| Precision      | 0.8719       | 0.1474         |
| Recall         | 0.8077       | 0.7000         |
| F1 Score       | 0.8386       | 0.2435         |  

-> SMOTE를 통해 오버샘플링을 진행하면서 과적합된 모델이 훈련된 것 같다.
- 데이터의 많은 손실이 예상되지만, 오버 샘플링이 아닌 언더 샘플링을 통해 모델의 성능을 올려보고자 한다.

---

### 🆕 [3 Cycle: 타겟 데이터 언더 샘플링]

1. 첫번째 사이클과 같은 데이터 전처리 + 타겟 데이터 언더 샘플링
2. LDA 차원 축소 진행, 파이프라인 구축하여 훈련 진행 후 결과 확인  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/ec096d96-8023-4894-b3b7-3dffad38979e">

#### 📍 재현율을 더 올리기 위해 임계치 조정을 하고자 한다.  

3. 임계치 조정 전, 임계치에 따른 정밀도/재현율 그래프 확인  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/1cab4f1b-112f-4f3f-8ead-d01e73f35699"> 

4. 가장 적절한 임계값 찾기  
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/89611ece-b700-4b74-8876-dd9ef55845c7">

5. 해당 값으로 임계값 조절 후 결과 재확인
<img src="https://github.com/SOYOUNGdev/project-machine_learning/assets/115638411/a725deb0-4183-4262-8a94-2713787f4a5f">


### 📍 3 Cycle
- 언더 샘플링을 통해 타겟 데이터의 비중을 맞춘 뒤, (LDA 이용)차원 축소와 (logistic regression)회귀 훈련을 진행하였다.
- 이전에 오버 샘플링 했을 때 보다 훈련 데이터와 검증 데이터 간의 평가 수치 차이가 작아진 것을 보아 과적합이 해결되었다고 생각된다.  

| 점수         | 훈련 데이터 | 검증 데이터 |
|----------------|--------------|----------------|
| Accuracy       | 0.8712       | 0.7561         |
| Precision      | 0.8889       | 0.8261         |
| Recall         | 0.8312       | 0.7600         |
| F1 Score       | 0.8591       | 0.7917         |

- 현재 모델에서는 재현율이 정밀도 보다 높아야 더 좋은 모델이므로 임계치를 낮춰 재현율을 올리고자 하였다.  
  그 결과, 임계치 조정 전보다 조금 더 나은 성능을 보이는 모델을 훈련할 수 있었다.

| 임계치 조정 여부 | 정확도 | 정밀도 | 재현율 | F1 | ROC-AUC |
|-----------------|--------|--------|--------|----|---------|
| 조정 전          | 0.7805 | 0.7895 | 0.7500 | 0.7692 | 0.7798 |
| 조정 후          | 0.8537 | 0.8182 | 0.9000 | 0.8571 | 0.8548 |
