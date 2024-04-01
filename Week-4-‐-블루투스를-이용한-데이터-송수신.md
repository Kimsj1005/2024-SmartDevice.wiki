## 블루투스 통신은
무선 통신 기술 중 하나로, 짧은 거리에서 전자 기기들이 서로 통신할 수 있게 해준다.  
이를 통해 스마트폰, 컴퓨터, 헤드셋, 스피커 등 다양한 기기들이 서로 정보를 주고받을 수 있다.  
블루투스는 저전력으로 동작하며 대부분의 전자기기에서 지원된다  

## IoT 시스템에서 불루투스는
IoT 장치들 간의 통신, 데이터 전송, 게이트웨이 연결 및 사용자 인터페이스 등  
다양한 역할을 수행하여 IoT 시스템의 효율성과 편의성을 증진시킨다.  


클래식 블루투스와 BLE는 블루투스 통신의 두 가지 주요 방식이다.  
|   |BLE|클래식 블루투스|
|----|-----|-----|
|전력 소비|저전력|상대적으로 높은 전력 소비|
|데이터전송속도|낮은 전송속도|높은 전송속도|
|연결범위|짧은 연결범위|더 긴 연결범위|


## 블루투스 클래식 방식으로 스마트폰과 통신하기

### 코드 작성 (파일 -> 예제 -> BluetoothSerial -> SerialToSerialBT)
```
// This example code is in the Public Domain (or CC0 licensed, at your option.)
// By Evandro Copercini - 2018
//
// This example creates a bridge between Serial and Classical Bluetooth (SPP)
// and also demonstrate that SerialBT have the same functionalities of a normal Serial
// Note: Pairing is authenticated automatically by this device

#include "BluetoothSerial.h"

String device_name = "ESP32-BT-SlaveSj";

// Check if Bluetooth is available
#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
  #error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

// Check Serial Port Profile
#if !defined(CONFIG_BT_SPP_ENABLED)
  #error Serial Port Profile for Bluetooth is not available or not enabled. It is only available for the ESP32 chip.
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);
  SerialBT.begin(device_name); //Bluetooth device name
  //SerialBT.deleteAllBondedDevices(); // Uncomment this to delete paired devices; Must be called after begin
  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}
```

### 실행 전 안드로이드 앱 "Serial Bluetooth terminal"을 검색하여 설치
![Screenshot_20240401_185835_Google Play Store](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/a94f060b-4fa7-4e65-a6a7-da12b4fe4c17)

### 스마트폰 블루투스 설정에서 "ESP32-BT-SlaveSj"을 찾아 등록
![Screenshot_20240401_190217_Settings](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/640b1243-34f1-4299-9e97-d4dde2a212a3)

### Serial Bluetooth terminal 앱에서 ESP32-BT-SlaveSj 에 연결
![Screenshot_20240401_190400_Serial Bluetooth Terminal](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/c6d541c2-816f-475a-abcc-8c5d2a442b25)   
![Screenshot_20240401_190438_Serial Bluetooth Terminal](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/251f2fb0-fd46-4624-876b-c7927b272ddd)

### 결과
#### ESP32 -> 스마트폰
![image](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/3f35142a-675e-4d2b-9c3f-04787181da2d)  
![Screenshot_20240401_190943_Serial Bluetooth Terminal](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/c2e92e90-48a0-4522-bac3-49e6aaa1036e)

#### 스마트폰 -> ESP32
![Screenshot_20240401_191026_Serial Bluetooth Terminal](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/2cb35ebc-a077-4798-83bb-c15b2bb54a3f)   
![image](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/3d5ba223-14df-4dc1-a142-8b9d90cf4038)





## BLE를 통해 RGB LED의 색 바꾸기
![image](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/ee3974fc-bf56-4866-8f50-494edd3d105d)  

### RGB모듈 제어 코드 작성
```
#define RED_PIN 4   // 빨간색 핀
#define GREEN_PIN 15 // 초록색 핀
#define BLUE_PIN 2  // 파란색 핀

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);
  
  // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // 빨강
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 초록
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 파랑
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 백색
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 끄기
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}
```

### 결과
https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/3bbd4378-1731-4f12-b90f-44f2780cb5d4

### BLE통신을 이용한 RGB 제어
