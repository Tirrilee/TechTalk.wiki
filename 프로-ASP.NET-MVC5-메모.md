# ASP.NET 프레임워크

그냥 메모용으로 정리한 거니까 안보셔도 됩니다. 책을 사서 보는 걸 추천드려요!!

## MVC

- 전송 방식
```
GET : 링크 클릭시
POST : &#64;html.begin 시
```
- Data Annotation을 체크하기 위해선 Model Validation을 사용해야한다.

- &#64;Html.ValidationSummary()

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

- Routing

RouteConfig.cs
새로운 Routing을 생성하려면 기존의 Routing보다 우선순위가 더 높아야한다.
높아야한다는 것은 결국 더 앞서서 정의되어있다는 뜻이다.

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
/*예시 1*/
public static IEnumerable<Product> Filter{
  (this IEnumerable<Product> productEnum, Func<Product,bool> selectorParam){}
}

// Fun 생성
Func<Product,bool> categoryFilter = delegate(Product prod){
  return prod.Category == "soccer";
};
Func<Product,bool> categoryFilter = prod => prod.Category == "soccer";

// 삽입 및 실행
products.Filter(categoryFilter);

/*예시 2*/
delegate double MathAction(double num);

MathAction ma2 = delegate(double input) { return input * input; };
double square = ma2(5);

MathAction ma3 = s => s * s * s;
double cube = ma3(4.375);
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


## Razor

-  &#64; model

&#64;model 구문은 Razor 페이지의 상단에 위치하는데 실제로 html에서 사용할 때에는 &#64;Model 으로 사용한다.

넘길때 View(Model 이름) 으로 넘긴다!

- Views 폴더 하위에 존재하는 이름이 밑줄( _ ) 로 시작하는 파일은 사용자에게 반환되지 않으므로 Render 하고자 하는 파일고 그 파일들을 지원하기 위한 파일들을 파일 이름 기준으로 구분해 지을 수 있다.

- Razor Attribute

```html
<div data-discount="&#64;ViewBag.ApplyDiscount" data-express="&#64;ViewBag.ExpressShip" data-supplier="&#64;ViewBag.Supplier"/>
<input type = "checkbox" checked = "&#64;ViewBag.ApplyDiscount"/>
```
data- 로 시작하는 Attrivute를 뜻하는 data Attribute는 사용자 지정 Attribute 이다!!!!

data- 의 기능은 ViewBag의 개체 속성값이 null 인 경우 Razor가 알아서 빈 문자열로 Render 해준다!

checked 같은 Attribute들은 자신의 값 대신 존재 여부 자체를 통해 자신이 포함된 HTML 요소의 구성을 변경
속성 값이 false 이거나 null 인 경우 HTML 요소에서 Attribute 자체를 완전히 제거

- HTML 요소를 담고 있지 않은 일반적인 문자열을 뷰에 삽입해야하는 경우 `` &#64;: text ``

- &#64;model 배열로 넘기기

```html
&#64;model Razor.Models.Product[]

&#64;if (Model.Length > 0){
  &#64;foreach(Razor.Models.Product p in Model){
    <td> &#64;p.Name </td>
  }
}
```

- Razor.Models를 사용하면 불편함 즉 namespace를 지정해 주는 것이 필요! (깔끔~)

``` html
&#64;using Razor.Models
&#64;model Product[]

&#64;if (Model.Length > 0){
  &#64;foreach(Product p in Model){
    <td> &#64;p.Name </td>
  }
}
```

- 가격을 정의할 때

```cs
&#64;p.Price.ToString("c")
```

### MVC 필수 도구

#### DI(Dependency Injection)

- Infrastructure : 다른 폴더에 들어가기 애매한 파일이나 폴더를 넣을 때 사용
- MVC 프레임워크가 필요한 개체를 얻을 때 IDependencyResolver Interface 사용

1. Ninject

- Infrastructure에 NinjectDependencyResolver class를 생성하였다.
(EssentialTools.Infrastructure는 임의로 지정한 namespace 이름이다.)
  아래는 NinjectWebCommon Class이다
  ```cs
  private static void RegisterServices (IKernel kernel) {
    System.Web.Mvc.DependencyResolver.SetResolver(new EssentialTools.Infrastructure.NinjectDependencyResolver(kernel));
  }
  ```
  WebCommon RegisterServices 함수에 System.Web.Mvc.DependencyResolver 클래스에 정의되어있는 정적 SetResolver 메서드를 사용하여 이 해결자를 프레임워크에 등록한다.
   Ninject와 MVC 프레임워크의 연결을 만드는 것이다.

