## 테스트 계획

1. 원본 상태
2. Connection Pool Size 변경

## 테스트 환경

1. Lambda Test
2. 10개의 Lambda에서 1000번 요청 반복

## 1. 원본상태

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1aac9356-2b5c-404f-bc78-eeb8492b90c8">

### 결과

- Hikari Pool Connection Timeout 발생

### 원인 분석

- `htop` 활용 CPU 트래킹 결과 CPU 피크 한번 이후 DB 커넥션 부족 발생
- RDS 리소스는 이상 없음
 
Hikari Pool Connection 갯수 부족으로 결론

## 2. Connection Pool Size 변경

### 개선

DB Connection 수 증가

```
hikari:
      maximum-pool-size: 20
      minimum-idle: 10
      idle-timeout: 30000
      max-lifetime: 1800000
      connection-timeout: 30000
```

|  | 값 |
| --- | --- |
| 평균 응답 시간(ms) | 40.12268775099935 |
| 최대 응답 시간(ms) | 682.5488730000216 |
| 최소 응답 시간(ms) | 8.207655999984127 |

<img width="800" alt="image 2" src="https://github.com/user-attachments/assets/ac6bd862-020f-4835-91d4-f142765afdd8">


### 결과

평균 응답 시간은 준수하나 최대 응답시간이 200ms 초과라는 단점 존재


### 개선 구상

1. 비동기 Bulk Insert 도입
  - Bulk Insert를 활용한 DB 응답 최적화
2. Application Local Cache를 활용한 AppKey 검사
  - AppKey 검사 과정에서 Cache를 활용해 DB 커넥션 활용 최소화
