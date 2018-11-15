# Hello-World 출력하기
``` html javascript
...
<div id='content'></div>
<script>
var h1 = React.createElement('h1', null, 'Hello-World!')
ReactDom.render(
  h1,
  document.getElementById('content')
)
</script>
...
```

ReactJS 를 처음 접하는 입장에서 두 함수를 먼저 이해하자.
> 하나는, html 의 element를 생성하는 react 함수
* React.createElement()

> 하나는, 생성된 element 를 html의 특정 element 의 하위에 rendering 하는 함수
* ReactDom.render()

## react.js 라이브러리의 React.createElement()
- 인자
React.createElement(elementName, data, child)
1. elementName : HTML 태그명 또는 직접 작성한 컴포넌트 클래스 객체
2. data
: 속성이나 상위 컴포넌트에 받는 값
: null 또는 {name: 'Azat', class: 'my-class'} 와 같은 형태로 전달
3. child
: 변수일 경우 자식 엘리먼트
: 문자열일 경우 내부 텍스트로 전달

- 예제

``` javascript html
React.createElement('h1', null, 'Hello-World!') // 의 경우 HTML에 렌더링 될 때는
<h1> Hello-World! </h1> // 식으로 렌더링
```


- 응용


## react-dom.js 라이브러리의 ReactDom.Render()