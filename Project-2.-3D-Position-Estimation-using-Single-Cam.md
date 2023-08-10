# 🗓️ When
- 2022/05 ~ 2022/12

# 🏢 Company
- [(주) Neubility](https://www.neubility.co.kr/)

# 🏆 Goal
- 카메라를 이용한 객체 3D Position 추정

# 🙇🏻‍♂️ Work
- 3D Position Estimation S/W Develop

# 📝 Description
## 1. 3D transformation method

### Summary
- 여러 지면 투영 방법 중 [3D 변환](https://darkpgmr.tistory.com/153)을 이용한 방법을 선택하여 진행.
- 3D 변환 방법은 Single Cam에 대한 방법론으로 Object가 지면에 있다는 가정하에 World 좌표계에서 Object가 지면상의 어느 위치에 있는지를 알아내는 간단한 카메라 기반 거리 추정 방법

### Detail
<div align="center">

| 2D to 3D Test |
| ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/189477723-dce12ab9-d983-49a2-9abc-1189a4225f3f.png) |

</div>

- Image의 Point(u, v)를 Suscribe 하면, Transformation Matrix를 통해 오른쪽 그림 처럼 로봇 좌표계 기준 3D Position(x, y, z)를 계산하여 Publish 한다.

<div align="center">

| Test |
| ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197326329-c348bc3d-5c65-4536-b3fb-34c4d7e4f2fd.gif) |

</div>

- 카메라로만 객체의 위치를 파악하여 서비스 모듈로 적용

## 2. Prior height information method
### Summary
- 1번 방법은 객체의 거리가 멀어질 수록 3D Position 오차가 심하게 발생
  - 먼 거리에서 가까이 올 수록 객체의 위치에 대한 흔들림 현상, 급격한 Position 변화가 발생
- 객체의 높이(Prior height)와 Bounding Box의 비율을 이용하여 흔들림현상 제거

<div align="center">

| 적용 원리 |
| ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197326133-24bbb068-5f86-4abf-bf4d-50aab6cb8da5.png) |

| Test |
| ------------- |
| ![image](https://user-images.githubusercontent.com/69780812/197325570-3e4ea1df-0946-4e02-bd4f-8c3563830a35.gif) |

</div>

## 3. Prior z-axis, Prior height information method
### Summary
- 2번 방법은 객체가 언덕위에 있으나 평지에 있으나 Bounding Box의 크기가 일정하면 같은 3D Position으로 추정된다.
- 1번 방법을 Enhancement 하고자 하는 방법