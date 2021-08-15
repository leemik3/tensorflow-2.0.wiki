## RNN (Recurrent Neural Network)

- 시간적으로 연속성이 있는 데이터를 처리하려고 고안된 인공 신경망
- 이전 은닉층이 현재 은닉층의 입력이 되면서 반복되는 순환 구조를 갖는다
- 기존 네트워크와 다른 점은 '기억을 갖는다'는 것

- 활용 분야 
    - 자연어 처리 : 음성 인식, 단어 의미 판단 및 대화 등 처리
    - 시계열 데이터 처리

- 이론적으로는 long sequence data도 처리할 수 있지만, 실제로는 vanishing/exploding gradient problem으로 인해 몇 개의 step만 볼 수 있음 ([long term dependency](https://github.com/leemik3/tensorflow-2.0/wiki/Long-Term-Dependency)) -> 해결책 : [LSTM](https://github.com/leemik3/tensorflow-2.0/wiki/LSTM), [GRU](https://github.com/leemik3/tensorflow-2.0/wiki/GRU)