나는 **pike version 3** 로 api 연습을 진행하였다.

<br/>

## openstack 구성요소 개념 정리

일단 구성요소 개념은 아래와 같다.

아래의 두 이미지를 보고 각 이름의 간단한 개념을 익혀보자.

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/openstack%20%EC%84%A4%EA%B3%84%EB%8F%84.png" height="300px"/>

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/openstack%20%EA%B0%9C%EB%85%90.PNG" height="450px"/>

<br/>

## URL을 알기 위해 Openstack Dashboard System 구성 확인하기

Dashboard에 들어가서, Glance, Compute등 각각 구성마다 url이 있다. 이 정보를 알아야한다.

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/openstack%20dashboard%20system%20information.png" height="500px"/>

<br/>

## Keystone

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/keystone%20%EA%B5%AC%EC%A1%B0.PNG" height="250px"/>

<br/>

- Token Backend : 사용자 별 Token을 관리
- Catalog Backend : 오픈스택의 모든 서비스의 End-point URL을 관리
- Policy Backend : 테넌트, 사용자 계정 및 Role 등을 관리
- Identity Backend : 사용자 인증을 관리

### Keystone api

시스템 정보를 알았다면 이제 api를 호출해보자.

맨처음 keystone을 이용해서 인증 api를 호출해야한다.

```bash
curl -i \
-H "Content-Type: application/json" \
-d '
{ "auth": {
  "identity": {
    "methods": ["password"],
    "password": {
      "user": {
        "name": "자신의 id",
        "domain": { "id": "자신의 domain id" },
        "password": "자신의 password"
      }
    }
  }
}
}' \
"http://{dashboard의 ip:8080}/auth/tokens" ; echo
```

내가 연습한 keystone은 아래와 같다.

```
curl -i \
-H "Content-Type: application/json" \
-d '
{ "auth": {
  "identity": {
    "methods": ["password"],
    "password": {
      "user": {
        "name": "admin",
        "domain": { "id": "default" },
        "password": "secret"
      }
    }
  }
}
}' \
"http://110.10.129.22:8080/identity/v3/auth/tokens" ; echo
```

내가 연습한 url은 **http://110.10.129.22:8080/identity/v3/auth/tokens** 인데 host뒤의 ``identity/v3/``는 위의 ``시스템 구성`` 에서 ``keystone`` 을 보면 해당 url을 알 수 있다.

위와 같이 하면 response가 아래처럼 온다.

```
HTTP/1.1 201 Created
Date: Wed, 03 Oct 2018 12:28:27 GMT
Server: Apache/2.4.18 (Ubuntu)
X-Subject-Token: gAAAAABbtLXrYP4asC66sEzD4VcHtUg11g3_EhwcGlHn8UDb6I0KsCKdvrGr93uTSqmPQ0gaB64cPBA9lK-z_tB30s6BVuZTQejCcafqzwyOuZvgo_52ec-g874x8pFmBzdEIvY54wFmefZvkf_YTxHJGpiCfzMoBA
Vary: X-Auth-Token
Content-Type: application/json
Content-Length: 312
x-openstack-request-id: req-6a1bd0ec-816e-45a0-a2c6-a3e511e5f3de
Connection: close

{"token": {"issued_at": "2018-10-03T12:28:27.000000Z", "audit_ids": ["I6AAqG2dSuiysEyQurxPBA"], "methods": ["password"], "expires_at": "2018-10-03T13:28:27.000000Z", "user": {"password_expires_at": null, "domain": {"id": "default", "name": "Default"}, "id": "0120ff52b86143a4a96c9fbed9cf3fa8", "name": "admin"}}}
```

위의 Response에서 Token은 **X-Subject-Token** 이다. 이 값을 잘 저장해두어야한다.

<br/>

## bash_profile

매번 토큰 값을 써줄수는 없으니, 모든 정보를 파일에 저장해두고 사용하는 것이 편리하다.

``$ vi ~/.bash_profile``

```
# openstack 명령어를 사용하기 위해 정의
export OS_USERNAME=사용자명
export OS_TENANT_NAME=Tenant명
export OS_PASSWORD=password
export OS_AUTH_URL=http://ip:port/identity

# token
# export OS_TOKEN=Keystone에서_나온_token값

# URL
export OS_KEYSTONE_URL=자신의_OS_KEYSTONE_URL
export OS_COMPUTE_URL=자신의_OS_COMPUTE_URL
export OS_GLANCE_URL=자신의_OS_GLANCE_URL
```

저게 무조건 저렇게 해야하는 것이 아니라, 자신이 필요한 정보를 이름과 함께 정의해놓으면 된다.

위의 URL은 dashboard의 시스템 구성에서 정보를 알 수 있다.

``$ source ~/.bash_profile`` : 수정한 파일을 바로 적용해준다. (따라서 **수정을 하면 바로 바로 적용** 해야한다.)

이렇게 ``bash_profile`` 을 만들어놓으면 token을 매번 복사해서 쓰는게 아닌 ``$OS_TOKEN`` 을 사용하면 위에 bash_profile에서 있는 값을 가져와서 실행해준다.

<br/>

## Image 확인하기

- 명령어

``$ openstack image list``

- api

```bash
$ curl -s -H "X-Auth-Token: $OS_TOKEN" \
   $OS_GLANCE_URL/images
```

<br/>

## Flavor 확인하기

- 명령어

``$ openstack flavor list``

- api

