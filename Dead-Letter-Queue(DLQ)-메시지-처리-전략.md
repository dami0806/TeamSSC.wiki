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

RabbitMQ에서 **일정 횟수 이상 실패한 메시지**는 **Dead Letter Queue(DLQ)** 로 이동하고, 이에 대한 방법이 필요했습니다.

---

## **연구 목표**
- DLQ에 쌓인 메시지 원인 분석  
- 자동 재처리 전략과 Slack 알림 비교  
- 신뢰성 있는 메시지 처리 시스템 구축  

---

## **DLQ 필요성과 주요 원인 분석**

> RabbitMQ에서 메시지 처리 중 오류가 발생하면 **무한 재시도**나 **메시지 유실** 같은 문제가 생길 수 있습니다.  
이 문제를 해결하기 위해, 실패한 메시지를 **Dead Letter Queue(DLQ)**에 저장하고, 적절한 시점에 이를 복구하는 전략을 채택했습니다.

### **DLQ의 역할**
- 장애 발생 시 **메시지 유실 방지**  
- 실패한 메시지 **재처리** 또는 **폐기**  
- 안정적인 시스템을 위한 **재전송 전략** 유지

---

## **DLQ로 메시지가 이동하는 과정**

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/98e35ecf-6751-429d-9393-23573123ddb1" />

### **메시지가 DLQ로 이동하는 조건**
1. **Consumer에서 예외 발생** (NACK 처리됨)  
2. **메시지 TTL 초과**  
3. **큐의 최대 길이 초과**  
4. **재시도 횟수 초과**  

---

## **DLQ에서 메시지를 다시 Exchange로 이동하는 전략**  

### **자동 재처리 (Retry Mechanism)**
- DLQ에서 최대 3~5회 재시도 후, 실패하면 Slack 알림을 전송하여 관리자가 알림을 받을 수 있게 합니다.  
- RabbitMQ의 **TTL**과 **DLX** 기능을 사용하여 재시도를 관리합니다. 

### **수동 재처리 - Slack 알림 (관리자 대응)**
- 관리자가 직접 DLQ 메시지를 조회하고 필요 시 재처리  
- **Spring AMQP** 또는 **RabbitMQ Management Plugin**을 통해 수동 복구 가능합니다.

---

## **최적 DLQ 처리 방식: 자동 재처리 + Slack 알림**

| 처리 단계 | 동작 방식 |
|----------|----------|
| **1차 재시도** | 일정 시간이 지난 후 DLQ에서 복구 후 1차 재처리 (성공 시 종료) |
| **2차 재시도** | 실패 시 Exponential Backoff 적용 후 2차 재처리 |
| **3차 재시도** | 최대 3~5회 재시도 후 실패 시 Slack 알림 전송 |
| **Slack 알림** | 관리자에게 실패한 메시지와 오류 유형 전송 |

---

> DLQ에서 메시지는 **자동 재처리**와 **Slack 알림**을 함께 적용하는 방식이 가장 효과적입니다.

### **참고문서** 
1. [RabbitMQ 공식 문서 - Dead Letter Exchange](https://www.rabbitmq.com/dlx.html)  
2. [RabbitMQ 메시지 재시도 가이드](https://www.rabbitmq.com/reliability.html)  
3. [Spring AMQP Dead Letter Queue](https://docs.spring.io/spring-amqp/reference/html/)  
4. [RabbitMQ QoS 연구 논문](https://arxiv.org/abs/2101.00050)