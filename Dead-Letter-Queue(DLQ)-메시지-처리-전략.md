# **Dead Letter Queue(DLQ) 메시지 처리 전략**


단순성을 위해서  circuit breaker 적용전 Retry적용 흐름도를 사용했습니다.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0445ac35-01f9-4224-ac05-99ca3d940e9c" />

메시지전송에 실패를 했을 경우 retry/ ciruitbreaker 사용 등의 메시지의 안정성을 높이기 위해 재전송전략을 사용했습니다.
하지만 시스템에 문제가 있을때에는 어떤 또다른 예기치 못한 상황이 발생했을지도 모르고, 오류라고 추측했던 부분 외의 부분에서 문제가 생길수도 있습니다.

그럼 개발자가 예상했던 범위 외의 오류로서 메시지의 신뢰성을 잃어버린다면 사용자 경험도 현저히 낮아질것이라 생각했습니다.
이를 해결하기 위해 메시지큐에 담기고, 전송이 실패했을경우 Dead Letter Queue, 즉 DLQ로 메시지를 보내 저장 후 시스템 안정시 복구 할수 있는 전략을 생각했습니다.

---
그래서 서킷 브레이커를 적용한 후 재시도 후에 실패하는 경우, 예기치 못하게 메시지가 손실될 상황이 있는경우 dlq로 메시지를 보관했습니다.
그리고, dlq에 저장된 메시지를 복구하되 이부분에도 문제가 있다면 **개발자 개입을 위한 모니터링** 을 하려고 합니다.

RabbitMQ에서 **일정 횟수 이상 실패한 메시지**는 **Dead Letter Queue(DLQ)** 로 이동된다.  
이러한 메시지를 어떻게 처리할 것인가에 대한 전략이 필요하다.

### **1.2 연구 목표**
- DLQ에 쌓이는 메시지의 원인 분석  
- **자동 재처리 전략과 Slack 알림 방식 비교**  
- 신뢰성 높은 메시지 처리 시스템 구축  

---

## **DLQ의 필요성과 주요 원인 분석**

> - RabbitMQ에서 메시지 처리 중 오류가 발생하면 **무한 재시도, 메시지 유실** 등의 문제가 발생할 수 있다.**  
 - 이를 해결하기 위해 **Dead Letter Queue(DLQ)** 를 사용하여 실패한 메시지를 보관하고,  
 이후 적절한 시점에 다시 **Exchange로 복구(Resend)하는 전략**이 필요했다.**  

 
### **DLQ의 역할**
- 장애 발생 시 **메시지 유실을 방지**  
- 메시지를 분석 후 **재처리 또는 폐기** 결정  
- 재전송 전략을 활용하여 시스템 안정성 유지

---

##  DLQ로 메시지가 이동하는 과정**

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/98e35ecf-6751-429d-9393-23573123ddb1" />

### **메시지가 DLQ로 이동하는 조건**
1. **Consumer에서 예외 발생** (NACK 처리됨)  
2. **메시지 TTL(Time-To-Live) 초과**  
3. **큐의 최대 길이 초과 (x-max-length)**  
4. **재시도 횟수 제한 초과 (x-dead-letter-exchange 사용)**  

---

## **DLQ에서 메시지를 다시 Exchange로 꺼내오는 전략**  

### **자동 재처리 (Retry Mechanism)**  
- DLQ에서 일정 횟수까지 메시지를 원래 Exchange로 다시 이동  
- RabbitMQ의 TTL& DLX 기능 사용 
- 최대 3~5회 재시도 후에도 실패하면 Slack 알림 전송 

### **수동 재처리 - Slack 알림 (관리자 즉시 대응)**
- 관리자가 직접 DLQ 메시지를 조회 후 특정 조건에 따라 재처리 
- RabbitMQ Management Plugin 또는 Spring AMQP 를 사용하여 수동 복구 가능 

저는 Spring AMQP를 선택했습니다.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/be7c761c-1ab7-4b43-9813-8d45d8cff51a" />



---

## **4. 최적의 DLQ 처리 방식: 자동 재처리 + Slack 알림 혼합 적용**
| 처리 단계 | 동작 방식 |
|----------|----------|
| **1차 재시도** | 특정 시간이 지난후 DLQ에서 원래 큐로 복구 후 1차 재처리 (성공하면 종료) |
| **2차 재시도** | 실패 시, Exponential Backoff를 적용하여 일정 시간 후 2차 재처리 |
| **3차 재시도** | 최대 3~5회 재처리 후에도 실패하면 Slack 알림 전송 |
| **Slack 알림** | 관리자에게 실패한 메시지와 오류 유형을 전송 |

---
> DLQ에 쌓이는 메시지를 **자동 재처리 + Slack 알림을 병행 적용**하는 방식이 최적  
### **🎯 참고문서** 
1. **RabbitMQ 공식 문서 - Dead Letter Exchange**  
   - [RabbitMQ DLX 공식 문서](https://www.rabbitmq.com/dlx.html)  
2. **RabbitMQ Retry Mechanism 공식 가이드**  
   - [RabbitMQ 메시지 재시도 가이드](https://www.rabbitmq.com/reliability.html)  
3. **Spring AMQP에서 DLQ 적용 사례**  
   - [Spring AMQP Dead Letter Queue](https://docs.spring.io/spring-amqp/reference/html/)  
4. **RabbitMQ 메시지 보장 및 QoS 정책 연구 논문**  
   - [RabbitMQ QoS 연구 논문](https://arxiv.org/abs/2101.00050)  
