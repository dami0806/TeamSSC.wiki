
## 트러블슈팅

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/09e3ee3a-c455-487e-aed5-99d116ca42d1" />

# **WebSocket & STOMP 인증 문제 트러블슈팅 분석**

---

## **1. 문제 발생 상황**

- **메시지를 전송할 때 인증 정보가 올바르게 유지되지 않으며, 다른 사용자의 이름으로 표시되는 문제가 발생했습니다.**
- 예를 들어, **A 사용자가 "안녕"을 보냈는데, B의 이름으로 표시가 되었었습니다.**

<img width="700" alt="image" src="https://github.com/user-attachments/assets/2e873de3-135a-4251-a790-85db94f499be" />


- **초기 접근:**
    - `SecurityContextHolder(ThreadLocal)`의 문제가 원인이라고 판단하고 `clearContext()`를 사용하여 정리했으나, **문제가 해결되지않았습니다.**

---

## **2. 초기 원인 분석과 오해**

### **1) ThreadLocal 문제로 착각**

- 문제의 원인을 **스레드 풀(ThreadPool) 사용으로 인해 `SecurityContextHolder`가 공유되면서 인증 정보가 섞인 것**이라고 오해했습니다.
- 이를 해결하기 위해, **`preSend()`에서 `SecurityContextHolder.setContext(securityContext)`를 설정하고, `postSend()`에서 `SecurityContextHolder.clearContext()`를 호출**→ **하지만 인증 정보가 여전히 섞이는 문제가 발생함.**

### **2) 실제 원인**

- STOMP 메시지 처리를 담당하는 **쓰레드가 다를 수 있기 때문에** 기존 `SecurityContextHolder(ThreadLocal)`에서 가져온 인증 정보는 유효하지 않았습니다..
- STOMP의 동작 방식으로 인해, **메시지를 보낼 때마다 STOMP 세션에서 인증 정보를 가져오도록 설계해야 했습니다.**.
- 기존 코드는 **STOMP 세션(SessionAttributes)에 저장된 인증 정보를 사용하지 않고, `SecurityContextHolder(ThreadLocal)`를 참조했기 때문에 인증 정보가 올바르게 유지되지 않았었습니다**

---

## **3. 문제 해결 과정**

### **1) 기존 접근 방식의 문제**

| 접근 방식 | 문제점 |
| --- | --- |
| **SecurityContextHolder(ThreadLocal)를 사용하여 인증 정보 저장** | 메시지를 보낼 때마다 새로운 쓰레드가 사용될 수 있어 인증 정보가 유지되지 않음 |
| **postSend()에서 `clearContext()` 호출** | 인증 정보가 잘못된 상태에서 메시지를 처리하는 문제가 발생 |
| **브로드캐스트 시 `SecurityContextHolder`를 사용** | 브로드캐스트는 새로운 쓰레드에서 실행되며, `SecurityContextHolder`가 자동으로 설정되지 않음 |

### **2) 올바른 해결 방법**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/df212a8a-7be0-40c5-ba87-68ca5fd693e7" />


- **STOMP 세션(SessionAttributes)에서 SecurityContext를 가져와 사용하도록 변경했습니다.**
- **`SecurityContextHolder(ThreadLocal)`를 사용하지 않고, STOMP 메시지 내부의 `Principal` 정보를 사용해서 인증을 유지했습니다.**
- **브로드캐스트 시에는 `SecurityContextHolder`가 아닌 STOMP 메시지 내부의 Principal을 활용해야 했던거였습니다.**
---

## **4. 트러블슈팅 상세 분석**

### **1) WebSocket 연결 시 STOMP 세션에 SecurityContext 저장**

### **📌 올바른 저장 방식**

- **WebSocket 연결 시 `SecurityContext`를 `SecurityContextHolder(ThreadLocal)`에 저장하지 않고, STOMP 세션(SessionAttributes)에 저장해야 합니다.**

### **🔍 왜 이렇게 해야 할까?**

- `SecurityContextHolder(ThreadLocal)`는 쓰레드별로 유지되므로, **다른 쓰레드에서 실행되는 STOMP 메시지 처리 과정에서는 인증 정보가 유지되지 않습니다.**
- 따라서, **STOMP 세션을 사용하면 WebSocket 연결 이후에도 인증 정보를 유지할 수 있습니다.**

---

### **2) 메시지 전송 시 STOMP 세션에서 SecurityContext 가져오기**
### **올바른 인증 정보 참조 방식**

- **STOMP 세션에서 `SecurityContext`를 가져와 새로운 쓰레드에서 사용해야 합니다**
- **기존 `SecurityContextHolder(ThreadLocal)`를 설정하는 부분을 제거하고, STOMP 세션에서 직접 가져와 메시지의 `Principal`로 설정했습니다**

### **🔍 왜 이렇게 해야 할까?**

- 메시지 전송을 담당하는 쓰레드는 WebSocket 연결 시 사용된 쓰레드와 다를 수 있습니다.
- 따라서, **`SecurityContextHolder(ThreadLocal)`를 사용하면 올바른 인증 정보를 유지할 수 없었습니다.**
- **STOMP 세션에서 SecurityContext를 직접 가져와야 메시지의 인증 정보가 잘 유지될수 있었습니다.**

---

### **3) 메시지 브로드캐스트 시 인증 정보 유지**

### **📌 브로드캐스트 시 SecurityContext 유지 방법**

- **STOMP 메시지 내부의 `Principal` 정보를 유지하여 메시지를 브로드캐스트해야 합니다.**
- **브로드캐스트 과정에서 `SecurityContextHolder(ThreadLocal)`는 설정되지 않으므로, `Principal`을 활용해야 합니다.**

### **🔍 왜 이렇게 해야 할까?**

- STOMP 브로드캐스트는 **새로운 쓰레드에서 실행될 가능성이 높습니다**.
- 이 경우, **기존 `SecurityContextHolder(ThreadLocal)`를 사용하면 인증 정보가 올바르게 유지된다는 보장이 없습니다.**.
- 따라서, **브로드캐스트할 때는 STOMP 메시지 내부의 Principal 정보를 그대로 사용해야 합니다.**











