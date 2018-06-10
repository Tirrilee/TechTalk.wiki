# Clean Code - 1

[Brunch Clean Code](https://brunch.co.kr/@cg4jins/2) 의 글을 정리했습니다.
깔끔한 코딩하기!!!

## 의미 있는 이름 짓기

####  지양합시다!

1. 준말(약어)
2. 데이터와 응용 클래스의 분리
> 예를 들어 getter/setter는 Entity, Value Object, DTO에만 있고 operation이 없는 데이터 클래스에서만 사용
> operation만 있는 클래스는 다른 형태의 동사를 사용

3. 상수는 대문자와 ' _ ' 로 사용
4. 클래스명은 명사
5. 데이터 필드명에 클래스명을 중복으로 사용하지 않는다.
> product.productName(X)
> product.name (O)

#### 함수는 간단하게!

1. 함수는 4줄이 넘지 않도록
2. 일관된 추상화 수준
3. if문은 return 문과 함께 쓰고 else는 지양
4. 함수 인자는 1개 또는 0개
5. null을 반환하지 않도록!

#### 주석은?

1. 안쓰는 소스코드는 주석 대신 반드시 삭제
2. 최대한 signature로 대체
> Method나 변수명에 녹일 수 있도록!

#### 객체

1. 생성자 대신 정적 팩토리 Method
> Business Logic에서 객체를 new해서 생성하지 않고 반드시 Factory를 만든다.
> 생성자를 사용자히 않는 이유는
> 1. 생성자는 이름이 없어서 의도를 알 수 없음
> 2. 생성 후 다른 클래스의 인자로 넘기고 그 안에서 다시 set하는 것을 방지

2. 객체 생성을 막을 때는 private 생성자

# Clean Code -2

[읽기 좋은 코드가 좋은 코드다](https://www.slideshare.net/e2goon/ss-33769330)

```
좋은 코드 > 나쁜 코드 + 주석
```

## 주석

1. 코드에 이미 있는 정보들은 설명하지 않는다. 즉 **새로운 정보** 만 설명한다.
2. 나쁜 주석을 달지 말고 이름을 고쳐라
3. 자신의 생각을 기록하라
> 해시 계산방법을 찾아서 넣었는데 더 좋은 방법을 생각해보자

4. 코드 결함을 설명하라
> TODO(ZOE) : 다른 이미지 포맷도 처리할 수 있게 해야한다.

```
TODO : 아직 하지 않은 일
FIXME : 오동작을 일으킨다고 알려진 코드
HACK : 아름답지 않은 해결책
WARN : 경고
XXX : 위험! 여긴 큰 문제가 있다.
TextMate : ESC(Escape)
```

5. 상수 설명 : 상수에서 표현되지 못하는 정보를 입력해야한다.
> NUM_THREAD = 8 // 이 상수값이 2*num 보다 크거나 같으면 안된다.
> image_quality = 0.72; // 사용자들은 0.72가 크기/해상도 대비 최선이라고 생각한다.

6. 나올 것 같은 질문 예측하기 & 세부 사항을 설명하기
> // 외부 서비스를 호출하여 이메일 서비스를 호출한다. (1분 후 Timeout 된다.)
> void SendEmail(string to, string subject, string body)

7. 이 함수의 단점을 설명해놓거나 주의해야할 사항을 설명해놓는다.
8. 명확하게 설명하라 (모호한 주석을 피하라 (ex)그것은))
9. 입출력 예제로 설명하라
10. 함수 파라미터 주석을 사용하라
```cs
Connect(/* timeout_ms = */10, /*use_encryption = */ false);
```

## 흐름 제어

1. 조건문
  - 조건문은 읽기 쉽게 써라
```cs
if(length >= 10){}
// 보다

if(10 <= length){}
// 가 더 읽기 편하다
```
  - 부정이 아닌 긍정문 부터 사용하자, 흥미롭고 확실하며 간단한 것 먼저 처리하자
  - 삼항연산자를 사용하자
  - 함수 중간에서 반환하라
  - 중첩은 최소화하라

2. 반복문
  - do while문은 피한다.

3. 표현을 단순화하는 다른 창의적인 방법

```cs
add_to -> set_total_money(total_memory());
add_to -> set_free_memory(free_memory());

#define ADD_FILED(field) add_to -> set_##field(field());
ADD_FILED(total_memory);
ADD_FILED(free_memory);
```

# Clean Code - 3

[깨긋한 코드 (CleanCode)](https://www.slideshare.net/jrogue/ss-38012889?next_slideshow=1)

- 코드는 이해하기 쉬워야 한다.
- 다른 사람이 그것을 이해하는 데 들이는 시간을 최소화해야한다.

- 비야네 스트롭스트룹 (C++ 창시자)
> 나는 우아하고 효율적인 코드를 좋아한다.
논리가 간단해야 버그가 숨어들지 못하고 의존성을 최대한 줄여야 유지보수가 쉬워진다.
오류는 명백한 전략에 의해 처리하고 성능을 최적으로 유지해야 사람들이 원칙없는 최적화로 코드를 망치려는 유헉에 빠지지 않는다.
**깨긋한 코드는 한가지를 제대로 한다.**

- 그레디 부치 (객체지향의 대가)
> 깨끗한 코드는 단순하고 직접적인다. 깨긋한 코드는 잘 쓴 문장처럼 읽힌다. 결코 설계자의 의도를 숨기지 않으며 명쾌한 추상화와 단순한 제어문으로 가득하다.

- 마이클 페어즈 ("Working Effectively with Legacy Code")
> 깨긋한 코드는 언제나 누군자 주의 깊게 짰다는 느낌을 준다.

- 론 제프리 ("Extrem Programming Installed")
> 중복 줄이기, 표현력 높이기, 초반부터 간단한 추상화 고려하기

- 워드 커닝엄 (Wiki 창시자)
> 코드가 그 문제를 풀기 위한 언어처럼 보인다면 아름다운 코드라 불러도 되겠다.