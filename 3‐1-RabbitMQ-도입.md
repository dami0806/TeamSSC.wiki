- 웹소켓 흐름  

<img width="700" alt="image" src="https://github.com/user-attachments/assets/32cb93ad-3fa2-4924-a0d2-49035661a791" />  

---

- 채팅 흐름  

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fbf129b1-3967-4757-bc51-a4ac09c2ef2a" />  
  
---

### RabbitMQ 메시지 큐 모니터링

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/05ccc63f-b241-4af2-804c-dd8b80653877" />

- 큐개수 총 4개로 정상적인 모니터링 UI
  
  
<img width="523" alt="image" src="https://github.com/user-attachments/assets/7722cb0e-a2dd-4599-a4ac-84e9c274e1f4" />

- 기수 팀 채팅과 전체 팀 채팅 각 2개 1개 오고 감 → 정상 처리
  
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/961c0a2d-a287-484d-bc4c-da75d1103391" />

- 정상적인 큐
  
<img width="840" alt="image" src="https://github.com/user-attachments/assets/bf4bd753-3d0a-4de5-a3a1-56815a79abab" />

- 정상적인 DLQ의 바인딩
  
문제 발생시 바인딩된 각 DLQ로 메시지 이동

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a2d3af8f-b088-4858-b709-2c13a62989c3" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/47579223-0d17-4b21-8d3e-aa07e12666a5" />
  
<img width="600" alt="image" src="https://github.com/user-attachments/assets/f80716be-2c32-4f12-9471-f0bce528a108" />

지속적인 누적상태→ SLAK 알림으로 컨슈머 수정및 재배포 요구