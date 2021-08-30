### 생성 모델 (Generative Model)
- 주어진 데이터를 학습하여, 데이터 분포를 따르는 **유사한 데이터를 생성**하는 모델

┌ discriminative model (판별자 모델) : 입력 이미지(x)에서 특성 추출을 잘 수행해서 정답(y)를 정확히 분류한다.  
└ generative model (생성자 모델) : 판별자 모델에서 추출한 특성들의 조합을 이용하여 새로운 입력 이미지를 만들어 낸다. 
입력 이미지에 대한 데이터 분포 p(x)를 학습

### 생성 모델의 유형
**1. 명시적 방법 (explicit density)**
- 확률 변수 p(x) 정의
- 변형 오토인코더 (variational autoencoder)  

**2. 암시적 방법 (implicit density)**
- 확률 변수 p(x)에 대한 정의 없이 p(x)를 샘플링하여 사용
- GAN(Generative Adversarial Network)