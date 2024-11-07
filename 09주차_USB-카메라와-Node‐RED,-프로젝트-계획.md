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

# 3. 프로젝트 계획 - 맞춤형 집중 도우미 시스템
(구조도 사진 첨부 예정)

## 3.1. 프로젝트 개요
1. __프로젝트 이름:__ 맞춤형 집중 도우미 시스템
2. __목적:__ 학습 환경에서 사용자의 집중도를 높이고 효율적인 집중 습관 개선을 돕기 위해, 실내 환경과 집중 상태를 모니터링하여 개인화된 피드백을 제공하는 시스템을 개발하고자 한다. 

## 3.2. 시스템 기능 정의
1. __실내 환경 모니터링:__
DHT11 센서를 이용하여 온도와 습도를 주기적으로 측정하여 데이터베이스에 저장한다. 온습도가 적정 수준을 벗어날 경우 LED On과 알림을 통해 사용자에게 환기 또는 온습도 조절을 권장할 수 있다. 
2. __집중 상태 체크:__
집중 시간 타이머를 설정하여 일정 시간 동안 사용자가 집중할 수 있도록 한다. 집중 시간 동안 USB 카메라로 주기적으로 사용자의 이미지를 촬영해, 작업 상태를 간단히 기록한다. 촬영된 이미지를 Node-RED 대쉬보드에서 확인할 수 있다. 
3. __데이터 관리 및 패턴 분석:__
MariaDB에 온습도와 집중 시간 데이터를 저장하여, 시간에 따른 변화 패턴을 분석한다. Node-RED 대쉬보드에서 실내 환경 및 집중 시간 데이터를 시각화하여 집중 습관에 대한 통계를 제공할 수 있다. 

## 3.3. 목표 시스템 구조
* __하드웨어 구성:__ DHT11 온습도 센서, USB 카메라, LED, 라즈베리파이4.
* __Node-RED:__ 모든 데이터 수집, 처리, 알림 및 대쉬보드 관리.
* __데이터베이스(MariaDB):__ 온습도, 집중 시간 및 상태 기록을 저장하여 장기적인 패턴 분석에 활용.

## 3.4. 프로젝트 기대 효과
작업 환경을 쾌적하게 유지하여 집중력을 향상시킬 수 있도록 도와준다. 개인의 집중 상태를 체크하여, 자주 방해 받거나 집중이 흐트러지는 패턴을 파악할 수 있을 것이다. 기록된 데이터를 바탕으로 사용자는 자신의 학습 환경의 최적화된 방법을 찾을 수 있을 것으로 기대된다. 

## 3.5. 향후 확장 가능성
모션 인식 기능을 추가하여 집중 상태를 더 정확하게 감지할 수 있다. 사용자의 온습도 조절 기록을 기반으로 최적의 환경을 추천하는 기능을 추가할 수 있다. 

# 4. 후기
 USB 카메라의 사양이 높지 않아 촬영 정보를 받는 속도가 느린 것은 아쉬웠다. 그러나 단순히 USB 포트 연결과 간단한 코드 설정 만으로 촬영을 통한 나만의 프로그램을 개발할 수 있다는 점이 흥미로웠다. 이러한 USB 카메라를 이용하여 개별 프로젝트에 꼭 활용해보고자 한다. 이번 프로젝트를 통해 Node-RED 환경과 USB 카메라, DHT11 온습도 센서 등에 관한 다양한 활용 경험을 쌓고, 기반 지식 학습 능률 향상이 기대된다. 
