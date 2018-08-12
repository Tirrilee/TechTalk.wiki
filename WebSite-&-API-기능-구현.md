# API 개발 시 구현해야 할 공통적인 기능

<br/>

## 기능

1. IP filter
2. Domain filter
3. ModelValidation & ModelValidation Filter
4. Define Error Code, Error Message
5. Define Response Format
6. Development Environment Configuration 
(서버 환경 설정 관련한 건 모두 여기서만 수정해야함 즉 정의는 이 파일 하나로 끝)
7. API Address Define
8. Jwt Authorization, Authentication Filter
9. 404 Page Custom (If UnAuthenticate, UnAuthorize are requested, we have to direct to Custom 404 Error Page or Login Page);
10. Mysql Connection Error 시 Exception 처리
11. **Error Exception 처리**

<br/><hr/><br/>

# Swagger

Swagger는 API구현 시 더 편리하게 API정보를 넘겨주기 위해 사용하는 프로젝트이다.

<br/>

## 1. Swagger Download

``Install NuGet > Swashbuckle``  Download

<br/>

## 2. Swagger 기능 구현

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Swagger%20Example.png"/>

<br/>

### 1) Creater Description

``SwaggerConfig.cs`` 에서 EnableSwagger 부분을 수정해야한다.


```cs
c.SingleApiVersion("버전명", "프로젝트 이름")
                         .Description("프로젝트 설명")
                         .TermsOfService("")
                         .Contact(cc => cc.Name("개발자 이름")
                                          .Url("자신을 소개할 수 있는 다른 URL")
                                          .Email("이메일"))
                         .License(lc => lc.Name("라이센스 이름")
                                          .Url("라이센스를 가지고 있는 개인/회사 URL"));
```

<br/>

### 2) api Description

Swagger에 들어가면 나오는 메인 리스트에서 API옆에 있는 설명을 설정하려면 각 Controller에 아래의 코드를 추가해야한다.

```cs
/// <summary>
/// 메인 페이지
/// </summary>
/// <returns></returns>
[Route("main")]
[ResponseType(typeof(BasicResFormat<RES_MAIN_PAGE>))]
public IHttpActionResult PostMainPage(REQ_MAIN_PAGE objReqParam)
```

위의 xml 주석인 <summary>를 읽고 API Description을 자동으로 달아준다.

하지만 부가적인 설정을 진행해줘야 xml 주석을 읽을 수 있다.

<br/>

#### - xml 설정

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/API%20Configuration.PNG"/>

<br/>

`` 프로젝트 오른쪽 클릭 > Properties`` 에 들어가면 새로운 창이 뜬다.

그곳에서  ``Build`` 탭으로 들어가면

맨 아래부분에 ``XML documentation file`` 이 존재한다.

이 부분을 활성화 시켜주면 ``XML documentation file`` 을 읽을 수 있다.

<br/>

#### - SwaggerConfig.cs 수정

SwaggerConfig에 보면 주석처리된 아래의 함수가 있을 것이다.

함수를 아래와 같이 수정해주어 Swagger가 xml형식도 읽을 수 있게 만들어준다.

```cs
c.IncludeXmlComments(string.Format(@"{0}\bin\프로젝트 이름.xml", System.AppDomain.CurrentDomain.BaseDirectory));
```

<br/>

### 3) Response Class

응답값 설명 구현하려면 Controller위에 Attribute를 추가해야한다.

```cs
[ResponseType(typeof(BasicResFormat<RES_MAIN_PAGE>))]
public IHttpActionResult PostMainPage(REQ_MAIN_PAGE objReqParam) 
```

위와같이 ``ResponseType`` 를 추가하면 해당 Response에 대한 설명이 추가된다.

<br/>

### 4) Model Class

각각의 Table Column에 대한 설명을 추가하려면 추가적인 개발이 필요하다.

만약 Swagger가 있는 곳과 Model이 있는 곳의 위치가 같으면 하지 않아도 되는 개발이지만 만약 같지 않다면 ``SwaggerSchemaFilter`` 라는 Filter를 개발해서 Model의 Column위에 붙여줘야한다.


