# Activation Function (활성화 함수)

![img](https://media.vlpt.us/images/hojp7874/post/c5df2d33-8ab2-483f-a24c-5c541eada090/image.png)

### linear
- 입력 뉴런과 가중치로 계산된 결괏값이 그대로 출력

### 시그모이드 함수 (sigmoid)
- 선형 함수의 결과를 0~1 사이의 비선형 형태로 변형
- 주로 로지스틱 회귀와 같은 (이진) 분류 문제를 확률적으로 표현하는데 사용
- Saturating Nonlinearity
- [Saturation 문제](https://github.com/leemik3/tensorflow-2.0/wiki/(~ing)Saturation-Problem)
- 기울기 소멸 문제 (vanishing gradient problem)

### 하이퍼볼릭 탄젠트 함수 (tanh)
- -1~1 사이의 비선형 형태로 전황
- 시그모이드애서 결괏값의 평균이 양수로 편향된 문제를 해결 
- 시그모이드의 최적화 과정이 느려지는 문제 개선
- 기울기 소멸 문제 
- Saturating Nonlinearity


### ReLU
- 경사 하강법에 영향을 주지 않아 학습 속도가 빠르다.
- 기울기 소멸 문제가 발생하지 않는다
- 은닉층에서 주로 사용
- 음수 값을 입력받으면 항상 0을 출력하기 떄문에 학습 능력이 감소한다.
- Non-Saturating Nonlinearity


### Leaky ReLU
- 렐루 함수의 문제를 해결


### Softmax 함수
- 보통 출력 노드의 활성화 함수로 많이 사용한다.


---

# Linear, Nonlinear Activation Function?
### Linear
    h(x) = cx (c는 상수)

1. Back Propagation 사용이 불가능
역전파는 활성화 함수를 미분하여 사용하는데, 미분값이 상수가 되므로 입력값과 무관한 결과가 나옴

2. 은닉층을 무시하고, 얻을 수 있는 정보를 제한함

### Nonlinear
1. 입력과 관련있는 미분값을 얻어서 역전파가 가능함
2. 심층 신경망을 통해 더 많은 핵심 정보를 얻을 수 있음


---
### Reference
https://subinium.github.io/introduction-to-activation/