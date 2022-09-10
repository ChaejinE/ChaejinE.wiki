# When
- 2020/11 ~ 2020/02

# Where
- (주)삼진엘앤디

# Purpose
- 본사 ESS 시료 Defects Detection S/W 납품

# Role
- Computer Vision Algorithm Develop

# Description
- [Github](https://github.com/ChaejinE/ESS_Inspect)
- 보안상 UI 이미지 X

## 너트 삽입 불량 Inspection Algorithm
![image](https://user-images.githubusercontent.com/69780812/189305156-0d3c6a6f-b1bb-49e3-8e44-0749712ccf6b.png)
- 왼쪽이 정상, 오른쪽이 불량
- 불량 데이터 확인 후 여러 실험 진행
  - 대부분의 삽입 불량 시 오른쪽과 같이 윗면, 아랫면 구멍의 차이 분포가 차이가 많이 나는 것을 확인
- Gray Image 변환 -> 너트 윗면 아랫면 면적차이 계산 (Contours, area) -> threshold 지정 후 불량 검사

## 미성형 불량 Inspection Algorithm
![image](https://user-images.githubusercontent.com/69780812/189305873-194cd81b-7fe6-4053-8c8b-378d8f5a4e52.png)
- 왼쪽이 정상, 오른쪽이 불량
  - 불량이 오른쪽처럼 끝만 미성형된 것을 찾아주는 니즈가 명확
- 카메라를 왼쪽에서 바라보도록 배치
- 불량 데이터 확인 후 여러 실험 진행
  - 정상, 비정상 이미지에서 해당 ROI의 유사도가 명확히 차이는 것을 확인
- Gray Convert -> Histogram -> 정상 이미지들의 Histogram 평균을 threshold로 불량 검사