### Sentry를 참고하여 'Logbat' Logback Appender를 커스텀하여 만들어봤습니다.

## 1. 왜 SentryAppender에서는 UnsynchronizedAppenderBase를 사용했을까?

### AppenderBase

- 기본적인 AppenderBase
- doAppend메서드에 syncrhonized 블록으로 동기화처리가 돼있음
    - 따라서 동기화 범위가 상대적으로 큼

### UnsynchronizedAppenderBase

- 동기화되지 않은 AppenderBase
    - 따라서 여러 메서드가 동시에 doAppend메서드를 구현할 수 있음
    - 커스텀한 동기화 조절이 가능함 → 동기화된 BlockingQueue를 사용한다면 UnsyncrhonizedAppenderBase를 상속해서 구현하면 됨

---

## 2. 백엔드로 API를 보내줄 HttpClient는 뭘 쓰면 좋을까?

- 라이브러리로 배포할 계획인 점으로, 개발하려는 Java SDK에는 최대한 의존성을 포함하지 않고자 했습니다. 
따라서 외부 Client를 이용하지 않고, Java 내장의 HttpClient를 이용했습니다.

---
## 3. 설정 파일을 읽는 방법

### 외부 라이브러리를 배제해야할까? 포함해야할까?

처음에는 가장 가볍게 jar를 구성하고자, 간단하게 필요한 부분만 직접 파싱하고자 했습니다.


