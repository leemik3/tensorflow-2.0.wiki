### Batch Size
mini batch의 데이터 수, 가중치 1회 갱신 기준   

### Iteration
- 한 mini batch에 대해서 한 iteration
- 한 epoch를 진행하기 위해서 이뤄지는 가중치 갱신 횟수   

### Epoch
전체 데이터셋에 대해서 1회 학습 기준   

- batch size * iteration = 전체 데이터 수   

---

### 배치 경사 하강법 (BGD : Batch Gradient Descent)
전체 학습 데이터를 하나의 배치로 묶어 학습시키는 경사 하강법
- 배치 크기가 n
- 1 epoch 당 1 업데이트
- 메모리가 가장 많이 필요 : 전체 데이터를 한 번에 처리하기 때문
- 수렴이 안정적


### 확률적 경사 하강법 (SGD : Stochastic Gradient Descent)
전체 데이터 중 단 하나의 데이터를 이용하여 경사 하강법을 1회 진행
- 배치 크기가 1
- 속도가 빠르다
- 수렴에 shooting 발생
- 기울기가 매우 크게 바뀜

### **미니배치 확률적 경사 하강법 (MSGD : Mini-Batch Stochastic Gradient Descent)
- 전체 데이터를 batch size개씩 나눠 배치로 학습
- 배치 크기는 사용자 지정
- 배치 크기가 클수록 성능이 좋지만, 메모리 문제가 발생할 수 있음

+) 최근에는 MSGD로 SGD를, 미니배치로 배치를 쓰는 경우가 많다.