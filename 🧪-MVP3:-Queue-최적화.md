## 테스트 계획

### Lock 비교
1. `synchronize` 키워드 사용
2. `ReetrantLock` 사용

### Queue 확장
- Single Producer, Single Consumer
1. Single Queue
2. Multi Queue (size: 3)

- N Producer, Single Consumer
1. Single Queue
2. Multi Queue (size 3)

## 테스트 환경

1. Read uncommited database mode
2. 복합 인덱스 2개
3. 50만개 데이터 insert
4. 5만개의 데이터, Lambda로 insert (warm up)
5. 10개의 인스턴스에서 vUser 50개로 무한 요청(100개 로그씩)

## Lock Style에 따른 성능 비교

### `synchronize`
<img width="800" alt="img" src="https://github.com/user-attachments/assets/3b8f4226-6f61-477e-ba01-759e7b19ed21"/>
<img width="800" alt="img" src="https://github.com/user-attachments/assets/cfaf14b5-e0d1-4ca1-a45d-4abfd615d15f"/>

### `ReetrantLock`
<img width="800" alt="img" src="https://github.com/user-attachments/assets/bd151458-f005-472e-8cc6-fc7682d99010"/>
<img width="800" alt="img" src="https://github.com/user-attachments/assets/9a27c100-0a54-4026-a7e2-bb700b929d87"/>

### 결론

`ReetrantLock`이 `synchronize`에 비해 평균 RPS와 평균 Response Time에서 우위를 보임

## Queue 확장

> [!NOTE]
> Single Producer, Single Consumer

### Single Queue
<img width="800" alt="img" src="https://github.com/user-attachments/assets/3f86d769-dbb3-4de7-91a9-b272526e73aa"/>
<img width="800" alt="img" src="https://github.com/user-attachments/assets/51649914-87ee-4d1d-87ad-74f6cd5a30ce"/>

### Multi Queue (size: 3)
<img width="800" alt="img" src="https://github.com/user-attachments/assets/69536a19-b835-4b24-9366-99eb818e3fea"/>
<img width="800" alt="img" src="https://github.com/user-attachments/assets/065142e9-c327-4b38-a477-983d1f1bc12c"/>

> [!NOTE]
> N Producer (size: 3), Single Consumer

### Single Queue
<img width="800" alt="img" src="https://github.com/user-attachments/assets/68b7dc7b-8385-4af1-a97f-2d424ce2cfe8"/>

### Multi Queue (size: 3)
<img width="800" alt="img" src="https://github.com/user-attachments/assets/ffee22ec-ba7e-40f5-9563-86552fbe9dba"/>

### 결론

MultiQueue 환경이 병목을 완화하는데 매우 주요한 역할을 담당한다.