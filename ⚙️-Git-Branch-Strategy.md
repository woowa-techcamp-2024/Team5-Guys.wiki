## 🔍 브랜치 전략

- GitHub Flow 전략을 기반으로 dev 브랜치를 추가하여 사용한다.
- branch명은 아래의 컨벤션대로 진행한다.
    
    **`main` `dev` `feature-{#issue번호}`**
    

```mermaid
gitGraph
    commit
    branch dev
    checkout dev
    branch "feature-#1"
    commit
    commit
    checkout dev
    merge "feature-#1"
    checkout main
    checkout main
    merge dev
```

## 🗂️ 머지 전략

- 개발 브랜치 → dev: **Squash and Marge**
- dev → main: **Rebase and Merge**