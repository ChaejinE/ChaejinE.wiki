# When
- 2022/03 ~

# Where
- Neubility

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
![image](https://user-images.githubusercontent.com/69780812/197320647-04aa7f1f-7c22-43fb-a7bf-014919ec35db.png)

## 1. Data Collection & Data Upload Automation
![image](https://user-images.githubusercontent.com/69780812/197320768-9d5a6474-e68b-49a7-ac60-9bedc2f1339d.png)
- Data Recording Program을 통한 Image Data, Inference 결과를 특정 시간 간격으로 Recording
- 이후, 해당 결과를 Azure Blob Storage로 차례대로 업로드.

![image](https://user-images.githubusercontent.com/69780812/197320739-b91c0b53-9afa-4f1a-a391-7a4f1888cc02.png)

- Data Recording을 하기 전 로봇의 정보를 등록
