## 외부 LED 연결을 위한 ESP32 세팅
![20240320_154923](https://github.com/Kimsj1005/kimsj1005/assets/104879166/6cf64293-6d7d-4739-a16a-76168de61f3d)  
![20240320_155118](https://github.com/Kimsj1005/kimsj1005/assets/104879166/fdaeeab2-84e7-4270-824e-cc4ad99e14d2)  
![20240320_155455](https://github.com/Kimsj1005/kimsj1005/assets/104879166/5036dc65-f577-4fa1-95e2-10a11de1194f)  
SVG 위치에 맞게 보드와 LED를 선으로 연결

### LED 점멸을 위한 코드 작성
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/7154c71d-8987-4233-a1b2-25d60c087ccf)  

**const in ledPin = 4;** -> 4번핀에 연결되어있는 LED를 ledPin 이라는 변수에 할당시키기  
**pinMode(ledPin, OUTPUT);** ->  
**digitalWrite(ledPin, HIGHT);** -> LED 불 켜기  
**delay(1000);** -> 1초 대기  
**digitalWrite(ledPin, LOW);** -> LED 불 끄기  
**delay(1000);** -> 1초 대기  

https://github.com/Kimsj1005/kimsj1005/assets/104879166/186aaa41-3136-4408-b8da-666060d8aab0

## 디지털 입력을 받아 LED를 켜고 끄기
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/192558e7-5a1a-405c-acaa-c2871a10bbe3)  

### 코드 작성