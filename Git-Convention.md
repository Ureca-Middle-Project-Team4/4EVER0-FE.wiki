<h2>✅ Git Commit Message Convention</h2>
<blockquote>
<p><strong>형식:</strong> <code inline="">type: [JIRA-ID] 커밋 메시지 (한글)</code><br>
단, <strong>JIRA ID는 브랜치명에서 자동으로 추출되어 커밋 메시지에 삽입되므로, 직접 작성하지 않아도 됩니다.</strong></p>
</blockquote>
<p>예시:</p>
<pre><code class="language-bash">feat: [EVER-15] 로그인 페이지 추가
fix: [EVER-23] 비밀번호 검증 오류 수정
</code></pre>

태그 | 설명
-- | --
feat | 새로운 기능 추가
update | 기존 기능 개선 또는 확장
fix | 버그 수정 또는 기능 보완
refactor | 코드 리팩토링 (기능 변화 없음)
move | 코드/파일 이동 또는 정리
delete | 기능 또는 코드/파일 삭제
test | 테스트 코드 작성 또는 수정
style | CSS/스타일 관련 작업
docs | 문서 및 주석 추가/수정
chore | 기타 작업 (빌드, 설정 등)


<h2>🔀 Pull Request (PR) Rule</h2>
<ul>
<li>
<p>PR은 반드시 코드 리뷰 후 <code inline="">Approve</code> 받은 뒤에 merge</p>
</li>
<li>
<p><code inline="">main</code>, <code inline="">dev</code> 브랜치는 <strong>직접 push 금지</strong>, <strong>PR을 통해서만 병합</strong></p>
</li>
<li>
<p>PR 제목은 커밋 메시지 컨벤션을 따를 것</p>
</li>
<li>
<p>커밋 메시지 및 브랜치 네이밍 규칙 필수 준수</p>
</li>
</ul>

<h2>🧠 참고</h2>
<blockquote>
<p>✅ 커밋 메시지에 <code inline="">[JIRA-ID]</code>는 직접 쓰지 않아도 됩니다.<br>
브랜치 이름에 <code inline="">EVER-15</code>처럼 이슈 ID가 포함되어 있다면,<br>
<strong>커밋 시 자동으로 <code inline="">[EVER-15]</code>가 메시지에 삽입됩니다</strong> (예: <code inline="">feat: [EVER-15] ~</code>).</p>
</blockquote>
