## Download Files
소규모 작업인 경우 단순 CDN 연결로 사용 할 수 있습니다.

``` html
<script src="https://cdnjs.cloudflare.com/ajax/libs/vue/2.0.3/vue.min.js"></script>
```
대규모 작업인 경우 npm을 이용하여 직접 다운로드 받아 사용하는 것을 추천합니다.

이번 스터디는 소규모(개인) 프로젝트로 CDN을 주로 사용할 예정이므로 해당 내용은 생략하겠습니다.

참고

[NPM 다운로드 방법](https://kr.vuejs.org/v2/guide/installation.html#NPM)

## 렌더링 방법
템플릿 구문을 사용하여 DOM에 데이터를 렌더링 합니다.

``` html
<html>
<head>
  <title>Hello</title>
</head>
<body>
<div id="app">
  {{ message }}
</div>
</body>
<script src="https://cdnjs.cloudflare.com/ajax/libs/vue/2.0.3/vue.min.js"></script>
<script>
  new Vue({
    el: '#app'
  })
</script>
</html>
```

Vue.js를 사용하기 위해 CDN으로 js를 script 태그로 포함했고, 새로운 Vue 인스턴스를 만들었습니다.

참조할 엘리먼트인 id가 #app인 div를 Vue가 알아챌 수 있도록 가리킵니다.


## Vue 인스턴스 (ViewModel)
모든 Vue 앱은 Vue 함수로 새 인스턴스를 만드는 것부터 시작합니다.
``` html
var vm = new Vue({
  // 옵션
})
```
옵션에는 다음과 같은 것들이 포함되어 있습니다.

* `el` 옵션

인스턴스에 연결할 HTML 요소
``` html
var vm = new Vue({
  el: '#app' 
})
```
* `data` 옵션

data 옵션에 주어진 모든 속성들은 인스턴스 내부에서 직접 사용 하지 않고 프록시 처리 합니다.
``` html
var model = {
  number = 2
}
var vm = new Vue({
  el: '#app',
  data: model
})
```
[ 데이터에 접근하는 방법 ]

vm.number = 3

model.number = 4

vm.$data.number = 5

[예제1](https://kr.vuejs.org/v2/guide/index.html#%EC%A1%B0%EA%B1%B4%EB%AC%B8%EA%B3%BC-%EB%B0%98%EB%B3%B5%EB%AC%B8)

* `computed` 옵션

함수 형태지만 속성처럼 취급합니다. (계산된 속성)

``` html
var vm = new Vue({
  el: '#app',
  data: { number : 0 },
  computed : {
    multi : function() {
      var a =  Number(this.number);
      if ( Number.isNaN(n)|| n<1) return 0;
      return number * 10;
    }
  }
});
```
vm.multi => 10 * 0 값이 도출 됩니다.

* `methods` 옵션
``` html
var vm = new Vue({
  el: '#app',
  data: { number : 0 },
  methods : {
    multi : function() {
      var a =  Number(this.number);
      if ( Number.isNaN(n)|| n<1) return 0;
      return number * 10;
    }
  }
});
```
`computed` 와 동일해보이지만 `methods` 옵션은 매번 함수 계산을 하고, `computed` 옵션은 캐싱된 결과를 바로 리턴만 합니다.
[예제2](https://kr.vuejs.org/v2/guide/index.html#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%85%EB%A0%A5-%ED%95%B8%EB%93%A4%EB%A7%81)

## 인스턴스 라이프사이클
![](https://kr.vuejs.org/images/lifecycle.png)
