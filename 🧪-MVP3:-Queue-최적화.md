## 테스트 계획

### Lock 비교
1. `synchronize` 키워드 사용
2. `ReetrantLock` 사용

### Bulk Size 비교

### Queue 확장
1. 데이터베이스 커넥션 풀 개선
2. 벌크 사이즈 개선

## 테스트 환경

1. Read uncommited database mode
2. 복합 인덱스 2개
3. 50만개 데이터 insert
4. 5만개의 데이터, Lambda로 insert (warm up)
5. 10개의 인스턴스에서 vUser 50개로 무한 요청(100개 로그씩)

