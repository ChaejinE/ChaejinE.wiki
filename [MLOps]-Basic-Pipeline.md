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
![image](https://user-images.githubusercontent.com/69780812/197320999-ddc16b8c-1509-4242-94c0-80d4f7eb404e.png)

## 1. Data Collection & Data Upload Automation
### Summary
![image](https://user-images.githubusercontent.com/69780812/197321009-75b6ea59-12be-4462-b17e-17b651ce4a79.png)

- Data Recording Program을 통한 Image Data, Inference 결과를 특정 시간 간격으로 Recording
- 이후, 해당 결과를 Azure Blob Storage로 차례대로 업로드.

### Detail
- Data Recording을 하기 전 로봇의 정보를 등록

![image](https://user-images.githubusercontent.com/69780812/197320782-42d6246c-5f10-4327-a924-da19a5ac459c.png)

![image](https://user-images.githubusercontent.com/69780812/197320965-8b0adcd8-06d2-4a44-967d-ca26194276d4.png)


![image](https://user-images.githubusercontent.com/69780812/197320810-04ef8cbb-baf8-4c0d-9d66-d112dad1a09d.png)

- 업로드 중, 성공, 실패 File List를 확인 가능하도록 개발
