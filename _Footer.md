## 브랜치 컨벤션 branch-type_branch-name
공동 작업을 할 때 가장 중요한 것은 **일관성**!
- 브랜치 이름은 짧고 명확하게!
- 구분 기호는 언더바(_)를 사용하여 구분!
- branch type
  - main(배포할 소스가 들어있는 branch)
  - dev(개발버전 소스가 들어있는 branch로 feature와 bug브랜치는 dev에 pull request를 통해 merge)
  - feature(기능 개발할 때 사용할 sub branch)
  - bug(버그를 수정할 때 사용할 sub branch)
  - release(출시 준비할 때 사용할 sub branch로 dev브랜치에서 분기)

### Example
- feature_login
- bug_mypage