## Download Files
소규모 작업인 경우 단순 CDN 연결로 사용 할 수 있습니다.

<pre><code><script src="https://cdn.jsdelivr.net/npm/vue"></script></code></pre>
대규모 작업인 경우 npm을 이용하여 직접 다운로드 받아 사용하는 것을 추천합니다.

이번 스터디는 소규모(개인) 프로젝트로 CDN을 주로 사용할 예정이므로 해당 내용은 생략하겠습니다.

참고

[NPM 다운로드 방법](https://kr.vuejs.org/v2/guide/installation.html#NPM)

## 렌더링 방법
선언적 렌더링 : 템플릿 구문을 사용하여 DOM에 데이터를 렌더링 합니다.

<div id="app">
  {{ message }}
</div>


