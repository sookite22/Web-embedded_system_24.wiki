# 목차
* GPIO
* 라즈베리파이의 통신 프로토콜
  * I2C(Inter-Integrated Circuit)
  * SPI(Serial Peripheral Interface)
  * UART(Universal Asynchronous Receiver-Transmitter)
  * 통신 프로토콜 비교
* 전기전자
* 리눅스 명령어
* 실습
  * LED 켜기
* 후기

# 1. GPIO(General Purpose Input/Output)란?
라즈베리파이는 다양한 모델이 있으며, 모두 GPIO 핀을 포함한다. 

> 전자 회로와의 상호작용을 위한 범용 핀으로, 디지털 신호를 입력 받거나 출력할 수 있다.
>> GPIO는 Raspberry Pi의 가장 중요한 기능 중 하나로, 하드웨어와 소프트웨어의 상호작용을 쉽게 구현하고 다양한 프로젝트에서 활용 가능하다.

![스크린샷 2024-09-30 151913](https://github.com/user-attachments/assets/3b34b989-c22d-409f-84e5-9b3afd014c9b)

* Physical Pin Numbering: 실제 보드에서의 핀 번호
* BCM Numbering: Broadcom SoC에서 정의된 핀 번호
* 3.3V 핀과 5V 핀: 전원 공급
* GND 핀: 접지
* GPIO 핀: 데이터 입력/출력 제어

### 주요 기능
1. 입력: 스위치 등 외부 장치로부터 신호 수신
2. 출력: LED 같은 장치 제어
3. PWM: 서보 모터와 같은 장치의 속도 및 위치 제어
4. I2C, SPI, UART: 통신 프로토콜을 사용한 외부 장치와의 데이터 교환

### 제어 방식
주로 RPi.GPIO 라이브러리로 Python을 사용하며 C/C++, Scratch, Node.js 등 기타 언어도 사용 가능하다. 

# 2. 라즈베리파이의 통신 프로토콜
라즈베리파이에서 지원하는 직렬 통신 프로토콜들을 알아보자. 이들은 외부 센서, 디스플레이, 마이크로컨트롤러와 같은 장치와 통신할 때 사용된다. 

## 2.1. I2C(Inter-Integrated Circuit)
특징: 마스터-슬레이브 방식의 양방향 통신
핀이 적음: 두 개의 라인으로 여러 장치를 연결 (SDA: 데이터, SCL: 클럭)
속도: 기본 속도는 100kHz, 최대 3.4MHz
주소: 각 슬레이브 장치는 고유한 주소를 가짐
활용: 온도 센서, RTC(Real Time Clock), LCD 디스플레이 등
I2C 통신 구조
마스터: 클럭을 제공하고 데이터를 요청하거나 전송
슬레이브: 요청에 따라 데이터를 제공하거나 수신

## 2.2. SPI(Serial Peripheral Interface)
특징: 마스터-슬레이브 방식의 동기식 통신
빠른 속도: MHz 단위의 빠른 데이터 전송 (최대 10MHz 이상)
다중 장치 연결: 각각의 슬레이브는 CS(Chip Select) 핀을 통해 선택됨
4개의 주요 핀:
MOSI (Master Out Slave In): 마스터에서 슬레이브로 데이터 전송
MISO (Master In Slave Out): 슬레이브에서 마스터로 데이터 전송
SCK (Serial Clock): 마스터가 제공하는 클럭 신호
CS (Chip Select): 슬레이브 장치를 선택
SPI 활용 예시
고해상도 디스플레이, SD 카드, DAC(디지털-아날로그 변환기)

## 2.3. UART(Universal Asynchronous Receiver-Transmitter)
특징: 비동기식 직렬 통신
단일 장치 간 통신: 두 장치 간의 직렬 통신, 마스터-슬레이브 개념 없음
핀이 적음: TX(전송), RX(수신) 두 개의 핀만 사용
속도: 전송 속도(baud rate)는 양쪽에서 동일하게 설정해야 함
활용: 시리얼 콘솔, GPS 모듈, 블루투스 모듈
UART 통신 구조
TX (Transmit): 데이터를 전송하는 핀
RX (Receive): 데이터를 수신하는 핀

## 2.4. 통신 프로토콜 비교
속도: SPI > I2C > UART
복잡성: SPI가 가장 복잡, I2C는 간단한 주소 체계, UART는 점대점 간 통신
핀이 필요: SPI(4개 이상) > I2C(2개) > UART(2개)
장치 수: I2C는 여러 슬레이브 가능, SPI는 여러 슬레이브 가능, UART는 1:1 통신

![image](https://github.com/user-attachments/assets/0804b6e1-7a0f-447f-98ee-1d5a9f688f98)





# 후기


