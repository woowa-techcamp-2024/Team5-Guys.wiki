### 수많은 로그 저장 요청으로, 어플리케이션 내의 커넥션 풀이 부족하기 시작했습니다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3d7222f5-be2c-4776-b329-a3d6b8ee565b">


이를 해결하기 위해, 단순히 커넥션 풀을 증가하는 방법도 가능하겠지만, 근본적인 해결책이 되기에는 어려움이 있을 것이고, 

커넥션 풀을 조금 더 효과적으로 쓸 수단이 필요하다고 생각했습니다. 따라서 로그를 저장하는 DB 요청을 N개씩 모아서 Bulk 처리하는 방향으로 리팩토링하고자 했습니다.

### 구조 설계하기 

의도하는 동작 방식은
외부에서 온 로그 저장 요청이 Queue에 저장되고, 
Queue에서 임의의 Bulk Size만큼 모이면 꺼내서 DB에 저장 요청을 보내는 방식을 의도했습니다.


**구상도**
<img width="1106" alt="image" src="https://github.com/user-attachments/assets/14acf8ba-339a-4aaa-ac2d-bb1f7aa314e6">


큐는 LinkedBlockingQueue를 이용하여 큐가 비어있을 때에도 busy waiting하지 않고, thread가 wait할 수 있도록 구상했습니다.

이 때, Queue에서 Bulk Size만큼 꺼내 DB에 저장요청을 하는 부분에 대한 설계가 필요했습니다.

### 1. Worker ThreadPool에서 Queue를 참조하여 Bulk만큼 꺼내가도록 반복하는 구조
Worker Thread들이 Queue를 참조하며 BulkSize만큼 DB에 저장요청을 보내도록 구상했습니다.

**구조**
<img width="1239" alt="image" src="https://github.com/user-attachments/assets/c10f7f15-486a-4fe6-acd6-ddb4d90cdc0c">

하지만 이 구조는 여러 Worker Thread가 Queue에 대해 경쟁하게 되는 것으로 인해 부하가 생길 것으로 판단했습니다.

### 2. Queue를 참조하는 스레드는 1개로만 유지하고, Worker ThreadPool에게 저장 요청을 위임하는 구조

WAS 과제를 하는 도중, main 스레드에서 accept이후 만들어진 Socket을 ThreadPool을 통해 수행하는 방법에서 아이디어를 얻어

Queue를 확인하는 작업은 별도의 Single Thread에서만 하게 한 후, 실제 저장 작업은 Worker ThreadPool을 통해 수행하고자 했습니다.

**구조**
<img width="1380" alt="image" src="https://github.com/user-attachments/assets/b5194f77-97a2-4593-bd30-11c3690d56bd">

이처럼 설계하면 LinkedBlockingQueue내에서 queue가 비어있으면 await하기 때문에 busy waiting할 일이 없고, 의미없는 스레드간의 경쟁도 사라지기 때문에 이 방법으로 선택했습니다.

---
## 구현

### Controller에서 Queue에 저장하기
<img width="800" alt="image" src="https://github.com/user-attachments/assets/a3a48d26-2ab2-4a77-b07e-f8b6120b5c53">


### Worker Thread 정의
<img width="800" alt="image" src="https://github.com/user-attachments/assets/ffaa6cdd-73c2-407d-a388-a17a4072bd19">


### Leader Thread 작업 정의 (Single Thread)
<img width="833" alt="image" src="https://github.com/user-attachments/assets/204c72d7-d05d-4774-a089-abf8f0694af6">

위 부분은 가장 최근 PR에서 bulk Size만큼 wait하는 코드로 변경됨에 따라 deprecated되었으나, 예시를 위해 남겨두었습니다.
리더 스레드는 queue를 참조하여 bulk size 이상인 경우 Log를 가져와서, followerExecutor(Worker ThreadPool)에 넘겨 저장을 위임하는 구조입니다.

기존 잘못된 구현
<img width="800" alt="image" src="https://github.com/user-attachments/assets/965d921e-eb6e-49ca-9cf8-2bcc5379b1b3">


