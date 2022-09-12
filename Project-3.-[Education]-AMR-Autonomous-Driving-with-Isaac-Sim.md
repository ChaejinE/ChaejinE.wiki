# When
- 2021/04 ~ 2021/09

# Where
- Hancom Academy NVIDIA 기반 자율주행 교육 이수

# Purpose
![image](https://user-images.githubusercontent.com/69780812/189307958-4a0712e0-ab5f-4580-b4e6-03f8910b78be.png)
- 물류 Picking -> 배송 부분에서 들어가는 운반 인력 보조 기능 시뮬레이션

# Role
- NVIDIA Issac-Sim 에서 물류 창고 Autonomous Driving 시나리오 구현

# Description
- [Github](https://github.com/teamlotto/Isaac-Sim-Warehouse)
## Scenario
### [DEMO Video](https://www.youtube.com/watch?v=RTxQUHCtFu8&t=5s)

![image](https://user-images.githubusercontent.com/69780812/189309297-7b3c9c4e-1527-4483-9133-c68aa8b76eba.png)
- Server에 운반할 물류 Container가 존재하는지 Query -> 운반 물류 Container Searching -> 운반 물류 Container 아래 진입 -> 해당 물류의 배송 위치로 운반

## 화물 진입 시나리오 Detail
![image](https://user-images.githubusercontent.com/69780812/189310354-1ef6addd-2a10-4d0b-9863-c9359f32b301.png)
- Container 아래를 cam으로 detection하면서 최대한 가운데로 진입

![image](https://user-images.githubusercontent.com/69780812/189310467-e40ca75f-62f0-4e4e-940a-60140ed45971.png)
- 특정 거리 만큼 진입 후 2D Lidar로 Pose Fine Tuning 후 정중앙으로 진입

## Client Request 구상
![image](https://user-images.githubusercontent.com/69780812/189688750-7b1c895d-451e-471f-bc2a-8fbd65374c87.png)

## User를 위한 Diagram 작성
![image](https://user-images.githubusercontent.com/69780812/189688862-da093ce1-8989-4676-8b23-06c200829193.png)
