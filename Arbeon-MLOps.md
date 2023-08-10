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
- Kubeflow를 이용한 Experiment Infra 구축
- CVAT Auto Labeling 적용
- Basic Deploy 환경 구축

# 📝 Description
## Kubeflow를 이용한 Experiment Infra 구축
### Summary
- Experiment를 위한 환경 셋업 후 AI Developer들에게 제공

<div align="center">

| Notebooks | VSCode |
| --- | --- |
| <img width="1176" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/e335433b-f5a7-49b4-917d-5439bf234302">| <img width="1282" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/0f1023fb-404e-4033-9af8-4f306b922ee1">| 

| NAS Mounts | Server Select |
| --- | --- |
| <img width="668" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/29a9bad5-ade9-40ef-8cf3-5b69b6529915"> | <img width="624" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/56e0ca7f-b516-4229-97fe-3e467f03e3ba"> |

| GPU 제공 | Custom 환경 Image |
| --- | --- |
| <img width="562" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/d0b376b9-0ed4-4502-805a-32bdcfed69b0"> | <img width="619" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/8dcd6795-d62b-4028-a46d-a2bc05bea0fb"> |

</div>

### Detail
- [Rancher](https://www.osckorea.com/solution/rancher?gclid=CjwKCAjw8symBhAqEiwAaTA__Hb2u_ww3FMfNsEHBN8L_EkPrA2adJFRSNxape8E0xMVcPxggABnmxoCe8UQAvD_BwE)를 이용하여 GPU 노드들을 모아 RKE2 클러스터를 구축
- Kubeflow 환경 구축 후 Notebooks(Jupyter Lab, VSCODE)환경 셋업 및 제공
  - GPU runtime NVIDIA로 셋업
  - ECR과 연동하여 특정 Pytorch, cuda 버전 컨테이너 이미지를 안정적으로 제공. 특정 환경에서 개발하므로 중구 난방의 환경에서 개발하지 않았게 되었음.
  - 필요한 NAS를 mount 할 수 있도록 셋업

## CVAT Auto Labeling 적용
### Summary

| Processing... | Result |
| --- | --- |
| <img width="1333" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/cc612337-7091-433d-972d-8487ba7abe62"> | <img width="703" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/ebc9fb64-ae13-4f7c-b6d7-4bab28a7e983"> |

### Detail
- CVAT + [nuclio](https://nuclio.io/)으로 serverless 추론 환경을 구성해 Object Detection, Segmentation 등 다양한 도메인에서 Auto Annotation 기능 구축

## Basic Deploy 환경 구축
### Summary
<p align="center">
  <img width="764" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/00a0beac-4249-48db-8894-3620b864fbf6" />
</p>
<p align="center">
도식도
</p>

| CICD | Deployment |
| --- | --- |
| <img width="995" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/9b4c1450-0df5-4b40-8051-e2c4993e424b"> | <img width="1160" alt="image" src="https://github.com/ChaejinE/ChaejinE/assets/69780812/7af0a576-9285-4dac-b77f-fd4cf1a8e608"> |

### Detail
- 모델 배포를 위한 API를 FastAPI로 개발
- API 코드는 총 4단계 (develop, integration, staging, production) 순으로 CICD 수행
  - CI는 unittest를 거치고, CD는 Helm을 통해 Cluster로 배포 