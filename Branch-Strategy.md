기프터즈 팀은 `GitLab-Flow` 방식을 사용합니다. 
https://youngtoad.tistory.com/46

## 브랜치 컨벤션 branch-type_branch-name
공동 작업을 할 때 가장 중요한 것은 **일관성**!
- 브랜치 이름은 짧고 명확하게!
- 구분 기호는 언더바(_)를 사용하여 구분!
- branch type
  - production(배포할 소스가 들어있는 branch)
  - pre-production(master -> production 사이의 staging 단계의 branch)
  - master(개발버전 소스가 들어있는 branch로 feature에서 merge request를 통해 merge)
  - feature(모든 기능 구현을 할 때 사용할 sub branch)

### Example
- feature_login