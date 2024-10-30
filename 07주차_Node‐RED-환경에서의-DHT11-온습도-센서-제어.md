# 목차
* DHT11 온습도 센서
  * 동작 원리
* 실습 
  * 라즈베리파이 Node-RED 환경에서 DHT11 온습도 센서 제어하기
* 후기

# 1. DHT11 온습도 센서란?
![스크린샷 2024-04-17 145408](https://github.com/sookite22/SmartDivice_24/assets/162407612/c243b37f-bfce-4dc6-b713-8b3feeb61d8b)

> 보정된 온도, 습도 디지털 신호를 출력하는 복합 센서이다. 센서에는 저항 감지 습식부품과 NTC 온도측정 장치가 포함되어 있으며, 고성능 8비트 마이크로컨트롤러와 연결할 수 있다. 저가의 장기간 안정성, 상대습도와 온도 측정, 장거리 신호 전달, 디지털 신호 출력과 정교한 보정능력이 특징이다. 
>> HVAC, 제습기, 시험 및 검사 장비, 자동차, 습도조절장치 등에 이용된다. 

* 습도 측정 범위: 30-90% RH (0℃에서) / 20-90% RH (25℃에서) / 20-80% RH (50℃에서)
* 온도 측정 범위: 0-50℃

* 핀 배열: VDD 전원 공급(3.5~5.5V) / DATA 직렬 데이터, 단일 버스 / NC. / GND

## 1.1. 동작 원리
> 습도 센서는 공기 중의 수분의 양을 측정하기 때문에 어느 정도의 면적, 공기와 닿는 부분을 갖고 있어야 한다. 센서에서 갖고 있는 작은 구멍들이 습도 센서를 위해 통풍이 잘 되는 구조를 가진다. 

### 1. 전기적으로 습도를 측정하는 방법 
1. 정전 용량 감지형(Capacitive Sensing)
> 두 개의 전극 사이에 수분을 흡수하는 유전체(다공성 폴리머)가 위치한다. 공기 중 습도가 증가하면 유전체가 더 많은 물 분자를 흡수해 정전 용량이 변하고, 이를 통해 전극 사이의 정전 용량 변화를 감지해 습도를 측정할 수 있다. 
>> 정확도가 높고, 온도 변화에 덜 민감하다. 반응 속도가 빠르며, 반복적인 측정에도 내구성이 좋다는 특징이 있다. 

2. 저항 감지형(Resistive Sensing)
> 두 개의 전극 사이에 습도에 민감한 저항 물질이 놓여 있다. 두 전극이 서로 연결되어 있지 않지만, 공기 중 수분을 통해 아주 미세하게 만나며 전류가 흐를 수 있게 된다. 공기 중 습도가 오르면 전류는 더 많이 흐르게 되는데, 이를 통해 변화된 저항 값으로 습도를 측정할 수 있다.
>> 비교적 간단한 구조와 저렴한 비용으로 구현된다. 그러나 온도 변화에 민감하며, 장기간 사용 시 정확도가 떨어질 수 있다는 특징이 있다.  

### 2. 온도를 측정하는 방법
> 반도체 기반 서미스터(온도 센서)를 사용하여 온도를 측정한다. 내부 회로가 서미스터의 저항 변화를 전기 신호로 변환하고, 이를 디지털 데이터로 제공하는 방식이다. 이는 간단하고 저렴하여 일상적인 환경 모니터링에 적합하다. 

# 2. 실습
## 2.1. 라즈베리파이와 Node-RED 환경에서 DHT11 온습도 센서 제어하기
* 본 실습 진행 중, 라즈베리파이5와 DHT11 온습도 센서의 호환이 안되는 것을 확인한 후, 라즈베리파이4로 변경하여 진행하였다. 
* DHT11 온습도 센서 연결 시 회로 연결을 잘못하면 고장이 발생할 수 있다는 것을 주의하자!

1. 팔레트에 DHT 센서 노드 추가
1) node-dht-sensor 종속성 설치
```bash sudo npm install --unsafe-pern -g node-dht-sensor ```

2) 노드 설치
```bash sudo npm install --unsafe-pern -g node-red-contrib-dht-sensor ```

3) Manage Palette> "node-red-contrib-dht-sensor" 설치

![스크린샷 2024-10-30 132955](https://github.com/user-attachments/assets/c1eec35a-61a5-46c5-b692-93e045b47207)

2. "rpi-dht22" 노드 더블클릭 > DHT11 선택 > pin - 7번 선택 

![스크린샷 2024-10-30 134312](https://github.com/user-attachments/assets/de8564b7-5754-4f8f-925b-17987ca25202)

3. Inject 노드 추가하여 연결 후, 시간 간격을 2초로 설정할 수도 있다. 

![스크린샷 2024-10-30 134644](https://github.com/user-attachments/assets/bd86d08f-12c3-4fbb-8beb-51a3ef2d8307)

4. debug 노드를 연결하여 동작이 잘 되는지 확인할 수 있다. 

![스크린샷 2024-10-30 140042](https://github.com/user-attachments/assets/87d1ecbb-41b6-4ca3-8827-62c13a50227c)

![스크린샷 2024-10-30 140013](https://github.com/user-attachments/assets/8c478322-8475-4eb6-a3ed-f437c2469b38)

5. debug 노드를 하나 더 연결하여 습도만 확인할 수 있도록 설정한다. debug1은 msg.payload로 변경한다. 

![스크린샷 2024-10-30 140449](https://github.com/user-attachments/assets/42fb0c73-bf03-4e7d-9b12-afb465bcac5e)

* 다음과 같이 두 개의 debug 노드를 통해 온도와 습도를 확인할 수 있다. 

![스크린샷 2024-10-30 140829](https://github.com/user-attachments/assets/0af4c3a7-a159-4808-ae9a-0e7d1bff154b)


6. gauge 대쉬보드 노드를 연결한 후, 다음과 같이 설정한다. 

![스크린샷 2024-10-30 142729](https://github.com/user-attachments/assets/81d773cb-c36b-4d38-b211-1906a2cdbec3)

![스크린샷 2024-10-30 142459](https://github.com/user-attachments/assets/f8ce2c6e-b62b-41ae-bf61-2ad453031d5d)

7. function 노드를 추가하여 다음 코드를 입력한다. 
```bash
msg.payload = msg.humidity;
return msg;
```

8. 다음과 같이 설정하고 function 노드와 연결한다. 

![스크린샷 2024-10-30 144456](https://github.com/user-attachments/assets/33f175b4-1bec-46cd-b76b-ab90f8f055d0)
![스크린샷 2024-10-30 144559](https://github.com/user-attachments/assets/97ac7ada-f558-4dda-bb9a-cc4f2a7040b0)

#### 결과 확인
![image](https://github.com/user-attachments/assets/0c88fac4-550c-4510-98a9-0dc75fd66847)

# 3. 후기
 라즈베리파이4로 변경한 후, 실습이 잘 진행되어서 다행이었다. Node-RED 환경에서 DHT11 온습도 센서를 제어하면서 노드에 대한 이해도도 높아지고, Node-RED의 기본적인 활용을 배울 수 있었다. 이를 통해 다음 프로젝트에서도 실습 기반 지식의 활용이 기대된다. 