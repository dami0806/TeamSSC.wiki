## WebSocket과 STOMP 스레드 구조도  

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/7b6250dd-37b0-41b4-855d-a4e4613fbcc2" />

---

###  **SecurityContext 객체가 ThreadLocal과 상호작용하는 과정**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1d36d637-f791-452c-8205-6d327938af38" />


1. **SecurityContext 객체는 처음에 ThreadLocal 밖에서 생성됨**
2.  **각 쓰레드는 SecurityContextHolder의 `ThreadLocal`을 통해 자신만의 SecurityContext를 참조**
3. **새로운 쓰레드에서는 SecurityContextHolder(ThreadLocal)에 저장된 기존 SecurityContext를 공유하지 않음 → 별도의 SecurityContext를 다시 생성하여 저장해야 함**
4. **쓰레드가 종료되면 `ThreadLocal` 공간이 해제되며, SecurityContext도 제거됨**

※ SecurityContextHolder는 공용 객체이며, 내부에서 ThreadLocal<SecurityContext>를 사용하여 각 쓰레드마다 독립적인 SecurityContext를 관리

---


## 1) 웹소켓 연결 (STOMP 핸드셰이크)  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c09564f6-b4f6-47c1-a582-502c1ece068f" />

단계 | SecurityContext 저장 위치 | 설명
-- | -- | --
1️⃣ 클라이언트에서 WebSocket 연결 시 JWT 포함 | STOMP 헤더에서 JWT 추출 | 클라이언트가 STOMP CONNECT 요청 시 JWT를 포함
2️⃣ JWT를 검증하고 SecurityContext 생성 | SecurityContext 객체 생성 | JWT를 검증한 후 SecurityContext 객체 생성
3️⃣ SecurityContext를 ThreadLocal에 저장 | SecurityContextHolder(ThreadLocal) | SecurityContextHolder.setContext(securityContext)를 통해 현재 쓰레드의 ThreadLocal에 등록
4️⃣ SecurityContext를 STOMP 세션(SessionAttributes)에 저장 | STOMP 세션 유지 | accessor.getSessionAttributes().put("SPRING_SECURITY_CONTEXT", securityContext);를 통해 STOMP 세션에도 등록
5️⃣ 이후 메시지 전송 시 STOMP 세션에서 SecurityContext를 가져와 ThreadLocal에 설정 | 새로운 쓰레드에서 SecurityContext 복원 | 새로운 메시지를 처리할 때, STOMP 세션에서 SecurityContext를 가져와 ThreadLocal에 설정

> 즉, 동일한 SecurityContext 객체를 SecurityContextHolder(ThreadLocal)과 STOMP 세션 두 곳에 저장하며,  
  새로운 메시지를 처리할 때 STOMP 세션에서 가져와 사용한다.

---
## 2.메시지 전송  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7cc63b66-76ef-4ec7-a7c3-406cf7ad7598" />

단계 | SecurityContext 처리 방식 | 설명
-- | -- | --
1️⃣ 새로운 쓰레드에서 메시지 처리 시작 | 기존 ThreadLocal에는 SecurityContext가 없음 | 메시지 처리 쓰레드는 기존 WebSocket 연결 쓰레드와 다를 수 있음
2️⃣ STOMP 세션에서 SecurityContext 가져오기 | accessor.getSessionAttributes().get("SPRING_SECURITY_CONTEXT") | STOMP 세션에 저장된 SecurityContext를 가져옴
3️⃣ SecurityContextHolder(ThreadLocal)에 설정 | SecurityContextHolder.setContext(securityContext) | 기존 SecurityContext를 ThreadLocal에 설정
4️⃣ 메시지 전송 후 SecurityContextHolder 초기화 | SecurityContextHolder.clearContext() | 보안상 메시지 처리 후 ThreadLocal에서 SecurityContext 제거


> 즉, 메시지를 보낼 때는 SecurityContext 객체를 새로 생성하지 않고,  
  STOMP 세션(SessionAttributes)에 저장된 SecurityContext를 그대로 가져와 SecurityContextHolder(ThreadLocal)에 설정하는 방식이다.

## **3) 메시지 브로드캐스트**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7ca01cff-ef30-499f-b07e-6d9b5eeec349" />


| **단계** | **SecurityContext 설정 방식** | **설명** |
| --- | --- | --- |
| **1️⃣ STOMP 메시지가 브로커를 거쳐 브로드캐스트됨** | 새로운 쓰레드에서 실행될 수 있음 | 메시지 내부의 Principal 정보는 유지됨 |
| **2️⃣ SecurityContextHolder 사용 여부** | ❌ 사용되지 않음 | **SecurityContextHolder(ThreadLocal)는 자동 설정되지 않음** |
| **3️⃣ 메시지 내부의 Principal을 사용** | `STOMP 메시지 내부의 Principal을 그대로 사용` | 메시지 작성 시 설정된 Principal 정보를 유지하여 브로드캐스트 |

> 즉, 브로드캐스트 시에는 SecurityContextHolder가 설정되지 않으며, 메시지 내부의 Principal 정보만 유지된다.

---
## 트러블슈팅

<img width="939" alt="image" src="https://github.com/user-attachments/assets/90d75009-0a75-4d92-8ed9-08c333d35eea" />















