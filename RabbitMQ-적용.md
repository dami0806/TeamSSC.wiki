 설명:

스레드 풀만으로는 안정적인 메시지 전송 보장 어려움
메시지를 비동기적으로 처리하고 데이터 유실 방지 위해 RabbitMQ 적용
✅ 적용한 패턴:

메시지 큐(Message Queue) 패턴
RabbitMQ를 이용한 안정적인 메시지 큐 시스템
✅ RabbitMQ 적용 코드:

``` java
@Bean
public Queue chatQueue() {
    return new Queue("chatQueue", true);
}

@Bean
public RabbitTemplate rabbitTemplate(ConnectionFactory connectionFactory) {
    return new RabbitTemplate(connectionFactory);
}
```

```java
복사
편집
public void sendMessage(String message) {
    rabbitTemplate.convertAndSend("chatQueue", message);
}
```

🚨 새로운 문제 발생:

부하가 많을 때 메시지 지연 증가
RabbitMQ 소비자가 메시지를 너무 많이 처리하려다 과부하 발생
✅ 해결 방법:
👉 속도 제한(Rate Limiting) 및 서킷 브레이커 적용