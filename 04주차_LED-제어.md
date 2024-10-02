# 목차
* GPIO(General Purpose Input/Output)
* 라즈베리파이의 통신 프로토콜
  * I2C(Inter-Integrated Circuit)
  * SPI(Serial Peripheral Interface)
  * UART(Universal Asynchronous Receiver-Transmitter)
  * 통신 프로토콜 비교
  * 라즈베리파이에서 I2C, SPI, UART 활성화하기
    * 예제 코드
* PCIe(Peripheral Component Interconnect Express)
* 전기전자
  * 옴의 법칙
  * 아날로그 신호와 디지털 신호
    * PWM(Pulse Width Modulation)
    * ADC(Analog-to-Digital Converter)
* 실습
  * Thonny IDE 인터페이스
  * LED On/Off 
  * 풀업(Pull-up)
  * 풀다운(Pull-down)
* 후기

# 1. GPIO(General Purpose Input/Output)란?
라즈베리파이는 다양한 모델이 있으며, 모두 GPIO 핀을 포함한다. 

> 전자 회로와의 상호작용을 위한 _범용 핀_ 으로, 디지털 신호를 입력 받거나 출력할 수 있다.
>> GPIO는 Raspberry Pi의 가장 중요한 기능 중 하나로, 하드웨어와 소프트웨어의 상호작용을 쉽게 구현하고 다양한 프로젝트에서 활용 가능하다.

