# Joint training, Alternate Training
1개의 model에서 n개의 output이 출력 : n개의 서로 다른 loss 발생, 어떻게 처리하느냐에 따라 2가지 방법


### Joint Training
여러 개의 loss들을 하나의 값으로 더해서 최종 loss로 사용


### Alternate Training
loss 개수에 맞게 optimizer를 생성해 각 optimizer를 번갈아 가면서 학습