#setState
#### 예제 ) Counter Component
```Javascript
import React, { Component } from 'react';

class Counter extends Component {
  state = {
    number: 0
  }

  handleIncrease = () => {
    this.setState({
      number: this.state.number + 1
    });
  }

  handleDecrease = () => {
    this.setState({
      number: this.state.number - 1
    });
  }

  render() {
    return (
      <div>
        <h1>카운터</h1>
        <div>값: {this.state.number}</div>
        <button onClick={this.handleIncrease}>+</button>
        <button onClick={this.handleDecrease}>-</button>
      </div>
    );
  }
}
export default Counter;
```
##### 상태 변수 State
Counter Component 는 사실 자바스크립트 문법 상 클래스에 해당함
클래스는 크게 두가지 요소를 가짐
하나는. 속성
하나는. 메서드
State 는 속성에 해당함 그렇지만 좀 특별한 속성임
React 라이브러리에서 이미 만들어놓은 Component 클래스에서 이 state 속성을 좀 특별히 사용하고 있기 때문

우선, state 속성을 컴포넌트의 상태를 관리하는 변수라는 정도만 알고 넘어감

##### setState
컴포넌트의 상태를 관리하려면 상태가 바뀔 때마다 해당 변수의 값을 바꿀 수 있어야 함
컴포넌트의 상태를 바꾸기 위해서 사용되는 메서드가 `setState()` !
특히나, 단순히 상태의 변수값만 바꾸어 주는 것이 아니라,
리액트에서는 setState() 함수가 호출되면 컴포넌트가 re-render 됨

`setState` 의 특징
> 1.객체로 전달되는 값만 업데이트
> 2.하지만 객체가 또 다른 리스트, 딕셔너리와 같이 depth가 있는 type의 데이터일 경우 더 깊이는 알지 못함

###### 에제 )
``` javascript
  state = {
    number: 0,
    foo: {
      bar: 0,
      foobar: 1
    }
  }
```
와 같이 state 가 선언되어 있을 때,
```javascript
this.setState({
	number:1
})
```
을 실행할 경우, 1번 특징에 의해 foo의 값은 남고 number의 값만 바뀜
즉,`state = { number:1, foo:{bar:0,foobar:1} }` 로 바뀜

그런데, 2번 특징에 의하면
```javascript
this.setState({
  foo: {
    foobar: 2
  }
})
```
을 실행할 경우, `state = { number:0, foo:{foobar:2} }` 로 바뀌고,
state.foo.bar 의 데이터는 없어짐

바로 이때 필요한 것이 전개연산자 `...` !

##### 전개연산자 `...`
``` javascript
this.setState({
  number: 0,
  foo: {
    ...this.state.foo,
    foobar: 2
  }
});```

전개연산자 : 기존의 객체안에 있는 내용을 해당 위치에다가 풀어준다는 의미

