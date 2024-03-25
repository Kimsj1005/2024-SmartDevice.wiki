## 외부 LED 점멸
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/cf4902d2-87d1-4dd3-8a82-88c742ca0768)  
### 코드 작성
```
const int ledPin = 4;  // LED 핀 번호 설정

void setup() {
  // LED 핀을 출력으로 초기화
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // ledPin에 HIGH값 쓰기
  delay(1000);                // 1초 대기
  digitalWrite(ledPin, LOW);  // ledPin에 LOW값 쓰기
  delay(1000);                // 1초 대기
}

```
### 결과
https://github.com/Kimsj1005/kimsj1005/assets/104879166/186aaa41-3136-4408-b8da-666060d8aab0


## PWM으로 LED 밝기 변경
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/067e3ee4-a29d-48f0-9b9d-b86b2c97065a)  
### 코드 작성
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/06f487f9-9434-424b-8e4e-37047dd59fbc)  
### 결과
https://github.com/Kimsj1005/kimsj1005/assets/104879166/e709ce02-59b9-408f-aa4d-3698481ac368


## 디지털 입력을 받아 LED를 켜고 끄기
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/192558e7-5a1a-405c-acaa-c2871a10bbe3)  
### 코드 작성
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/11debea3-07ec-46cd-94a5-589861d91d2a)  
### 결과
https://github.com/Kimsj1005/kimsj1005/assets/104879166/8ef8232c-673d-4e03-8036-4c8717c52db6


## 가변 저항을 사용하여 LED 밝기 조절
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/38a7654a-9bec-4612-acbf-fcd2dce4cc49)  
### 코드 작성
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/fc781a0b-e930-4d6d-a801-ef6c38eca27c)  
### 결과
https://github.com/Kimsj1005/kimsj1005/assets/104879166/a380beb1-7c02-48cd-9989-44ffd106f6c9




## ADC
ADC란 Analog-to-Digital Converter(아날로그 디지털 변환회로)의 약자이다.  
연속적인 아날로그 신호를 0과 1로 구성된 디지털 신호로 변환하는 칩이다.  


## 가변저항
가변저항(Potentiometer)은 전자회로에서 저항을 임의로 바꿀 수 있는 저항기이다.  
가변저항으로 저항을 바꾸면 전류의 크기도 바뀐다.  


## 옴의 법칙
옴의 법칙은 도체의 두 지점사이에 나타나는 전위차(전압)에 의해 흐르는 전류가 일정한 법칙에 따르는것을 말한다.  
두 지점 사이의 도체에 일정한 전위차가 존재할 때, 도체의 저항의 크기와 전류의 크기는 반비례한다.  