-  생성자 주입 (Contructure Injection) 과정
```
- MVC 프레임워크가 요청을 수산한 다음 HomController를 대상으로 하고 있다는 것을 알아낸다
- GetService 메서드의 Type 매개별수에 HomeController 클래스를 지정해서 사용자 지정 의존성 해결자 클래스에게 새로운 HtomeController 클래스의 인스턴스 생성을 요청
- 사용자 지정 의존성 해결자 클래스에게 Ninject Kernel의 TryGet Method에 Type 매개 변수 개체를 전달해서 Ninject 에 새로운 HomeController 클래스의 생성 요청
- Ninject는 HomeController에 자신이 정보를 가지고 있는 IValueCalculator Interface에 대한 의존성을 선언하고 있다는 것을 알아낸다
- Ninject는 LinqValueCalculator 클래스의 인스턴스를 생성하고 이를 이용해서 HomeController 클래스에 새로운 인스턴스를 생성
- Ninject는 인스턴스를 사용자 지정 의존성 해결자에게 전달해주고 이를 다시 MVC 프레임워크에 반환해준다
```
- Binding과 함께 Parameter를 넘기는 방법

   Property 설정
   ```cs
   kernel.Bind<IDiscountHelper>().To<DefaultDiscountHelper>().WithPropertyValue("DiscountSize",50M);
   ```

   Constructor 설정
   ```cs
   kernel.Bind<IDiscountHelper>().To<DefaultDiscountHelper>().WithConstructorArgument("DiscountSize",50M);
   ```

   "" 안에 있는 이름은 Property 이름이거나 생성자의 Parameter 이름이다.

- 조건적 바인딩 사용하기

   만약 같은 Interface가 2개 이상의 Class로 Binding 되어있다면 조건 Binding Method를 이용하여 선택할 수 있다.

- 개체 범위 설정하기

   Ninject가 생성해주는 개체들의 생명주기를 응용프로그램의 상황에 맞게 조정할 수 있도록 지원해주는 기능
   만약 단일 인스턴스를 응용 프로그램 전체에서 공유하고 싶을 수도 있고, 또는 플랫폼이 수신한 각 HTTP 요청마 새로운 인스턴스를 생성하고 싶은 경우도 있을 수 있다.

- 범위 설정 방법

```
InRequestScope()
 : 요청마다 오직 하나의 클래스 인스턴스만 생성, 결과적으로 각 요청은 자신만의 개별적인 객체를 얻음

InTransientScopte()
: 범위를 지정하지 않는 상태와 동일하며 의존성을 해결할 때마다 매번 새로운 개체를 생성

InSingletonScope()
: 응용 프로그램 전체에 공유되는 단일 인스턴스

InThreadScope()
: 단일 인스턴스를 생성해서 단일 스레드에서 요청된 모든 개체들의 의존성을 해결
```

사용 예제
```cs
kernel.Bind<IValueCalculator>().To<LinqValueCalculator>().InRequestScope();
```

2. Unity

#### 단위 테스트 프레임워크

#### Mocking 도구

Moq Library를 사용해야한다.

- 독립적으로 동작할 수 없는 개체들을 테스트해야하는 경우 관심있는 클래스나 메서드에서만 테스트를 집중할 수 있어야한다.
Mock 개체를 사용하면 관심있는 기능을 검사하는 일에만 집중할 수 있다.

- 유료버전에 Fakes라는 기능이 있는데 이보다 Moq Package를 NuGet에서 Download 받는 것이 좋다.

- 코드 전부를 작성한게 아닌, 일부만 작성

```cs
/* 예시 1*/

// Arrange (시나리오 작성)
Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total=>total);
var target = new LinqValueCalculator(mock.Object);

// Act (작업 시도)
var result = target.ValueProducts(products);

// Assert (결과 검증)
Assert.AreEqual(products.Sum(e=>e.Price),result);

/* 예시 2*/
// 만약 Mocking을 하고 싶은데 DI를 사용했다고 한다면
// Ninject Resolver Class로 가서 아래의 로직을 작성한다
// 그렇다면 어떤 코드의 변화도 없이 Mocking을 실행할 수 있다.
Mock<IproductRepository> mock = new Mock<IproductRepository>();
mock.Setup(m => m.Products).Returns(new List<Product>{
  new Product {Name = "name1", Price = 100},
  new Product {Name = "name2", Price = 200}
  });

kernel.Bind<IproductRepository>().ToConstant(mock.Object);
```

