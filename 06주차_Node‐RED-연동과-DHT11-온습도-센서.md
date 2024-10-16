# 목차
* DHT11 온습도 센서
* Node-RED
  * Node-RED 구성 요소
* 실습
  * DHT11 온습도 센서 제어하기
  * 라즈베리파이5 Node-RED 연동과 기초 실습
    * 슬라이더 바를 통한 게이지와 그래프 출력
  * Node-RED에서 LED On/Off 하기
* 후기

# 1. DHT11 온습도 센서란?
> 온도와 상대 습도를 측정하기 위해 사용되는 저렴한 디지털 센서이다. 

![스크린샷 2024-04-17 145408](https://github.com/sookite22/SmartDivice_24/assets/162407612/c243b37f-bfce-4dc6-b713-8b3feeb61d8b)

# 2. Node-RED란?
> __시각적 프로그래밍__ 을 통해 IoT, 웹 서비스, 데이터베이스 등의 다양한 시스템을 연결하고 자동화할 수 있는 _흐 기반의 프로그래밍 도구(Flow-Based Programming, FBP)_ 이다. IoT 및 다양한 서비스 통합 작업을 간편하게 수행할 수 있는 강력한 도구로, 비전문가도 쉽게 접근하여 복잡한 시스템을 설계할 수 있도록 도와준다. 
>> IBM에 의해 개발되었으며, _오픈 소스_ 프로젝트로 유지 관리되고 있다. 주로 IoT(사물 인터넷) 애플리케이션을 개발하고, 다양한 서비스 및 디바이스를 통합하는 데 사용된다. 

![node-red_output-2722x1080](https://github.com/sookite22/SmartDivice_24/assets/162407612/706f838b-d109-4dfa-9b96-6e980a8a066d)

### 주요 특징
1. __비주얼 프로그래밍 인터페이스:__
Node-RED는 웹 기반의 드래그 앤 드롭 방식의 __흐름(flow)__ 기반 개발 환경을 제공한다. 사용자는 코드를 직접 작성하지 않고도 다양한 노드(nodes)를 연결하여 복잡한 워크플로우를 쉽게 설계할 수 있다는 장점이 있다. 

2. __노드(Node)와 플로우(Flow):__
각 노드는 특정 기능을 수행하는 블록을 말한다. 플로우는 노드를 연결하여 데이터가 흐르는 경로를 정의한다. JSON 포맷으로 저장되며, 쉽게 내보내기 및 가져오기를 할 수 있다

4. __확장성:__
Node-RED는 Node.js로 작성되어 있어, _Node.js 생태계의 패키지_ 를 활용하여 기능을 확장할 수 있다. 사용자 정의 노드 및 플러그인을 통해 기능을 확장할 수 있다. 

5. __유연성:__
다양한 서비스와 디바이스를 손쉽게 연결할 수 있다. 

6. __커넥터:__
다양한 프로토콜과 서비스(API, MQTT, HTTP, WebSocket 등)를 지원하는 노드를 통해 다양한 시스템과 쉽게 통합할 수 있다. 

7. __활발한 커뮤니티:__
많은 사용자와 개발자가 다양한 노드를 공유하고 있어, 필요한 기능을 쉽게 찾을 수 있다. 

### 장점
1. 가볍다(라즈베리파이와 같은 작은 컴퓨터에서도 운영 가능)
2. 이해하기 쉬운 흐름 기반 프로그래밍 도구
3. 이벤트 기반 및 Non-blocking 모델 지원
4. JavaScript로 프로그램 가능
5. Node-RED 대시보드(UI) 제공
6. 자신만의 UI 제작 가능(커스터 마이징)
7. 잘 정리된 개발 가이드 제공
8. 직접 필요한 노드 제작 가능

### 기본 사용법
1. 브라우저에서 _http://localhost:1880_ 에 접속하여 편집기를 사용한다. 
2. 편집기에서 노드를 _드래그 앤 드롭_ 하여 배치하고, 연결선을 그어 _플로우를 구성_ 한다. 
3. 노드의 __속성__ 을 설정하고, 필요에 따라 JavaScript 코드를 작성하여 기능을 정의 한다. 

### 활용 사례
* __IoT 솔루션:__ 센서 데이터 수집 및 처리, 디바이스 제어
* __API 통합:__ 여러 웹 서비스 API를 연결하여 데이터 통합
* __자동화 작업:__ 주기적인 작업 자동화 및 워크플로우 관리

## 2.1. Node-RED 구성 요소
![스크린샷 2024-06-24 173904](https://github.com/sookite22/SmartDivice_24/assets/162407612/922e17f7-e9dc-47ef-9b2a-dee397814637)

1. __노드(Nodes):__
Node-RED의 기본 구성 요소로, 각각 _특정 기능_ 을 수행한다. 다양한 종류의 노드가 존재하며, 입력, 출력, 처리, 소셜, 데이터베이스 등의 기능을 제공한다. 드래그 앤 드롭 방식으로 편집기에서 연결하여 사용한다. 
입력 노드 (Input Nodes), 출력 노드 (Output Nodes), 기능 노드 (Function Nodes), 소셜 노드 (Social Nodes), 저장소 노드 (Storage Nodes), 네트워크 노드 (Network Nodes)가 있다. 

2. __플로우(Flows):__
노드들이 연결된 _경로_ 로, 데이터가 흐르는 방향을 정의한다. 플로우는 _JSON_ 형태로 저장되며, 쉽게 내보내기 및 가져오기를 할 수 있다. 이를 통해 복잡한 작업을 시각적으로 설계하고 관리할 수 있다. 

3. __편집기(Editor):__
Node-RED의 웹 기반 _사용자 인터페이스_ 로, 노드를 배치하고 플로우를 설계하는 데 사용된다. 브라우저로 접속할 수 있으며 편집기를 통해 노드의 속성을 설정하고, 디버깅 메시지를 확인할 수 있다. 

4. __런타임(Runtime):__
Node-RED의 _백엔드_ 부분으로, Node.js 기반에서 동작한다. 플로우를 실행하고, 노드 간의 메시지 전송을 관리한다. 외부 API와의 통신, 데이터베이스 연결 등을 처리한다. 

5. __메시지(Messages):__
노드 간에 전달되는 _데이터 단위_ 이다. 메시지는 JavaScript 객체 형태로, msg 객체로 표현된다. 메시지 객체는 다양한 속성을 가질 수 있으며, 노드의 입력과 출력을 통해 전달된다. 

6. __대시보드(Dashboard):__
웹 기반 대시보드이다. 이를 통해 데이터를 _시각화_ 하고, 사용자 인터페이스를 구축할 수 있다. 다양한 위젯을 제공하여 실시간 데이터 모니터링 및 제어가 가능하다. 

7. __팔레트(Palette):__
노드를 선택하고 관리할 수 있는 인터페이스이다. 

# 3. 실습
## 3.1. DHT11 온습도 센서 제어하기
#### 회로 연결
* VCC - 1번 핀 (3.3V)
* GND - 6번 핀 (Ground)
* DATA - GPIO4 (7번 핀)

1. 라즈베리파이 운영체제 업데이트 및 업그레이드

```bash sudo apt-get update ```

```bash sudo apt-get upgrade```

2. Python 버전 확인("python -V") 후, 2 버전이거나 없으면 python3 , pip 설치

```bash sudo apt-get install python3.8 python3-pip``` 이 안되면 ```bash sudo apt install build-essential python-dev python-openssl``` 입력

3. DHT11 실습 파이썬 코드 라이브러리 설치
* ```bash git clone https://github.com/adafruit/Adafruit_Python_DHT.git``` 으로 라이브러리 설치 (홈 디렉터리에 설치)

* 설치한 라이브러리 폴더로 이동 > ```bash sudo python setup.py install``` 실행

* 다시 home 으로 이동 > ```bash sudo apt-get install –y libgpiod-dev``` 명령어로 libgpiod 설치

* ```bash sudo pip3 isntall adafruit-circuitpython-dht``` 명령어로 라이브러리 설치

* ```bash sudo nano simpletest.py``` 파일 생성 후, 다음 코드 입력

```bash
import time
import board
import adafruit_dht
dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```

3-6. sudo python3 simpletest.py 으로 실행
- DHT11 센서를 감지 오류와 adafruit-circuitpython-dht 패키지 설치 오류 발생!

#### 오류 해결 - 가상환경 구축
* 가상환경 사용 시 시스템 전체에 영향을 주지 않고 독립적인 환경 구현이 가능하다. 

```bash
python3 -m venv ~/myenv  # 가상환경 생성
```
```bash
source ~/myenv/bin/activate # 가상환경 활성화
```

가상 환경 내에 라이브러리 설치
```bash
pip install adafruit-circuitpython-dht 
```
```bash
pip show adafruit-circuitpython-dht # 설치 확인
```

실행
```bash
python /home/pi/CODE/gpio_6_temp.py
```

#### 결과 확인
![스크린샷 2024-10-16 153732](https://github.com/user-attachments/assets/929117a8-92f0-4ae0-9940-8712a5fee94c)

--------------------------------------------------

## 3.2. 라즈베리파이5 Node-RED 연동과 기초 실습
다음과 같이 명령어를 입력하면 라즈베리파이 환경에서 최신 버전의 node.js와 Node-RED를 설치할 수 있다. 
```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)"
```

1. Node-RED 설치 후, 프롬포트 창에 _'node-red'_ 입력 -> "Started flows"가 나타나면 성공이다.

2. Server now running at http://localhost:1880/ 를 통해 Node-RED 환경에 들어갈 수 있다. 

3. 대쉬보드 설치
노드 실행 환경에서 대쉬보드를 따로 설치할 수 있다. 

* _팔렛트 관리 > 설치 가능한 노드 > "dashboard" 검색_

![스크린샷 2024-06-24 162248](https://github.com/sookite22/SmartDivice_24/assets/162407612/f63cbd8b-693c-4d89-83fe-a00764a87118)
![스크린샷 2024-06-24 162427](https://github.com/sookite22/SmartDivice_24/assets/162407612/50c95b79-34d3-4c6f-8129-776e2d7a35de)
![스크린샷 2024-06-24 162521](https://github.com/sookite22/SmartDivice_24/assets/162407612/767ba2e7-52d3-40b2-bc92-6f718993ebdc)

그럼 다음과 같은 대쉬보드를 사용할 수 있게 된다.
 
![스크린샷 2024-10-14 164412](https://github.com/user-attachments/assets/04b41379-899a-4b2c-af33-0c4d53f7fc25)

준비가 끝났다면 간단한 실습을 진행해보자. 

### 3.1.1. 슬라이더 바를 통한 게이지와 그래프 출력
#### 1) 게이지 출력
![스크린샷 2024-10-14 165637](https://github.com/user-attachments/assets/0b488079-b65e-4c0d-b08e-3e7892eedcc7)

__slider__ - 슬라이더 바 입력 노드

* 노드를 더블 클릭하면 편집이 가능하다. 

![스크린샷 2024-10-14 164743](https://github.com/user-attachments/assets/f85655a9-ed21-4efa-821c-7b02d04942f8)
0부터 10까지 1씩 증가

__gauge__ - 게이지 출력 노드. 결과를 웹 브라우저를 통해 보여준다. 

![스크린샷 2024-10-14 164917](https://github.com/user-attachments/assets/f15cb8c3-2252-4a64-a8a5-aad648412bba)
0부터 10까지 색으로 표시

* 오른쪽 상단 "deploy(배포하기)"를 클릭하면 프로그램이 동작을 시작한다. 

![스크린샷 2024-10-16 135814](https://github.com/user-attachments/assets/13a53c98-5102-4537-a351-8cbc04a25e26)

#### 결과 확인
![스크린샷 2024-10-14 165904](https://github.com/user-attachments/assets/a83232f9-c66e-4668-9e94-256f4974ecda)

![스크린샷 2024-10-14 165920](https://github.com/user-attachments/assets/a3ab0b93-b1b5-4b2e-b7d6-b8fd1d8bbe24)

![스크린샷 2024-10-14 165818](https://github.com/user-attachments/assets/cad4d2fe-7b22-4d9d-ab3c-66e097c28f58)
 
#### 2) 그래프 출력
![스크린샷 2024-10-14 170801](https://github.com/user-attachments/assets/c0b1b2a3-3b72-495e-90ab-15bb709315b6)

__chart__ - 그래프 출력 노드

#### 결과 확인
![스크린샷 2024-10-14 170609](https://github.com/user-attachments/assets/1c2b6d1b-6beb-4c12-a09d-ef093c20f958)

## 3.2. Node-RED에서 LED On/Off 하기
1. Node-RED 환경에 들어가서 다음과 같이 구성한다. 

![스크린샷 2024-10-16 133512](https://github.com/user-attachments/assets/c5a0d367-0554-4197-98e9-6d40a0e4b8b2)

2. inject 노드의 타입을 boolean으로 설정하여 각각 true와 false를 입력한다. 

![스크린샷 2024-10-16 133729](https://github.com/user-attachments/assets/c6d2ddee-632f-4bd7-9231-4e2fc38e3c56)

3. output 노드의 GPIO 핀을 알맞게 설정한다. 

![스크린샷 2024-10-16 133954](https://github.com/user-attachments/assets/d320e3d8-8d5d-4bb0-b021-2e84a08050c9)

#### 결과 확인
https://github.com/user-attachments/assets/0ead69cd-c286-46c4-899b-0cecd3f1ca6d

# 4. 후기
 라즈베리파이5 환경에 Node-RED를 설치하여 LED를 제어하는 실습을 진행했다. Node-RED라는 편리한 환경에서 새롭게 노드를 구성하여 제어할 수 있다는 것이 흥미로웠다. DHT11 온습도 센서도 Node-RED 환경에서 제어할 수 있으면 좋겠지만 아쉽게도 라즈베리파이5와 연동 시 문제가 있다는 것을 확인했다. 다음에는 라즈베리파이4와 연동하여 DHT11 온습도 센서를 활용할 기회가 됐으면 한다. 다른 다양한 센서와 코드를 이용하여 Node-RED의 이점을 적절히 활용하고자 하는 욕구가 생겼다. 