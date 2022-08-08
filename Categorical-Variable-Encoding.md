# Categorical variable 인코딩 기법 7가지
### One-hot coding
값을 각각 컬럼으로 바꾸고, 1/0으로 여부 표현
### Ordinal coding
순서가 있는 경우에 해당, 컬럼 1개에 대해서 1,2,3,, 으로 값 표현. 컬럼이 늫어나지 않는다.
### Sum coding
### Helmert coding
### Polynomial coding
### Backward difference coding

### Binary coding
one hot encoding 과 유사하지만, 늘어나는 변수의 개수가 훨씬 적다.

### Hashing encoding

### Mean target encoding
- high cardinality 데이터에 효과적인 방법
- 각 카테고리의 값을 학습 데이터의 target 값의 평균값으로 설정한다.


---
### Reference
Potdar, Kedar, Taher S. Pardawala, and Chinmay D. Pai. "A comparative study of categorical variable encoding techniques for neural network classifiers." International journal of computer applications 175.4 (2017): 7-9.
