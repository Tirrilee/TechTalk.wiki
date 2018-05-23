# Web Hacking

#### CORS - Cross Origin Resource Sharing

- Cors란?

CORS란 Cross Origin Resource Sharing의 줄입말로 Cross-Site HTTP Request를 가능하게 하는 표준 규약이다.
다른 도메인으로부터 리소스가 필요한 경우 사용한다.
기존에는 XMLHttpRequest는 보안상의 이유로 자신과 동일한 도메인으로만 HTTP요청을 보내도록 제한하기 때문에 Cross Domain을 하려면 아래의 과정을 진행해야한다.

```
[똑또기 재용]

CORS는 우리 예전에 여행 앱만들때 잠시 나왔던 용어잖아
같은 컴퓨터에서 두개의 서버를 열었을 때
ionic server = :8100
django server = :8200

주소를 가지는데

자바스크립트로!! 다른 웹페이지에 접근하는 코드를 실행할 때는
실행한 웹페이지와 같은 도메인을 가진 페이지로만 즉, 같은 서버의 페이지에만 접근이 가능하다는 규칙이야

그러다보니 우리는 ionic server 에서 django server 로 접근하려고 했는데 이렇게 접근할 때 typescript 를 써서 api server 에 접근했잖아 (typescript 는 javascript의 변형이라 똑같이 CORS 정책이 적용된거같은데..)
그러니깐 ionic server 의 웹페이지는 typescript를 통한 다른 페이지로의 접근에 있어서는  :8100/아래의 페이지들에만 접근이 가능한데 :8000/api/ 아래의 페이지들로 접근하려 하니깐
막혔던거야


결론적으로 웹해커들은 javascript injection 공격을 통해 자바스크립트를 주입해서 리소스들을 가져오려는 공격시도를 많이하거든

이런이유때문에 CORS정책이 default 정책으로 적용이 되어있는거고
분명히 다른 서버의 페이지에서 javascript를 돌렸는데 그 대상이 우리서버네? 뭐야 왜 이상한데서 내 서버페이지에 접근하려는거지? 가 되버리는거지 그래서 이거는 일단 공격시도로 보겠다는거고 막겠다는 정책인거야
```

