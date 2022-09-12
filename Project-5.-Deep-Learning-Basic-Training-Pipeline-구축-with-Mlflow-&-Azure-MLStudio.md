# When
2022/03 ~ 2022/05

# Where
- (주) Neubility

# Purpose
- 딥러닝 학습 결과 공유 및 모델 버저닝을 통한 관리

# Role
- 딥러닝 Training Pipeline 구축

# Description
- 딥러닝 학습 결과 공유 및 모델 버저닝을 통한 관리 필요성 인지
- MLOps Life cycle 중 Training & Tracking 부분을 우선 순위로 두고, 개발 진행 
- mlflow(tracking & model Versioning)도입
  - 원활한 experiment tracking 공유를 위해 Azure MLStudio를 mlflow tracking server로 도입

![image](https://user-images.githubusercontent.com/69780812/189653148-94539cc7-98be-4409-8ed3-2dcdb8c420c8.png)
- 2가지 형태의 Repository 구성
  - 1. mlflow control github repostiory 용도 : model github repository's code execution using docker
  - 2. model github repostiory 용도 : train, test, validation using mlflow
- mlflow client API로 model train, test, validation github repository를 docker로 실행하는 파이프라인 코드 개발
  - 사전에 model train, test, validation github repository에 MLproject 및 mlflow API를 통해 param, artifacts 저장을 위한 의존성 코드 주입
  - mlflow tracking server를 Azure MLStuio 로 설정

![image](https://user-images.githubusercontent.com/69780812/189655234-139a9b9b-2cf0-44e7-9a6f-97dd3768dc7b.png)
- 실험 결과 Azure MLStudio로 공유

![image](https://user-images.githubusercontent.com/69780812/189655330-e444309e-8457-46e9-9f68-3c19472c2444.png)
- Production Level Model Azure MLStudio로 공유

![image](https://user-images.githubusercontent.com/69780812/189655417-14e25c01-b187-452b-bd2b-546c7bdb63ab.png)
- Artifacts Azure MLStudio로 공유