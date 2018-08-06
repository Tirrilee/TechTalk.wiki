# JWT Token에 대한 이해와 구현

- [JWT에 관련된 정보](https://github.com/appkr/jwt-scratchpad)

## Stateful

클라이언트에게서 요청을 받을 때마다 클라이언트 상태를 계속 유지하고 이 정보를 서비스 제공에 이용합니다. 예를 들면 session을 유지하는 web server가 있다고 가정합니다. user가 login을 하면 session에 login을 했다고 저장해두고 서비스를 제공할 때 그 데이터를 사용합니다. session은 서버의 컴퓨터 메모리에 담을 때도 있고 데이터 베이스에 담을 수도 있습니다.

**단점**

1. user가 늘어나면 session이 많이 생성되고 server의 램이 과부화되어, Database에 넣는다 해도 데이터베이스 성능에 무리를 줄 수 있습니다. (cache Server를 생성하기도 하기도 합니다.)
2. 서버 확장이 어려워집니다. 여기서 서버 확장이란 더 많은 트래픽을 감당하기 위해 여러 프로세스를 돌리거나 서버 컴퓨터를 추가하는 것을 의미합니다. 세션을 이용하면 이러한 과정이 매우 복잡해집니다.
(왜냐하면 세션은 하나의 특정 서버에 있습니다. 만약 세션을 생성했으면, 사용자는 세션을 생성한 서버로만 접속을 하게 만들어야합니다.)
3. CORS(Cross Origin Resource Sharing) :`
쿠키를 여러 도메인에서 관리하는 것은 번거로움

<br/>

## Stateless

이 방법은 반대로 상태를 유지하지 않습니다. 상태 정보를 저장하지 않으면 서버는 클라이언트에서 들어오는 요청만으로 작업을 처리합니다. 이렇게 상태가 없는 경우 클라이언트와 서버의 연결고리가 없기 때문에 서버의 확장성이 높아집니다.

1. 보안 : 쿠키를 사용함으로 발생하는 취약점이 사라짐
2. 확장성 : 로그인 정보가 사용되는 분야의 확장성 (예) facebook login을 다른 서비스에서 사용가능)
3. 여러 플랫폼 및 도메인 (CORS) : session을 사용하면 자신이 요청하던 서버에만 요청을 해야함
(이렇게 된다면 asserts 파일은 모두 CDN에서 서버에서는 오직 API만 처리할 수 있게 구현 가능) 
4. 웹 표준 기반

+) CDN?

일종의 캐시 역할을 할 수 있도록 전체 네트워크 상에 동일한 콘텐츠 내용을 복제하여 대규모 인터라넷 또는 인터넷 상에 분산시켜 놓는 시스템입니다. 콘텐츠가 복제되어 특정 국가 또는 전세계에 걸쳐 분산 배치되면 사용자들은 그것이 하나의 웹사이트에 있을 때보다 훨씬 빠르게 엑세스 할 수 있습니다.

+) Proxy Server?
  - PC와 외부 인터넷 사이의 징검다리
  - 외부 인터넷에서는 Client의 정보를 알 수 없음
  - 외부 인터넷의 내부 침입을 막는 방화벽과 관련
  - Cache 기능이 있음

<br/>

## 대표적인 무상태 인증

### HTTP Basic 인증

- 사용자 아이디와 비밀번호를 base64로 인코딩해서 매 요청마다 Authorization 헤더에 붙여 보낸다.
(e.g. Authorization: Basic am9obkBleGFtcGxlLmNvbTpwYXNzd29yZA==)
- base64 인코딩은 평문이나 마찬가지다.
즉, 네트워크 구간에서 탈취 당하면 '빵' 털린다.
(e.g. base64_decode('am9obkBleGFtcGxlLmNvbTpwYXNzd29yZA=='); //"john@example.com:password" )
- 인트라넷 등 방화벽 안에서 클라이언트를 식별할 때만 유용하다.

<br/>

### 토큰 기반 인증

- Oauth
  - 도메인 사용자외에 별도의 Client Id와 Client Secret가 필요하다.
  - 페이스북 API, 유튜브 API 등 예측할 수 없는 클라이언트가 API를 소비하는 오픈 API 서비스에 적절하다.
  - 토큰 뿐만아니라, Client* 발급 및 관리, 각 API 엔드포인트에 대한 접근 권한 제어를 포함하는 등, 크고 무겁다.
  - 즉, 큰 서비스에만 어울린다.

- JWT
  - 토큰만 다룬다. 도메인 사용자를 그대로 사용하고, 도메인 사용자와 토큰간의 맵핑 테이블을 이용한다 (주로 속도가 빠른 키-값 저장소 이용).
  - 네트워크 구간에서 변조가 불가능하다. 변조되면 토큰은 무효화된다.
  - 네트워크 구간에서 탈취 당해도 유효 기간(ttl) 또는 리프레시 가능 기간(refresh_ttl)이 지나면 무효화된다.
  - 토큰 안에 사용자를 식별하기 위한 정보를 담고 있다. 즉, 토큰만 해독하면 사용자를 식별할 수 있다.
  - 캡티브 API, 소형 API 서비스에 어울린다.

<br/>

### JWT 해부

- header : 토큰 타입과 해쉬 알고리즘을 담고 있다.
  - base64 encoding
  - { type : 'JWT', alg : 'HS256' }

- payload : 사용자 아이디 또는 이메일 등 사용자를 식별하기 위한 정보 등을 담고있지만, 담을 수 있는 내용에는 제한이 없다. 다만 많은 정보를 가질 수록 크기가 커지므로 필요한 정보만 담아야한다. 마지막에 붙은 == 은 padding인데 여기서는 패딩을 제거하고 토큰으로 사용한다.
  - base64 encoding
  - { name : 'zoe', surname:'lee' }

- secret : 해시키를 담고 있다.
  - hmacsha256(b64(header)+'.'+b64(payload), secretkey)

- 결국
  - header+'.'+payload(Claims)+'.'+secret 으로 전송된다.
  - ``` <base64-encoded header>.<base64-encoded claims>.<base64-encoded signature> ```

<br/>

### JWT의 흐름

1. server가 token을 받아서 서명으로 유효한지 검증
2. 유효하다고 판단하면 claim set을 decoding해서 token에 담긴 데이터를 열어봄
3. 만료시간이 담겨있으므로 token이 사용가능한지 검사하고 이상이 없으면 바로 사용
4. application에서 사용자 정보 확인하고 바로 정보 조회

<br/>

### JWT 단점

- 보안성

JWT의 단점으로 가장 많이 꼽히는 것은 만료 시간 젼에 토큰이 탈취되어도 서버에서 조치를 취할 수 없다는 것이다. 하지만 만료시간을 너무 빠르게 줄이면 로그인을 자주 해야하므로 사용자에게 불편해진다.

이러한 방식을 해결하기 위해 엑세스 토큰과 리프레시 토큰을 나누어서 사용한다.

서비스를 요청하는 데 사용하는 만료 주기가 짧은 엑세스 토큰과 엑세스 토큰을 재발급받을 수 있는 보안이 철저하고 만료주기가 긴 리프레시 토큰을 사용한다.

+) 로그인시 사용자에게 로그인 메시지를 보내도 괜찮을 것 같습니다. (제생각)

- 로그아웃

JWT는 로그아웃을 했다고 토큰을 만료시킬 수 없다 따라서 블랙리스트를 사용해 로그아웃 요청으로 전달된 토큰을 등록하여 해당 토큰에 대한 요청을 거부한다.

그러나 매 요청마다 블랙리스트를 조회하면 서버에 부하가 걸릴 확률이 높아진다.

<br/>

### Access Token / Refresh Token

Access Token은 Resource에 직접 접근할 수 있는 정보만을 제공한다. Access Token이 있어야 Server 자원에 접근할 수 있어, 짧은 수명을 가지고 만료 기간을 가진다. 주로 Session에서 관리된다.

Refresh Token은 새로운 Access Token을 발급하기 위한 정보이다. AccessToken이 없을 때 Refresh Token을 이용해 Auth Server에 요청해서 받을 수 있다. Refresh Token은 외부에 노출되지 않도록 관리해야하므로 주로 DB에 저장합니다.

<br/>

### OAuth의 과정

1. Access Token 발급

```
1. 사용자가 client에게 로그인을 한다.

2. client는 server에게 로그인 정보를 주고 server는 client에게 후에 client를 식별할 수 있도록 client id 와 client secret을 준다.

3. 사용자는 해당 로그인과 권한과 관련된 정보를 선택한다.
예를 들어 구글 캘린더에 접근하려고 할때 "000사용자가 구글 캘린더에 접근하려고 합니다. 하시겠습니까?"

4. server가 client에게 code 값을 전달한다.

5. client는 client id, client secret, code를 server에게 전달한다.

6. 서버는 모든 정보가 유효한지 판단한 후 Access Token을 발급한다.

7. client는 Access Token을 DB에 저장한다.

8. 이후 Access Token을 이용해서 정보를 얻는다.
```

<br/>

### JWT 주의사항

1. 빠른 인증 과정을 위해 토큰에 정보를 적게 담아야 한다. (모두가 약자를 쓰는 것도 이런 의도)
2. 노출된 Access Token은 빠르게 만료시켜야한다.
3. Sliding Sessions에 대한 처리가 필요하다
4. Claim Set은 누구나 열어볼 수 있기 때문에 중요한 정보는 담지 말아야 한다.

+) Sliding Session이란?

일정 기간 사용하지 않으면 만료되는 세션이다. 사용자가 작업을 수행하려면 access token이 발급되고, 만약 사용자가 만료된 access token을 사용하려하면 세션은 비활성화되고 새 access token을 요청한다. 이 상황에서 refresh token을 통해 새로운 토큰을 발급받을지의 여부는 개발팀이 결정하게 된다.
