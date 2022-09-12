# When
- 2022/06 ~ 2022/09

# Where
- (주) Neubility

# Purpose
- Image Data 추출 공용 프로그램 및 시간 단축

# Role
- Data Extraction을 위한 Web Server 개발

# Descripiton
- GUI Tool보다 Web이 더 공용 프로그램으로써 이용하기 좋다고 판단
- 기존 잘 안되는 부분만 확인하여 추출하는 Image Extraction 과정을 개선하고자 진행
  - 기존 : mp4 or ros2 bag record db3 파일 저장 => USB 추출 => NAS 업로드 => 다운로드 => 각 개인의 image extraction code => Inference => Training에 사용할 이미지 filtering => Server Local File system에 저장
  - 개선 : mp4 or ros2 bag record db3 파일 저장 => Azure Blob Storage Upload => Image Extraction Web 이용 => Training 사용할 이미지 Azure Blob Storage에 저장.
- 해당 공용 Tool을 통해, 일주일 걸리는 작업을 하루로 단축

![image](https://user-images.githubusercontent.com/69780812/189687054-29a17a10-2b03-4c32-bf24-b43272eb5a9e.png)
- Image Data Extraction을 하기 위한 Web Page

![image](https://user-images.githubusercontent.com/69780812/189687174-daf9aa01-632c-4469-b05d-77ff8fd48877.png)
- 추출하고자하는 파일 선택

![image](https://user-images.githubusercontent.com/69780812/189687366-a81eed8d-48b5-48c6-9864-690bf00ffaa0.png)
- 해당 Frame에 대한 현재 model의 inference 결과를 보면서 잘 안되는 부분을 Button을 조작해 Training/Test/Validation Data 추출

![image](https://user-images.githubusercontent.com/69780812/189687561-d34de6a0-6d4b-409a-a196-331dd6c5c978.png)
- 자동으로 Blob Storage에 저장