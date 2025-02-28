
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
### **WebSocket 성능 그래프**
![WebSocket 성능 분석](https://github.com/user-attachments/assets/6bf93500-30b0-43af-9816-d5fca2ba51f5)

### **HTTP 성능 그래프**
![HTTP 성능 분석](https://github.com/user-attachments/assets/6348e912-a610-4246-8ec8-93dfcc9f971b)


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
