## Commit Convention

```
<타입 소문자>: <설명>

[본문(선택 사항)]
- 1번 내용
- 2번 내용
  2번 내용
  2번 내용(앞에 공백 2칸)
- 3번 내용
  3번 내용
```

- feat: 새로운 기능 추가
- fix: 버그 수정
- refactor: 새로운 기능 추가와 관련 없는 코드 개선 작업
    - 파일 삭제, 이동
    - 모듈 분리
- chore: 잡일…
- style: 스타일 관련 기능(코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
- test: 테스트 코드 작성
- docs: 문서 작성
    - 마크다운, javadoc
- config: 의존성 관리, 빌드, 배포 등 개발 환경에 관련된 작업
    - config, yaml, yml 설정 등등

## Package Structure

```sql
- domain/
  - 도메인 명/
    - application/ (service Layer)
    - domain/
      - 도메인 객체
      - values/ (VO)
      - enums/ (enum)
      - service/ (도메인 서비스)
    - presentation/ (controller Layer)
      - payload/ (DTO)
        - request/
        - response/
      - 컨트롤러
    - repository/ (Repository Layer)
    - utils/
- common/
- configuration/
```

## PR Convention
```markdown
<!-- PR 제목 -->
<...이슈명> 한 문장으로 요약
ex. Feat/#5 JaCoCo 설정 추가 및 테스트 커버리지 리포트 생성
```

```markdown
<!-- PR 템플릿 -->
## 🚀 작업 내용

## 📸 이슈 번호

- close ...#<이슈번호>

## 👀 Focus Commits [Optional]

- 커밋해시: 내용

## ✍ 궁금한 점
- 중점적으로 봐줄 내용
- 변수명 괜찮나요
- 로직이 좀 더럽나요
- 가독성이 좀 그런가요?
```

- 작업내용
    - 진행 작업에 대한 내용
- 이슈 번호
    - 연관된 이슈 번호
- Focus Commits
    - 집중해서 봐야 할 커밋
- 궁금한 점
    - 문제사항
    - 이슈사항
    - 같이 논의하면 좋을 것 같은 부분