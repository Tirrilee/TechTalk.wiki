# ASP.NET 프레임워크

그냥 메모용으로 정리한 거니까 안보셔도 됩니다. 책을 사서 보는 걸 추천드려요!!

## MVC

- 전송 방식
```
GET : 링크 클릭시
POST : @html.begin 시
```
- Data Annotation을 체크하기 위해선 Model Validation을 사용해야한다.

- @Html.ValidationSummary()

 : 제출한 폼이 받아들여지지 않는 이유를 알려주는 정보 (Validation Error를 나타내줌)
ValidationSummary가 있으면 폼이 다시 돌아오더라도 데이터는 유지된다.

- 유효성 검사 오류가 발생하면 Helper Method가 input 요소에 input-validation-error라는 이름의 CSS 클래스를 추가한다.
```html
<input class="input-validation-error" type="text" name="Name"/>
```
- MVC Architecture 각 부분들은 경계가 명확하고 자기 충족적이므로 이를 관심사의 분리라고 한다 (Separation of Concerns)
이렇게 각각을 분리하면 유지 보수가 쉬워진다.

- View Model : 물리적인 데이터 / Domain Mode : 실제로 구현

- TDD(Test Driven Development) 개발
1. Unit Testing : 개별적인 클래스들의 동작을 응요프로그램의 다른 부분과 독립적으로 정의하고 검정
2. Integration Testing : 전체 웹 응용 프로그램을 구성하는 다수의 구성요소들이 더불어 수행하는 동작들을 정의하고 검증
3. Regression Testing : 오래된 기능에서 발생할 수 있는 새로운 버그를 감지하는 기능

보통 배포시 버그의 원인이 될 가능성이 높다고 판단되는 특성이나 기능에 대한 단위 테스트 작성에 사용

테스트를 수행하는 방법에 관련되서는 그 사람의 선택이지만 무조건 테스트는 진행해야 한다 (당연)

- Unit Test
1. Arrange : 테스트에 대한 조건들을 설정
2. Act : 테스트를 수행
3. Asset : 반환된 결과가 요구 사항을 만족하는지 검증

+) DI를 사용하면 단위테스트에 큰도움이 된다. Repository의 가상 구현 을 생성한 다음 이를 컨트롤러에 주입해서 구체적인 시나리오르르 만들 수 있다.

- 실패 > 성공 > 리펙터 (Red - Green - Refactor) 작업 방식
1. 응용프로그램에 추가할 새로운 기능이나 메서드 결정
2. 새로운 기능의 동작을 검증할 테스트부터 먼저 작성하고 작성이 완료되면
3. 테스트를 수행해서 빨간불을 얻는다 (일부러)
4. 새로운 기능을 구현하기 위한 코드를 작성한다
5. 녹색 불을 얻을 때까지 테스트 수행과 수정을 반복한다.
6. 필요한 경우 코드를 래팩터한다.
7. 테스트를 수행해서 변경사항이 여러분이 추가한 기능의 동작에 영향을 주지 않았는지 확

- TDD가 권장되는 이유는 프로그래머가 코딩을 시작하기 전에 변경이나 개선 작업이 어떻게 동작하게 될지에 관해서 많은 생각을 하게 만듬
계획상의 명확한 최종 목표와 그 목표를 달성했는지 여부를 언제든지 확인 가능
테스트를 먼저 작성함으로써 코드 작성에 사용되는 기술로 인한 선입견이 생기기 전에 어떻게 완벽한 구현을 할 수 있을 지를 먼저 생각하게 해준다.

- 통합 테스트 - UI 자동화 (UI Automation)
버튼 눌림, 링크 이동, 폼 제출과 같이 사용자가 수행할 수 있는 동작들을 재현해서 응용프로그램의 전체 기술 계층을 테스트 할 수 있도록 함

Selenum RC / WatiN

## C#

### yield
IEnumerable<T> 형식에 대한 확장 메서드에서 yield 키워드를 이용해서 원본 데이터의 항목들에 특정 선택 기준을 적용한 다음 선별된 결과물들의 모음을 다시 IEnumerable로 반환할 수 있다.

```cs
// static으로 정의된 FilterByCategory
foreach(Product prod in productEnum)
{
  if(prod.Category == categoryParam){
    yield return prod;
  }
}

foreach(Product prod in products.FilterByCategory("Soccer"))
```

### Delegate

```cs
// 정의
public static IEnumerable<Product> Filter{
  this IEnumerable<Product> productEnum, Func<Product,bool> selectorParam){}
}

// Fun 생성
Func<Product,bool> categoryFilter = delegate(Product prod){
  return prod.Category == "soccer";
};
Func<Product,bool> categoryFilter = prod => prod.Category == "soccer";

// 삽입 및 실행
products.Filter(categoryFilter);
```

- var : 자동 형식 추론

- LINQ : 클래스에 존재하는 데이터를 질의하기 위함 (찾아보세요-거의 사용할 일 없음 (나는))
LINQ 의 확장 메서드
1.  마침표 표기법(Dot Notation)
2. 지연되는 LINQ 확장 메서드 : 가장 최신의 값을 가져와서 수행할 수 있음

### 비동기 메서드

```cs
return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => { return antecedent.Result.Content.Headers.ContentLength; });
```

httpTask가 실행되는 동안 다른 동작을 실행 가능
Task는 Background 작업이 만들어내는 결과에 기반한 강력한 형식

- 백그라운드 작업이 완료됬을 때 수행할 작업을 지정 -> Continuation

위의 예제를 보면 return이 두번 사용되고 있는 것을 확인할 수 있음

ContentLength는 nullable long 충족적이므로
GetPageLength() 함수를 만들려면 Task<long?> GetPageLength()로 만들어야한다.

- Async, Await 키워드 사용하기

```cs
public async static Task<long?> GetPageLenth(){
  HttpClient client = new HttpClient();
  var httpMessage = await client.GetAsync("url");

  // HTTP 요청이 완료되기를 기다리는 동안
  // 여기에서 다른 작업들을 처리할 수 있다.
  return httpMessage.Content.Headers.ContentLenth;
}
```

async : 비동기 Method

await : async 메서드가 반환해주는 Task의 결과를 대기하는 한편 계속해서 메서드 내의 나머지 구문들을 실행하도록함

** await를 사용하면 async를 사용해야함!