관련된 자료를 보려면 옆의 url로 접속하면 된다. [.NET CORS관련 자료](https://docs.microsoft.com/ko-kr/aspnet/web-api/overview/security/enabling-cross-origin-requests-in-web-api)

1. Nuget Package Install

```
Install-Package Microsoft.AspNet.WebApi.Cors
```

2. WebApiConfig.Register에 아래의 코드를 추가해준다.

```cs
config.EnableCors();
```

3. Controller위에 Attribute를 둔다.

```cs
[EnableCors(origins: "http://mywebclient.azurewebsites.net", headers: "*", methods: "*")]
public class TestController : ApiController{}
```

Cross Domain이 모든 API에 접근하려고 하려면 Controller에 각각 작성하지 않고, 아래와 같이 수정하면된다.

WebApiConfig.Register
```cs
var cors = new EnableCorsAttribute("www.example.com", "*", "*");
config.EnableCors(cors);
```

4. Header를 보면 바뀐것을 볼 수 있다.

원래는 아래처럼 Header에 쓰여있다.
```
Origin: http://myclient.azurewebsites.net
```

하지만 CORS를 이용해서 변경된 Header는 아래와 같다.
Allow-Origin이라고 변경되었고 Cross Domain을 할 url을 사용한다.
``* `` (와일드 카드)를 사용하면 전체를 허용하는 것이다.
```
Access-Control-Allow-Origin: http://myclient.azurewebsites.net
```

<br/>

#### Authentication, Authorization 구현

- Authentication

: 시스템 접근 시 등록된 사용자 인지 여부 확인

- Authorization

: 접근 후 인증된 사용자에게 권한 부여
: 권한에 따라 사용할 수 있는 기능이 제한

1. 사용하는 방식은 여러가지 인데 C# 에서 지원해주는 역할 관리 방식을 사용할 수 있다. [roleManager 사용 방법](https://msdn.microsoft.com/ko-kr/library/5k850zwb(v=vs.100).aspx)

2. 혹은 DB에서 관리자를 저장해놓고 불러와서 사용할 수도있다.

+) shouldLockout 이란? ([shouldLockout 참고 자료](https://code.msdn.microsoft.com/ASPNET-MVC-5-Security-And-44cbdb97))

만약 이 flag가 true로 설정되어있다면 몇 번의 로그인을 실패하면 locked out이 된다.

만약 비밀번호가 맞으면  2FA(2단계 인증 솔루션)으로 가게되고 (만약 존재한다면)
실패하면 사용자 레코드의 failed log-ins의 값이 증가한다.

```cs
var signInManager = new SignInManager(userManager, authenticationManager);
var signInStatus = await signInManager.PasswordSignInAsync(username, password, isPersistent, shouldLockout);
```

<br/>

#### Token

일단 Authentication token을 발행하는 방법은 은 크게 2가지가 있다.
바로 Cookie-based와 Token-based 방법이다.
Token-based는 SPA 방식에서 유명세를 타고 있다고 한다.

1. Cookie-based

사용자가 username과 password를 주면 token을 발행한다.  이 쿠키를 Cookie Authentication Middleware가 받게 된다.

2. Token-based

토큰 기반 시스템은 stateless 합니다.

- 유저가 아이디와 비밀번호로 로그인을 합니다
- 서버측에서 해당 계정정보를 검증합니다.
- 계정정보가 정확하다면, 서버측에서 유저에게 signed 토큰을 발급해줍니다.

여기서 signed 의 의미는 해당 토큰이 서버에서 정상적으로 발급된 토큰임을 증명하는 signature 를 지니고 있다는 것입니다

- 클라이언트 측에서 전달받은 토큰을 저장해두고, 서버에 요청을 할 때 마다, 해당 토큰을 함께 서버에 전달합니다.
- 서버는 토큰을 검증하고, 요청에 응답합니다.

+) Bearer Token

JWT : Json WebToken의 약자이며 Authentication Header내에 사용되는 Token Format이다.
이 토큰은 두개의 시스템끼리 안전한 방법으로 통신할 수 있도록 설계하며
JWT를 Bearer Token이라고 부르기도 한다.

1. Header : 토큰 타입과 암호화 방법을 보관
2. Payload : user ingormation 상품 정보 등 정보를 넣을 수 있다.
3. Signatuer : Header, Payload, Secret Key의 조합. Secret key는 서버에 안전하게 보관되어야 한다.

+) Stateless 상태

 Stateless : Client의 이전 상태 기록하지 않음 (웹서버가 사용자의 작업을 기억하고 있지 않음)

 Stateful ; Client의 이전 상태 기록 (사용자의 상태를 서버가 기억하고 있다가 사용)

<br/>

#### ValidateAntiForgeryToken

