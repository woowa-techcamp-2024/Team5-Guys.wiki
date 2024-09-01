### Why lambda?

필요한 테스트 상황 :

- 여러 컴퓨터에서 요청을 보내는 생황
- 여러개의 요청이 지속적으로 오는 상황

이때, 여러개의 컴퓨터를 사용하기에 가장 적합한 방법이 lambda로 판단

lambda는 한번 트리거 되면 내가 작성한 코드가 AWS의 Gravation 2(t4 인스턴스) 에서 실행됨.

실행환경이 이미 AWS 내부에 지정 되어있다.

ec2를 사용하여 여러 컴퓨터를 사용하려면 실행환경을 직접 관리해야하며, 테스트가 끝나면 종료해야한다.

lambda는 트리거 횟수와 실행 시간에 비례해 과금이 책정되므로 **5분 이내의 짧은 시간에 한번에 많은 인스턴스**에서 요청을 보내기 좋은 환경으로 판단.

---

아래와 같은 요청을 보내면 `repeat` 횟수만큼 서버로 요청을 보내는 람다 생성

```json
{
	"appKey": {appKey},
	"repeat": number
}
```

```tsx
const responses = await Promise.all(
    Array.from({ length: m }, async () => {
        const response = await fetch(url, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'appKey': appKey
            },
            body: JSON.stringify({
                appKey: appKey,
                repeat: n,
            }),
        });

        const data = await response.json();
        return {
            statusCode: response.status,
            data,
        };
    })
);
```

<aside>
⚠️ 이 요청을 보내는 컴퓨터가 한번에 얼마나 많은 요청을 보낼 수 있는지도 고려해서 요청을 보낼것

</aside>

[Feat/#72 AWS Lamda 테스트 환경 만들기 #79](https://github.com/woowa-techcamp-2024/Team5-Guys/pull/79)