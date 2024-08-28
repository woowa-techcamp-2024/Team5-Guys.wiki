## 🚨 문제 발생!

- Java SDK를 통해서 Log를 전송하는 과정에서 `SSLHandshakeException`이 발생함.

```
Caused by: javax.net.ssl.SSLHandshakeException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
Caused by: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
Caused by: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

## 🛠️ 원인 찾기

- 원인을 찾기 위해 예외 상황 재현 과정에서 특이한 점을 발견했습니다.
  - 회사 내부망으로 접속한 경우 예외가 발생한다.
  - curl이나 브라우저에서 보내는 요청에 대해서는 정상적으로 처리된다.
  - Java의 `HttpClient`를 활용한 요청을 보낼 때만 예외가 발생한다.
    - 모든 API 요청에 대해 예외가 발생한다.

- 정리하자면 아래와 같은 상황이 되었습니다.

|  | 회사 내부망 | 인터넷 |
| --- | --- | --- |
| 브라우저 & Curl | ✅ | ✅ |
| Java | ❌ | ✅ |

### 테스트 코드

```java
HttpClient httpClient = HttpClient.newBuilder()
            .build();

HttpRequest httpRequest = HttpRequest.newBuilder()
    .uri(URI.create("https://api.logbat.info/test/count"))
    .header("Content-Type", "application/json")
    .GET()
    .build();

HttpResponse<String> response = httpClient.send(httpRequest, HttpResponse.BodyHandlers.ofString());
System.out.println("Response: " + response.body());
```

> [!WARNING]  
> 테스트 편의를 위해 URL을 `https://api.logbat.info/test/count`로 변경했습니다.

- 결과
<img width="800" alt="HttpClient Result" src="https://github.com/user-attachments/assets/8b551dce-8bc2-4118-a81c-a35c58ad0708">

### CURL 결과는?

정상적으로 200을 반환한다.

<img width="800" alt="curl Result" src="https://github.com/user-attachments/assets/e872bbea-71dd-4896-bceb-4b1843d0a594">

## 🔍 실마리 찾기

### 인증서 비교해보기


## ⛳️ 우리 힘으로 해결해보자!

## 💡 결과는?

- 며칠 후 인프라 팀에서 서비스 도메인에 대한 예외 등록을 완료했다는 전달을 받았습니다.
  - 테스트 결과 바로 통과

## 🧪 결론

- 인트라넷의 화이트리스트는 쉽게 뚫을 수 없습니다.