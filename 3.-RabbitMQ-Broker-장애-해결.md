# **RabbitMQ Broker 장애 감지 및 복구 전략**

> RabbitMQ는 **안정적인 메시지 브로커**지만, **Broker 장애** 가 발생하면 모든 Consumer가 영향을 받게됩니다.  
그래서 **Broker 장애 감지 및 복구 전략** 을 생각해 보았습니다.   

RabbitMQ Consumer 장애 감지 복구 전략과는 다르게 **모든 Consumer가 메시지를 받을 수 없는 상황**이 발생할 가능성이 높았습니다.

---  

## **RabbitMQ Broker 장애의 주요 원인**  
| 장애 원인 | 설명 |
|------------|------------------------------------------|
| **네트워크 단절** | RabbitMQ 서버와 연결이 끊어짐 (VPN 문제, 방화벽 설정) |
| **RabbitMQ 프로세스 종료** | RabbitMQ 서비스가 비정상 종료됨 (OOM, 크래시) |
| **디스크 공간 부족** | 디스크 기반 메시지 저장 시 공간 부족으로 인해 메시지 처리 불가능 |
| **High Memory Watermark 초과** | 설정된 메모리 제한 초과로 인해 메시지 수신 불가 |
| **클러스터 노드 장애** | 클러스터 환경에서 특정 노드 장애 발생 시 전체 서비스 영향 |

> 📌 **참고 문서:**  
> - [RabbitMQ Networking Guide](https://www.rabbitmq.com/networking.html)  
> - [RabbitMQ Memory Alarms](https://www.rabbitmq.com/memory.html)  
> - [RabbitMQ Disk Alarms](https://www.rabbitmq.com/disk-alarms.html)  

---

## **RabbitMQ Broker 장애 감지 방법**

### 1. ConnectionListener
- RabbitMQ의 연결이 끊어지는 즉시 감지 가능
- 감지 후 **서킷 브레이커를 활성화해서 Consumer가 메시지를 받지 않도록 차단** 하는 방법으로 사용했습니다.

### 2. Heartbeat
- **Heartbeat 메커니즘**은 브로커와 애플리케이션 간 연결 상태를 지속적으로 확인할 수 있었습니다.
- 일정 횟수 이상 Heartbeat가 끊어지면 이 때를  장애 감지로 판단하고 이 부분에 복구를 하는 시점으로 적용하는 방법이 있습니다.

 
저는 ConnectionListener를 선택해 **Spring AMQP** 를 이용했습니다.[DLQ흐름 설명페이지의 그림에서의 관련 이야기](https://github.com/dami0806/TeamSSC/wiki/Dead-Letter-Queue(DLQ)-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%B2%98%EB%A6%AC-%EC%A0%84%EB%9E%B5#dlq%EC%97%90%EC%84%9C-%EB%A9%94%EC%8B%9C%EC%A7%80%EB%A5%BC-%EB%8B%A4%EC%8B%9C-exchange%EB%A1%9C-%EA%BA%BC%EB%82%B4%EC%98%A4%EB%8A%94-%EC%A0%84%EB%9E%B5)

> 📌 **참고 문서:**  
> - [RabbitMQ Heartbeat](https://www.rabbitmq.com/docs/heartbeats)  
---

## 서킷 브레이커를 활용한 RabbitMQ 복구 전략
<img width="803" alt="image" src="https://github.com/user-attachments/assets/768dd8b8-97a4-4274-9bed-982e11029862" /> 

### RabbitMQ 장애 복구 흐름

1. **RabbitMQ 장애 감지**
   - ConnectionListener가 연결 끊김을 감지하면 **서킷 브레이커를 OPEN 상태로 변경** 합니다.
   - RabbitMQ 브로커가 실제로 다운되었는지 확인합니다.

2. **서킷 브레이커 HALF_OPEN 상태 전환**
   - 일정 시간이 지나면 **HALF_OPEN 상태로 변경**됩니다.
   - `circuit-test` 메시지를 전송해서 복구 여부를 확인합니다.
   - 메시지가 정상 소비되면 **CLOSED 상태로 변경** 해서 복구 완료로 간주합니다.

3. **3회 연속 실패 시 장애 확정**
   - **Slack 알림을 통해 RabbitMQ 장애를 바로 개발자에게 전달** 합니다.
   - **메시지를 DLQ로 이동시켜 장애 중 메시지 손실을 방지** 합니다.

4. **개발자가 RabbitMQ 브로커 직접 재시작**
   - Slack 알림을 받은 후 서버 수정및 문제를 직접 해결 합니다.
   - 이후 **circuit-test 메시지를 전송해보며 최종 연결 상태를 점검** 합니다.

---

## 다시 정리해보는 RabbitMQ 복구 전략 필요성

- **RabbitMQ는 자동 복구가 어려운 경우가 있었다**
  - 브로커 재시작 후에도 Consumer 연결이 자동으로 복구되지 않음.
  - 네트워크 문제나 내부 설정으로 인해 예기치 못한 장애가 지속될 가능성이 높음

- **장애 후 정상적인 메시지 처리를 보장해야 했다**
  - Consumer 재연결만으로는 복구 여부를 확인하기는 어려움
  - 서킷 브레이커를 사용해 **테스트 메시지를 전송하고 복구 상태를 확인**  

- **테스트 메시지를 통한 검증 필요했다**
  - 브로커 연결이 복구되었다고 해도 **메시지가 정상적으로 처리되는지 확인**
  - Exchange, Queue 바인딩이 유지되었는지, Consumer가 정상 동작하는지 검증

