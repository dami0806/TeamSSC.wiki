# **WebSocket / STOMP 기반 전체 Consumer 안정성 및 신뢰성 향상 전략**

> **WebSocket 및 STOMP 환경에서 전체 Consumer 장애가 발생하는 원인을 분석하고, 감지/복구를 하려고 합니다.**  

---

## **1️⃣ 전체 Consumer 장애 (WebSocket/STOMP 장애) 발생 가능 원인**

### **전체 Consumer 장애란?**
- WebSocket 서버 또는 STOMP 메시지 브로커에서 장애가 발생하여 **모든 Consumer가 동시에 영향을 받는 경우**입니다.
- 개별 Consumer 장애(클라이언트 문제)와 달리 **서버 또는 메시지 브로커의 문제로 인해 모든 클라이언트가 메시지를 송수신할 수 없는 상태**입니다.

### **주요 원인 및 감지 방법**
| 장애 유형  | 원인  | 감지 방법  | 근거 문서 |
|------------|------------------|------------------|------------------|
| **WebSocket 서버 장애** | WebSocket 서버 프로세스 다운 | 서버 내 WebSocket 세션 개수 모니터링 (`sessions.size()`) | [[1]](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_client_applications) |
| | CPU, 메모리 과부하 | WebSocket Ping-Pong 응답 시간 분석 | [[2]](https://netty.io/wiki/user-guide-for-4.x.html) |
| | 네트워크 연결 문제 | WebSocket 연결 이벤트 감지 (`onclose`) | [[3]](https://www.w3.org/TR/websockets/) |
| **STOMP 메시지 브로커 장애** | STOMP 브로커 프로세스 다운 | STOMP `ERROR` 프레임 감지 | [[4]](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#websocket-stomp) |
| | 메시지 버퍼 초과 | STOMP 메시지 큐 길이 모니터링 | [[5]](https://www.rabbitmq.com/stomp.html) |
| | Deadlock 발생 | STOMP 메시지 재전송 실패율 분석 | [[6]](https://www.rabbitmq.com/reliability.html) |

---

## **2️⃣ 장애 감지 및 복구 순서**
WebSocket과 STOMP는 서로 다른 레이어에서 동작하지만, 장애 발생 시 서로 영향을 줄 수 있습니다.  
**어떤 장애가 먼저 감지되는지는 장애 원인과 환경 설정에 따라 다릅니다.**  

### **✅ 장애 감지 순서**

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/658e9284-30ff-4ddb-965b-b0ec26fdcb4c" />

1. **WebSocket 장애가 먼저 감지될 가능성이 높음**
   - WebSocket이 STOMP의 기반 프로토콜이므로, **WebSocket이 끊어지면 STOMP도 정상적으로 작동할 수 없음**.
   - WebSocket 장애 발생 시, STOMP 연결이 자동으로 끊기게 됨.
   - 따라서, **WebSocket 장애가 먼저 감지될 가능성이 큼**.


<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a28cb8da-2827-4236-9a07-2a168f5a2f4d" />

2. **STOMP 장애가 먼저 감지될 가능성도 있음**
   - WebSocket이 정상적으로 유지되더라도, **STOMP 브로커가 다운되거나 메시지 전송에 실패하는 경우** STOMP 장애가 먼저 감지될 수 있음.
   - 이 경우, WebSocket 자체는 정상 작동 중일 수 있음.

---

## **3️⃣ 장애 감지 및 복구 흐름**
### **1️⃣ WebSocket 장애 감지 및 복구 과정**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6e1a0be0-2c7c-49d5-9f1b-d9e97df7d441" />

✔ **즉, WebSocket이 장애가 나면 STOMP는 확인할 필요 없이 WebSocket을 먼저 복구해야 함**  

---

### **2️⃣ STOMP 장애 감지 및 복구 과정**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/804d1288-0662-4ee6-8bf6-dff2c3d88a6e" />

✔ **STOMP 장애 발생 시 WebSocket을 먼저 확인하는 것이 아니라, STOMP만 재구독 시도**  
✔ **그러나, STOMP 장애 후 WebSocket이 끊어졌다면 WebSocket을 먼저 복구해야 함**

---

## **4️⃣ 최적의 장애 복구 전략**
| 장애 유형 | 감지 순서 | WebSocket 확인 필요 여부 | STOMP 확인 필요 여부 |
|------------|------------------|------------------|------------------|
| **WebSocket 장애** | WebSocket이 먼저 감지됨 | ✅ WebSocket 복구 후 STOMP 재구독 | ❌ WebSocket이 복구되지 않으면 STOMP 재구독할 필요 없음 |
| **STOMP 장애** | STOMP가 먼저 감지됨 | ⭕ STOMP 복구 후 WebSocket 연결이 유지되는지 확인하는 것이 안정성 측면에서 유리함 | ✅ WebSocket이 정상이라면 STOMP만 재구독 시도 |

✔ **WebSocket 장애가 먼저 발생하면 STOMP는 자동으로 끊어지므로 WebSocket을 복구한 후 STOMP를 복구해야 함**  
✔ **STOMP 장애가 먼저 발생하면 WebSocket이 정상인지 체크한 후, WebSocket이 정상이라면 STOMP만 재구독 시도**  
✔ **STOMP 장애 이후 WebSocket이 끊어졌다면 WebSocket을 먼저 복구해야 함**  

---

 **최적의 장애 복구 전략**
```plaintext
1. WebSocket 장애 감지 시 → WebSocket 먼저 재연결 후 STOMP 재구독 (STOMP 상태 확인 불필요)
2. STOMP 장애 감지 시 → WebSocket이 정상인지 확인 후 STOMP만 재구독 (필요 시 WebSocket도 확인)
3. WebSocket 복구 후 STOMP 자동 재구독 → 정상 운영 복귀
```
