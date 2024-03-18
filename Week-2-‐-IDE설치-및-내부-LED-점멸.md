## ① 아두이노 IDE 및 CP2102 드라이버 설치

### 1) arduino ide 사이트에 접속하여 프로그램 설치

https://www.arduino.cc/en/software

![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/bb07ba75-78be-4f9e-9389-54164a8df33b)

### 2) CP2102 사이트에 접속하여 드라이브 설치

https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/7d7a94ad-f36a-447a-9503-ba96e995127c)

## ② 아두이노 IDE에서 ESP32 설정

### 1) 아두이노 IDE 열기

### 2) 추가 보드 관리자 URL 입력하기 
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json  
위 URL을 아래 사진과 같이 입력하기  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/9ef2f92c-633c-4a80-8c44-fb5aa823ddc6)  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/79d5eeb5-5364-41e7-a713-0b2802e08d6b)  

### 3) 보드 매니저 설치하기
esp32를 검색하고 나온 보드매니저를 설치  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/f6d4ac35-4000-4b99-ab52-6077398abcd8)  

## ③ ESP32 연결

### 1) ESP32 보드 설정
도구 -> 보드 -> esp32 -> ESP32 Dev Module  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/765355e1-e88d-46af-bc6d-f40becec6d55)
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/b805f466-7c39-43d9-bcd3-ccc73d9a0fe7)
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/e609528c-aff9-4ac9-8637-35bc293c837b)  

### 2) 포트 연결 설정
도구 -> 포트 -> 자신의 상황에 맞는 포트 설정  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/ce969fa2-97b4-4cec-888e-8558377f3a7e)  

### 3) 내부 LED 점멸
IDE에 코드 입력  
파일 -> 예제 -> 01Basic -> Blink  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/43b27e49-2996-465f-9d12-9e042da19917)
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/9d78eeed-199f-46aa-bf3f-86d6a6e93d27)
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/c8e6e2ec-16cd-433d-8498-0b23fb589c62)  

-> 버튼을 눌러 코드 실행  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/a4834454-40a8-410d-adc8-c6c28907a5cb)  

코드 오류  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/a09e8b15-5905-4268-a128-25992aeb40ca)  
오류를 확인해보니 LED_BUILTIN 가 선언되지 않았다 라고 함

오류 해결  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/d3ab5a39-784b-4391-bd4d-555e52119791)  
LED_BUILTIN 이 선언되지 않은 오류이니 선언해줌

코드 실행  
![image](https://github.com/Kimsj1005/kimsj1005/assets/104879166/9479fce9-06c7-4909-b695-c1cc677ba798)  
https://github.com/Kimsj1005/kimsj1005/assets/104879166/6d80ca65-ab59-4218-a21c-bd6215de2e1d  
해결완료

https://github.com/Kimsj1005/kimsj1005/assets/104879166/4f069924-b19d-463d-a021-9dbc2a799403

