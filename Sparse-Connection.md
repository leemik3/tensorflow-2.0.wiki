fully connected 된 네트워크와 달리 sparse하게 연결한다.  
input layer에서 output layer로 나가는 layer간의 관계를 통계적(statistical)으로 분석한 후, 연관관계(correlation)가 강한 것들끼리만 연결.  

**Fully connection**  
- 장점 : 행렬연산으로 생각하고 GPU에서 병렬 처리할 수 있다.  
- 단점 : DNN 구조에서 노드나 layer이 증가하게 되면 optimization 측면에서 NP hard 문제로 귀결된다. 

**Sparse connection**  
- 장점 : CNN 구조에서 노드나 layer이 증가할 때 polynomial 문제로 귀결시킬 수 있다 (대충 해결할 수 있다는 뜻인듯)  
- 단점 : Dense connection에 비해 까다롭다.   

### Reference
[tistory : GoogLeNet(Inception)](https://89douner.tistory.com/62)  
[Youtube : Inception and Xception](https://www.youtube.com/watch?v=V0dLhyg5_Dw)