## ✅ Git Commit Message Convention

**참고:** [AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)  
**형식:** `태그(영어 대문자): 설명(한글)`

| 태그     | 설명                         |
|----------|------------------------------|
| Feat     | 없던 파일 생성, 초기 세팅    |
| Update   | 새로운 기능 추가             |
| Fix      | 버그 수정 또는 코드 수정     |
| Refactor | 코드 리팩토링                |
| Move     | 파일 이동 또는 정리          |
| Delete   | 기능 또는 파일 삭제          |
| Test     | 테스트 코드 작성             |
| Style    | CSS 관련 작업                |
| Docs     | 문서 수정 및 README 갱신 등  |


## 🌿 Branch Naming Convention

**형식:** `kebab-case`


| 브랜치 타입     | 설명                               | 예시                           |
|------------------|------------------------------------|--------------------------------|
| main             | 배포 가능한 상태만 관리             | `main`                         |
| dev              | 배포 전 통합 개발 브랜치            | `dev`                          |
| feature          | 신규 기능 개발 (Jira 이슈 포함)     | `feature/EVER-4-login`         |
| fix              | 버그 수정 (Jira 이슈 포함)          | `fix/EVER-5-user-api-crash`    |
| refactor         | 코드 리팩토링 (기능 변화 없음)      | `refactor/EVER-6-auth-cleanup` |
| hotfix           | 긴급 배포용 치명적 오류 수정        | `hotfix/EVER-7-token-expired`  |

## 🔀 Pull Request (PR) Rule

- PR은 코드 리뷰 후 approve 받은 뒤 merge  
- `main`, `dev` 브랜치는 PR을 통해서만 push 가능  
- 커밋 메시지 및 브랜치 네이밍 규칙 필수 준수
