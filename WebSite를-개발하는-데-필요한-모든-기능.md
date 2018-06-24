# WebSite를 개발하는 데 필요한 모든 기능

### Install package

1. DB 연동
  - Sql Connection : MSSQL 연동
  - Mysql.data : Mysql 연동

2. Dependency Injection
  - Ninject
    - MVC :
    - API :
  - Unity
    - MVC : Unity MVC, Unity
    - API : Unity WebApi, Unity

<br/>

## BackEnd

공통적으로 필요한 기능들과 자세하게 구현되어있는 것들은 그것들에 대한 설명을 적어놓았습니다.

<br/>

### Unity

- Interceptor
- Register Type

<br/>

### BaseController

BaseController에서는 Authorize, Log, Exception Handler를 구현합니다.
BascController를 상속 받으면 BaseController를 자식 Class가 실행되기 전에 실행되면서 아래의 Filter를 실행시킵니다.
Filter Attribute를 사용할 때에는 Attribute의 정확한 종류를 알아야합니다.

<br/>

#### Authorize Filter

##### OnAuthorization

1. Ajax요청과 Page 요청은 Error Page가 다르기 때문에 에러를 다르게 설정

- Ajax 요청 오류 : 인증 실패 상태값 설정
- Page 요청 오류 : 오류 페이지로 Redirect

> 오류가 나면

1. 오류가 나면 세션 삭제

 - 세션 삭제 : Database에서 저장한 Session 정보 삭제, 정보 삭제 시 이유 저장
 - Cookie 만료 : (예) Expire date를 하루 전으로 돌림
 - 현재 Session 삭제 : Client 측의 Session

2. 1번과 2번 과정 오류 시 Log저장

##### AuthorizeCore

> 정상 실행 시

1. Cookie에 저장된 Session 정보를 조회 (Cookie에는 암호화가 되어 있음)
2. Session Key 값 복호화
3. Session 정보가 현재 Database에 있는 정보와 일치하는지 확인
4. Menu 조회 (권한에 따라 접근하는 메뉴가 달라짐)
5. 관리자 정보 생성
6. 기존의 Session 정보 삭제 & 새로운 로그인 정보 Session 저장

> 오류가 나면

1. 정상 실행 과정 오류시 Log 저장
2. 중간에 오류가 날 경우 string에서 이유를 저장

##### ExecuteResult

로그인 페이지로 영구 Redirection 수행

1. Session에서 정보를 가져오지 못하면 Login페이지
2. 가져온다면 Main Page로 가져옴

#### Logging Filter

##### OnActionExecuted

Action Log를 처리하는 기능

1. 관리자 Session 정보 조회
  - Session 정보가 Null이면 오류 return
2.  요청 데이터 가져오기 : Get인지 Post인지 확인
3. 요청 데이터가 존재할 경우 Log에 저장할 정보 생성
4. 관리자 로그 등록
(계정 아이디, 계정 ip, 메뉴 경로, 함수 이름,  로그 암호화)

#### ExceptionHandle Filter

##### OnException

1. 어느 Controller와 Method에서 가져왔는지 분석
  - Ajax 요청일 경우 오류 Json Return
  - Page 요청일 경우 오류 Page Return (Status Code를 정확히 넣고)
2. 상세 오류의 경우 Log에 저장하고 Mail로 전송

위의 Filter를 모두 수행한 다음에는 BaseController로 들어옵니다.

1. AntiClickJackCss, AntiClickJackScript를 가져옴
(누를 것들 혹은 누르지 않을 것들을 미리 정의 )

##### OnActionExecuting

Action 처리 전 실행부

1. 인증 필터를 거쳐 사용자 정보가 Session에 저장되어 있는 경우 해당 정보를 Contoller 또는 View에서 사용할 수 있도록 설정
   - Session 정보 가져옴
   - Ajax가 아니면 Page에서 Menu도 설정해줘야하기 때문에 Menu 재설정

##### OnActionExecuted

Action 처리 후 실행부

<br/>

### LoginController

##### Index

1. 이미 로그인이 된 경우 Main으로 Redirect : Session이 Null이 아닐때

