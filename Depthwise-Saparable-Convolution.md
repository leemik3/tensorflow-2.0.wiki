## 1. Depthwise Convolution
- 각 채널만의 spatial feature을 추출하기 위함
![image](https://user-images.githubusercontent.com/57309696/152347279-9c9cd4e7-ee1b-4156-a38b-0a6846da5be9.png)

||Parameter 수|설명|
|------|---|---|
|**Standard Convolution**|kernel size * kernel size * input channel 수 * filter 개수|filter channel = input channel 이고, filter 개수를 조절해서 ouput channel을 조절함. input channel 별로 다른 연산을 수행하지 않음|
|**Depthwise Convolution**|kernel size * kernel size * input channel 개수|각 input channel 별로 다른 연산을 수행한다.|


## 2. Saparable Convolution (Point-wise Convolution)
- 1*1 convolution
    1. spatial feature을 가지지 않는다. (depthwise와 반대)
    2. feature map 개수 (output channel)를 조절할 때 사용한다. (dimensional reduction - 연산량 감소)

## 1+2 = Depthwise Saparable Convolution
- 기존 convolution 과 결과적으로는 유사 (spatial, channel 방향 모두 고려함), 연산량은 훨씬 적음

---
### Reference
1. https://paperswithcode.com/method/depthwise-convolution
2. https://coding-yoon.tistory.com/122
3. https://hichoe95.tistory.com/48
4. [논문 리뷰] Huang, H., Tang, B., Luo, J., Pu, H., & Zhang, K. (2021). Residual Gated Dynamic Sparse Network for Gearbox Fault Diagnosis Using Multi-Sensor Data. IEEE Transactions on Industrial Informatics.