```bash
$ curl -s -H "X-Auth-Token: $OS_TOKEN" \
   $OS_COMPUTE_URL/flavors
```

<br/>

## Project 정보 확인하기

- 명령어

``$ openstack project list``

- api

```bash
$ curl -g  -X GET -H "Accept: application/json" -H "X-Auth-Token: $OS_TOKEN" $OS_KEYSTONE_URL/projects
```

<br/>

## Network group 생성

기존에 있는 **private** , **public** network로 사용하는 것보다

network group에서 만들어서 사용해야한다고 한다.

[network group을 생성하는 방법](https://github.com/JaeYeonLee0621/contributhon-2018-team1/blob/master/2018-09-06/2018-09-06_vm%20%EC%99%B8%EB%B6%80%20%EC%A0%91%EC%86%8D%20%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0.rst) 을 참고해서 network group을 생성한다.

나는 **contributhon-practice** 를 생성하였다.

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/5.5%20network%20%E1%84%89%E1%85%A2%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC.png" height="500px"/>

<br/>
<br/>

#### +) 여기서부터는 Postman을 이용해서 api를 날려서, Postman에 넣었던 변수를 작성하였다.

## Server List 확인

```
Header : X-Auth-Token : OS_TOKEN
method : GET
url : OS_COMPUTE_URL/servers
```

<br/>

## Server Detail 확인

``Server 상태 체크`` 를 할 때도 쓰인다.

```
Header : X-Auth-Token : OS_TOKEN
method : GET
url : OS_COMPUTE_URL/servers/detail
```

<br/>

## Server 생성

```
Header : X-Auth-Token : OS_TOKEN
method : POST
url : OS_COMPUTE_URL/servers
body:
{
    "server": {
        "name": "instance_name",
        "imageRef": "image_id(image list 뽑았을 때 원하는 이미지의 id)",
        "flavorRef": "OS_COMPUTE_URL/flavors/flavor_id(flavor list 뽑았을 때 원하는 flavor id)",
        "networks" : [{
            "uuid" : "network_id(network list 뽑았을 때 원하는 network의 id)"
        }]
    }
}
```

<br/>

## Server 삭제

```
Header : X-Auth-Token : OS_TOKEN
method : DELETE
url : OS_COMPUTE_URL/servers/server_id(server list 뽑았을 때 삭제하길 원하는 server id)
```

<br/>

## network list

devstack horizon에서 시스템 구성을 보면 neutron은 ``http://10.0.2.15:9696/`` 으로 되어있다.

하지만 ``자신의 ip:9696`` 으로 날리면 아예 연결이 안된다는 오류가 뜬다.

**멘토님이 알려주신 해결 방법**

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/neutron%20netwrok%20list%20api%E1%84%89%E1%85%B5%20%E1%84%8B%E1%85%B2%E1%84%8B%E1%85%B4%E1%84%89%E1%85%A1%E1%84%92%E1%85%A1%E1%86%BC.png" height="200px" width="500px"/>

<br/>

**포트포워딩하기**

```
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/xenial64"
  config.vm.provider "virtualbox" do |vb|
      vb.memory = "6144"
      vb.cpus = "6"
  end
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.network "forwarded_port", guest: 9696, host: 9696
end
```

9696을 포트포워딩하는 설정을 추가하고

``$ vagrant reload`` 를 진행한다.

그러면 9696이 연결이 가능하고,

```
Header : X-Auth-Token : OS_TOKEN
method : GET
url : OS_NEUTRON_URL/v2.0/networks
```

을 하면 network list가 나온다.


<br/>

### 오류 해결하기

<br/>

#### 1. ``$ openstack``명령어 에러

**bash_profile에서 token을 정의해놓으면 작동하지 않는 경우가 있다.**

이럴때는 bash_profile의 token을 없애준 후 source 명령어를 사용하면 되는데 이때도 지워지지 않는 경우가 있다.

``$ export`` 를 사용하면 export로 정의된 변수값을 알 수 있다.

``$ unset 변수명``을 사용하면 해당 값을 없앨 수 있다.

``$ export 변수명=변수값``을 사용하면 새로운 변수를 입력할 수 있다.

위의 명령어를 이용하여 변수를 제거하거나 생성한 후 다시 시도해본다.

<br/>

#### 2. Failed to discover available identity versions when contacting http://110.10.129.22/identity. Attempting to parse version from URL. **Could not determine a suitable URL** for the plugin

``AUTH_URL`` 에 포트를 제대로 써놓지 못해서 **버전 오류** 가 나는 경우가 있었다.

위의 문제는 url 오류이기 때문에 url을 다시 체크해보자!

<br/>

#### 3. Authentication Error

Keystone에서 token을 발행해서 썼다고 하더라도 authentication erorr가 날 때가 있었다.

나는 token 갱신도 했는데 왜? 라고 생각하지만 버전 차이가 있을 수 있다고 한다.

keystone에서 token을 발행할 때 ``version2`` 는 해당 response에서 가져오면 됬는데 ``version3`` 는 몇개의 api는 ``authentication error`` 가 난다.

**따라서 ``$ openstack token issue`` 를 이용해 id 값을 token으로 사용해야한다.**

<br/>

### 명령어

``$ openstack flavor list --debug``

openstack 명령어를 실행할 때 이렇게 뒤에 ``--debug``를 쓰면 해당 명령어를 실행할 때 날리는 api들의 url, request, response를 볼 수 있다.