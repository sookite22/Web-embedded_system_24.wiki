# 목차
* USB 카메라
* 실습
  * USB 카메라 연동 및 설정
  * Node-RED 구성
* 후기

# 1. USB 카메라란? 
> USB 포트를 통해 컴퓨터나 기타 장치에 연결하여 비디오나 사진을 촬영할 수 있다. 일반적으로 웹캠이나 외장 카메라로 사용되며, 드라이버 설치 없이 쉽게 사용 가능하다.  >> 간편한 연결성과 범용성 때문에 다양한 장치와 시스템에서 사용되며, 본 실습에서 Node-RED와 연동하여 사용할 예정이다. 

# 2. 실습
## 2.1. USB 카메라 연동 및 설정하기
#### 회로 연결
![KakaoTalk_20241106_001623691](https://github.com/user-attachments/assets/96eb5c4b-2d93-4102-b3b0-d4c6c3867504)

1. 라즈베리파이 업데이트
```bash
sudo apt-get update
```

2. USB 카메라로 사진을 찍기 위한 소프트웨어인 fswebcam을 설치한다. 
```bash
sudo apt-get install fswebcam
```

3. 다음 명령어를 통해 연결된 USB 카메라의 장치 번호를 확인할 수 있다. 
```bash
v4l2-ctl --list-devices
```

#### 결과 확인

## 2.2. Node-RED 구성하기
1. 노드를 다운받는다. 

2. 다음과 같이 노드를 구성한다. 


#### 결과 확인

# 3. 후기
 
