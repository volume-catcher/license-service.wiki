### 1. master branch
- **제품으로 출시될 수 있는 브랜치**
### 2. develop branch
- **다음 출시 버전을 개발하는 브랜치**
### 3. feature branch
- **기능을 개발하는 브랜치**
- develop 브랜치에서 분기하고, develop 브랜치에 병합한다.
- `$ git checkout -b feature/login develop`
- `feature/{issue-number}-{기능요약}`
### 4. release branch
- **이번 출시 버전을 준비하는 브랜치**
- 배포를 위한 최종적인 버그 수정, 문서 추가 등 배포와 직접적으로 관련된 작업을 수행한다.
- `release/{release-version}`
### 5. hotfix branch
- **출시 버전에서 발생한 버그를 수정하는 브랜치**
- master 브랜치에서 분기하고, master 브랜치로 병합한다.
- `hotfix/{issue_number}`

<img width='500' src='https://user-images.githubusercontent.com/54898819/179944232-97426405-b1a5-4fcc-bb81-90fe5fffaaef.png'/>


---
## 시행착오 및 회고
### 1. Feature 브랜치는 이슈 단위로 생성하자.
- 기존의 방식에서는 Feature branch를 하나의 기능 단위로 생성하였음 (ex. feature/라이선스_발급)
- 내가 이해하는 *커밋*은 *하나의 동작하는 기능 단위*임
- '커밋 = 브랜치' 단위가 되어 한 번 커밋을 하게 되면 더 이상 동일 브랜치를 사용할 일이 없어졌고, 결국 브랜치가 일회용이 되는 문제 발생
- 이를 보완하고자 브랜치를 이슈 단위로 생성하도록 브랜치 생성 기준 변경