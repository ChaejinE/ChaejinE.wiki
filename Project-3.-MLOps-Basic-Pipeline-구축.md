# When
- 2022/03 ~ 2022/12

# Company
- (주) Neubility

# Purpose
- 데이터 구축 자동화
- 모델 학습 공유 및 자동화
- 모델 배포 자동화

# Role
- Web Server 구축 (Interface 역할)
  - Backend(Django), Frontend(Vue.js)
- MLflow, Azure MLStudio를 이용한 Pipeline 구축

# Description
## 0. Basic Pipeline 구상
![image](https://user-images.githubusercontent.com/69780812/197320999-ddc16b8c-1509-4242-94c0-80d4f7eb404e.png)

## 1. Data Collection & Data Upload Automation
### Summary
![image](https://user-images.githubusercontent.com/69780812/197322588-fbe0eddf-7ce5-438b-94e5-1e9cff89f360.png)
- Data Collection & Upload 할지를 Server에 Request
- 데이터 수집이라는 응답을 받으면, Data Recording Program을 실행하여 Image Data, Inference 결과를 특정 시간 간격으로 Recording
- 이후, 해당 결과를 Azure Blob Storage로 차례대로 업로드.

### Detail
| Robot 정보 등록  | Record 로봇 리스트 | 업로드 상태 확인 |
| ------------- | ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197320782-42d6246c-5f10-4327-a924-da19a5ac459c.png)  | ![image](https://user-images.githubusercontent.com/69780812/197320965-8b0adcd8-06d2-4a44-967d-ca26194276d4.png)  | ![image](https://user-images.githubusercontent.com/69780812/197320810-04ef8cbb-baf8-4c0d-9d66-d112dad1a09d.png) |
- Data Recording 준비를 위한 Page
  - Data Recording을 하기 전 로봇의 정보 및 수행할 Task 등록
  - Record 수행하는 Robot List up
  - 업로드 중, 성공, 실패 File List를 확인

## 2. Data Extract & Labeling
### Summary
![image](https://user-images.githubusercontent.com/69780812/197321947-2433b4ca-5d0a-42ed-9e37-892688a86857.png)
- Web Server로 Data 추출 후 Labeling 진행

### Detail
| Image Extract Page | CVAT Auto Labeling |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197323030-9683a42b-31b1-44a8-9d2e-8211ff8ac8f7.png) | ![image](https://user-images.githubusercontent.com/69780812/197323522-587421c6-56d0-4e46-bef0-5f887314b64b.png) |
- Data Extract를 위한 Page
- nuclio platform을 활용한 Semi-AutoLabeling 도입
  - Custom model 이용

## 3. Model Training & Tracking
### Summary
![image](https://user-images.githubusercontent.com/69780812/197322340-15f1c2b2-631d-4488-8c5e-fc0cc7ed4b6a.png)
- 모델 Train/Test를 위한 정보를 Server에서 입력
- Server는 Celery worker에 해당 정보를 전달
- worker는 해당 정보를 통해 mlflow api github repository의 코드를 실행
- mlflow api github repository는 해당 모델의 train을 담당하는 github repository를 해당 hyperparmeters, branch로 실행
- train/test를 담당하는 github respository는 Azure MLstudio로 artifacts, best model, parameters를 logging 

### Detail
| Train/Test page  | Metric |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197323337-0485ab51-88d2-4c65-a47a-8017b4bb12ad.png) | ![image](https://user-images.githubusercontent.com/69780812/197323423-5457d0cc-a9b8-4f2a-ab9f-f92ad6892a54.png) |

| Artifacts | Models |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197323432-9c8dc15d-a11b-4ed6-9899-af62c390864d.png) | ![image](https://user-images.githubusercontent.com/69780812/197323439-56e3f0ca-e7c7-4cad-9ff3-abb180c008a6.png) |
- Training을 하기 위한 Page
- Mlflow API를 통해 model repository 제어 코드 개발
- Model Repository에 mlflow api를 통해 logging 코드 적용
- Azure MLStudio 로깅 및 결과 공유

## 4. Model Deployment
- 구상중 ...
### Summary
### Detail
