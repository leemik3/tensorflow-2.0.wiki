오차 정보를 역전파시키는 과정에서 기울기가 급격히 0에 가까워져 학습이 안 되는 현상  
### 원인
- 내부 공변량 변화 (internal covariance shift)
    - 네트워크의 각 층마다 활성화 함수가 적용되면서 입력 값들의 분포가 계속 바뀌는 현상
    - 논문 曰) change in the distribution of network activations due to the change in network parameters during training (훈련하는 동안 네트워크의 파라미터가 바뀌면서, network activations의 분포가 바뀌는 현상)
    - -> 해결하면 training이 빨라짐
- 너무 높은 learning rate - gradients explode나 vanish됨

### 해결 방법
- 손실 함수로 ReLU 사용
- 초깃값 튜닝
- 학습률 조정
- Batch Normalization
- gradient clipping

#### 참고 (Reference : [Batch Normalization 논문](https://www.cs.toronto.edu/~hinton/absps/JMLRdropout.pdf))
- 기존의 Saturation problem으로 인한 vanishing gradient problem은 ReLU를 사용하거나, 초깃값 튜닝, 작은 학습률 사용으로 다뤄졌었음. 그러다가 Batch Normalization 등장
- 사실상 Internal covariance shift을 타겟으로 제안된 해결 방법은 **Batch Normalization**
- 원래는 학습률을 낮춰서 조정해야하는데, 배치 정규화 과정을 거치면 파라미터 크기나 초깃값 설정에 따른 기울기 의존성이 적어지기 때문에 높은 학습률을 쓸 수 있음


#### 참고 wiki : [Batch Normalization](https://github.com/leemik3/tensorflow-2.0/wiki/Batch-Normalization)


