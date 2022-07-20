### 1. master branch
> 제품으로 출시될 수 있는 브랜치
### 2. develop branch
> 다음 출시 버전을 개발하는 브랜치
### 3. feature branch
> 기능을 개발하는 브랜치
- develop 브랜치에서 분기하고, develop 브랜치에 병합한다.
- `$ git checkout -b feature/login develop`
- 명명 규칙: `feature/{issue-number}-{기능요약}`
### 4. release branch
> 이번 출시 버전을 준비하는 브랜치
- 배포를 위한 최종적인 버그 수정, 문서 추가 등 배포와 직접적으로 관련된 작업을 수행한다.
- 명명 규칙: `release/{release-version}`
### 5. hotfix branch
> 출시 버전에서 발생한 버그를 수정하는 브랜치
- master 브랜치에서 분기하고, master 브랜치로 병합한다.
- 명명 규칙: `hotfix/{issue_number}`

<img width='300' src='https://user-images.githubusercontent.com/54898819/179944232-97426405-b1a5-4fcc-bb81-90fe5fffaaef.png'/>
