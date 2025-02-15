# **RabbitMQ Broker 장애 감지 및 복구 전략**

> RabbitMQ는 **안정성이 있는 메시지 브로커**지만, **Broker 자체가 장애를 일으키면** 모든 Consumer가 영향을 받게 됩니다.  
그래서 **Broker 장애 감지 및 복구 전략** 을 생각해 보았습니다.  

---

## **RabbitMQ Broker 장애란?**
  
RabbitMQ Broker 장애는 **RabbitMQ 서버 자체가 정상적으로 동작하지 않는 상태**가 되버립니다.  
개별 Consumer 장애와는 다르게 **모든 Consumer가 메시지를 받을 수 없는 상황** 이 벌어질 수 있습니다.  

---

## **RabbitMQ Broker 장애의 주요 원인**  
|  장애 원인 |  설명 |
|------------|------------------------------------------|
| **네트워크 단절** | RabbitMQ 서버와 애플리케이션이 연결되지 않음 (VPN 문제, 방화벽 설정) |
| **RabbitMQ 프로세스 종료** | RabbitMQ 서비스가 비정상 종료됨 (OOM, 프로세스 크래시) |
| **디스크 공간 부족** | RabbitMQ는 디스크 기반 메시지 저장을 수행하므로, 디스크 공간이 부족하면 메시지 처리가 불가능 |
| **High Memory Watermark 초과** | RabbitMQ가 설정된 메모리 제한을 초과하여 메시지를 받지 못함 |
| **클러스터 노드 장애** | RabbitMQ 클러스터 환경에서 특정 노드 장애 발생 시 전체 서비스 중단 가능 |

