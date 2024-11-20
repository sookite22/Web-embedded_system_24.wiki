# 목차
* AIoT란?
  * AIoT
  * AIoT 스마트 라이프
  * AIoT 특징
  * AIoT 응용 사례
  * 미래의 AIoT 기술
* 프로젝트 1주차
* 후기

# 1. AIoT란?
## 1.1. AIoT(Artificial Intelligence of Things)
![스크린샷 2024-11-19 002539](https://github.com/user-attachments/assets/533c9b90-054d-486d-9c41-3f4e85f51e3e)

> 2015년, 일본의 가전 기업인 샤프(Sharp)가 차별화된 고객 가치 제공으로 경쟁력을 확보하기 위하여 처음 만든 용어이다. 단순히 물건이 인터넷에 연결되어 데이터를 주고받는 것(IoT)이 아니라, __인공지능(AI)__ 에 의해 학습하고 성장하는 시스템을 목표로 한다. 
>> 샤프의 AIoT 중심 전략은 가전제품뿐만 아니라 서비스 기반 비즈니스 모델로의 전환을 목표로 하고 있다. 

* __IoT:__ 센서와 네트워크를 통해 실시간 데이터를 수집 및 전송.
* __AI:__ 수집된 데이터를 분석, 학습(머신러닝 등)하여 자동화된 의사결정 및 예측 수행.
 
## 1.2. AIoT 스마트 라이프
샤프는 스마트 라이프를 달성하기 위한 3가지 방법을 제시했다. 

1. __장비의 AIoT화 (Make Devices AIoT Ready):__
기존의 가전제품을 스마트 디바이스로 업그레이드하여 AI와 IoT 기술을 통합한다. 사용자 맞춤형 제어 기능을 제공할 수 있다. 

2. __AIoT 서비스의 확장 (Expand AIoT Service):__
가전제품에 연결된 데이터를 활용해 다양한 서비스 생태계를 확장한다. 클라우드 기반 데이터 분석 등을 통해 유지 보수 서비스, 에너지 효율 관리 등 추가 기능 제공할 수 있다. 

3. __AIoT 플랫폼의 제공 (Provide AIoT Platforms):__
소비자와 기업이 AIoT 기술을 효과적으로 활용할 수 있는 플랫폼을 제공한다. 

## 1.3. AIoT 특징
센서 및 디바이스, 사용자 인터페이스, 서비스 플랫폼의 자동화

* __자동화:__ 수집된 데이터를 실시간으로 분석하여 자동화된 프로세스를 구현.
* __스마트화:__ 데이터 기반으로 더 똑똑한 시스템을 구축해 효율성을 높임.
* __예측 가능성:__ AI의 예측 기능으로 고장 예측, 사용자 행동 분석 등이 가능.
- 디바이스 자체에 AI 탑재.
- 사용자 친화적 디바이스 이용 방법(Interface).
- 사용자 맞춤형 및 예지 기반의 지능화된 고부가 서비스 제공.

## 1.4. AIoT 응용 사례
* 스마트홈: AIoT 기반의 스마트 디바이스로 에너지 관리 및 자동화.
* 스마트 시티: 교통, 환경 모니터링, 공공 안전에 AIoT 활용.
* 헬스케어: 웨어러블 기기로 건강 데이터를 모니터링하고 AI로 분석.
* 산업: AIoT를 활용한 공장 자동화 및 유지 보수 최적화.

## 1.5. 미래의 AIoT 기술
![스크린샷 2024-11-19 000811](https://github.com/user-attachments/assets/0ae8c5f8-d032-499d-b2a7-d1cd5fb98565)
![스크린샷 2024-11-19 001001](https://github.com/user-attachments/assets/a4f2303a-63da-47e1-90cc-04e4e9f950f0)

> 위 기술들은 Edge Computing을 중심으로 서로 연결된다. Edge Computing은 데이터를 실시간으로 처리하여 스마트 장치(예: thermostats, appliances, home robots)와 자율 시스템(예: autonomous vehicles)이 빠르게 반응할 수 있게 한다. Voice AI와 Vision AI는 장치와 사용자가 자연스럽게 상호작용하도록 돕는다. 
>> 결과적으로 모든 장치는 클라우드 또는 중앙 서버와 통신하면서도, Edge Computing 덕분에 많은 데이터를 로컬에서 처리하여 지능적이고 효율적으로 작동한다. 이 구조는 미래의 AIoT 생태계를 보다 효율적이고 사용자 친화적으로 만들 수 있다. 

# 2. 프로젝트 1주차: 시스템 설계 및 기본 환경 구축
* 목표: 프로젝트 구조를 정리하고, 하드웨어 및 소프트웨어 환경을 구축합니다.
* 하드웨어 설정: DHT11 센서 및 USB 카메라를 라즈베리파이와 연결하여 작동 여부를 테스트합니다.
* 소프트웨어 설정:
Node-RED 설치 및 필요한 노드 추가(MQTT, MariaDB, Dashboard 등).
MariaDB 설정 및 데이터베이스 초기화(테이블 생성: 온습도 데이터, 사용자 상태 기록 등).
OpenCV 설치 및 기본 카메라 테스트 코드 작성.
* 시스템 구조 설계:
프로젝트 구조 다이어그램을 작성(사용자 정의 요구사항 반영).
데이터 흐름 및 연결 방식 정의(MQTT, 데이터베이스, 대시보드 등).
* 기본 대쉬보드 생성:
온습도 데이터를 표시할 간단한 그래프 UI 생성.

## 2.1. 하드웨어 설정
### 2.2.1. OpenCV 설치 및 카메라 테스트
##### OpenCV 설치
```bash
sudo apt-get update
sudo apt-get install python3-opencv
```

##### 코드 작성
```bash
import cv2

cap = cv2.VideoCapture(0)  # 0번 카메라 사용
if not cap.isOpened():
    print("Camera not found.")
    exit()

while True:
    ret, frame = cap.read()
    if not ret:
        break
    cv2.imshow("Camera Test", frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

다음과 같이 OpenCV를 사용하여 카메라가 정상 작동하는 것을 확인할 수 있다. 

![스크린샷 2024-11-20 150428](https://github.com/user-attachments/assets/382f245c-9de6-43d1-b46e-004f4409b55b)

## 2.2. 소프트웨어 설정
### 2.2.1. MariaDB 설정
##### 1.  MariaDB 설치
```bash
sudo apt-get install mariadb-server
```

##### 2. MariaDB에 접속하여 데이터베이스를 생성하고 필요한 테이블 생성

```bash
CREATE DATABASE focus_assistant;
USE focus_assistant;

CREATE TABLE temperature_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    temperature FLOAT,
    humidity FLOAT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_status (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    status VARCHAR(255),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2.2.2. OpenCV를 사용하여 카메라로 이미지를 캡처하고 저장하는 기본적인 코드 작성
```bash
pip install opencv-python
```

## 2.3. 시스템 구조 설계
### 2.3.1. 프로젝트 구조 다이어그램
* Raspberry Pi: 모든 하드웨어와 소프트웨어가 실행되는 중앙 장치.
* DHT11 센서: 온도 및 습도 측정.
* USB 카메라: 사용자 집중도 확인.
* MariaDB: 온도 및 습도 데이터, 사용자 상태 기록.
* Node-RED: 시스템의 데이터 흐름을 관리.
* MQTT 브로커: 각 장치 간의 메시지 전송을 위한 통신 프로토콜.

### 2.3.2. 데이터 흐름 및 연결 방식
* DHT11 센서에서 데이터를 수집하여 Node-RED로 보내고, Node-RED는 이 데이터를 MariaDB에 저장합니다.
* USB 카메라는 사용자의 집중 상태를 추적하고, Node-RED 대시보드에서 이를 표시합니다.
* MQTT는 장치 간 통신을 관리하며, 다른 장치(예: 스마트폰)에서 상태 알림을 받을 수 있도록 합니다.

## 2.4. 기본 대쉬보드 생성
* 대시보드 구성:
데이터 표시: 온도 및 습도 값을 표시할 수 있는 대시보드 위젯(예: gauge, chart)을 추가합니다.
알림: 카메라와 관련된 정보나 사용자의 집중도를 보여주는 알림을 추가합니다.

* 대시보드 노드 설정:
dashboard 노드를 사용하여 대시보드를 설계합니다.
예를 들어, 온도/습도 그래프를 추가하려면, chart 노드를 연결하고, mqtt out 또는 다른 노드를 통해 데이터를 전달합니다.

# 후기
 특별한 가이드 없이 혼자 프로젝트를 해보자니 어렵기도 하지만 그만큼 배울 점이 많은 시간이 될 것이라 기대된다. AIoT 개념과 특징을 기반으로 개별 프로젝트에 적용해볼 예정이다. 