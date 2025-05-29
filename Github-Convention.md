
<h1>Github Convention</h1>

<h3>✅ Git Commit Message Convention</h3>
<p><strong>참고:</strong> <a href="https://gist.github.com/stephenparish/9941e89d80e2bc58a153">AngularJS Git Commit Message Conventions</a><br>
<strong>형식:</strong> <code inline="">태그(영어 대문자): 설명(한글)</code></p>

태그 | 설명
-- | --
Feat | 없던 파일 생성, 초기 세팅
Update | 새로운 기능 추가
Fix | 버그 수정 또는 코드 수정
Refactor | 코드 리팩토링
Move | 파일 이동 또는 정리
Delete | 기능 또는 파일 삭제
Test | 테스트 코드 작성
Style | CSS 관련 작업
Docs | 문서 수정 및 README 갱신 등


<hr>
<h3>🔀 Pull Request (PR) Rule</h3>
<ul>
<li>
<p>PR은 코드 리뷰 후 <strong>approve</strong> 받은 뒤에 merge</p>
</li>
<li>
<p><code inline="">main</code>, <code inline="">dev</code> 브랜치는 <strong>반드시 PR을 통해서만</strong> push 가능 (protection 설정)</p>
</li>
<li>
<p>커밋 메시지, 브랜치 네이밍 규칙을 지켜야 함</p>
</li>
</ul>
<hr>
<p>필요 시 예시와 함께 각 항목별 추가 설명도 도와드릴 수 있어요.</p></body></html>다음은 깃헙 커밋, 브랜치, PR 규칙을 보기 좋게 정리한 마크다운입니다:

---

### ✅ Git Commit Message Convention

**참고:** [[AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)
**형식:** `태그(영어 대문자): 설명(한글)`

| 태그       | 설명                  |
| -------- | ------------------- |
| Feat     | 없던 파일 생성, 초기 세팅     |
| Update   | 새로운 기능 추가           |
| Fix      | 버그 수정 또는 코드 수정      |
| Refactor | 코드 리팩토링             |
| Move     | 파일 이동 또는 정리         |
| Delete   | 기능 또는 파일 삭제         |
| Test     | 테스트 코드 작성           |
| Style    | CSS 관련 작업           |
| Docs     | 문서 수정 및 README 갱신 등 |

---

### 🌿 Branch Naming Convention

**브랜치 이름 형식:** `kebab-case`

| 브랜치명         | 설명                         | 예시                       |
| ------------ | -------------------------- | ------------------------ |
| main         | 배포 가능한 상태만 관리              |                          |
| dev          | 배포 전 개발 브랜치                |                          |
| feature      | 새로운 기능 개발, 완료 후 dev로 merge | `feature/#1-login`       |
| refactor/fix | 기능 수정이나 버그 수정용 브랜치         | `refactor/#4-user-api`   |
| hotfix       | 배포 후 치명적인 버그 수정            | `hotfix/fix-login-error` |


### 🔀 Pull Request (PR) Rule

* PR은 코드 리뷰 후 **approve** 받은 뒤에 merge
* `main`, `dev` 브랜치는 **반드시 PR을 통해서만** push 가능 (protection 설정)
* 커밋 메시지, 브랜치 네이밍 규칙을 지켜야 함
