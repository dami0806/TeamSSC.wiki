# **RabbitMQ Consumer 장애 감지 및 복구 전략**  

**NACK 횟수 관리(여러번 시도) vs 서킷 브레이커 적용 & Consumer 범위 설정에 대한 고찰**  

> RabbitMQ는 **메시지 지향 미들웨어** 로서 안정적인 메시지 전송을 보장했지만,  
**Consumer 장애**가 발생할 경우 기존의 ACK/NACK메커니즘만으로는 효과적인 장애 복구가 어려웠습니다.
---

## **1. RabbitMQ Consumer 장애 감지 및 복구 문제**  

### **RabbitMQ 기본 동작**  

> 
  1. Producer가 메시지를 RabbitMQ의 Exchange에 발행 (Publish)  
  2. Exchange는 적절한 Queue에 메시지를 전달  
  3. Consumer가 Queue에서 메시지를 가져가 처리 (Pull 방식)  
  4. 메시지 처리 후 결과를 RabbitMQ에게 반환  
    - **ACK** (정상 처리) → RabbitMQ에서 메시지 제거   
    - **NACK** (처리 실패) → 메시지 재전송 또는 DLQ이동  
  5. Consumer 장애 발생 시 RabbitMQ는 NACK을 감지하여 메시지를 재전송 

