# **RabbitMQ Consumer 장애 감지 및 복구 전략**  
### **NACK 횟수 관리 vs 서킷 브레이커 적용 & Consumer 범위 설정에 대한 고찰**  

> RabbitMQ는 **메시지 지향 미들웨어** 로서 안정적인 메시지 전송을 보장했지만,  
**Consumer 장애**가 발생할 경우 기존의 ACK/NACK메커니즘만으로는 효과적인 장애 복구가 어려웠습니다.
---

## **RabbitMQ Consumer 장애 감지 및 복구 문제**  

### **RabbitMQ 기본 동작**  

> 
  1. Producer가 메시지를 RabbitMQ의 Exchange에 발행 (Publish).  
  2. Exchange는 적절한 Queue에 메시지를 전달.  
3. Consumer가 Queue에서 메시지를 가져가 처리 (Pull 방식).  
 4. 메시지 처리 후 결과를 RabbitMQ에게 반환.  
    - **ACK** (정상 처리) → RabbitMQ에서 메시지 제거.   
    - **NACK** (처리 실패) → 메시지 재전송 또는 DLQ(Dead Letter Queue) 이동.    5. 
 Consumer 장애 발생 시 RabbitMQ는 NACK을 감지하여 메시지를 재전송. 

> **📌 참고 문서:** [RabbitMQ Acknowledgement Mechanism](https://www.rabbitmq.com/confirms.html)  

 **RabbitMQ는 기본적으로 NACK을 감지할 수 있지만, 특정 Consumer를 자동으로 차단하는 기능을 제공하지 않기 때문에 감지 후 처리 시나리오를 생각해봤다.**


---
<img width="822" alt="image" src="https://github.com/user-attachments/assets/49da84ff-23bf-4fb9-9780-30de5303025d" />

## **RabbitMQ의 NACK 처리 방식과 문제점**

### 문제점 1: 동일 Consumer에게 지속적인 메시지 재전송 가능성**
- RabbitMQ는 **기본적으로 Round-Robin 방식으로 Consumer에게 메시지를 분배** 를 하는데,  
  **Queue에 다른 Consumer가 없거나 특정 Consumer가 계속 NACK을 반환하면** ,  
  같은 Consumer에게 메시지가 계속 전달될 가능성이 있습니다.  
- **이때 동일한 Consumer가 장애를 겪는 상태에서 무한 루프에 빠지게 됩니다.**
  - **Consumer가 계속해서 장애 상태라면, 메시지가 지속적으로 같은 Consumer에게 할당되면서 재처리를 시도하는 악순환 발생.**
  - **결과적으로 RabbitMQ의 메시지 큐가 가득 차거나, Consumer가 지속적으로 재시도를 수행하면서 과부하가 발생할 수 있습니다.**

### **해결 방법**
- **서킷 브레이커 적용:** 일정 횟수 이상 실패한 Consumer를 차단해서 RabbitMQ가 다른 Consumer에게 메시지를 분배하도록 유도.
- **RabbitMQ의 DLQ(Dead Letter Queue) 설정:** 최대 재시도 횟수를 초과하면 DLQ로 메시지를 이동시켜 무한 루프를 방지.
<img width="783" alt="image" src="https://github.com/user-attachments/assets/bd8b5663-b5bf-47fc-b5cd-290f5e409442" />


## **Consumer 단위 서킷 브레이커 vs NACK 횟수 추적 방식 비교**
| 비교 항목 | **NACK 횟수 추적 방식** | **Consumer 단위 서킷 브레이커 방식** |
|---------|--------------------|--------------------------|
| **Consumer 차단 기준** | Consumer 내부에서 직접 NACK 횟수 추적 | 서킷 브레이커가 개별 Consumer 장애 감지 |
| **Consumer 복구 방식** | 일정 시간 후 수동으로 Consumer 재시작 | 서킷 브레이커가 자동 복구 |
| **RabbitMQ 메시지 처리** | Consumer 종료 시 RabbitMQ가 다른 Consumer에 메시지 전달 | RabbitMQ는 자동으로 다른 Consumer에게 메시지 전달 |
| **Consumer 상태 관리** | 개별 Consumer 상태를 직접 관리해야 함 | 서킷 브레이커가 개별 Consumer 상태를 자동 관리 |
| **운영 중 안정성** | Consumer 강제 종료 후 재시작이므로 불안정할 가능성 | 서킷 브레이커가 자동으로 차단 및 복구하여 더 안정적 |

**Consumer 단위 서킷 브레이커를 적용하면 장애 Consumer만 차단되기 때문에 RabbitMQ 서비스 전체의 안정성이 향상되었습니다**

---
## **최적의 장애 복구 전략 설계**
<img width="991" alt="image" src="https://github.com/user-attachments/assets/66f5d0d8-53af-423d-a3ad-015f939116c7" />

### **재시도 횟수 설정 및 근거**
✅ **RabbitMQ 기본 설정**
- Consumer가 NACK을 반환하는 과정에서 **무한 루프**가 발생하지 않도록 적절한 제한이 필요했습니다.

✅ **재시도 횟수 설정**
1. **메시지 재전송 최대 3회** → Consumer가 장애를 일시적으로 겪을 경우, 3회까지는 재시도를 허용  
2. **서킷 브레이커 활성화 후 추가 3회 재시도** → Consumer 장애가 지속되면 서킷 브레이커 활성화 후 테스트 메시지(`circuit-test`) 전송  
3. **모든 재시도 실패 시 DLQ로 이동** → 메시지를 무한 재전송하지 않도록 최종적으로 DLQ로 이동  

✅ **근거**
- **3회 재시도 기준:** 네트워크 오류 또는 일시적 장애로 인해 NACK이 발생할 경우, 대부분 3회 이내로 해결됨.  
- **서킷 브레이커 적용 후 추가 3회:** 서킷 브레이커는 Consumer가 일정 시간 동안 복구될 기회를 제공하기 때문에 추가 3회 재시도를 허용  
- **DLQ 이동:** RabbitMQ는 기본적으로 **Dead Letter Queue (DLQ)** 를 제공하여, 일정 횟수를 초과한 메시지를 안전하게 저장하고 후처리할 수 있도록 지원함.

> **📌 참고 문서:** [RabbitMQ Dead Letter Exchange (DLX)](https://www.rabbitmq.com/dlx.html)

---

## **최종 복구 전략**
| 단계 | 설명 | 결과 |
|------|------|------|
| 1️⃣ **메시지 재시도** | 특정 Consumer에서 NACK 발생 시 3회까지 재시도 | 3회 성공 시 정상 처리, 실패 시 서킷 브레이커 활성화 |
| 2️⃣ **서킷 브레이커 활성화** | 일정 횟수 이상 NACK 발생하면 서킷 브레이커 OPEN 상태 전환 | 서킷 브레이커 활성화 후 테스트 메시지 전송 |
| 3️⃣ **서킷 브레이커 복구 테스트** | Consumer가 복구되었는지 확인하기 위해 테스트 메시지 (`circuit-test`) 전송 | 테스트 성공 시 서킷 브레이커 해제, 실패 시 DLQ 이동 |
| 4️⃣ **DLQ 이동** | 서킷 브레이커 상태에서 모든 재시도가 실패하면 DLQ로 이동 | 최종적으로 실패한 메시지 보관 후 후처리 수행 |

> **RabbitMQ + 서킷 브레이커 + DLQ를 조합하여 최적의 장애 감지 및 복구 시스템을 구축**

---

## **3. Consumer 범위 설정과 장애 유형에 따른 구분**  
서킷 브레이커를 사용했을때 범위를 설정하면서 많은 고민을 했었다.
개별 컨슈머 문제에 전체 범위의 서킷 브레이커를 사용하면 정상적인 컨슈머를 방해하는 상황이 일어나기때문에 개별 서킷브레이커를 적용했다.  
그러면 전체적인 컨슈머 문제가 발생하는 상황과 그에 대한 전략은 어떻게 세워야 할지 생각을 해보았다.

특정 Consumer만 장애를 겪는 것과, 전체 Consumer가 장애를 겪는 것은 원인이 다르므로,  
**Consumer 범위를 세분화하고 그에 맞는 장애 감지 및 복구 전략을 도출해야 한다.**  

| 장애 유형  | 설명  | 원인 예시  | 감지 방법  | 서킷 브레이커 적용 여부  |
|---------|--------------------|-------------------|-------------------|----------------|
| **개별 Consumer 장애** | 특정 Consumer만 메시지를 처리하지 못하는 경우 | 특정 Consumer의 OOM(메모리 부족), CPU 과부하, 비즈니스 로직 오류 | NACK 횟수 감지, ACK 지연 감지 | ✅ 적용 |
| **전체 Consumer 장애 (WebSocket/STOMP 포함)** | 모든 Consumer가 장애를 겪어 메시지를 처리하지 못하는 경우 | WebSocket 서버 장애, STOMP 브로커 장애, 네트워크 장애 | WebSocket 상태 감지 / STOMP 오류 코드 감지 | ✅ 적용 |
| **RabbitMQ 브로커 장애** | RabbitMQ 브로커 자체가 다운되어 메시지 전송이 불가능한 경우 | RabbitMQ 브로커 장애, 네트워크 단절, 디스크 공간 부족 | RabbitMQ ConnectionListener 활용 | ✅ 적용 |

> RabbitMQ에서는 개별 Consumer 장애는 감지할 수 있지만, "전체 Consumer 장애"를 감지하는 기능은 없다.  
**모든 Consumer가 동시에 장애를 겪는다면, RabbitMQ 브로커 장애 또는 네트워크 장애로 인해 발생한 문제일 가능성이 높다.**  

---

## **4. 전체 Consumer 장애가 RabbitMQ 자체에서 감지되지 않는 이유**  

RabbitMQ는 **개별 Consumer의 메시지 처리 상태를 기반으로 장애 여부를 감지**한다.  
그러나 **모든 Consumer가 장애를 겪을 경우** RabbitMQ는 이를 개별 Consumer 문제로 인식하며,  
메시지를 재전송하려고만 시도할 뿐, 전체적인 Consumer 장애 여부를 판단하는 기능은 제공하지 않는다.  

### **RabbitMQ가 전체 Consumer 장애를 감지하지 못하는 이유**  
1. **RabbitMQ는 개별 메시지 단위로 ACK/NACK을 처리**하므로, 전체 Consumer의 장애 여부를 인식하는 메커니즘이 없음.  
2. **Consumer 장애인지, 네트워크 장애인지, RabbitMQ 브로커 장애인지 구분하는 기능이 부족**함.  
3. **WebSocket이나 STOMP 프로토콜을 사용하는 경우, RabbitMQ는 Consumer의 연결 상태를 알 수 없음.**  

### **컨슈머 자체가 아닌 해당 문제위치에서 서킷브레이커 전략 도입**
 **서킷 브레이커 적용:** 전체 Consumer 장애 발생 시 서킷 브레이커를 활성화하여 일정 시간 동안 메시지 소비 중단  
 **WebSocket 자동 재연결:** WebSocket 장애 발생 시 지수 백오프(Exponential Backoff) 방식으로 자동 재연결  
 **STOMP 브로커 복구 시 메시지 재전송:** STOMP 브로커 장애가 해결되면, 서킷 브레이커를 해제하고 메시지 재전송  

> 이부분은 따로 다룰 예정입니다.

---

## **5. RabbitMQ 장애 감지 및 복구 전략 최종 비교**  

| 장애 유형  | 감지 방법  | 서킷 브레이커 적용 여부  | 복구 전략  |
|---------|-------------------|----------------|----------------------|
| **개별 Consumer 장애** | NACK 횟수 감지, ACK 지연 감지 | ✅ 적용 | 일정 횟수 이상 NACK 발생 시 서킷 브레이커 활성화 후 DLQ 이동 |
| **전체 Consumer 장애** | WebSocket 상태 감지, STOMP 오류 코드 감지 | ✅ 적용 | WebSocket 자동 재연결, STOMP 브로커 복구 후 메시지 재전송 |
| **RabbitMQ 브로커 장애** | ConnectionListener 활용, RabbitMQ 관리 API 활용 | ✅ 적용 | RabbitMQ 복구 후 ConnectionListener에서 자동 재연결 시도 |