- 먼저 Setup 메서드를 호출해서 Mock 개체에 메서드를 추가한다.
Moq 기본적으로 LINQ와 람다식을 이용해서 동작한다.
Setup을 호출하면 Moq은 구현을 요청한 인터페이스에 접근할 수 있도록 해당 인터페이스를 전달한다.
전달된 인터페이스를 이용해서 람다 식으로 구성하고자 하는 메서드를 선택할 수 있다.

- It 클래스를 사용해서 관심을 갖고 있는 매개변수 값들을 Moq에 알려줘야한다.
Mock으로 구성한 메서드를 호출했을 때 Moq이 반환할 결과를 지정할 수 있다.
현재 Setup에서 결과값을 가공하지 않는 통과 메서드(Pass-Through)를 정의하고 있다.

- mock.Object는 개체의 Object 속성 값을 읽어서 Mock 개체를 사용하는 것이다.

- Moq은 정의된 순서의 역순으로 동작들을 평가하기 때문에 가장 마지막으로 호출된 Setup 메서드를 첫번재로 고려한다.
따라서 Moq을 작성할 때에는 가장 일반적인 동작들은 먼저 작성하고 제한적인 동작들은 나중에 작성한다.

- Mocking 예외 던지기

```cs
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v=>v==0))).Throws<System.ArgumentOutOfRangeException>();
```

- 특정 범위의 값들을 위한 Mocking

```cs
mock.Setup(m => m.ApplyDiscount(It.IsInRange<decimal>(10,100,Range.Inclusive))).Returns<decimal>(total=>total-5);
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v>=10 && v<=100)));
```

** 잘 만들어진 단위 테스트는 간결하고 한가지 문제에만 집중해야한다

### MVC5 정리

- App_Data

 : SQL Server Express, SQLite 및 기타 파일 기반 저장소를 사용할 경우 XML파일이나 데이터베이스 같은 내부 데이터를 저장하는 위치
IIS는 이 폴더의 내용을 외부로 서비스 하지 않는다

- Views/Web.config

 : 응용프로그램을 위한 구성파일이 아니고 View가 동작하는데 필요한 구성과 IIS에 의해서 뷰 파일 자체가 서비스 되지 않도록 제한하는데 필요한 구성 그리고 기본적으로 뷰에 임포트하는 네임스페이스에 대한 정보가 포함되어있다.

- Global.asax

 : 전역 ASP.NET 응용프로그램 클래스 , 코드 숨김 (code-behind) 클래스에는 라우팅 구성 정보가 등록되며, 응용프로그램이 초기화되거나 종료될 때 또는 처리되지 않은 예외가 발생했을 때 실행될 코드가 설정된다.

- Web.config

 : 응용 프로그램 구성을 위한 파일이다.

+) Convention over Configuration(CoC) : 컨트롤러와 뷰의 관계를 명시적으로 구성할 필요가 없이 명명규칙에 따라 파일의 이름을 지정하기만 하면 된다.

- Debugger Mode

Web.config에 가면
```
<system.web>
    <compilation debug="true".../>
```
에서 정의해 놓는다. 이는 배포시에 무조건 False로 변경해줘야하는데, 프로젝트 구성을 Release 모드로 변경하면 자동으로 변경된다.

### URL Routing

- Route Config 파일을 작성할 때 주의해야할점

위에서부터 우선순위를 두고 적용해 나간다.
따라서 제약조건이 작은 것부터 위에 둬야 적용할 수 있다.

- URL Test시 주의해야할점 : URL은 반드니 (~) 틸트 문자로 시작해야한다.

- 가변적인 Routing을 지정하고 싶을 땐 앞에 에스터리스트(  `` * ``  )를 붙여야한다. : {controller}/{action}/{ `` *  `` catchAll}

ex) /Customer/List/Delete/Perm
Controller : Customer
Action : List  
catchAll : Delete/Perm

-  Routing Option

