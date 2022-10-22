# When
- 2020/05 ~ 2021/02

# Company
- (주)삼진엘앤디

# Purpose
- 시료의 결함을 Detection해서 고객 제품의 품질 향상

# Role
- Deep Learning Model 논문 Searching 및 구현
- Computer Vision 기능 개발 및 Test
- 광학 물품 조사 및 설계

# Description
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