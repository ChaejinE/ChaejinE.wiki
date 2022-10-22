# When
- 2022/07 ~

# Where
- (주) Neubility

# Purpose
- 카메라를 이용한 객체 3D Position 추정

# Role
- 3D Position Estimation S/W Develop

# Description
## 1. 3D transformation method
### Summary
- 여러 지면 투영 방법 중 [3D 변환](https://darkpgmr.tistory.com/153)을 이용한 방법을 선택하여 진행.
- 3D 변환 방법은 Single Cam에 대한 방법론으로 Object가 지면에 있다는 가정하에 World 좌표계에서 Object가 지면상의 어느 위치에 있는지를 알아내는 간단한 카메라 기반 거리 추정 방법

### Detail
| 2D to 3D Test |
| ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/189477723-dce12ab9-d983-49a2-9abc-1189a4225f3f.png) |
- Image의 Point(u, v)를 Suscribe 하면, Transformation Matrix를 통해 오른쪽 그림 처럼 로봇 좌표계 기준 3D Position(x, y, z)를 계산하여 Publish 한다.

| 미성형 불량 |
| ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197325570-3e4ea1df-0946-4e02-bd4f-8c3563830a35.gif) |
- 카메라로만 객체의 위치를 파악하여 서비스 모듈로 적용

## 2. 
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

![image](https://user-images.githubusercontent.com/69780812/189651622-0e1403e2-13cc-4b05-9ec7-5c42d355fd56.png)
- C_c : Camera 좌표계에서 Camera의 origin point, (0, 0, 0) 일 것이다. 이를 cam point를 world point로 구하는 수식에 대입하면 두 번째 수식과 같이 될 것이다. 그러므로 맨 마지막 수식 처럼 표현될 수 있다.
- 이는 Camera 좌표계의 Origin이 World 좌표계에서 어느 위치에 있는지와 같은 의미다.

![image](https://user-images.githubusercontent.com/69780812/189651691-cafb335f-d4a5-4633-be28-c2dac8707135.png)
- 위에서 봤던 Tx, Ty, Tz를 구하는 수식에 대해서 다시 살펴보자.
- Tx, Ty, Tz : World 좌표계에서 바라본 Camera 좌표계 Origin에 대한 Translation 인 것이다.
  - t1, -t2, -t3 : Camera 좌표계에서 바라본 World 좌표계 Origin에 대한 Translation 인 것이다. 
  - 즉, cam_f에 대해 base link ground 기준에서 Tx, Ty, Tz를 바로 얻은 것이다.
- 위의 Rotation Matrix는 cam to world(baselink ground)로 가는 rotation으로, 카메라 좌표계로 바꿔주는 Matrix의 역행렬인 것이다. 마찬가지로 메카니컬적으로 고정되어있는 카메라의 Rotation Matrix를 바로 얻을 수 있었다.

![image](https://user-images.githubusercontent.com/69780812/189651829-f7ac29a3-ab27-4b18-8303-5714b47da117.png)
- 위에서 봤던 dx, dy, dz를 구하는 수식에 대해서 다시 살펴보자.
  - dx, dy, dz : World 좌표계에서 바라본 Camera 좌표계로 회전만해서 바라본 Point 좌표다.
  - u, v, 1 : Camera 좌표계에서의 Point 좌표계다. (z 부분이 1이므로 normalized plane 상의 좌표다.)

![image](https://user-images.githubusercontent.com/69780812/189651904-b2c8d557-b57f-456a-9bfd-ebc62102c392.png)
- R_c^w * P_c : dx, dy, dz
- -R_c^w*t : Tx, Ty, Tz

![image](https://user-images.githubusercontent.com/69780812/189651966-1e91e009-d7d8-4c00-92ef-c6835a67c6f7.png)
- 위에서 이미 구한 값들이기 때문에 최종적으로는 아래와 같이 나올 것이다.

![image](https://user-images.githubusercontent.com/69780812/189652017-434800c0-3dda-4f8b-bea0-659028a521ce.png)
- 그런데 저 -Tz/dz 는 무엇일까?

![image](https://user-images.githubusercontent.com/69780812/189652067-5e80c0d3-3bc4-48d2-99e7-664308ce0259.png)
- 일단 위에서 구하던 것을 normalization 평면상에서의 point를 구한 것이기 때문에 n (scale factor)가 1이었다. 
  - n은 카메라 좌표계에서 Z의 거리를 조절해주는 역할이 크기 때문에 normalized plane 카메라 좌표계에서 찾은 점을 지면에 닿게 하는 것이 3D Transform 방법에 핵심이다.

![image](https://user-images.githubusercontent.com/69780812/189652139-724af38e-741e-41e3-b9c4-5383ef4c7cfb.png)
- 위 처럼 해당 Normalized plane의 좌표를 Scale을 조절하면 지면에 투영할 수 있는 기하학임을 알 수 있다.

![image](https://user-images.githubusercontent.com/69780812/189652189-aa260d5c-574b-45bf-b715-f1146d475323.png)
- 그러므로 scale factor를 고려한 수식은 위와 같다.

![image](https://user-images.githubusercontent.com/69780812/189652222-465bad6d-eb3f-4a00-86e5-b4059b8fe750.png)
- 지면에서의 좌표를 구하는 수식이므로 Z=0 이다. 그러므로 n, scale factor를 구함으로써 최종적인 수식을 사용해 World 상에서의 좌표를 구해낼 수 있게 된다.

![image](https://user-images.githubusercontent.com/69780812/189652263-0110ebf0-ccf4-4687-8b10-73972700562d.png)