> **📌 참고 문서:** [RabbitMQ Acknowledgement Mechanism](https://www.rabbitmq.com/confirms.html)  

 **RabbitMQ는 기본적으로 NACK을 감지할 수 있지만, 특정 Consumer를 자동으로 차단하는 기능을 제공하지 않기 때문에 감지 후 처리 시나리오를 생각했습니다.**


---
<img width="822" alt="image" src="https://github.com/user-attachments/assets/49da84ff-23bf-4fb9-9780-30de5303025d" />

## **RabbitMQ의 NACK 처리 방식과 문제점**

### 문제점: 동일 Consumer에게 지속적인 메시지 재전송 가능성
- RabbitMQ는 기본적으로 **Round-Robin 방식**으로 Consumer에게 메시지를 분배하는데,   
  **Queue에 다른 Consumer가 없거나 특정 Consumer가 계속 NACK을 반환하면** 같은 Consumer에게 메시지가 반복 전달될 가능성이 높았습니다.  
- **이 경우 장애를 겪고 있는 Consumer가 무한 루프에 빠질 위험이 있습니다.**
  - **Consumer가 지속적으로 NACK을 반환하면, 동일한 Consumer에게 반복적으로 메시지가 전달됨**
  - **결과적으로 메시지 큐가 가득 차거나, Consumer가 재시도를 반복하며 시스템에 과부하 발생 가능**

### **해결 방법**  
- **서킷 브레이커 적용:** 일정 횟수 이상 실패한 Consumer를 차단하여 RabbitMQ가 다른 Consumer에게 메시지를 분배하도록 유도  
- **DLQ 설정:** 최대 재시도 횟수를 초과하면 DLQ로 메시지를 이동하여 무한 루프 방지  

---
 
<img width="783" alt="image" src="https://github.com/user-attachments/assets/bd8b5663-b5bf-47fc-b5cd-290f5e409442" />

## **Consumer 단위 서킷 브레이커 vs NACK 횟수 추적 방식 비교**  
| 비교 항목 | **NACK 횟수 추적 방식** | **Consumer 단위 서킷 브레이커 방식** |
|---------|--------------------|--------------------------|
| **Consumer 차단 기준** | Consumer 내부에서 직접 NACK 횟수 추적 | 서킷 브레이커가 개별 Consumer 장애 감지 |
| **Consumer 복구 방식** | 일정 시간 후 수동으로 Consumer 재시작 | 서킷 브레이커가 자동 복구 |
| **RabbitMQ 메시지 처리** | Consumer 종료 시 RabbitMQ가 다른 Consumer에 메시지 전달 | RabbitMQ는 자동으로 다른 Consumer에게 메시지 전달 |
| **Consumer 상태 관리** | 개별 Consumer 상태를 직접 관리해야 함 | 서킷 브레이커가 개별 Consumer 상태를 자동 관리 |
| **운영 안정성** | Consumer 강제 종료 후 재시작이 필요하여 불안정할 수 있음 | 서킷 브레이커가 자동으로 복구하여 안정적 |

**Consumer 단위 서킷 브레이커를 적용하면 장애 Consumer만 차단되므로 RabbitMQ 서비스 전체의 안정성이 높아졌습니다.**


---
## **2. 최적의 장애 복구 전략 설계**
<img width="990" alt="image" src="https://github.com/user-attachments/assets/66f5d0d8-53af-423d-a3ad-015f939116c7" />

- DLQ는 메시지 손실을 막기 위해 특정 메시지를 따로 보관
- 서킷 브레이커는 Consumer 부하를 줄이기 위해 Consumer를 일시적으로 차단

### **재시도 횟수 설정 및 근거**  

 **RabbitMQ 기본 설정**
- Consumer가 NACK을 반환하는 과정에서 **무한 루프**가 발생하지 않도록 적절한 제한이 필요했습니다.

 **재시도 횟수 설정**
1. **메시지 재전송 최대 3회** → Consumer가 장애를 일시적으로 겪을 경우, 3회까지는 재시도를 허용  
2. **서킷 브레이커 활성화 후 추가 3회 재시도** → 장애 지속 시 서킷 브레이커 활성화 후 `circuit-test` 메시지를 전송해 확인  
3. **모든 재시도 실패 시 DLQ로 이동** → 무한 재전송을 방지하기 위해 최종적으로 DLQ로 이동    

 **근거**
- **3회 재시도 기준:** 네트워크 오류 또는 일시적 장애는 대부분 3회 이내 해결이 될것이라 예상    
- **서킷 브레이커 적용 후 추가 3회:** Consumer가 복구될 가능성을 고려해 추가 3회 시도   
- **DLQ 이동:** RabbitMQ는 기본적으로 **DLQ** 기능을 제공하여 후처리를 가능하게 함  

> **📌 참고 문서:** [RabbitMQ Dead Letter Exchange](https://www.rabbitmq.com/dlx.html)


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
## RabbitMQ Consumer 장애 감지 및 복구 흐름

### 1. Consumer 장애 감지   
RabbitMQ에서 Consumer가 메시지를 처리할 때 NACK이 발생 감지함.  
NACK이 3 번 발생하면 서킷 브레이커가 동작하도록 설정.

### 2. 서킷 브레이커 활성화 기준   

- 50% 이상 실패율 발생 시 서킷 브레이커 OPEN 상태로 전환.  
- 최근 10개 요청 기준으로 실패율 계산(slidingWindowSize = 10).  
- 서킷 브레이커가 OPEN 상태가 되면 일정 시간(10초) 동안 새로운 요청 차단.  

```java

Resilience4jConfig.java 파일  

 @Bean
public CircuitBreakerConfig rabbitMQCircuitBreakerConfig() {
    return CircuitBreakerConfig.custom()
            .failureRateThreshold(50)  // 50% 이상 실패하면 차단 (NACK 발생률 기준)
            .waitDurationInOpenState(Duration.ofSeconds(10))  // 10초 후 반열림
            .slidingWindowSize(10)  // 최근 10개 요청 기준으로 실패율 계산
            .build();
}

```
- failureRateThreshold(50%) → 최근 10개의 메시지 중 5개 이상 NACK이면 서킷 브레이커 작동
- waitDurationInOpenState(10초) → 서킷 브레이커 OPEN 후 10초 동안 메시지 전달 차단
- slidingWindowSize(10) → 최근 10개 요청을 기준으로 실패율 계산 (과거의 실패율 계산시 서킷의 성능이 낮아짐)



### 3. 서킷 브레이커가 동작하면?  

Consumer가 메시지를 받지 않도록 차단(OPEN 상태).  
일정 시간이 지나면 Half-Open 상태로 전환하여 테스트 메시지를 전송.  
Consumer가 정상적으로 메시지를 처리하면 서킷 브레이커 CLOSED(정상 운영) 상태로 복구.  

### 4. 서킷 브레이커 복구 테스트  

서킷 브레이커가 Half-Open 상태로 전환되면 테스트 메시지를 보내 정상 동작 여부를 확인.  
테스트 실패 시 다시 OPEN 상태 유지.  
테스트 성공 시 서킷 브레이커 CLOSED 상태로 복구.  

---
## 3.서킷 브레이커와 DLQ가 함께 동작하는 최적의 방법  

### 메시지 6개일 경우 상황 정리
🔥RabbitMQ의 재시도는 "메시지 단위", 서킷 브레이커는 "Consumer 단위"로 동작


요청 번호 | 메시지 상태 | 실패 여부 | 서킷 브레이커 상태 | RabbitMQ 동작
-- | -- | -- | -- | --
1 | 메시지 A | ✅ 성공 | CLOSED (정상) | 정상 처리
2 | 메시지 B | ❌ 실패 (1회 NACK) | CLOSED (정상) | 재시도
3 | 메시지 C | ✅ 성공 | CLOSED (정상) | 정상 처리
4 | 메시지 B (재시도) | ❌ 실패 (2회 NACK) | CLOSED (정상) | 재시도
5 | 메시지 B (재시도) | ❌ 실패 (3회 NACK) | CLOSED (정상) | ✅ DLQ 이동
6 | 메시지 D | ❌ 실패 (1회 NACK) | ❗ 50% 실패율 초과 → 서킷 브레이커 OPEN | 메시지 대기 (Queue 유지)

- 메시지 B는 3번 실패 -> DLQ로 이동
- 메시지 D는 1번 실패했지만, 서킷 브레이커가 50% 이상 실패율을 감지해서 OPEN 상태
- 서킷 브레이커가 OPEN으로 Consumer가 추가 메시지를 받지 못함
- RabbitMQ는 서킷 브레이커 영향을 받지 않으므로, 메시지 D는 Queue에 계속 대기


---

## **4. Consumer 범위 설정과 장애 유형에 따른 구분**  
서킷 브레이커를 사용했을때 **범위** 를 설정하면서 많은 고민을 했었습니다.
`개별 컨슈머 문제`에 전체 범위의 서킷 브레이커를 사용하면 `다른 정상적인 컨슈머`를 방해하는 상황이 일어나기때문에 개별 서킷브레이커를 적용했습니다.  
그러면 전체적인 컨슈머 문제가 발생하는 상황과 그에 대한 전략은 어떻게 세워야 할지 생각을 해보았습니다.

특정 Consumer만 장애를 겪는 것과, 전체 Consumer가 장애를 겪는 것은 원인이 다르므로,  
**Consumer 범위를 세분화하고 각 범위에 대한 장애 감지 및 복구 전략을 도출하기로 했습니다.**  

| 장애 유형  | 설명  | 원인 예시  | 감지 방법  | 서킷 브레이커 적용 여부  |
|---------|--------------------|-------------------|-------------------|----------------|
| **개별 Consumer 장애** | 특정 Consumer만 메시지를 처리하지 못하는 경우 | 특정 Consumer의 메모리부족, CPU 과부하, 비즈니스 로직 오류 | NACK 횟수 감지, ACK 지연 감지 | ✅ 적용 |
| **전체 Consumer 장애 (WebSocket/STOMP 포함)** | 모든 Consumer가 장애를 겪어 메시지를 처리하지 못하는 경우 | WebSocket 서버 장애, STOMP 브로커 장애, 네트워크 장애 | WebSocket 상태 감지 / STOMP 오류 코드 감지 | ✅ 적용 |
| **RabbitMQ 브로커 장애** | RabbitMQ 브로커 자체가 다운되어 메시지 전송이 불가능한 경우 | RabbitMQ 브로커 장애, 네트워크 단절, 디스크 공간 부족 | RabbitMQ ConnectionListener 활용 | ✅ 적용 |

> RabbitMQ에서는 개별 Consumer 장애는 감지할 수 있지만, "전체 Consumer 장애"를 감지하는 기능은 없다.  
**모든 Consumer가 동시에 장애를 겪는다면, RabbitMQ 브로커 장애 또는 네트워크 장애로 인해 발생한 문제일 가능성이 높다.**  
---
## 최종 정리 
서킷 브레이커가 OPEN 상태이면 Consumer가 메시지를 받을 수 없고,  
서버는 계속 메시지를 받을 수 있고, 실패한 메시지는 DLQ로 이동이 가능하다.  

서킷 브레이커 도입으로 메시지 처리는 가능하지만, Consumer가 일시적으로 멈춰서 서버 부하를 방지하고  
재시도 + DLQ전략으로 메시지의 안정성을 보장 확보

---

## **4. 전체 Consumer 장애가 RabbitMQ 자체에서 감지되지 않는 이유**    
RabbitMQ는 **개별 Consumer의 메시지 처리 상태를 기반으로 장애 여부를 감지**합니다.  
그러나 **모든 Consumer가 장애를 겪을 경우** RabbitMQ는 이를 개별 Consumer 문제로 인식하며,  
메시지를 재전송하려고만 시도할 뿐, 전체적인 Consumer 장애 여부를 판단하는 기능을 제공하지 않습니다.  

### **RabbitMQ가 전체 Consumer 장애를 감지하지 못하는 이유**  
1. **RabbitMQ는 개별 메시지 단위로 ACK/NACK을 처리**하므로, 전체 Consumer의 장애 여부를 인식하는 메커니즘이 없음.  
2. **Consumer 장애인지, 네트워크 장애인지, RabbitMQ 브로커 장애인지 구분하는 기능이 부족함.**  
3. **WebSocket이나 STOMP 프로토콜을 사용하는 경우, RabbitMQ는 Consumer의 연결 상태를 알 수 없음.**  


### **컨슈머 자체가 아닌 해당 문제위치에서 서킷브레이커 전략 도입**  

 **서킷 브레이커 적용:** 전체 Consumer 장애 발생 시 서킷 브레이커를 활성화하여 일정 시간 동안 메시지 소비 중단  
 **WebSocket 자동 재연결:** WebSocket 장애 발생 시 지수 백오프방식으로 자동 재연결  
 **STOMP 브로커 복구 시 메시지 재전송:** STOMP 브로커 장애가 해결되면, 서킷 브레이커를 해제하고 메시지 재전송  

> 이부분은 따로 다루었습니다. 
[전체 컨슈머 안정성 및 신뢰성 높이기 (WebSocket stomp)](https://github.com/dami0806/TeamSSC/wiki/%EC%A0%84%EC%B2%B4-%EC%BB%A8%EC%8A%88%EB%A8%B8-%EC%95%88%EC%A0%95%EC%84%B1-%EB%B0%8F-%EC%8B%A0%EB%A2%B0%EC%84%B1-%EB%86%92%EC%9D%B4%EA%B8%B0-(WebSocket-stomp)#websocket--stomp-%EA%B8%B0%EB%B0%98-%EC%A0%84%EC%B2%B4-consumer-%EC%95%88%EC%A0%95%EC%84%B1-%EB%B0%8F-%EC%8B%A0%EB%A2%B0%EC%84%B1-%ED%96%A5%EC%83%81-%EC%A0%84%EB%9E%B5)

---

## **5. RabbitMQ 장애 감지 및 복구 전략 최종 비교**  

| 장애 유형  | 감지 방법  | 서킷 브레이커 적용 여부  | 복구 전략  |
|---------|-------------------|----------------|----------------------|
| **개별 Consumer 장애** | NACK 횟수 감지, ACK 지연 감지 | ✅ 적용 | 일정 횟수 이상 NACK 발생 시 서킷 브레이커 활성화 후 DLQ 이동 |
| **전체 Consumer 장애** | WebSocket 상태 감지, STOMP 오류 코드 감지 | ✅ 적용 | WebSocket 자동 재연결, STOMP 브로커 복구 후 메시지 재전송 |
| **RabbitMQ 브로커 장애** | ConnectionListener 활용, RabbitMQ 관리 API 활용 | ✅ 적용 | RabbitMQ 복구 후 ConnectionListener에서 자동 재연결 시도 |