![스크린샷 2024-09-30 155119](https://github.com/user-attachments/assets/6943db0b-7ae3-49dd-ba9a-c77b08496ad0)

* Physical Pin Numbering: 실제 보드에서의 핀 번호
* BCM Numbering: Broadcom SoC에서 정의된 핀 번호
* 3.3V 핀과 5V 핀: 전원 공급
* GND 핀: 접지
* GPIO 핀: 데이터 입력/출력 제어

### 주요 기능
1. 입력: 스위치 등 외부 장치로부터 신호 수신
2. 출력: LED 같은 외부 장치에 신호를 전송하여 제어
3. PWM: 모터와 같은 장치의 속도 및 위치 제어
4. I2C, SPI, UART: 통신 프로토콜을 사용한 외부 장치와의 데이터 교환

### 제어 방식
주로 RPi.GPIO 라이브러리로 Python을 사용하며 C/C++, Scratch, Node.js 등 기타 언어도 사용 가능하다. 

# 2. 라즈베리파이의 통신 프로토콜
라즈베리파이에서 지원하는 직렬 통신 프로토콜들을 알아보자. 이들은 외부 센서, 디스플레이, 마이크로컨트롤러와 같은 장치와 통신할 때 사용된다. 

## 2.1. I2C(Inter-Integrated Circuit)
![스크린샷 2024-09-30 153123](https://github.com/user-attachments/assets/8d6d68be-f45b-44a3-a5e4-39647ed19204)

> 마스터-슬레이브 방식의 __양방향 통신__ 이다. _두 개의 라인_ 으로 여러 장치를 연결(SDA: 데이터, SCL: 클럭)한다. 기본 속도는 100kHz, 최대 3.4MHz이며, 각 슬레이브 장치는 고유한 주소를 가진다. 
>> 온도 센서, 압력 센서, RTC(Real Time Clock), LCD 디스플레이 등에 활용 가능하다. 

#### 통신 구조
* __마스터:__ 클럭을 제공하고 데이터를 요청하거나 전송한다. 
* __슬레이브:__ 요청에 따라 데이터를 제공하거나 수신한다. 

## 2.2. SPI(Serial Peripheral Interface)
![스크린샷 2024-09-30 153051](https://github.com/user-attachments/assets/e5287094-cacb-4a15-bbdf-2b45c82d48f0)

> 마스터-슬레이브 방식의 __동기식 통신__ 이다. MHz 단위의 빠른 데이터 전송(최대 10MHz 이상)이 가능하다. 각각의 슬레이브는 CS(Chip Select) 핀을 통해 선택된다. 
>> 고해상도 디스플레이, SD 카드, DAC(디지털-아날로그 변환기), 데이터 로깅 장치 등에 활용 가능하다. 

#### 주요 핀
* __MOSI(Master Out Slave In):__ 마스터에서 슬레이브로 데이터 전송
* __MISO(Master In Slave Out):__ 슬레이브에서 마스터로 데이터 전송
* __SCK(Serial Clock):__ 마스터가 제공하는 클럭 신호
* __CS(Chip Select):__ 슬레이브 장치 선택

## 2.3. UART(Universal Asynchronous Receiver-Transmitter)
![스크린샷 2024-09-30 153148](https://github.com/user-attachments/assets/046a2d81-4896-4ac3-9a62-0828494216bb)

> __비동기식 직렬 통신__ 이다. 두 단일 장치 간의 직렬 통신을 하며, 마스터-슬레이브 개념은 없다. TX(전송)와 RX(수신) 두 개의 핀만 사용하며, 전송 속도(baud rate)는 양쪽에서 동일하게 설정해야 한다. 
>> 시리얼 콘솔, GPS 모듈, 블루투스 모듈 등에 활용 가능하다. 

#### UART 통신 구조
* __TX(Transmit):__ 데이터를 전송하는 핀
* __RX(Receive):__ 데이터를 수신하는 핀

## 2.4. 통신 프로토콜 비교
* 속도: SPI > I2C > UART
* 복잡성: SPI가 가장 복잡, I2C는 간단한 주소 체계, UART는 점대점 간 통신
* 필요한 핀 목차
* GPIO(General Purpose Input/Output)
* 라즈베리파이의 통신 프로토콜
  * I2C(Inter-Integrated Circuit)
  * SPI(Serial Peripheral Interface)
  * UART(Universal Asynchronous Receiver-Transmitter)
  * 통신 프로토콜 비교
  * 라즈베리파이에서 I2C, SPI, UART 활성화하기
    * 예제 코드
* PCIe(Peripheral Component Interconnect Express)
* 전기전자
  * 옴의 법칙
  * 아날로그 신호와 디지털 신호
    * PWM(Pulse Width Modulation)
    * ADC(Analog-to-Digital Converter)
* 실습
  * Thonny IDE 인터페이스
  * LED On/Off 
  * 풀업(Pull-up)
  * 풀다운(Pull-down)
* 후기

# 1. GPIO(General Purpose Input/Output)란?
라즈베리파이는 다양한 모델이 있으며, 모두 GPIO 핀을 포함한다. 

> 전자 회로와의 상호작용을 위한 _범용 핀_ 으로, 디지털 신호를 입력 받거나 출력할 수 있다.
>> GPIO는 Raspberry Pi의 가장 중요한 기능 중 하나로, 하드웨어와 소프트웨어의 상호작용을 쉽게 구현하고 다양한 프로젝트에서 활용 가능하다.

![스크린샷 2024-09-30 155119](https://github.com/user-attachments/assets/6943db0b-7ae3-49dd-ba9a-c77b08496ad0)

* Physical Pin Numbering: 실제 보드에서의 핀 번호
* BCM Numbering: Broadcom SoC에서 정의된 핀 번호
* 3.3V 핀과 5V 핀: 전원 공급
* GND 핀: 접지
* GPIO 핀: 데이터 입력/출력 제어

### 주요 기능
1. 입력: 스위치 등 외부 장치로부터 신호 수신
2. 출력: LED 같은 외부 장치에 신호를 전송하여 제어
3. PWM: 모터와 같은 장치의 속도 및 위치 제어
4. I2C, SPI, UART: 통신 프로토콜을 사용한 외부 장치와의 데이터 교환

### 제어 방식
주로 RPi.GPIO 라이브러리로 Python을 사용하며 C/C++, Scratch, Node.js 등 기타 언어도 사용 가능하다. 

# 2. 라즈베리파이의 통신 프로토콜
라즈베리파이에서 지원하는 직렬 통신 프로토콜들을 알아보자. 이들은 외부 센서, 디스플레이, 마이크로컨트롤러와 같은 장치와 통신할 때 사용된다. 

## 2.1. I2C(Inter-Integrated Circuit)
![스크린샷 2024-09-30 153123](https://github.com/user-attachments/assets/8d6d68be-f45b-44a3-a5e4-39647ed19204)

> 마스터-슬레이브 방식의 __양방향 통신__ 이다. _두 개의 라인_ 으로 여러 장치를 연결(SDA: 데이터, SCL: 클럭)한다. 기본 속도는 100kHz, 최대 3.4MHz이며, 각 슬레이브 장치는 고유한 주소를 가진다. 
>> 온도 센서, 압력 센서, RTC(Real Time Clock), LCD 디스플레이 등에 활용 가능하다. 

#### 통신 구조
* __마스터:__ 클럭을 제공하고 데이터를 요청하거나 전송한다. 
* __슬레이브:__ 요청에 따라 데이터를 제공하거나 수신한다. 

## 2.2. SPI(Serial Peripheral Interface)
![스크린샷 2024-09-30 153051](https://github.com/user-attachments/assets/e5287094-cacb-4a15-bbdf-2b45c82d48f0)

> 마스터-슬레이브 방식의 __동기식 통신__ 이다. MHz 단위의 빠른 데이터 전송(최대 10MHz 이상)이 가능하다. 각각의 슬레이브는 CS(Chip Select) 핀을 통해 선택된다. 
>> 고해상도 디스플레이, SD 카드, DAC(디지털-아날로그 변환기), 데이터 로깅 장치 등에 활용 가능하다. 

#### 주요 핀
* __MOSI(Master Out Slave In):__ 마스터에서 슬레이브로 데이터 전송
* __MISO(Master In Slave Out):__ 슬레이브에서 마스터로 데이터 전송
* __SCK(Serial Clock):__ 마스터가 제공하는 클럭 신호
* __CS(Chip Select):__ 슬레이브 장치 선택

## 2.3. UART(Universal Asynchronous Receiver-Transmitter)
![스크린샷 2024-09-30 153148](https://github.com/user-attachments/assets/046a2d81-4896-4ac3-9a62-0828494216bb)

> __비동기식 직렬 통신__ 이다. 두 단일 장치 간의 직렬 통신을 하며, 마스터-슬레이브 개념은 없다. TX(전송)와 RX(수신) 두 개의 핀만 사용하며, 전송 속도(baud rate)는 양쪽에서 동일하게 설정해야 한다. 
>> 시리얼 콘솔, GPS 모듈, 블루투스 모듈 등에 활용 가능하다. 

#### UART 통신 구조
* __TX(Transmit):__ 데이터를 전송하는 핀
* __RX(Receive):__ 데이터를 수신하는 핀

## 2.4. 통신 프로토콜 비교
* 속도: SPI > I2C > UART
* 복잡성: SPI가 가장 복잡, I2C는 간단한 주소 체계, UART는 점대점 간 통신
* 필요한 핀: SPI(4개 이상) > I2C(2개) > UART(2개)
* 장치 수: I2C는 여러 슬레이브 가능, SPI는 여러 슬레이브 가능, UART는 1:1 통신

![image](https://github.com/user-attachments/assets/0804b6e1-7a0f-447f-98ee-1d5a9f688f98)

## 2.5. 라즈베리파이에서 I2C, SPI, UART 활성화하기
1. raspi-config에서 통신 프로토콜을 활성화가 가능하다. 

```bash
sudo raspi-config
```

2. smbus, spidev, pySerial 라이브러리로 통신 구현이 가능하다. 

### 2.5.1. 예제 코드
1. I2C 예제 (온도 센서 읽기):
```python
import smbus
bus = smbus.SMBus(1)
address = 0x48
temp = bus.read_byte_data(address, 0)
print(f"Temperature: {temp}ºC)
```

2. SPI 예제 (ADC 값 읽기):
```python
import spidev
spi = spidev.SpiDev()
spi.open(0, 0)
adc_value = spi.xfer2([1, (0) << 4, 0])
print(adc_value)
```

3. UART 예제 (GPS 모듈 데이터 읽기):
```python
import serial
ser = serial.Serial('/dev/ttyAMA0', 9600)
data = ser.readline()
print(data)
```

# 3. PCIe(Peripheral Component Interconnect Express)란?
> 컴퓨터 내부에서 고속 데이터 전송을 위한 __확장 슬롯 인터페이스__ 이다. 컴퓨터와 외부 하드웨어 장치(그래픽 카드(GPU), SSD, 네트워크 카드 등) 간 빠르게 연결하고, 데이터 전송 속도를 높여 컴퓨터 성능을 향상시킨다. 

### 주요 특징
* __고속 데이터 전송:__ 기존의 PCI보다 훨씬 빠른 속도를 제공하고, 대용량의 데이터를 빠르게 주고받을 수 있다. 
* __직렬 통신 방식:__ 데이터를 직렬로 전송하여 더 효율적이고 높은 대역폭을 지원할 수 있다. 
* __Lane 구조:__ 데이터를 주고받는 _Lane(레인)_ 이라는 통로로 이루어지며, x1, x4, x8, x16 등 다양한 레인이 존재한다. 레인이 많을수록 데이터 전송 속도가 높아진다. 

## 3.1. 라즈베리파이에서의 PCIe
> Raspberry Pi 4 및 그 이상의 모델에서 PCIe 레인을 제공한다. 기본적으로는 USB 포트로 활용되지만, 특정 보드에서는 PCIe 슬롯으로 전환 가능하다. 

* Raspberry Pi Compute Module 4 (CM4):
풀 사이즈 라즈베리파이에서 직접 PCIe 슬롯 제공은 없지만 CM4에서 PCIe를 지원, PCIe 2.0 x1 레인 사용 가능(단일 레인, 최대 5Gbps)

# 4. 전기전자
## 4.1. 옴의 법칙
> 옴의 법칙은 전기 회로에서 전압, 전류 및 저항 간의 관계를 설명하는 기본 법칙 중 하나이다. 
> > _V = I * R_

![image](https://github.com/sookite22/SmartDivice_24/assets/162407612/ff4c6895-196d-4b20-a24e-4854047ec30d)

* __전압(Voltage)__ 은 전기 회로에서 _전력_ 을 나타낸다. 단위 - 볼트(V)
* __전류(Current)__ 는 전기 회로를 통해 흐르는 _전자의 흐름_ 을 나타낸다. 단위 - 암페어(Ampere, A)
* __저항(Resistance)__ 은 전기 회로에서 전류의 흐름을 제한하는 _속성_ 을 나타낸다. 단위 - 옴(Ohm, Ω)

![image](https://github.com/sookite22/SmartDivice_24/assets/162407612/82f1acee-2e40-4df0-9ed2-fd14d7f22057)

* 이 법칙은 전기 회로의 각 구성 요소의 상호 작용을 설명한다. 즉, 전압은 전류와 저항의 곱으로 정의된다. 따라서 전압은 전류와 저항에 의해 결정된다. 예를 들어, 저항이 크면 전류가 작아지고, 전압도 작아진다. 

## 4.2. 아날로그 신호와 디지털 신호
> 전자 신호는 전자기기나 전기 회로에서 전달되는 신호로, 정보를 나타낸다. 

#### 아날로그 신호
![istockphoto-1305253523-170667a(1)](https://github.com/user-attachments/assets/37da9923-d6d5-47c7-baa3-05f4ac7cef37)

> 시간에 따라 _연속적_ 으로 변화하는 값(연속적인 전압이나 전류)으로 표현되는 신호이다. 
>> 소리나 음악, 온도계 등 실제 환경에서 얻은 데이터를 처리하는데 주로 사용된다. 

#### 디지털 신호
![istockphoto-1305253523-170667a((2)](https://github.com/user-attachments/assets/5bf24b8e-88fa-4199-8645-a406538f5da1)

> 시간에 따라 _일정한 간격_ 으로 변화하는 _이산적_ 인 값으로 표현되는 신호이다. _0과 1_ 로 구성된 _비트(bit)_ 형태로 정보를 전달한다. 
>> 컴퓨터, 휴대폰 등의 데이터를 처리하는데 사용된다. 

### 4.2.1. PWM(Pulse Width Modulation)
![KakaoTalk_20241002_144357730](https://github.com/user-attachments/assets/0bea1488-5597-49fc-a550-9a456c7dbe00)

> 펄스의 폭을 조절하는 제어하여 디지털 신호를 아날로그 신호로 변환해주는 장치이다. 일정한 주기(cycle) 동안 On/Off를 반복하며 On이 되어있는 시간(Duty Cycle)을 조절하여 원하는 출력을 조절할 수 있다. 
>> 주로 LED의 밝기나 모터의 출력을 조절할 때 사용된다. 
>>> 예를 들어, 50%의 Duty Cycle로 PWM 신호를 주면, 전체 시간 중 절반만 전압이 전달되므로 평균적으로 중간 수준의 출력이 발생한다. 

### 4.2.2. ADC(Analog-to-Digital Converter)
> 아날로그 신호를 일정한 시간 간격으로 측정하여 디지털로 변환해주는 장치이다. 이 과정을 __샘플링__ 이라고 하는데, 샘플링 속도가 높을수록 아날로그 신호를 더 정확하게 포착할 수 있다. 변환된 디지털 값의 정밀도는 __해상도__ 라고 하는데, 해상도가 높을수록 더 세밀한 아날로그 값 차이 구분이 가능하다. 
>> 온도, 소리, 빛 등의 아날로그 센서 값을 읽고 디지털 처리할 때 사용된다. 

* 대부분의 아두이노 보드는 내장된 ADC를 갖고 있지만, 라즈베리파이는 기본적으로 ADC를 포함하고 있지 않아 아날로그 신호를 읽기 위해서는 별도의 외부 ADC 모듈을 추가로 사용해야 한다는 점이 있다. 

# 5. 실습
## 5.1. Thoony IDE
> 초보자를 위해 설계된 __파이썬용 통합 개발 환경__ 이다. 직관적인 인터페이스와 명확한 메뉴 및 아이콘으로 구성되어 있어 쉽게 기능을 활용할 수 있다. 

![스크린샷 2024-10-02 150107](https://github.com/user-attachments/assets/869d1b0c-74a2-4e54-856b-11063b66a15b)

* 라즈베리파이 OS는 자체적으로 Thonny가 설치되어있다. 

## 5.2. LED On/Off
### 회로 연결
![스크린샷 2024-09-30 234340](https://github.com/user-attachments/assets/80d6dd09-9b46-4ab5-9d10-8531778028be)

* LED의 +극과 -극의 구분에 유의하자. 

### 코드 작성
```
from gpiozero import LED

led = LED(12) # LED 핀 OUTPUT 지정: GPIO 12

# 무한반복
while True:
    number_input=int(input("Enter 0 or 1: ")) # 코드 실행 시 Enter 0 or 1: 출력
    
    if number_input == 1: # 1 입력 시 LED ON
        led.on()
        print('P1 on -> led1 on')
    if number_input == 0: # 0 입력 시 LED OFF
        led.off()
        print('P1 off -> led1 off')
```

### 결과 확인
![스크린샷 2024-09-30 234608](https://github.com/user-attachments/assets/4af8283a-f36d-4276-b2ab-bc12b2fe83fb)

![KakaoTalk_20240930_234706100](https://github.com/user-attachments/assets/0e0913a0-7275-4cb0-a2be-916592604257)

0과 1 입력을 통해 LED가 제어되는 것을 확인할 수 있다. 

## 5.3. 풀업(Pull-up)

### 회로 연결
![스크린샷 2024-09-30 235314](https://github.com/user-attachments/assets/06ec113d-0976-4a0c-91db-47c3611bc8cc)

### 코드 작성
```
from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21) # LED 핀 OUTPUT 지정: GPIO 21
switch = Button(20) # 스위치 핀 INPUT 지정: GPIO 20
pullup = LED(16) # 풀업 핀 OUTPUT 지정: GPIO 16

# 무한반복
while True:
    pullup.on() # 풀업 '1' 상태 유지
    sleep(0.5) # 0.5초 딜레이
    
    if switch.is_pressed: # 스위치를 누르고 있으면 LED ON
        led.on()
        print("switch: on")
    else: # 스위치에서 손을 떼면 LED OFF
        led.off()
        print("switch: off")
```

### 결과 확인
https://github.com/user-attachments/assets/d09b70f5-045b-499c-a030-adc7847a4656

스위치를 누르면 LED가 on, 스위치에서 손을 떼면 off 되는 것을 확인할 수 있다. 

## 5.4. 풀다운(Pull-down)

### 회로 연결
![스크린샷 2024-09-30 235336](https://github.com/user-attachments/assets/01e286aa-1230-4a83-944c-602ea6e2d223)

### 코드 작성
```
from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21) # LED 핀 OUTPUT 지정: GPIO 21
switch = Button(20) # 스위치 핀 INPUT 지정: GPIO 20
pulldown = LED(16) # 풀다운 핀 OUTPUT 지정: GPIO 16

# 무한반복
while True: 
    pulldown.off() # 풀다운 '0' 유지
    sleep(0.5) # 0.5초 딜레이

    if switch.is_pressed: # 버튼을 누르지 않을 시 LED OFF
        led.off()
        print("switch: off")
      else: # 버튼을 누르고 있을 때 LED ON
        led.on()
        print("switch: on")
```

### 결과 확인
https://github.com/user-attachments/assets/1bad7fd1-4137-44d5-aead-f1fd3d092bb3

스위치를 누르고 있으면 on, 누르지 않으면 off 되는 것을 확인할 수 있다. 

# 6. 후기
 

