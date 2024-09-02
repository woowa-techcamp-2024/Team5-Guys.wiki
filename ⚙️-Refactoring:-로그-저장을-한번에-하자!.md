### 수많은 로그 저장 요청으로, 어플리케이션 내의 커넥션 풀이 부족하기 시작했습니다.
![image](https://github.com/user-attachments/assets/3d7222f5-be2c-4776-b329-a3d6b8ee565b)


이를 해결하기 위해, 단순히 커넥션 풀을 증가하는 방법도 가능하겠지만, 근본적인 해결책이 되기에는 어려움이 있을 것이고, 

커넥션 풀을 조금 더 효과적으로 쓸 수단이 필요하다고 생각했습니다. 따라서 로그를 저장하는 DB 요청을 N개씩 모아서 Bulk 처리하는 방향으로 리팩토링하고자 했습니다.

### 구조 설계하기 

의도하는 동작 방식은
외부에서 온 로그 저장 요청이 Queue에 저장되고, 
Queue에서 임의의 Bulk Size만큼 모이면 꺼내서 DB에 저장 요청을 보내는 방식을 의도했습니다.


구상도
<img width="1106" alt="image" src="https://github.com/user-attachments/assets/14acf8ba-339a-4aaa-ac2d-bb1f7aa314e6">

이 때, Queue에서 Bulk Size만큼 꺼내 DB에 저장요청을 하는 부분에 대한 설계가 필요했습니다.

### 1. Worker ThreadPool에서 Queue를 참조하여 Bulk만큼 꺼내가도록 반복하는 구조









### 2. Queue를 참조하는 스레드는 1개로만 유지하고, Worker ThreadPool에게 저장 요청을 위임하는 구조

<img width="1380" alt="image" src="https://github.com/user-attachments/assets/b5194f77-97a2-4593-bd30-11c3690d56bd">
