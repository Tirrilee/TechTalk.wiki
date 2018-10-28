[원글 - Javascript은 어떻게 동작하는가](https://engineering.huiseoul.com/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EB%8F%99%ED%95%98%EB%8A%94%EA%B0%80-%EC%97%94%EC%A7%84-%EB%9F%B0%ED%83%80%EC%9E%84-%EC%BD%9C%EC%8A%A4%ED%83%9D-%EA%B0%9C%EA%B4%80-ea47917c8442)

# engine, runtime, callstack

자바스크립트는 single thread와 callback queue를 이용한다.

<br/>

## Javascript Engine

google의 V8 engine이 제일 유명한데 V8 engine은 chrome과 node.js에서 사용된다.

V8 engine은 두 부분으로 구성된다.

- Memory Heap : 메모리 할당이 이루어지는 곳
- Call Stack : 코드가 실행되면서 Stack Frame이 쌓임

<br/>

## Runtime

자바스크립트는 engine이 중요하긴 하지만 engine만으로 모든 것이 이루어지지는 않는다.

browser에서 제공하는 web api와 dom, ajax, setTimeout 등과 함께 이루어져 있는데

event roof와 callback queue가 가장 유명하다.

<br/>

## call Stack

Javascript는 single thread 즉 call stack이 하나여서 한번에 한가지 일을 할 수 있다.

call stack 각각은 stack frame이라고 부른다. call stack이 실행되고 예외가 발생했을 때 stack trace가 만들어진다. **stack trace** 란 예외가 발생했을 때 call stack의 상태이다.

**blowing the Stack** 이란, call stack이 최대의 크기에 다다랐을 때 나타나는데 보통 재귀 함수를 테스트하지 않았을 때 일어날 수 있다.

single thread는 어쩌면 multi thread에서 일어나는 dead lock이 없기 때문에 코딩이 더 쉬울 수 있다.

하지만 단일 Thread의 제한점도 많은데 만약 한개의 Thread에서 특정 코드의 실행이 늦어진다면 어떨까?

<br/>

## 동시성과 이벤트 루프

만약 위와 같은 상황이 벌어진다면 ``blocking`` 이되어 browser는 rendering을 할 수 없고 아무것도 할 수 없는 상황이 온다.

바로 이러한 상황의 해결책은 ``asynchronous callbacks`` 이다.

<br/>
<hr/>
<br/>

# V8 엔진의 내부 + 최적화된 코드를 작성을 위한 다섯 가지 팁

Javascript engine은 Javascript Code를 실행하는 프로그램 혹은 인터프리터이다.

Javascript engine은 **인터프리터** 로 구현될 수도 있고, Javascript code를 byte code로 변환하는 **Just in time compiler** 로 구현도 가능하다.

## V8은 왜 만들었는가?

V8은 google이 개발하였고, opensource이며 c++로 제작된다.

V8의 다른 엔진과의 차이점은 node.js runtime으로 사용된다는 것이다.

V8은 javascript의 수행속도 개선을 목표로 고안되었는데, 인터프리터 대신 machine code로 번역한다.

Just in time compiler를 구현함으로써 코드 실행시에 machine code로 컴파일하는데, 바이트코드와 같은 중간코드를 생산하지 않는다.

## V8에는 원래 2개의 compiler가 있었다.

- full code jen : 간단하고 빠른 컴파일러로 단순하고 상대적으로 느린 머신코드를 생산한다.
- crank shaft : 좀 더 복잡한 just in time 최적화 컴파일러로 고도로 최적화된 코드를 생성한다.

V8 내부에서는 내부적으로 여러 개의 Thread를 사용한다.

- **main thread** : 코드를 가져와서 컴파일하고 실행
- **compile을 위한 별도의 thread가 코드를 최적화.** main thread는 쉬지 않고 코드 수행 가능
- profiler thread는 어떤 method에서 많은 시간이 사용되는지 runtime에 알려주어 **크랭크 샤프트** 가 이를 최적화하게 함
- garbage collector swap을 처리하는 Thread

javascript 코드를 실행하면
- full code jen을 이용해 parsing된 javascript code를 직접 machine code로 번역
- 머신 코드의 실행을 매우 빠르게 실행
- 따라서 인터프리터가 필요없음
- code가 쌓이면 얻은 충분한 데이터로 어떤 method를 최적화 할지 알 수 있음

**크랭크 샤프트** 는 다른 Thread에서 최적화 시작.

크랭크 샤프트는 javascript 추상 구문 트리를 static single-assignment(SSA)로 번역하는데 이를 **Hydrogen** 이라고 부른다. 대부분의 최적화는 여기서 이루어진다.

### Inlining

미리 가능한 많은 코드를 인라이닝한다.

**인라이닝** 이란 호출 지점을 호출된 함수의 내용으로 바꾸는 것

### Hidden Class

javascript은 prototype 기반의 언어이며, class가 없고 객체는 복제를 통해 생성된다.

dynamic programming language이기 때문에 객체가 생성된 후에도 쉽게 수정 가능

대부분의 javascript interpretor가 hash function기반이기 때문에 dictionary와 유사한 구조를 이용해 객체 속성 값의 위치를 메모리에 저장한다.

java와 c#에서는 고정된 객체 레이아웃이 결정되고 런타임시 동적으로 수정할 수 없어, 속상값은 메모리에 고정된 offset을 가진 연속적 buffer로 저장할 수 있어 offest길이는 속성타입에 따라 쉽게 결정될 수 있다.

하지만 javascript은 이것이 매우 비효율적이기 때문에 hidden class를 사용한다. 이는 java와 같은 언어에서도 많이 사용하지만 runtime에서 생성된다는 차이점이 있다.

### Inline Caching

인라인 캐싱은 같은 메소드에 대한 반복되는 호출은 가은 타입의 객체에서 이루어진다는 것이다.

인라인 캐싱은 최근 메소드 호출에 paramter로 전달된 객체 타입의 캐시를 유지하고 이 정보를 이용해 앞으로 넘어올 파라미터를 가정한다. 만약 이 가정을 잘 할 수 있다면, 이전의 히든 클래스에서 찾아 저장햇던 정보를 사용할 수 있다.

V8 engine은 특정 속성에 접근하기 위한 offset을 계산하기 위해 해당 객체의 hidden class를 뒤져야한다. 하지만 이를 생략하면 더 빠른 실행속도를 보장할 수 있다.

만약 히든 클래스는 같고 다른 두 객체를 만들면 V8은 인라인캐싱을 사용할 수 없다.

### 머신코드로 컴파일

hydrogen graph가 최적화되면 크랭크샤프트는 이를 **리튬** 이라고 부르는 하위 레벨로 낮춘다. 리튬 구현은 대부분의 아키텍처마다 다르나 레지스처 할당이 이 수준에서 이루어딘다.

리튬이 **머신 코드** 로 컴파일되면 **On Stack Replacement (OSR)** 이라는 것이 일어난다. 수행시간이 긴 메소드를 컴파일하고 최적화하기 전에 어떤 코드가 느리게 수행됬는지 기억하고, 모든 stack, register등을 전환하여 코드의 수행 중간에 인라인하고 최적화 버전으로 옮겨탄다.

반대로 **deoptimization** 이라는 보호장치가 있는데 변형을 수행하여 최적화되지 않은 코드로 돌려놓는 것이다.

### garbage collection

mark and sweep의 접근방법을 이용해 예전 세대를 제거한다.

marking단계에서는 javascript의 수행을 중단한다.

이러한 수행을 안정적으로 하기 위해 V8은 점진적인 마킹을 이용한다.

Heap의 일부만을 확인한 다음 정상적인 javascript 실행을 계속하여, 매우 짧은 코드 중단만 일어나게 한다.

## 이그니션과 터보팬

V8 5.9의 배포와 더불어 새로운 실행 파이프라인이 소개되었는데, 이 파이프라인은 더 큰 성능 향상을 가져오고 실제 javascript 응용프로그램에서 메모리를 현저히 절약할 수 있다.

새로운 실행 파이프라인은 **V8의 인터프리터인 이그니션** 과 **새로운 최적화 컴파일러인 터보팬** 위에서 만들어졌다.

## 어떻게 최적화된 자바스트립트 코드를 작성할 것인가.

### 1. 객체 속성의 순서

객체 속성을 같은 순서로 초기화해서 히든 클래스 이후에 최적화 코드가 공유될 수 있도록 한다.

### 2. 동적 속성

객체 생성 이후에 속성을 추가하는 것은 히든 클래스 대상으로 최적화된 모든 메소드를 느리게 만드므로 모든 객체의 속성을 생성자에서 할당한다.

### 3. 메소드

동일한 메소드를 반복적으로 수행하는 코드가 서로 다른 메소드를 한 번씩만 수행하는 코드보다 더 빠르게 동작한다.

### 4. 배열

값이 띄엄띄엄 있는 배열은 피하는 것이 좋다. 모든 요소를 가지지 않는 배열은 해시테이블이다. 커다란 배열을 미리 할당하지 말고 사용하면서 크기가 커지도록 하는게 좋다. 배열의 요소를 삭제하면 값이 띄엄띄엄 생긴다.

### 5. 태깅된 값

V8은 객체와 숫자를 32bit로 표현한다. object (flag = 1)인지 정수 (flag = 0)인지 Small Integer라는 하나의 비트에 저장하고 이 때문에 31bit가 남는다.

따라서 어떤 숫자가 31비트보다 크면 이 숫자를 분리해서 double tyep으로 전환한다음 이 숫자를 넣을 새로운 객체를 생성한다.

이 동작은 비용이 높아 31bit 이하의 숫자를 사용하는 것이 좋다.

<br/><hr/><br/>

# 메모리 관리 + 4가지 흔한 메모리 누수 대처법

javascript은 무언가가 생겨날 때 메모리가 할당되며 이들이 더이상 사용되지 않으면 자동으로 메모리가 반환되는데 이 과정을 garbage collection이라고 한다.

<br/>

## 메모리 생명주기

### 1. 메모리 할당 (allocate)

각 프로그램이 사용할 수 있도록 운영체제가 메모리를 할당한다. 저수준 언어는 개발자가 처리해줘야하나, 고수준에서는 개발자가 신경쓸 필요가 없다.

<br/>

### 2. 메모리 사용 (use)

할당된 메모리를 실제로 프로그램이 사용하는 단계이다. 코드상에서 할당된 변수를 사용함으로써 읽기와 쓰기 작업이 이루어진다.

<br/>

### 3. 메모리 해제 (release)

프로그램에서 필요하지 않은 메모리를 다시 사용가능하게 만든다. 메모리 할당과 마찬가지로 저수준 언어에서는 이를 명시적으로 처리한다.

<br/>

## 메모리란 무엇인가.

하드웨어에서 컴퓨터 메모리는 많은 수의 flip flop으로 구성되어있고, 각 flip flop은 몇개의 트랜지스터를 가지고 있으며 하나의 비트를 저장할 수 있다.

개별 flip flop은 unique identifier를 통해 위치를 확인할 수 있기 때문에, 읽기 쓰기가 가능하다. 개념적으로 컴퓨터 메모리는 여러개의 비트로 구성된 커다란 배열이며 여기에 무언가를 읽고, 쓸수 있다.

코드는 컴파일 하면 컴파일러는 원시 데이터타입을 검사해 얼마나 많은 메모리가 필요한지 계산한다.

그럼 필요로 하는 양이 stack space라는 곳에서 프로그램이 할당된다. stack space라고 부르는 까닭은 함수가 호출되면 해당 함수의 메모리가 기존 메모리 위에 추가되기 때문이다.

함수가 호출되면 LIFO의 순서로 제거된다.

어떤 함수가 다른 함수를 호출할 때 각 함수는 자신만의 stack 꾸러미를 가지고 모든 지역변수와 함수의 실행이 어디서 이루어지는지 기억하는 program counter가 들어있다.

함수가 종료되면 함수의 메모리 블록은 다른 용도로 사용될 수 있도록 반환된다.

<br/>

## 동적 할당

동적으로 타입을 할당하면 운영체제에 명시적으로 적당량의 공간을 요구하는 것을 런타임에 해야한다. 이러한 메모리는 **Heap space** 로부터 할당을 받는다.

<br/>

## 메모리가 더 이상 필요하지 않을 때 놓아주기

garbage collector라는 소프트웨어가 메모리 할당을 추적하고 언제 할당된 메모리가 더 이상 사용되지 않는지 파악해서 자동으로 반환하는 것이다.

이러한 과정을 추정에 기반하는데 일반적으로 메모리의 일부가 필요한지 알아내는 문제는 알고리즘으로 풀 수 없는 문제이기 때문이다.

Garbage collector는 어떤 메모리를 가리키는 모든 변수가 scope를 벗어나게 됬을 때 처럼 더이상 접근 불가능한 메모리를 수집한다. 이는 보수적인 입장에서 추측하는 것이다.

<br/>

## 가비지 컬렉션

### 메모리 참조

가비지 컬렉션이 의존하는 알고리즘의 주요 개념은 **Reference** 이다.

메모리 관리의 관점에서 어떤 다른 객체에 접근할 수 있으면 다른 객체를 참조한다고 말한다.

Javascript에서 객체라는 개념은 function scope나 global lexical scope까지 포함한다.

> lexical scoping은 변수 이름이 중첩된 함수에서 해석되는 방식을 정의한다.
중첩되어 있는 더 안쪽의 함수는 부모 함수가 값을 반환한 다음에도 부모 함수의 scope를 포함하고 있다.

<br/>

### 참조횟수계산 garbage collection

객체가 가리키는 참조가 하나도 없는 경우 garbage collection 대상으로 간주한다.

<br/>

### 순환 참조 때문에 생기는 문제

순환때문에 생기는 제한점이 있다. 두 객체가 생성되고 서로를 참조하면 순환참조가 생성된다. 객체들은 함수 호출뒤에 scope를 벗어나게 되므로 실질적으로는 쓸모가 없지만, 이들이 차지하던 메모리는 반환될 수 있다. 하지만 참조횟수계산 알고리즘에서는 두 객체가 적어도 한 번은 참조한 것으로 간주하고 둘 다 garbage collection이 될 수 없다.

<br/>

### 마크스위프 알고리즘

객체가 필요한지 결정하기 위해 이 알고리즘은 해당 객체에 닿을수있는지를 판단합니다.

#### 1. Roots

일반적으로 로트는 코드에서 참조되는 전역변수이다. node.js에서 이와 동일한 객체는 global이다.

<br/>

#### 2. 활성화 여부

모든 루트와 그 자식들을 검사해서 활성화 여부를 표시한다. 루트가 닿을 수 없는 것들은 가비지로 표시된다.

<br/>

#### 3. 메모리 반환

garbage collector는 활성으로 표시되지 않는 모든 메모리를 OS로 반환한다.

<br/>

### garbage collector의 직관적이지 않은 행동

garbage collector는 비결정주의이다. 즉 개발자가 garbage collector가 언제 작동하는지 예측이 어렵다. 예측이 어렵다고는 하지만, 대부분의 garbage collector의 구현을 보면 공통적으로 메모리 할당 중에 garbage collector를 넘겨주는 패턴이 있다. 즉 할당이 일어나지 않으면 대부분의 garbage collector는 아무 일도 하지 않는다.

1. 큰 규모의 메모리 할당이 일어남
2. 이 요소들의 대부분은 unreachable의 상태로 표시횜
3. 더이상 메모리 할당이 일어나지 않음

이 시나리오에서는 더이상의 컬렉션을 넘겨주지 않는다. 즉 garbage collection에서 unreachable reference가 존재하지만, 이를 가져가려하지 않아, 더 많은 메모리를 사용하는 원인이 된다.

<br/>

### 메모리 누수란 무엇인가

프로그램에서 사용했다가 더 이상 필요하지 않지만 아직 OS나 자유메모리 풀에 반환되지 않은 메모리 조각을 말한다. 어떤 메모리가 사용중인지 아닌지는 결정할 수 없는 문제이기 때문에, 개발자만이 어떤 메모리 조각이 운영체제에 반환할 수 있는지 분명히 할 수 있다.

<br/>

## 네가지 흔한 자바스크립트 메모리 누수

### 1. 전역 변수

선언되지 않은 변수가 참조되면 전역 객체에 새로운 변수를 생성하는 것이다.

브라우저 상에서는 window가 되는데 예를 들어

```
bar = "some text";
```

일때

```
window.bar = "some text";
```

로 컴파일한다.

```
function foo(){
  this.var1 = "this";
}
```

만약 foo()가 다른 함수 내에서 호출되지 않으면 this는 window를 가리킨다.

> javascript 파일 상단에 **use strict** 를 사용하면 위와 같은 점들을 회피할 수 있다.

전역변수를 사용할 수 있지만, 사용을 마친 다음에는 꼭 ``null``로 할당하거나 다른 변수로 할당할 수 있다.

<br/>

### 2. 잊혀진 타이머 혹은 call back 함수

observer를 사용할 때는 사용이 종료되었을 때 꼭 명시적으로 그것을 제거해야한다.

하지만 현재에는 객체가 unreachable한 상태가 되면 자동으로 observer handler를 가져간다.

```
var element = document.getElementById('launch-button');
var counter = 0;
function onClick(event) {
   counter++;
   element.innerHtml = 'text ' + counter;
}
element.addEventListener('click', onClick);
// 필요한 작업 수행

element.removeEventListener('click', onClick);
element.parentNode.removeChild(element);
// 이제 요소들이 스코프를 벗어나게 되면
// 순환참조를 잘 처리하지 못 하는 구형 웹브라우저에서도
// 해당 요소와 onClick 콜백을 가비지컬렉터가 가져감
```

**jQuery** 를 사용한다면 노드가 사용 불가 상태가 되기 전에 리스너를 제거할 수 있다. **jQuery** 는 프로그램이 구형 브라우저에서 동작할 때도 메모리 누수가 없도록 한다.

<br/>

### 3. Closer

Closer는 자신이 감싸고 있는 바깥 함수의 변수에 접근할 수 있는 내부의 함수를 말한다.

```
var theThing = null;
var replaceThing = function () {
  var originalThing = theThing;
  var unused = function () {
    if (originalThing) // 'originalThing'에 대한 참조
      console.log("hi");
  };
  theThing = {
    longStr: new Array(1000000).join('*'),
    someMethod: function () {
      console.log("message");
    }
  };
};
setInterval(replaceThing, 1000);
```

``replaceThing`` 이 호출되면 ``theThing`` 은 커다란 배열과 새로운 클로저( ``someMethod`` )를 포함하는 새로운 객체를 얻는다.

한번 동일한 부모 스코프에 있는 클로저들에 대한 스코프가 생성되고 나면 이것은 공유된다.

위의 경우 ``someMethod``  클로저를 위해 생성된 스코프는 ``unused`` 와 공유되었다. ``unused`` 는 ``originalThing`` 에 대한 참조를 가지고 있고, ``unused`` 가 다시 사용되지 않는 다고 해도 ``someMethod`` 는 ``theThing`` 을 통해 ``replaceThing`` 의 스코프 바깥에서 사용될 수 있다.

``unused`` 가 ``originalThing`` 에 대해 갖고 있는 참조 때문에 강제로 활성 상태가 유지된다.

<br/>

### 4. DOM에서 벗어난 요소 참조

```
var elements = {
    button: document.getElementById('button'),
    image: document.getElementById('image')
};
function doStuff() {
    elements.image.src = 'http://example.com/image_name.png';
}
function removeImage() {
    // image는 body 요소의 바로 아래 자식임
    document.body.removeChild(document.getElementById('image'));
    // 이 순간까지 #button 전역 요소 객체에 대한 참조가 아직 존재함
    // 즉, button 요소는 아직도 메모리 상에 있고 가비지컬렉터가 가져갈 수 없음
}
```

테이블 셀에 대한 참조 하나만으로도 전체 테이블이 메모리에 남아있게 된다.

<br/><hr/><br/>

# 이벤트 루프와 비동기 프로그래밍의 부상(async/await를 이용한 코딩 팁 5가지)

**동기적인 Ajax를 사용하는 것은 절대로 하면 안되는 일이다.**

## 이벤트 루프 잘라보기

이벤트 루프는 시간의 흐름에 따라 코드의 수행을 처리하며 그 때마다 JS엔진을 작동시킨다.

JS엔진은 단지 임의의 JS코드에 대한 On Demand 실행 환경이라는 뜻이다. 각 이벤트를 스케쥴링하는 것은 그것을 둘러싸고 있는 환경이다.

<img src=""/>

Web API란 개발자가 접근할 수 없는 Thread로 호출만이 가능하다. 브라우저의 동시성이 확보되는 지점이기도 하고, 노드 개발자의 경우 이것은 c++ api이다.

Event Roof는 Call stack과 Callback Queue를 감시하는 일을 한다.

만약 callstack이 비어있으면 Event Roof는 Queue에서 새로운 이벤트를 밀어넣을 것이다.

이러한 반복을 Event Roof에서는 Tick이라고 한다.

## setTimeout의 동작 방식

자동으로 callback을 이벤트 루프 큐에 넣지 않는다.

setTimeout(Web API)은 타이머를 설정하기만 한다. 하지만 이것은 1000ms라면 1000ms 뒤에 실행된다기 보다 1000ms 후에 큐에 추가될 것이라는 의미이다. 하지만 이전에 추가된 이멘트가 있으면 그만큼 시간이 느려진다.

## ES6에서 잡이란 무엇인가.

Job Queue가 도입되었는데, 이것은 이벤트큐 위에 존재하는 계층이다.

Job Queue는 이벤트 Roof Queue에서 모든 Tick 끝에 부착되어있는 Queue이다. 이는 나중에 실행될 수 있는 또 다른 기능을 추가시킬 수 있다는 의미이며 이것이 바로 다음 순서로 다른 무엇보다도 우선해서 실행할 것이다. 하지만 이것은 다음의 이벤트를 수행하는 자원을 고갈시킬 수도 있다. (예 ``While(true)``)

## async/await

async/await는 모든 major browser에서 지원된다.
