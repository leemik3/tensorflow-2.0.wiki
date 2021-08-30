### Autoencoder
- 입력을 출력으로 복사하는 신경망
- 은닉층의 노드 개수가 입력값보다 적음

1. **인코더 (인지 네트워크 / Recognition Network)** : 특성에 대한 학습 수행
2. **은닉층 (병목층)** : 모델의 뉴런 개수가 최소인 계층. 차원이 가장 낮은 입력 데이터의 압축 표현이 포함됨
3. **디코더 (생성 네트워크 / Generative Network)** : 병목층에서 압축된 데이터를 원래대로 재구성(reconstruction). 최대한 입력에 가까운 출력 생성
4. **손실 재구성** : 입력층과 출력층의 뉴런 개수가 동일하다는 것만 제외하면 일반적인 다층 퍼셉트론 (MLP)과 구조가 동일. 손실 함수는 입력과 출력의 차이로 계산

#### 오토인코더가 중요한 이유
1. 데이터 압축
2. 차원의 저주 예방 : 특성 개수를 줄여주기 때문에 데이터 차원이 감소하여 차원의 저주 피할 수 있음
3. 특성 추출 : 비지도 학습으로, 자동으로 중요한 특성을 찾아 준다.

#### 오토인코더에서 많이 사용되는 손실함수
1. 평균 제곱 오차 : 입력 값이 (0,1) 범위에 있지 않은 경우
2. binary cross entropy : 입력 값이 (0,1) 범위에 있는 경우

---

# Lecture : AutoEncoder and Variational AutoEncoder - 딥러닝 홀로서기
- 오토인코더 개념이 어려워서 들음
- link : https://www.youtube.com/watch?v=54hyK1J4wTc

**기존 supervised learning** : loss function을 줄여나가는 방향으로 학습!  
그런데 label이 없는 데이터는 loss function이 없는데? --> AutoEncoder 등장

**AutoEncoder** : input data와 reconstructed input data와의 차이를 loss function으로!    
따라서 loss function을 줄인다 = input data와 reconstructed input data와의 차이를 줄인다 = z 벡터에 중요한 feature만 남기는 방향으로 학습

P<data>(x) -> z 벡터 -> <model>(x)

Q. 어떤 확률 분포? A. reconstructed image 기준으로 이 이미지의 이 픽셀 value가 몇일 확률 (3 channel 이면 channel 별로 다 예측이겠지?)

### Generative Models의 분류
1. Explicit density estimation : p<model>(x)가 어떻게 생겼는지 정확히 정의할 수 있음
   1. Tractable density : density를 계산할 수 있음  ex) PixelRNN/CNN
   2. Approximate density : density를 가정하고 근사하는.. (뭐 이런) ex) Variational AutoEncoder, 
2. Implicit density estimation : p<model>(x)가 어떻게 생겼는지는 모르겠지만 sampling은 할 수 있음
[그림첨부]

---

# Lecture Note : 오토인코더의 모든 것 - naver d2
- 오토인코더 개념이 어려워서 들음
- link : https://www.youtube.com/watch?v=o_peo6U7IRM

## Autoencoder
input과 output이 동일한 값을 가지도록 하는 네트워크면 Autoencoder라고 부름

### Autoencoder의 Keywords
1. Unsupervised learning
2. Nonlinear dimensionality reduction  
    = Representation Learning  
    = Efficient coding learning  
    = Feature Extraction  
    = Manifold Learning  
3. Generative model learning
4. ML density estimation (Maximum Likelihood estimation)
> 오토인코더 학습 시 : 학습방법은 **Unsupervised learning**을 따르며, loss는 negative ML로 해석된다. (**ML density estimation**)  
> 학습된 오토인코더에서 : 인코더는 차원 축소 역할을 수행하며 (**Manifold Learning**), 디코더는 생성 모델 역할을 수행한다. (**Generative model learning**)


## [CH1. Revisit Deep Neural Networks]
Deep Neural Network를 학습시키는 거랑 Maximum Likelihood랑 같다