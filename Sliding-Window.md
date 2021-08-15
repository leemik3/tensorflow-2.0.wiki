Rolling window = Sliding Window 같은 듯?

- window size (m)
- forecast horizon (h)

![](https://kr.mathworks.com/help/econ/rollingwindow.png)


---

# Sampling rate based sliding window structure
- unit step (time) : t  
ex) 6 - 6초 동안  
- sampling frequency (rate) : k  
ex) 50 - 1초에 50번 수집
- window size : t * k  
ex) 300 - 총 300번 수집 

[예시 reference](https://ieeexplore.ieee.org/abstract/document/8976123?casa_token=c7Hb9XqLhG4AAAAA:_nhpXqaxmMRkc7FjekJq9ZBmKE47BlI3VapL2TRh0ALRIP6XED3yNLcYZ0YKZfDY8Exo3FNXS9Q) Ⅲ-B unit segmentation 부분