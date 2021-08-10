### 필요한 이유
Internal Covariate Shift로 인한 vanishing gradient problem
- 기존에는 ReLU 쓰기, 학습률 줄이기, initialization에 신경 쓰기,,, 로 해결했음

### Batch Normalization이란?
- internal covariate shift를 줄이는 과정을 거침
- layer input의 평균과 분산을 고정시키는 정규화 과정을 수행함

### Batch Normalization의 효과
- 파라미터 크기와 초깃값에 따른 '기울기의 의존성'을 줄임으로써 gradient flow에 긍정적 영향을 줌 -> 높은 learning rate을 쓸 수 있게 됨
- 모델을 정규화해서 드롭아웃의 필요성을 낮춤
- saturating nonlinearities를 사용할 수 있게 함

