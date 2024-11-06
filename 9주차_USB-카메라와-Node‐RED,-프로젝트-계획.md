# 목차
* USB 카메라
* 실습
  * USB 카메라 연동 및 설정
  * Node-RED 구성
* 프로젝트 계획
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

![스크린샷 2024-11-06 004322](https://github.com/user-attachments/assets/8982469a-d68e-4fd3-ad87-a44d92cd861b)

## 2.2. Node-RED 구성하기
1. Manage palette > "node-red-contrib-image-output", "node-red-contrib-usbcamera", "node-red-base64" 노드 설치

![스크린샷 2024-11-06 005104](https://github.com/user-attachments/assets/af140be1-7e69-4585-97f2-f7932f75a0eb)
![스크린샷 2024-11-06 005736](https://github.com/user-attachments/assets/a2d51b6f-0fdc-4c84-a235-6099bc725966)

2. 다음과 같이 노드를 구성한다. 
![스크린샷 2024-11-06 013511](https://github.com/user-attachments/assets/3b6e7e04-3a4f-43c3-876d-13c4278d7270)

#### 대시보드 설정
* usbcamera 노드 설정

![스크린샷 2024-11-06 011432](https://github.com/user-attachments/assets/ef025fd5-a956-4cc2-b5c8-bcc45a8f9f1f)

* image preview 노드 설정

![스크린샷 2024-11-06 011547](https://github.com/user-attachments/assets/5344d5de-9c0d-4700-a249-f09de5058f30)

* base64 노드 설정

![스크린샷 2024-11-06 011900](https://github.com/user-attachments/assets/b3145754-a91b-451b-bb09-d6bac6c6dcb9)

* template 노드 설정
HTML로 변경 후, 다음 코드를 입력한다. 

```bash 
<img src="data:image/jpeg;base64,{{payload}}" alt="Image" style="max-width: 100%;">
```

![스크린샷 2024-11-06 012505](https://github.com/user-attachments/assets/0efae7e0-bbaf-4df6-9d5c-71b507c6b222)

* dashboard template 노드 설정

![스크린샷 2024-11-06 013027](https://github.com/user-attachments/assets/b80e3858-ec0a-4433-9edd-1aa5c4fc1ba4)

#### 결과 확인
![스크린샷 2024-11-06 015717](https://github.com/user-attachments/assets/022521ac-dac3-4df7-b11b-afa580d9580d)

* 모바일로도 결과를 확인할 수 있다. 

![스크린샷 2024-11-06 021655](https://github.com/user-attachments/assets/4ad6a282-e0c4-4ad2-8824-06d72cf934c4)

# 3. 

# 4. 후기
 USB 카메라의 사양이 좋지는 않아 촬영 정보를 받는 속도가 느린 것은 아쉬웠다. 그러나 단순히 USB 포트 연결과 간단한 코드 설정 만으로 촬영을 통한 나만의 프로그램을 개발할 수 있다는 점이 재미있었다. 카메라의 다양한 활용 분야가 기대된다. 
