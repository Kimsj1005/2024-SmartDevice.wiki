## ESP32의 Wi-Fi API의 제공 기능

### ① Stationo 모드(STA 모드 또는 Wi-Fi Client 모드):
           기존의 Wi-Fi 네트워크에 Client로서 연결
### ② AP 모드(소프트-AP 모드 또는 액세스 포인트 모드):
           다른 장치들이 ESP32의 Wi-Fi 네트워크에 연결되어 통신
### ③ 보안 모드:
           WPA2 및 WPA3와 같은 다양한 보안 모드를 지원
### ④ 액세스 포인트 스캔:
           주변 네트워크에 대한 정보(SSID, 신호 강도, 보안 설정 등)를 수집



## 메시지를 반환하는 웹 서버

### 코드 작성
```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "Wi-Fi SSID";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "PASSWORD";           // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}
```

### 결과
시리얼 모니터에서 IP adress를 확인 후 접속  
![image](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/4bc25815-814b-407f-84cc-fc2428cea184)  
![Screenshot_20240417_155443_Chrome](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/cf9cfdb2-c8e0-4e0e-bc3c-885e83286983)



## HTML을 이용하여 웹 페이지 꾸미기

### 기존 코드에 html 추가하기
```
const char index_html[] PROGMEM = R"rawliteral(
  <!DOCTYPE HTML>
  <html>
    <head>
      <meta charset="utf-8">
      <style>
      </style>
    </head>
    <body>
      <p style="color: blue; font-size: 90pt">Hello from ESP32!</p>
      <p style="color: red; font-size: 45pt; text-decoration: underline">Hello from ESP32!!</p>
      <p style="color: yellow; font-size: 45pt; text-decoration: overline; font-style: italic">Hello from ESP32!!!</p>
    </body>
    </html>
)rawliteral";
          // 파란색, 90pt Hello from ESP32! 를 출력하기
          // 빨간색, 45pt, 밑줄 Hello from ESP32!! 를 출력하기
          // 노란색, 45pt, 윗줄, 기울어진 Hello from ESP32!!! 를 출력하기
```
```
void handleRoot() {
  server.send(200, "text/html", index_html);
}
```

### 결과
![Screenshot_20240417_162432_Chrome](https://github.com/Kimsj1005/2024-SmartDevice/assets/104879166/378913c1-622e-4684-8b81-5c6e68749673)