CSRF에 대한 설명은 [웹사이트 기능 구현 로직 분석](https://github.com/Tirrilee/TechTalk/wiki/WebSite-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84-%EB%A1%9C%EC%A7%81-%EB%B6%84%EC%84%9D)에 나와있다!

일반적으로 CSRF는 GET과 같은 조회성 method에서는 발행하지 않고 POST, PATCH, DELETE와 같은 변경이 가능한 method에서 적용한다.

<br/>

##### Multiple Apps hosted at one Domain

여러개의 app이 한개의 도메인에 묶여있는 경우에 특히 session hijacking, login CSRF 그리고 다른 공격에 취약하다.
비록 다른 이름일지라도 같은 도메인에 묶여 있다면

> 예를 들어 example1.edu.net 과 example2.edu.net

암시적으로 신뢰 관계에 묶여있다.

즉 신뢰관계로 묶인 두 도메인은 잠정적으로 신뢰하지 않는 host를 다른 사용자의 쿠키에 영향을 주게 만들 수 있다.

 <br/>

##### 방어 방법 ([참고](https://github.com/pillarjs/understanding-csrf/pull/10/files?short_path=2c41220))

>  JSON API만 사용

제한된 CORS 환경에서 JavaScript를 통한 AJAX 호출만 사용합니다. 이 방법은 <form>이 JSON 같은 정보를 전송할 수 없다는 점을 이용하여 요청 값을 JSON만 허용하는 방법입니다. 이 방법은 상기한 형태의 폼을 통한 공격 가능성을 제거합니다.


> CORS 비활성화

CSRF 공격을 배제하는 가장 첫 번째 방법은 cross-origin 요청을 비활성화하는 것입니다. 만약 CORS를 허용하려면 사이드 이펙트(부수효과)를 발생시키지 않는 OPTIONS, HEAD, GET 메서드만 허용시켜야 합니다.

불행히도, 위의 메서드를 통한 요청들은 JavaScript를 사용하지 않으므로 모두 차단되지 않습니다. (따라서 CORS를 적용할 수 없습니다)


> GET 메서드가 사이드 이펙트를 일으키지 않게하기

GET 요청이 데이터베이스의 그 어떤 관련된 데이터도 변경할 수 없게 해야 합니다. 이는 주로 초보자들이 많이 하는 실수이며 무려 어플리케이션의 CSRF 공격을 넘어서 수 많은 공격을 가능하게 만듭니다.


> POST 사용 자제

왜냐하면 <form>은 GET과 POST 메서드만 허용하기 때문입니다. 이러한 방식 대신 PUT이나 PATCH, DELETE 같은 메서드를 사용하면 공격자가 사이트를 공격할 수 있는 방법이 크게 줄어듭니다.


> Method Override 사용하지 않기

많은 어플리케이션들이 기본 폼에 PUT 과 PATCH, DELETE 요청을 지원하기 위해 method-override를 사용합니다. 하지만, 이것은, 요청을 완전히 취약점이 없는 취약점으로 변경했습니다.

그러니 어플리케이션에 method-override를 사용하지말고 그냥 AJAX를 쓰는게 낫습니다.


> CSRF 토큰

- 서버가 클라이언트로 토큰을 전송합니다.
- 클라이언트가 폼을 토큰과 함께 제출합니다.
- 토큰이 올바르지 않으면 서버에서 요청을 거부합니다.
- 공격자는 타겟 사이트에서 CSRF 토큰을 얻는 방법을 찾으려 할 것이고 이 때 JavaScript를 쓸 것입니다. 따라서 사이트가 CORS를 지원하지 않는다면(CORS는 Javascript이 아니기 때문에 공격 가능 but Javascript를 사용하면 자동으로 Block) 공격자가 CSRF 토큰을 얻을 수 있는 방법이 없습니다.

+) 반드시 AJAX를 통해 CSRF 토큰에 접근할 수 없도록 하세요! /csrf 같이 바로 토큰을 받아올 수 있는 라우트는 만들지 말고, 특히 그 라우트에 CORS를 지원하지 마세요.


```
[똑또기 재용]

여기서 키포인트는 CSRF 라는 용어랑 CORS 라는 용어인거같애

CSRF 는 <form> 을 제출할 때, ex) button type=submit 을 통해 제출할 때
토큰을 같이 넘기는 걸 말하는 건데
토큰을 자동으로 생성해서 넘기겠지 아마?

근데 여기서 CSRF가 없을 때 어떤 웹해킹이 가능하냐 하면

예를들어, 관리자 페이지에서 어떤 아이템을 삭제하는 기능이 있는데 이 기능을 실행하는 루트를 웹해커가 알아냈다고 가정해봐

그러면 /manager/delete 라는 url에다가 post 내용을 title="삭제대상입니다" 를 post 했을 때 서버에서는 post.title 을 가져와서 이 타이틀을 가진 아이템을 삭제하는 그런거야

그런데 이 메카니즘을 알고있는 웹해커가 관리자 권한이 없는 상태에서 그냥 postman 같은거 사용해서 강제로 post만 날리는거지 저 웹에다가 그러면 권한이 없는데도 삭제가 될 수 있잖아?

물론 여기서 권한이라는걸 체크하기 위해 json token 이나 일반적인 인증방식이 사용되겠지만

CSRF는 꼭 로그인과 같은 인증방식을 통해 부여되는 토큰이아니라

form 이 제출될때마다 무조건 부여가되는 방식으로 동작해
그러니깐 csrf를 생성시키는 코드 밑에 있는 버튼을 꼭 눌러야지만 그 토큰이 생성되는거지
그러니깐 개발자가 정한 버튼을 제외한 방식으로 포스트를 하면 토큰없이 포스트가 날아갈꺼고 서버에서는 토큰이없어! 안되 이렇게 되는거야
```

<br/>

#### Refresh token after authentication

예전에는 hidden에 token을 넣어서 보내곤 했는데, 현재는 프로그램이 실행될때마다 만들어진다.
만약 Cookie에있는 정보를 요청을 보낼때마다 보낸다면,  CSRF가 문제가 될수 있다. 만약 local storage가 사용된다면, CSRF의 공격이 더 어려워 질 수 있는데 매 요청마다 서버에 token을 자동으로 보내지 않기 때문이다. 따라서 local storage에 저장하고 AntiForgeryToken이 필요한 요청에서만 보내는 것이 더 안전하다.

<br/>
