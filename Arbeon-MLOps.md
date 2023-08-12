# 🗓️ When
- 2023/01 ~ 

# 🏢 Company
- [Arbeon](https://www.arbeon.com/ko/)

# 🏆 Goal
- Data Processing Infra
- Experiments Infra
- Continuous Training Pipeline Infra
- Model Serving API Deploy

# 🙇🏻‍♂️ Work
- CVAT Auto Labeling 적용
- Kubeflow Notebook + Mlflow를 이용한 Experiment Infra 구축 및 운영
- Kubeflow Pipeline을 이용한 Basic Continuous Training Pipeline 구축 및 운영
- Basic Deploy 환경 구축 및 운영

# 📝 Description
## Kubeflow + Mlflow를 이용한 Experiment Infra 구축
### Summary
- Experiment를 위한 환경 셋업 후 AI Developer들에게 제공

### Detail

<div align="center">

<img width="500" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/ec77514d-5316-42f0-b8bc-df399d9e81ef">

</div>

- [Rancher](https://www.osckorea.com/solution/rancher?gclid=CjwKCAjw8symBhAqEiwAaTA__Hb2u_ww3FMfNsEHBN8L_EkPrA2adJFRSNxape8E0xMVcPxggABnmxoCe8UQAvD_BwE)를 이용하여 GPU 노드들을 모아 RKE2 클러스터를 구축

<div align="center">

| Notebooks | VSCode |
| --- | --- |
| <img width="1176" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/e335433b-f5a7-49b4-917d-5439bf234302">| <img width="1282" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/0f1023fb-404e-4033-9af8-4f306b922ee1">| 

</div>

- Kubeflow Notebook 환경 Setup

<div align="center">

| NAS Mounts | Server Select |
| --- | --- |
| <img width="668" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/29a9bad5-ade9-40ef-8cf3-5b69b6529915"> | <img width="624" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/56e0ca7f-b516-4229-97fe-3e467f03e3ba"> |

</div>

- 실험을 위한 데이터 저장소(NAS) 선택 기능 제공
- 실험을 위한 서버 선택 기능 제공

<div align="center">

| GPU 제공 | Custom 환경 Image |
| --- | --- |
| <img width="562" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/d0b376b9-0ed4-4502-805a-32bdcfed69b0"> | <img width="619" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/8dcd6795-d62b-4028-a46d-a2bc05bea0fb"> |

</div>

- GPU 노드들을 모두 NVIDIA Runtime으로 셋업 후 제공
- 원하는 환경 내 Custom 환경 컨테이너 이미지를 제공
  - python, cuda, torch 버전 등을 fix 하여 모델 개발의 스펙을 지정하기 쉽도록 하였음.
  - 원하는 환경의 노트북 이미지가 있으면, 셋업하여 제공하였음.

<div align="center">

| 실험 추적 | 모델 버전 관리 |
| --- | --- |
| <img width="1089" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/2ae2ad08-22c7-4696-ba3c-cbca40af2ab7"> | <img width="821" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/671f9dd3-c8cc-4bc3-bfa1-f284c5659fd8"> |

</div>

- mlflow를 통한 실험 기록 및 추적 제공
- mlflow에 모델 저장 및 버전 관리 제공

## Kubeflow Pipeline을 이용한 Basic Continuous Training Pipeline 구축 및 운영
### Summary
<div align="center">

| Pipeline | CICD |
| --- | --- |
| <img width="484" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/d86dadfb-a93b-4f23-b353-1ee6ad8f2835"> | <img width="873" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/a65c3b39-1c6d-45e8-98b4-3b701580b813"> |

</div>

- 모델 별 Train-Test 파이프라인을 만들어 Batch 학습 구축
- Trigger 시 수행되도록 GitLab CICD를 통해 누적된 데이터를 학습하도록 Basic Continuous Training 진행

### Detailed
- Model Template Code 개발 후 mlflow을 통한 실험 기록, 모델 저장 코드 적용
  - Python decoreator로 AI 개발자에게 모듈로서 제공
- 각 Training, Testing 원격 저장소에 CICD 적용
  - Unittest - Execution Test - Docker build - Pipeline Test - Pipeline Deploy 과정을 수행
  - stage : develop, integration, production

## CVAT Auto Labeling 적용
### Summary
- 1차 레이블링을 Auto Labeling으로 대체하여 Data Manager에게 제공

### Detail
<div align="center">
 
| Processing... | Result |
| --- | --- |
| <img width="1333" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/cc612337-7091-433d-972d-8487ba7abe62"> | <img width="703" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/ebc9fb64-ae13-4f7c-b6d7-4bab28a7e983"> |

</div>

- CVAT + [nuclio](https://nuclio.io/)으로 serverless 추론 환경을 구성해 Object Detection, Segmentation 등 다양한 도메인에서 Auto Annotation 기능 구축

## Basic Deploy 환경 구축
### Summary
- CICD, Helm을 통해 배포 로직을 구성하여 모델 배포자에게 제공 

### Detail
<p align="center">
  <img width="764" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/00a0beac-4249-48db-8894-3620b864fbf6" />
</p>
<p align="center">
도식도
</p>

| CICD | Deployment |
| --- | --- |
| <img width="995" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/9b4c1450-0df5-4b40-8051-e2c4993e424b"> | <img width="1160" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/7af0a576-9285-4dac-b77f-fd4cf1a8e608"> |

- 모델 배포를 위한 API를 FastAPI로 개발
- API 코드는 총 4단계 (develop, integration, staging, production) 순으로 CICD 수행
  - CI는 unittest를 거치고, CD는 Helm을 통해 Cluster로 배포 