ex)
```cs
Route myRoute
= routes.MapRoute("AddControllerRoute","Home/{action}/{id}/{*catchAll}",

// 기본값 설정이 먼저 실행된다.
new {controller= "Home", action="index", id = UrlParameter.Optional },

// H로 시작하는 Controller만 실행 | 정규식을 이용해서 지정할 수 있다.
new {controller = "^H.*", action="^Index$|^About$",

// Get 형식만 받을 수 있음
httpMethod = new HttpMethodConstraint("GET"),
// httpMethod = new HttpMethodConstraint("GET", "POST")

// 받은 값 제약조건

// 한 개만 적용
id = new RangeRouteConstraint(10,20),

// 여러개 적용
id = new CompoundRouteConstraint(new IRouteConstraint[] {
  new AlphaRouteConstraint(),
  new MinLengthRouteConstraint(6)
  })
},

// Chrome에서만 접근 가능
new {customConstraint = new UserAgentConstraint("Chrome") },

// 아래의 namespace부터 찾은 이후 찾지 못하면 전체를 둘러본다 (Route를 먼저 찾는 우선순위를 준다)
new[] {"URLsAndRoutes.AdditionalControllers"});

// Route의 속성을 변화시키고 싶을 때 (현재는 다른 namespace에 대한 검색을 비활성화 시킴)
myRoute.DataTokens["UseNamespaceFallback"] = false;
```

- Route Attribute 제약 조건

```cs
// id는 int 형식일 때만
[Route("Users/Add/{user}/{id:int}")]

[Route("Users/Add/{user}/{password:alpha:length(6)}")]

// RoutePrefix가 적용되지 않음
[Route("~/Test")]
```

### 고급 라우팅 기능

```html
<a href ="/Home/CustomVariable"> URL </a>
```
위와 같은 형식으로 지정하면 매우 귀찮고 불편하다

```cs
&#64;Html.ActionLink("This is an outgoing URL","CustomVariable");
&#64;Html.ActionLink("This is an outgoing URL","CustomVariable",new{ id = "Hello" });
&#64;Html.ActionLink("This is an outgoing URL","Index","Home");
```
위와 같이 실행될 Action Method 이름을 Mapping하면 URL이 변경되더라도 일일이 변경해 줄 필요가 없다

<br/>

```cs
&#64;Html.ActionLink("This si an outgoing URL","Index","Home",null, new{
  id = "myAnchorID",
  &#64;class = "myCssClass"
  })
```
위의 것을 a 태그로 바꾸면

```html
<a class="myCssClass" href="/" id="myAnchorId"/>
```

<br/>

```cs
&#64;Html.ActionLink("This is an outgoing URL","Index","Home",
"https","myserver.mydomain.com","myFragmentName",
new {id="MyId"},
new {id="myAnchorID",&#64;class="myCssClass"})
```
위의 것을 a 태그로 바꾸면
```html
<a class="myCssClass" href="https://myserver.mydomain.com/Home/Index/MyId#myFragmentName" id="myAnchorID" class="myCssClass"/>
```

<br/>

ActionLink 이외에도 URL을 만들어주는 것이 있음 (a태그 없이 URL만 생성)
```cs
&#64;Url.Action("Index","Home", new {id = "MyId"})
```
```html
/Home/Index/MyId
```

<br/>

RedirectToRoute를 지정

```cs
return RedirectToRoute(new {controller="Home",action="Index",id="MyId"});
```

<br/>

Route 이름 지정 후 사용하기
```cs
// RouteConfig 파일에서 정의 혹은 Attribute로 정의해도 괜찮음
route.MapRoute("MyOtherRoute","App/{action}",new {controller="Home"})

// <a Length="8" href="/App/Index?Length=5">Click me </a>
&#64;Html.RouteLink("Click me","MyOtherRoute","Index","Customer");
```

<br/>

#### Segment 재사용

```cs
routes.MapRoute("MyRoute","{controller}/{action}/{color}/{page}");
```
라는 단일 라우트가 있고
사용자가 ``/Catalog/List/Purple/123`` 이라...</decimal></decimal></decimal></decimal></IproductRepository></Product></IproductRepository></IproductRepository></decimal></decimal></IDiscountHelper></IDiscountHelper></LinqValueCalculator></IValueCalculator></DefaultDiscountHelper></IDiscountHelper></DefaultDiscountHelper></IDiscountHelper></HttpResponseMessage></Product></Product></T>