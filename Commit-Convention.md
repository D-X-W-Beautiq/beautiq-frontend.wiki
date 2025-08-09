<html>
<body>
<!--StartFragment--><ul>
<li>
<p><code>Type: subject</code> → type과 콜론 후 한칸 띄고 subject</p>
<ul>
<li>
<p>ex) Feat: 회원가입 API 추가</p>
</li>
<li>
<p>Type 종류</p>

커밋 타입 | 설명
-- | --
Init | 개발 환경 초기 세팅
Feat | 새로운 기능 추가
Fix | 버그 수정
HotFix | 급하게 치명적인 버그를 고치는 경우
Update | 기능 보완
Modify | 단순한 코드 수정 (ex. 오타, 문자열 변경 등)
Refactor | 코드 리팩토링
Move | 코드나 파일을 이동하는 경우
Format | 코드 스타일, 포매팅 수정
Rename | 파일 혹은 폴더명을 수정하는 경우
Remove | 파일이나 코드를 삭제하는 경우
Design | CSS 수정
Docs | 문서(주석) 수정
Test | 테스트 코드 추가 및 수정
Comment | 필요한 주석 추가 및 변경
Chore | 패키지 매니저 수정, 그 외 기타 수정 (ex. .gitignore)
WIP | 작업 중
Security | 보안 관련 수정
Performance | 성능 향상 관련 변경
Build | 빌드 시스템 관련 변경
CI | 지속적 통합(CI) 관련 설정 변경
Revert | 이전 커밋을 되돌리는 경우
Deprecation | 기능이나 API를 더 이상 사용하지 않기로 결정한 경우
Accessibility | 접근성 향상 관련 변경


</li>
</ul>
</li>
<li>
<p>Subject</p>
<ul>
<li>제목은 최대 50글자가 넘지 않도록 하고 마침표 및 특수기호는 사용하지 않는다.</li>
<li>제목은 <strong>개조식 구문</strong>으로 작성. → 서술형 문장이 아니라, 간결하고 요점적인 서술을 의미. + 명령조
<ul>
<li>
<p>예시</p>
<pre><code class="language-tsx">* Fixed --&gt; Fix
* Added --&gt; Add
* Modified --&gt; Modify
</code></pre>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>최대한 작은 단위의 Commit 지향.</p>
</li>
</ul>
<!-- notionvc: 1451544a-f252-4102-b479-909a4415fc24 --><!--EndFragment-->
</body>
</html>