5️⃣ 문제 4: 메시지 지연 및 처리 실패 → 속도 제한(Rate Limiting) 및 서킷 브레이커 적용
✅ 설명:

메시지 폭증 시 서버가 과부하되지 않도록 속도 제한 설정
서킷 브레이커를 활용해 일정 이상 장애 발생 시 자동 차단
✅ 적용한 패턴:

Rate Limiting (속도 제한) 패턴
Circuit Breaker (서킷 브레이커) 패턴
✅ 속도 제한 적용 코드:

```java

@RateLimiter(name = "chatRateLimiter", fallbackMethod = "fallback")
public String sendMessage(String message) {
    rabbitTemplate.convertAndSend("chatQueue", message);
    return "Message Sent";
}

public String fallback(String message, Throwable t) {
    return "Rate limit exceeded. Please try again later.";
}
```
🚨 새로운 문제 발생:

메시지가 정상적으로 처리되지 못하고 사라지는 경우 발생
✅ 해결 방법:
👉 데드 레터 큐(DLQ) 적용하여 메시지 보존 및 분석

