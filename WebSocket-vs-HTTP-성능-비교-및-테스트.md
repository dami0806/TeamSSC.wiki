
## **JMeter 테스트 설정**  
### **1. HTTP 테스트 구조**
- **송신:** `POST /chat/send`  
- **수신 (Polling 방식):** `GET /chat/messages`  
- **구성:**  
  - 100명 사용자가 요청  
  - 50%는 송신, 100%는 메시지 받기  
  - 요청마다 새로운 연결 사용  

### **WebSocket 테스트 구조**
- **송신:** WebSocket 메시지 전송  
- **수신:** WebSocket 메시지 수신 (**Push 방식**)  
- **구성:**  
  - 100명 사용자가 요청  
  - 최초 연결 후 유지  
  - 50%는 송신, 100%는 메시지 받기  

---
## **테스트 결과 그래프**

<img width="642" alt="image" src="https://github.com/user-attachments/assets/30e47858-18d6-4ea5-96f0-86ff2587f6a6" />

### **WebSocket 성능 그래프**
<img width="770" alt="image" src="https://github.com/user-attachments/assets/f279a8e4-9958-49c1-818e-e9e2ed468ba0" />


### **HTTP 성능 그래프**
<img width="803" alt="image" src="https://github.com/user-attachments/assets/f949f1a9-8354-4985-86b8-ce3caecd8dcf" />

초반에는 websocket의 connect Time이 컸지만 이후에는 줄어들어 데이터 크기와 네트워크 부하면에서 낮은것을 볼수 있었다.  

1. **WebSocket 최초 연결(111ms)은 한 번만 발생**  
    - WebSocket의 첫 연결 **111ms 응답 시간** 이후 요청은 0~16ms정도로 빨랐다.  
2.  **WebSocket은 작은 데이터(최대 157B)를 빠르게 처리**   
3. **HTTP는 매 요청마다 큰 데이터를 송수신 (최대 5407B)**  
    - 요청당 전송 크기: **193~5407B**
    - 연결 유지 비용이 높고, 처리량이 많을수록 오버헤드가 발생할수 있다.  
4. **실시간 채팅에는 WebSocket이 적합**
    - 초기 연결 비용이 있지만, 이후 **빠른 전송속도와 과 낮은 네트워크 오버헤드**  
    - HTTP는 매 요청마다 재연결이 필요해 실시간성에서는 불리해 보인다.

  
## **2. 성능 비교 결과**
| 항목 | HTTP | WebSocket |
|------|------|-----------|
| **총 요청 수** | 400 | 600 |
| **평균 응답 시간** | 3ms | 1ms |
| **최소 응답 시간** | 0ms | 0ms |
| **최대 응답 시간** | 122ms | 120ms |
| **표준 편차** | 6.69ms | 5.48ms |
| **에러율** | 0.00% | 0.00% |
| **처리량 (Throughput)** | 40.4 req/sec | 60.5 msg/sec |
| **수신 데이터량 (Received KB/sec)** | 38.94 KB/sec | 3.76 KB/sec |
| **송신 데이터량 (Sent KB/sec)** | 7.41 KB/sec | 3.82 KB/sec |
| **평균 요청 크기** | 988.0 Bytes | 63.7 Bytes |


HTTP는 요청당 부하가 높고, socket이 더네트워크 부하(송수신 양)가 낮고, 데이터 크기가 작아 실시간 채팅에 적합해 보인다.

---
