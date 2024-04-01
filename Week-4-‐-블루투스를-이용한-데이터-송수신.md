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

#### 실행 전 안드로이드 앱 "Serial Bluetooth terminal"을 검색하여 설치
![Screenshot_20240401_185835_Google Play Store](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/a94f060b-4fa7-4e65-a6a7-da12b4fe4c17)

#### 스마트폰 블루투스 설정에서 "ESP32-BT-SlaveSj"을 찾아 등록
![Screenshot_20240401_190217_Settings](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/640b1243-34f1-4299-9e97-d4dde2a212a3)

#### Serial Bluetooth terminal 앱에서 ESP32-BT-SlaveSj 에 연결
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

## BLE통신을 이용한 RGB 제어 코드 작성

### 코드 작성
```
//라이브러리를 가져옵니다.
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
//서비스와 특성에 대한 UUID를 정의합니다.
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define RGB_CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
#define NOTYFY_CHARACTERISTIC_UUID "d501d731-f0f9-4121-a7f6-2c0f959f1583"
//RGB LED에 사용될 핀 번호를 정의합니다
#define RED_PIN   4
#define GREEN_PIN 15
#define BLUE_PIN  2
//BLE 관련 객체를 선언합니다.
BLEServer *pServer; //BLE 서버 객체
BLEService *pService; // BLE 서비스 객체
BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
//RGB 값을 저장할 변수들을 초기화합니
int redValue = 0;
int greenValue = 0;
int blueValue = 0;
//BLE 특성에 대한 콜백 클래스를 정의합니다.
class MyCallbacks : public BLECharacteristicCallbacks {
  //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.

    // 값이 유효한 경우에만 처리
    if (value.length() > 0) {
      // RGB 값을 파싱하여 각각의 변수에 저장
      int delimiterPos1 = value.indexOf(',');
      int delimiterPos2 = value.lastIndexOf(',');

      if (delimiterPos1 != -1 && delimiterPos2 != -1 \
             && delimiterPos2 < value.length() - 1) {
        redValue = value.substring(0, delimiterPos1).toInt();
        greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
        blueValue = value.substring(delimiterPos2 + 1).toInt();

        // RGB 값을 LED의 밝기로 변환하여 제어합니다.
        analogWrite(RED_PIN, 255 - redValue);
        analogWrite(GREEN_PIN, 255 - greenValue);
        analogWrite(BLUE_PIN, 255 - blueValue);
      }
    }
  }
};

void setup() {
  // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
  BLEDevice::init("RGB LED Control");
  pServer = BLEDevice::createServer();
  pService = pServer->createService(SERVICE_UUID);
  
  // RGB 특성 생성 및 설정
  pRGBCharacteristic = pService->createCharacteristic(
    RGB_CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_WRITE
  );  
  pRGBCharacteristic->setCallbacks(new MyCallbacks());

  // Notify/Indicate 특성 생성 및 설정
  pCharacteristic = pService->createCharacteristic(
                      NOTYFY_CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_NOTIFY |
                      BLECharacteristic::PROPERTY_INDICATE
                    );
    // Create a BLE Descriptor
  pCharacteristic->addDescriptor(new BLE2902());

  // 서비스를 서버에 추가
  pService->start();

  // BLE 광고 시작
  BLEAdvertising *pAdvertising = pServer->getAdvertising();
  pAdvertising->start();

    // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // RGB 값을 16진수 형태로 변환하여 Notify
  char hexValue[8]; 
  sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
  //Notify 특성의 값을 hexValue로 설정합니다.
  pCharacteristic->setValue(hexValue); 
  pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.

  delay(100);  // 알림 간격을 조절할 수 있습니다.
}
```

#### "nRF Connect for Mobile"을 검색하여 설치
![Screenshot_20240401_215113_Google Play Store](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/ce88a0e5-4eef-43ea-a45d-512cff6c4cc8)

#### 앱을 실행하여 SCAN하고 "RGB LED Control"에 CONNECT
![Screenshot_20240401_215421_nRF Connect](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/99ace8b4-7ee1-45d3-896a-7fead1888e42)

#### 맨 아래 Unknown Service의 UUID를 확인하고 클릭
![Screenshot_20240401_215437_nRF Connect](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/ccb84c37-637e-4291-b7fb-6d288be742d5)

#### 그 위 Unknown Characteristic옆 화살표 클릭
![Screenshot_20240401_215441_nRF Connect](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/30206e7c-df44-46c2-a302-4917c37ef5c3)

#### TEXT (UTF-8)로 설정, RGB값 입력 후 SEND
![Screenshot_20240401_215453_nRF Connect](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/fee5715f-7479-48f8-9c7a-cb1d6f366192)



### 결과
![20240401_215708](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/75416267-d34d-49be-96ad-615cbe1ec6e5)
![20240401_215731](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/f80950d1-227c-40a4-9a00-dc96c0015bc8)