#### - SwaggerSchemaFilter.cs [SwaggerSchemaFilter](https://github.com/Tirrilee/DoungJi-ASP.NET-Ver1.0/blob/master/DoungJi.API/Infrastructure/SwaggerSchemaFilter.cs)

swagger에 설명을 더해주는 filter를 개발해야한다. 

관련 코드에 대해서는 다 공부가 필요하다ㅜㅜ (열심히 하겠습니다...)

#### - SwaggerConfig 수정

SchemaFilter를 추가하기 위해 c.SchemaFilter 부분의 주석을 풀고 위에서 개발한 SwaggerSchemaFilter를 추가해줘야한다.

```cs
c.SchemaFilter<SwaggerSchemaFilter>();
```

#### - Swagger Colunm Filter

Swagger에 설명을 추가하고 싶은 Column위에 아래와 같은 Attribute를 추가한다.

```cs
[SwaggerSchema(Description = "아이디")]
public int id { get; set; }
```

<br/><hr/><br/>

# Slack Message

<br/>

Slack Message를 사용하기 위해 Slack Class를 생성하였다.

Slack Message Code는 아래와 같다.

```cs
public class Slack
{
    public static void SendSlackMessage(string _url, string _errMsg)
    {
        string SlackAPIUrl      = string.Empty; // Slack API Host
        string SlackAPIKey      = string.Empty; // Slack API Key (Key 발급 방법은 구글을 검색하면 알 수 있다.)
        string SlackChannel     = string.Empty; // Slack Channel (생성한 Channel 이름 > 꼭 #을 앞에 붙여줘야한다.)
        string param            = string.Empty;
        string errMsg           = string.Empty;

        try
        {
            var task = Task.Run(() =>
            {
                SlackAPIUrl     = Config.SlackAPIUrl;
                SlackAPIKey     = Config.SlackAPIKey;
                SlackChannel    = Config.SlackChannel;
                errMsg          = string.Format("[{0}] {1}", _url, _errMsg);

                param           = string.Format("token={0}&channel={1}&text={2}&pretty={3}", SlackAPIKey, HttpUtility.UrlEncode(SlackChannel), HttpUtility.UrlEncode(errMsg), "1");

                var restClient  = new RestClient(SlackAPIUrl);
                var request     = new RestRequest("api/chat.postMessage?" + param, Method.POST);

                IRestResponse objRestResponse   = restClient.Execute(request);
                var content                     = objRestResponse.Content;
            });
        }
        catch
        {
            // Nothing to do
        }
    }
}
```

위의 코드를 구현하려면 한가지 라이브러리가 필요하다.

``Nuget package Download > RestSharp`` 를 다운로드 받으면 RestClient, RestRequest 등을 사용할 수 있다.

<br/><hr/><br/>

# Log

<br/>

로그를 구현현하는데 필요한 패키지를 log4net이다.

``NuGet Package > log4net`` 을 download한다.

log4net을 사용하려면 많은 작업이 필요하다.

<br/>

### - [Log Configuration File](https://github.com/Tirrilee/DoungJi-ASP.NET-Ver1.0/blob/master/DoungJi.API.Common/Configuration/Configuration.cs)

Log file에 관련된 모든 Configuration 정의

### - [ILogHandle](https://github.com/Tirrilee/DoungJi-ASP.NET-Ver1.0/blob/master/DoungJi.API.Domain/Contracts/Log/ILogHandle.cs)

Log를 Unity를 이용하여, Dependency Injection으로 사용하기 위해서 개발한다.

### - [Log](https://github.com/Tirrilee/DoungJi-ASP.NET-Ver1.0/blob/master/DoungJi.API.Domain/Implementations/Log/Log.cs)

Log 설정을 진행하고, Log를 쓰는 기능을 구현

### - [LogHandle](https://github.com/Tirrilee/DoungJi-ASP.NET-Ver1.0/blob/master/DoungJi.API.Domain/Implementations/Log/LogHandle.cs)

Log파일에서 생성한 함수를 가져옴 > Log를 실질적으로 쓰고 Error Catch를 해주는 곳