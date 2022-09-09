# When
- 2020/11 ~ 2020/02

# Role
- Computer Vision Algorithm 구현

# Description
## 너트 삽입 불량 Inspection Algorithm
![image](https://user-images.githubusercontent.com/69780812/189305156-0d3c6a6f-b1bb-49e3-8e44-0749712ccf6b.png)
- 왼쪽이 정상, 오른쪽이 불량
- 불량 데이터 확인 후 여러 실험을 진행
  - 대부분의 삽입 불량 시 오른쪽과 같이 윗면, 아랫면 구멍의 차이 분포가 차이가 많이 나는 것을 확인
- Gray Image 변환 -> 너트 윗면 아랫면 면적차이 계산 (Contours, area) -> threshold 지정 후 불량 검사