# Loss Function (손실 함수)

두 가지 관점
- Back propagation이 잘 작동하는지의 관점 : Cross Entropy가 더 좋음
- Maximum Likelihood 관점 : continuous 한 output이면 MSE, discrete한 output이면 CSE

### 평균 제곱 오차 (MSE)
- 실제 값과 예측 값의 차이를 제곱하여 평균을 낸 것
- 작을 수록 예측력이 좋음
- y가 연속형 변수일 때 주로 사용 
- 회귀에서 주로 사용됨
```angular2html
model.compile(optimizer=tf.keras.optimizers.SGD(lr=0.1), loss='mse')
```

### 크로스 엔트로피 오차(CEE)
- 분류 문제에서 원핫 인코딩을 했을 떄만 사용할 수 있음
- 분류 문제에서는 데이터의 출력을 0과 1로 구분하기 위해 시그모이드를 주로 사용하는데, 
시그모이드 함수에 포함된 자연 상수 e 때문에 평균제곱오차를 적용하면 매끄럽지 않은 그래프가 되므로
  크로스 엔트로피 손실 함수를 사용한다. (자연 로그를 모델의 출력값에 취함)


--- 
### Reference
[Youtube : naver d2, '오토인코더의 모든 것 1/3 - 30분 경](https://www.youtube.com/watch?v=o_peo6U7IRM)