> 📌 **참고 문서:**  
> - [RabbitMQ Networking Guide](https://www.rabbitmq.com/networking.html)  
> - [RabbitMQ Memory Alarms](https://www.rabbitmq.com/memory.html)  
> - [RabbitMQ Disk Alarms](https://www.rabbitmq.com/disk-alarms.html)  

---

## **RabbitMQ Broker 장애 감지 방법**

### **1. ConnectionListener를 이용한 Broker 장애 감지**  
- Spring AMQP의 `ConnectionListener`를 활용하면 **RabbitMQ 연결이 끊어질 때 즉시 감지** 할 수 있습니다.  
- 장애 감지 후 **서킷 브레이커를 활성화하여 Consumer가 메시지를 받지 않도록 차단** 할 수 있습니다.  

### **2. Heartbeat을 이용한 Broker 장애 감지**  
- RabbitMQ는 **Heartbeat 메커니즘**을 통해서 브로커와 애플리케이션 간의 연결을 지속적으로 확인합니다.  
- **Heartbeat가 일정 횟수 이상 끊어지면** RabbitMQ가 비정상적인 상태로 판단할 수 있습니다.  

### **3. RabbitMQ Management API를 이용한 Broker 상태 감지**  
- RabbitMQ Management API(`/api/nodes`, `/api/queues`)을 통해서  
**현재 브로커의 상태를 주기적으로 확인**할 수 있습니다. 
 
저는 ConnectionListener를 선택해 Spring AMQP를 이용했습니다.[DLQ흐름 설명페이지의 그림에서의 관련 이야기](https://github.com/dami0806/TeamSSC/wiki/Dead-Letter-Queue(DLQ)-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%B2%98%EB%A6%AC-%EC%A0%84%EB%9E%B5#dlq%EC%97%90%EC%84%9C-%EB%A9%94%EC%8B%9C%EC%A7%80%EB%A5%BC-%EB%8B%A4%EC%8B%9C-exchange%EB%A1%9C-%EA%BA%BC%EB%82%B4%EC%98%A4%EB%8A%94-%EC%A0%84%EB%9E%B5)

> 📌 **참고 문서:**  
> - [RabbitMQ Heartbeat](https://www.rabbitmq.com/heartbeat.html)  
> - [RabbitMQ Management HTTP API](https://www.rabbitmq.com/management.html)  

---

## **서킷 브레이커를 활용한 RabbitMQ 복구 전략**  

<img width="803" alt="image" src="https://github.com/user-attachments/assets/768dd8b8-97a4-4274-9bed-982e11029862" />

여기서 서킷 브레이커는 단순한 재연결을 위한 시도가 아니라, ** 정말 개발자의 개입이 필요한 브로커 장애가 발생한건지**를 알아내기 위함으로 사용했습니다.  

### **RabbitMQ 장애 복구 흐름 (Slack 알림 vs 서킷 브레이커 역할 구분)**

1️⃣ **RabbitMQ 장애 감지 (ConnectionListener 활용)**  
- ConnectionListener가 RabbitMQ 연결 끊김을 감지하면 **서킷 브레이커를 OPEN 상태로 변경**  
- 이 시점에서는 **RabbitMQ 브로커가 실제로 다운되었는지 확정되지 않음**  
- 그리서 **RabbitMQ가 일시적인 문제인지, 영구적인 장애인지 확인하는 과정이 필요했습니다.**  

2️⃣ **서킷 브레이커가 HALF_OPEN 상태로 전환되며 점진적 복구 시도**  
- 일정 시간이 지나면 **HALF_OPEN 상태로 변경**  
- `circuit-test` 메시지를 전송하여 RabbitMQ가 정상 복구되었는지 확인  
- 연결된 Consumer가 메시지를 정상적으로 소비하면 **CLOSED 상태로 변경하기 (정상 복구)**  

3️⃣ **서킷 브레이커가 3회 연속 실패하면 최종 장애로 판단**  
- 여기서부터 **개발자의 개입이 필요**  
- **Slack 알림을 통해 RabbitMQ 브로커 장애를 즉시 전송**  
- **메시지를 Dead Letter Queue(DLQ)로 이동하여 손실 방지**  

4️⃣ **개발자가 RabbitMQ 브로커를 직접 재시작**  
- Slack 알림을 받은 후 **브로커 문제를 확인**  
- 필요하면 **RabbitMQ 브로커를 직접 재시작**  
- **RabbitMQ 브로커가 재시작되면, 자동으로 Exchange, Queue, 바인딩, Consumer가 복구되었습니다.**  
- 이후 **circuit-test 메시지를 통해 최종 연결 상태를 확인**  

>  - 서킷 브레이커는 RabbitMQ 장애가 일시적인 문제인지, 실제 브로커 장애인지 판단하는 역할  
  - 실제 장애로 확인되면 Slack 알림을 통해 개발자가 직접 개입하도록 설계  
  - RabbitMQ 브로커 재시작은 Slack 알림 후 개발자가 직접 수행해야 함  
  - 서킷 브레이커가 3회 실패하면 DLQ로 메시지 이동 + Slack 알림 전송 후 개발자 개입  

---

### **서킷 브레이커를 활용한 RabbitMQ 복구 전략의 필요성 및 근거**

- **RabbitMQ는 자동 복구가 불가능한 경우가 많다.**  
  - RabbitMQ 브로커가 재시작되더라도, 기존의 Consumer 연결이 자동으로 복구되지 않는 경우가 있다.  
  - 네트워크 문제 또는 RabbitMQ 내부 설정 문제로 바로 메시지를 처리하면 추가적인 장애가 발생할수 도 있다.  

- **RabbitMQ 장애 후 정상적인 메시지 처리가 보장되지 않는다면**  
  - RabbitMQ 장애 후 단순히 Consumer를 재연결하는 것만으로는 복구 상태를 확인할 수 없다.   
  - 서킷 브레이커로 **test message를 전송해보는 테스트 과정이 필요**  

- **테스트 메시지를 전송하는 이유**  
  - RabbitMQ의 내부 연결이 복구되었다 하더라도, **실제로 메시지가 정상적으로 처리되는지 확인해야 한다.**  
  - Exchange와 Queue 바인딩이 유지되었는지, Consumer가 정상적으로 동작하는지 검증해야 한다.  