##### RequestLogin

1. 이용자 정보 조회 : DB에서 정보를 얻고 정보가 맞는지 확인
2. Cookie 생성
  - Value : SessionKey 값을 암호화
  - Expires : 30일 뒤
  - Path : 경로 (선택)

  <br/>

### AntiCSRF Filter Attribute

1. Token 가져오기
  - ClientToken 가져오기 (Header)
  - ServerToken 가져오기 (Cookie)
2. Token 값 null인지 확인
  - null이라면 log 찍기
  - Ajax와 Page 요청은 다름
3. AntiForgery라는 static class를 이용하여 (기존에 존재) Validate 확인

<br/>

### ModelVaerification

1. ModelState 값 가져오기
2. ModelState가 IsValid 값인지 확인
  - Ajax와 Page 다르게 오류 처리

  <br/>

### 다른 기능 정리

- Config File

 : 실행파일로 넣음 (사람들이 까볼 수 없게)

 Google API Key와 같은 보안이 필요한 곳에 사용

- Error Page View

; 404 Error, Internal Error 등을 표시해주는 페이지

- Encryption, Decryption

: 암호화, 복호화를 해주는 함수

- Constants
  - Error Code & Message 정의
  - Cookie, Session Information
  - URL 정의 (Default Page URL 정의 & Page URL, AJAX URL 다르게 정의)
  - Success Code는 0000 (Is Success Code 함수)
  - 정규식 정의

- Enum
  - 사용자 타입별로
  - 메뉴 별로
  - 사용자 권한 별로
  - Date Type ("yyyyMM","yyyyMMdd" 등)
- Util
  - 공통 함수 정의 (기본적인 함수 ex)Convert, Byte 등)

- ModelVerification ([Model Validation](https://docs.microsoft.com/ko-kr/aspnet/core/mvc/models/validation?view=aspnetcore-2.0))

- Ajax 공통 파일

<br/>

## Database

#### Account
- Account Id
- ID
- Password : 암호화
- SecurityCode
- LastLoginDate
- LastLogin Ip
- PWD Update date
- UserFlag
- Register Date
- Update Date

#### Admin
- AdminNo
- Account No
- GradeNo
- Name
- PhoneNo
- Email
- UserFlag- RegisterDate
- UpdateDate

#### LoginSession
- SessionKey
- AccountNo
- IP Address
- Login date
- Access date

#### LoginFailHistory
- SequenceNo
- TryDate
- AccountNo
- ID
- TryCount
- IPAddress
- ErrorCode
- ErrorMessage
- RegisterDate

#### SiteMenuAccessLog
- SequenceNo
- MenuNo
- SiteTypeCode
- MenuPath
- MethodName
- LogDesc
- LogYMD
- LogHash
- RegisterDate

#### Site Menu
- MenuNo
- MenuGroupNo
- MenuName
- MenuDesc
- MenuSortNo
- MenuPath
- MenuSegment
- UserFlag
- RegisterDate
- UpdateDate

<br/>

## FrontEnd

<br/>

#### ``C#``

- BundleConfig

<br/>

#### JavaScript

- ready : 페이지 로딩 때 실행되는 함수

<br/>

#### JQuery

- Ajax : Ajax 공통 함수 정의
- Modal
- Config : Server Information

<br/>

#### Render

- Styles.Render : css 파일 Rendering
- Scripts.Render : js 파일 Rendering
- Javascript는 정의되어있으면 가져오기
```cs
@if (IsSectionDefined("CustomJavascript"))
{
   @RenderSection("CustomJavascript");
}
```
- `` @Html.AntiForgeryToken()`` 를 넣어 CSRF 방지


<br/>

#### 필수

- Clean Code를 위해 Naming 정책
- 주석 (Copyright)
- summary
- 공통적인 기능을 가진 것은 최소화
- 공통적으로 쓰이는 부분은 묶어서
- 기능을 최소한으로 쪼개서
- sudo code를 짰을 때 그 sudo code처럼 실행되도록
- Interface는 구현할 때 확장성을 생각하고 구현해야한다.
- 주석을 달지 않아도 될만큼의 Naming
