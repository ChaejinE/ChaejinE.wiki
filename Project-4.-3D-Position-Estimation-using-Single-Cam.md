# When
- 2022/04 ~ 2922/06

# Where
- (주) Neubility

# Purpose
- 카메라를 이용해 후방에서 객체를 인지하여 접촉 사고 방지

# Role
- 3D Position Estimation S/W Develop

# Description
- dark programmer가 말하는 지면 투영 방법 중 [3D 변환](https://darkpgmr.tistory.com/153)을 이용한 방법을 선택하여 진행.
- 3D 변환 방법은 Single Cam에 대한 방법론으로 Object가 지면에 있다는 가정하에 World 좌표계에서 Object가 지면상의 어느 위치에 있는지를 알아내는 간단한 카메라 기반 거리 추정 방법
- 서스펜션으로 인해 처짐을 고려한 로봇 Base link의 ground를 World 좌표계로 기준 지정.

![image](https://user-images.githubusercontent.com/69780812/189477723-dce12ab9-d983-49a2-9abc-1189a4225f3f.png)
- 왼쪽 그림 처럼 2D Image의 Point(u, v)를 Suscribe 하면, Transformation Matrix를 통해 오른쪽 그림 처럼 로봇 좌표계 기준 3D Position(x, y, z)를 계산하여 Publish 한다. 

## Appendix
![image](https://user-images.githubusercontent.com/69780812/189477799-f64d4bea-1321-480d-a948-af4edce3020b.png)
- 위 수식을 이용해 base_link에서의 X, Y 좌표를 찾을 수 있었다. (Z=0, Object는 지면에 있다는 가정)
- 이 수식으로 해당 좌표를 찾기 위해서는 Tx, Ty, Tz, dx, dy, dz를 알아야함을 알 수 있다.
- 이 수식에 대한 간단한 설명을 진행하면 아래와 같다.

![image](https://user-images.githubusercontent.com/69780812/189477844-912fb791-8d56-4af4-83b5-7147edd51d81.png)
- 아래첨자는 해당 좌표계에 대한 문자이다.
  - c : camera coordinates system
  - w : world coordinates system
  - P_c : point in the camera coord
  - P_w : point in the world coord
  - t : translation vector in the camera coord
  - R_w^c : world to camera Rotation matrix
- world 좌표계에서 잡힌 한 점을 camera 좌표계에서 point로 표현하는 수식이다.

![image](https://user-images.githubusercontent.com/69780812/189477867-8d03b217-a672-49b9-becf-98fb0a017dc5.png)
- camera에서의 point를 world 좌표계에서 point로 표현하는 수식이다.