data preprocessing 단계에서 사용할 수도 있고, anomaly 상황에 대한 분석을 할 수도 있고  application 하기 나름

#### 공통적으로 [Class-Imbalance](https://github.com/leemik3/tensorflow-2.0/wiki/Class-Imbalance) 문제를 많이 겪음
---
## 종류

#### Supervised Anomaly Detection

#### Semi-Supervised (One-Class) Anomaly Detection

#### Unsupervised Anomaly Detection

---
## 기법

#### 1. Reconstruction / Autoencoder
- 정상 샘플 : 복원된 데이터가 input과 비슷함
- 비정상 샘플 : 복원된 데이터가 input과 다름
Normal data를 잘 reconstruct하는 generative model (GAN, etc)을 학습시킴
Reconstruct loss가 높은 (임계값 기준) 데이터를 비정상 데이터로 분류

#### 2. One class classification
Normal feature들이 한 점에 모이도록 hypersphere을 학습시킴
Train feature의 중심과 멀리 있을 경우 비정상 데이터로 분류

#### 3. Feature matching
데이터들의 feature에 대한 확률 분포 분석
Normal feature의 분포와 다를 경우 비정상으로 분류
