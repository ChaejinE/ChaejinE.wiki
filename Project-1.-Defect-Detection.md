# 🗓️ When
- 2020/02 ~ 2021/03

# 🏢 Company
- [(주)삼진엘앤디](http://www.samjin.co.kr/kor/)

# 🏆 Goal
- 시료의 결함을 Detection해서 고객 제품의 품질 향상

# 🙇🏻‍♂️ Role
- Deep Learning Model 논문 Searching 및 구현
- Computer Vision 기능 개발 및 Test
- 광학 물품 조사 및 설계

# 📝 Description
## 1. Dust(um) detection
### Summary
- 작은 결함을 찾는 Deep Learning model 논문 Searching
- 결함 데이터 수집 및 해당 모델 검증
- train, test code 구현 및 적용
- 광학 테스트 기구 설계

### Detail
| Paper Searching | Train/Test Code 개발 |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/189300833-69817c6b-032f-4a06-826c-0bd97727d028.png) | ![image](https://user-images.githubusercontent.com/69780812/189301699-6b28c155-c458-447d-8d90-38219c2f505d.png) |
- [Segmentation Based Deep Learning Approach For Surface-Defect Detection](https://arxiv.org/pdf/1903.08536.pdf)
  - um 단위의 작은 Defects을 찾는데 유리하면서도, 런타임에 적절한 가벼운 모델을 선정
- [Github](https://github.com/ChaejinE/DeepLearning_SSDD/tree/main/ssdd/train)
- tensorflow2를 이용해 modeling, train, test code 개발

| 광학 테스트 기구 설계 | um 단위 결함 검출 |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/189302175-9d646d89-a923-48b4-8a18-e30c98d5dd80.png) | ![image](https://user-images.githubusercontent.com/69780812/189301939-6567ff98-7b86-4493-8472-16ca3436f723.png) |
- 4 면의 결함을 동시에 처리하기 위한 Machine Setup 진행
- 위 먼지들을 Segmentation 기반으로 학습한 모델을 통해 검출하는 S/W 개발 (보안상 UI는 게시 X)

## 2. ESS 결함 Detection
### Summary
- 정상과 결함과의 차이를 구분하는 Computer Vision SW 개발

### Detail
| 너트 삽입 불량 | 미성형 불량 |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/189305156-0d3c6a6f-b1bb-49e3-8e44-0749712ccf6b.png) | ![image](https://user-images.githubusercontent.com/69780812/189305873-194cd81b-7fe6-4053-8c8b-378d8f5a4e52.png) |

- 너트 삽입 불량
  - 불량 데이터 확인 후 여러 실험 진행
  - 대부분의 삽입 불량 시 오른쪽과 같이 윗면, 아랫면 구멍의 차이 분포가 차이가 많이 나는 것을 확인
  - Gray Convert -> 너트 윗면 아랫면 면적차이 계산 (Contours, area) -> threshold 지정 후 불량 검사
- 미성형 불량
  - 불량 데이터 확인 후 여러 실험 진행
  - 정상, 비정상 이미지에서 해당 ROI의 유사도가 명확히 차이는 것을 확인
  - Gray Convert -> Histogram -> 정상 이미지들의 Histogram 평균을 threshold로 불량 검사