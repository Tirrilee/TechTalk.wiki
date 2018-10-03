# Open Stack

Contributhon 2018에서 추천한 강의를 정리했습니다.

저는 Open Stack을 공부하고 있고, Open Stack 관련하여 총 16강의 강의를 정리할 예정입니다 :)

이 글에 쓰여진 것 이외에도 당연히 알아서 실습을 해보고 공부를 해보셔야합니다 :)

<br/>

## [1. 클라우드 컴퓨팅과 공개 소프트웨어](https://www.youtube.com/watch?v=VOnGQVgZyO8&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67&index=1)

<br/>

### 클라우드 컴퓨팅 - 개념

IT 자원을 구매하거나 소유할 필요 없이 필요한 만큼 사용료를 주고 쓰는 개념 (Like AWS)

- As A Service

IT를 소유하지 않고, 필요한 시점에 필요한만큼 사용

- Platform

만들어진 서비스를 재활용하거나 새로운 서비스를 창조

- Virtualization

하부 구조에 영향이 없고, 유연하게 확장 가능

<br/>

### 클라우드 컴퓨팅의 경제성

이전에는 ``오버 프로비저닝``으로 서버의 성능을 사용자가 최대로 이용할 것을 예측하고 서버의 용량을 결젱

``언더 프로비저닝`` 서버의 자원을 평범하게 놓으나, 이는 잘못된 방법 (만약 트래픽이 평균보다 많아질 경우 처리하지 못함)

``On demand, scalable`` 사용할 만큼 스케일을 변화시키면서 사용

<br/>

### 클라우드 컴퓨팅 - 제공 유형에 따른 분류

#### IaaS : 인프라 제공 서비스

프로세싱 파워, 서버, 네트워크, 가상화 및 OS와 같은 기본적인 컴퓨팅 자원을 제공하는 클라우드 서비스

#### PaaS : 플랫폼 제공 서비스

어플리케이션 개발 플랫폼을 제공하는 서비스, API 제공, 다양한 기종의 단말에서 개발환경을 제공

#### SaaS : 소프트웨어 제공 서비

별도의 전용 소프트웨어를 제공하여 소비자가 단지 어플리케이션만을 사용하는 것

EX) 구글 드라이브

<br/>

### 클라우드 컴퓨팅 - 컨테이너 & 베어베탈

#### 가상머신

하이퍼바이저 위에서 별도의 운영체제와 함께 동작

#### 컨테이너

공통된 운영체제 (Kernal)을 기반으로 독립적으로 응용프로그램 실행

#### 베어베탈

가상화 / 컨테이너 기반이 준비되어있지 않은 물리 서버로 베이메탈에 가상화 / 컨테이너 서비스를 구축하여 클라우드 컴퓨팅 서비스를 만듬

<br/>

### 클라우드 컴퓨팅 - 프로그래머블 / 소프트웨어 정의 인프라

#### 프로그래머블

원할때 원하는 만큼 자원을 확장하거나 줄이는 과정을 수동이 아닌 프로그래밍으로 제어

#### 소프트웨어 정의 인프라

인프라 전체를 소프트웨어 기반으로 제어하는 환경을 소프트웨어 정의 인프라라고 명명

<br/><hr/><br/>

## [2. OpenStack 소개](https://www.youtube.com/watch?v=SaMLYLHmSq8&index=2&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67)

<br/>

### OpenStack

- 클라우드 환경에서 컴퓨팅 자원과 스토리지 인프라를 셋업하고 구동하기 위해 사용하는 오픈 소스 소프트웨어 프로젝트의 집합

- ``Compute Pool (Server가 있는 공간)`` , ``Storage Pool (저장소)`` , ``Network Pool`` 을 Cloud OS라는 OpenStack을 이용하여 구동하고 Setup 및 제어하는 역할

- IaaS 형태의 클라우드 컴퓨팅 오픈소스 프로젝트로 컴퓨팅, 스토리지, 네트워킹 자원을 관리하는 여러개의 하위 프로젝트들로 이루어진 오픈소스

<br/>

### OpenStack 구성요소

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/OpenStack%20%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%AD%E1%84%89%E1%85%A9.png" height="250px"/>

Nova   : VM Instance 관리

Cinder : 가상 하드디스크와 같은 디스크를 관리하는 구성요소

Glance : 가상 머신을 위한 이미지를 관리 (ex) Ubuntu, CentOS)

<br/>

### OpenStack 구성요소 (쉽게)

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/OpenStack%20%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%AD%E1%84%89%E1%85%A9%20%E1%84%89%E1%85%B1%E1%84%8B%E1%85%AE%E1%86%AB%20%E1%84%87%E1%85%A5%E1%84%8C%E1%85%A5%E1%86%AB.png"/>

#### Nova       : VM Instance 관리
#### Swift      : Object Storage 관리
> Object 스토리지란?
만약 쇼핑몰에 이미지를 올려놨을 때 한번에 많은 사람들이 이미지를 읽으려고 시도할 것이다.
그런 자원들을 관리할 때 단순한 디스크보다는 Object 자원에서 관리하는 것이 효율적이다.

#### Glance     : VM Image 관리
#### KeyStone   : 통합 인증 관리
#### Horizon    : 웹 관리 포털
KeyStone과 같은 기능들을 웹에서 관리할 수 있도록 만듬
#### Cinder     : 디스크를 읽고 쓰고 지우는 디스크 자원을 관리
#### Newtron    : (가상) 네트워크 관리
#### Heat       : 템플릿 관리
예를 들어 어떤 상황에서는 가상머신 10개를 만들어라와 같은 일종의 템플릿 형태로 만들 수 있다.
#### Ceilometer : Block Storage 관리
리소스를 얼마나 사용했는지 모니터링하고 관리

<br/>

### 개방형 인프라

``Data Center Cloud``, ``Container``, ``Edge``, ``CI/CD (클라우드 기반에서 소스들이 동작하는지 확인하기 위해 임시로 자원을 만듬)`` 을 구축하고 관리가 가능

<br/>

### 하이브리드 클라우드를 처리하기 위해 노력중!

+) 하이브리드 클라우드란 ..
<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Hybrid%20Cloud%20Platform.png" height="250px"/>

<br/><hr/><br/>

## [3. 오픈스택을 설치하기 위한 시스템 준비](https://www.youtube.com/watch?v=_wT1wYmQ3G8&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67&index=3)

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Network%20%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC%E1%84%83%E1%85%A9.png" height="250px"/>

<br/>

#### Floating IP
- Floating IP는 Public Network로부터 Instance를 Access하기 위한 IP로 사용됨
- Private IP와 달리 DHCP를 통한 IP자동할당이 아닌 Static한 IP설정이 필요함

#### Private IP
- Private IP는 동일한 Broadcast Domain안에 포함된 Instance간의 통신에 사용
- OpenStack에서 언급되고있는 Private IP는 내부 DHCP 서버를 통해 Instance의 NIC에 할당

<br/><hr/><br/>

## [4. DevStack으로 오픈스택 시작하기](https://www.youtube.com/watch?v=cysJ9PvMKAY&index=4&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67)

### openstack 설치하기

``sudo passwd root`` : root의 password를 설정해준다.

``useradd -U -G sudo -s /bin/bash -m stack``

``echo "stack ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers`` : 패스워드를 입력하지 않는다고 설정해놓는다.

``passwd stack`` : stack에 password를 설정해준다.

``su stack`` : stack 권한으로 들어온다.

``cd ~``

``git clone git://git.openstack.org/openstack-dev/devstack.git`` : openstack git을 clone

``cd devstack/samples``

``cp local.conf ../`` : local.conf 파일을 부모 directory에 복사

``vim local.conf`` : local.conf 수정

아래의 값을 원하는 비밀번호로 수정
```
ADMIN_PASSWORD=원하는 패스워드
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
```

``git branch -a`` : 맨 아래의 있는 branch가 최신!

``git checkout stable/queens``

``./stack.sh`` : openstack 설치!

<br/><hr/><br/>

## [07 오픈 스택 사용하기 - Horizon 대시보드](https://www.youtube.com/watch?v=vmz7KNH0GQE&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67&index=7)

### Horizon 대시보드란?

- 웹 대시보드를 통해 OpenStack 자원을 관리하는 프로젝트
- Python Django + Angular js 로 구현

### 주요 용어

1. 사용자와 프로젝트 : 한 사용자는 여러 프로젝트에 속할 수 있음
2. Instance : OpenStack에서는 설치 환경 내에서 가상머신이 실행중인 대상을 이야기한다.
3. Instance Type (Flavor) : Virtual Box와 달리 미리 인스턴스 유형을 지정하고 (CPU, Ram, Dick 용량 등) 해당 인스턴스 유형을 사용하도록 되어있다.
  > 클라우드 인프라는 하나를 커스텀하기보다 특정 유형을 여러개 생성하여 합치는 것이 더 나은 워크 플로우

3. OpenStack에 있는 2가지 유형의 IP 주소
  - Fixed IP : Instance가 생성된 이후에 종료될때까지 변하지 않는 IP 주소 (관리용)
  - Floating IP : 서비스를 위해 필요에 따라 인스턴스에 연결 / 해제하는 IP 주소 (서비스용)

### 네트워크 유형

- 프로바이터 네트워크
  - 사용하는 환경내에서 주어지는 라우터 등 네트워크 인프라를 사용하는 경우
  - 다른 네트워크 장비와 같이 서비스를 구성하는 경우

- 셀프 서비스 네트워크
  - OpenStack Neutron에서 가상 네트워크 라우터 등을 통해 네트워크를 연계하여 사용

### 살펴볼 과정

1. 외부 네트워크 생성 : 물리 네트워크 인프라와 연 (Floating IP를 이용해서 어떻게 외부에서 접근할 수 있는지)
2. 내부 네트워크 생성 : 인스턴스가 사용할 가상 네트워크 (필요에 의해 여러개 생성 가능)
> 라우터 : 외부 네트워크와 내부 네트워크 연결

3. 이미지 생성 : 사용할 인스턴스 이미지 직접 등록
4. Flavor 생성 : 인스턴스 유형을 미리 정하기
5. 인스턴스 생성 : 1~4를 기반으로 인스턴스 생성
6. 블록 스토리지 생성 : 가상 디스크 추가 가능
7. ssh 접속과 볼륨 연결 확인 : 인스턴스 접속

<br/><hr/><br/>

## [9. 오픈스택 Swift 소개 & 설치](https://www.youtube.com/watch?v=3DDUly2zfnA&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67&index=9)

<br/>

### OpenStack Storage

#### Object
그림, 영상, 문서와 같이 형태가 각기 다른 비정형 데이터

#### Object Storage
비정형 데이터를 저장/관리하기 위한 스토리지

+) Block Storage : Disk Storage (Block 단위로 수정 가능)

#### Object Storage 특징

- 계층 구조를 가지지 않고, 평평한 구조를 갖는다.
- Object의 일부분만을 수정할 수 없다. (Object 자체를 저장)
- HTTP 기반의 Rest API를 이용하여 Object를 다룬다.

<br/>

### OpenStack Swift

- 독립적인 구축이 가능

지체적으로 Object Storage 구축을 하고 싶다면 Swift를 이용하여 구축 가능

- 스토리지 확장이 용이

Swift에는 Object를 저장하는 Object Storage Server 존재

만약에 용량이 부족할 경우 Object Storage Server의 용량만 변화시켜 증설 가능

- 기본 3개의 복제본을 가진다.

Storage Polish를 이용해서 복제본의 개수를 제어 가능

- Eventually Consistency Storage

3개의 복제본 모두 생성될때, 업데이트 시점에 모두 같은 데이터를 가질 수도 있고 안가질 수도 있음

하지만 언젠가는 3개가 같은 내용을 가진다는 것을 보장

<br/>

### OpenStack Swift의 개념 구성 요소

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/OpenStack%20Swift%20%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%AD%E1%84%89%E1%85%A9.png" height="250px"/>

#### Account

swift의 최상위 개념으로 swift를 이용하기 위한 계정

Account는 container를 정의하기 위한 namespace

swift는 여러개의 Account를 가질 수 있음

#### Container

Object를 저장하는 공간

Container 이름은 하나의 Account 내에서는 중복될 수 없다.

#### Object

문서, 이미지, 영상과 같은 비정형 데이터

swift 에서는 단일 object에 대해 최대 5GB까지 지원한다.
(그 이상의 파일은 쪼개어 업로드 해야한다.)

<br/>

### OpenStack Swift의 개념 구성 요소 - 서버

#### Proxy Server

클라이언트를 요청을 받아, 인증/로깅/과금 등을 처리하고 요청을 적절한 서버로 전달해주는 서버

요청을 해석하여 account/container/object로 요청을 전달한다.

#### Account Server

account 정보를 저장하는 서버

#### Container Server

container 정보를 저장하는 서버

#### Object Server

object를 실제 디스크에 저장하는 서버

이외에도 Consistency를 맞추기 위한 여러 데몬이 실행되고 있음

> Proxy Server가 account, container, object 서버로 요청을 전달하는데
모든 요청은 HTTP REST API 기반 통신으로 하고있다.

<br/>

### Ring 이란?

- OpenStack Swift는 데이터를 분산하여 저장하는 분산 스토리지

- Account / Container / Object가 어디에 (어느 서버의 어느 디스크에) 저장되어야 할지 혹은 저장되어있는지 기록하는 파일

- Proxy, Account, Container, Object 모든 서버가 동일한 내용의 Ring을 가지고 있어야한다.

<br/>

### Ring의 구조

#### deivce 목록 테이블

account, container, object 서버에 대해 각 서버별로 어떤 디바이스들을 가지고 있고,

각 디바이스는 어떤 포트와 ip를 가지고 있는지 확인 가능

#### devices lookup table

실제 데이터를 어느 디바이스에 저장해야할지 결정

2차워 배열로 되어있으며, Replicas / Partition 으로 구성되어있고, Device List의 Index 번호를 나타내고 있다.

<br/>

### Ring의 구조 - 위치 결정하기

- 각 요소 이름의 md5값을 구함
- md5 값을 Ring을 생성할 때 지정한 partition 값으로 mod 연산
- 위에서 나온 값은 device lookup table에서 partition열의 번호
- 해당 열의 replica로 지정된 device 번호를 이용하여 데이터 위치를 결정

<br/><hr/><br/>

## [11. OpenStack 공개 소프트웨어 개발 에코시스템 소개](https://www.youtube.com/watch?v=m4CnFmx9iTg&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67&index=14)

### OpenStack에서 바라보는 개방성 : Four Opens

1. Open Source : 재사용 및 확장 가능한 진정한 의미에서 오픈소스 (no enterprise edition)

2. Open Design : 요구 사항 수집 및 로드맵 승인 등 모든 절차를 대중에게 공개

3. Open Development : 모든 소스 코드 공개를 개방된 코드 리뷰 과정을 거치며 모든 과정은 투명하게 문서화됨

4. Open Community : 커뮤니티를 통해 설계 과정을 결정. 모든 프로젝트 미팅은 공개 IRC 채널을 통해 열리며 기록되어짐.

<br/><hr/><br/>

## [14. OpenStack과 REST API](https://www.youtube.com/watch?v=m4CnFmx9iTg&list=PLkgLtPJ7Lg3paDba9_z8m-VRGR88CFK67&index=14)

<br/>

### API로 클라우드를 관리하려면?

#### API 파악시 장점
- 어떤 구성 요소가 있는지 파악 가능
- 추상화 되어있는 기능에 대한 자세한 이해
- 시스템 구축 표준화 방안 마련

#### OpenStack에서 CLI와 API의 차이점
- CLI 에서 수행하는 모든 명령어를 API 호출로 사용 가능
- API를 활용하면 다양한 아이디어를 붙여 클라우드 소프트웨어를 만들 수 있음
- 다른 클라우드와 상호 연동 가능

Hybrid Cloud가 가능 (OpenStack이 AWS와 상호 연동 가능)
- OpenStack 일부 구성요소만을 사용하여 클라우드 서비스 구축 가능

예를 들어 Naver의 경우에는 플랫폼을 이용한 서비스를 하기 때문에 Nova는 필요없지만, Keystone을 이용한 인증 서비스는 필요할 수 있다. 이럴때 API를 활용하여 해당 서비스만을 이용할 수 있다.

<br/>
<hr/>
<br/>


## openstack 구성요소 개념 정리

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/openstack%20%EC%84%A4%EA%B3%84%EB%8F%84.png" height="300px"/>

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/openstack%20%EA%B0%9C%EB%85%90.PNG" height="450px"/>

<br/>

## keystone

사용자 인증을 통해 물리 서버 내의 자원을 사용할 수 있도록 관리한다.

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/keystone%20%EA%B5%AC%EC%A1%B0.PNG" height="250px"/>

<br/>

- Token Backend : 사용자 별 Token을 관리
- Catalog Backend : 오픈스택의 모든 서비스의 End-point URL을 관리
- Policy Backend : 테넌트, 사용자 계정 및 Role 등을 관리
- Identity Backend : 사용자 인증을 관리

<br/>

### Keystone 동작 순서

- Tenant에는 User가 포함된다.
- User는 Role을 가지고 있다.
- Token을 발행할 때 Tenant와 User 정보가 필요하다.
- 서비스가 있고 각 서비스는 Endpoint URL을 가지고 있다.
- User는 Endpoint URL을 통해 서비스에 접근한다.

<br/>

## Block Storage & Object Storage 차이

### Block Storage

클라우드 컴퓨트 서비스에서 할당 받은 인스턴스는 실제 물리 컴퓨터를 여러 대 사용할 수 있도록 가상화 시켜 놓은 컴퓨터이므로 실 컴퓨터처럼 하드 디스크를 추가할 수 있다. 다만, 클라우드 컴퓨팅에서 컴퓨터나 서버를 인스턴스라고 부르는 것처럼, 인스턴스에 추가하는 하드 디스크를 블록 스토리지(Block Storage)라고 부른다.

### Object Storage

오브젝트 스토리지는(Object Storage)는 블록 스토리지와는 다르게 **단독으로 구성** 될 수 있으며, **사용자 계정의 컨테이너에 파일이나 데이터를 저장할 수 있는 저장 공간** 이다. 오브젝트 스토리지는 사용자 계정이 있으며, 해당 사용자는 스토리지를 이용하기 위하여 시스템에 로그인을 하고, 파일을 저장할 수 있는 디렉터리라고 하는 컨테이너를 생성 및 삭제할 수 있으며, **해당 컨테이너에 데이터나 음악, 동영상, 문서와 같은 파일을 업로드** 하고 다운로드 받을 수 있다. 또한, 데이터가 필요 없을 경우에는 삭제도 가능하다.

<br/><hr/><br/>

## Instance Creation

1. **Horizon Dashboard** 와 **Openstack CLI** 는 사용자의 자격과 권한 그리고 identity를 얻기 위해 **Keystone** 을 사용하여 **auth-token** 을 받는다.

2. **인스턴스를 런칭** 하거나 **nova boot** 를 한 이후 **nova-api를 호출** 한다.

3. **nova-api** 는 **identitiy (Keystone)** 을 user validation으로 사용하고 권한을 적용한다.
  - Keystone은 token을 validate하고 update된 authentication header를 role과 함께 준다.

4. **keystone** 에서 응답을 받으면 nova-api는 n**ova-database** 와 충돌이나는지 그리고 **초기의 데이터베이스 entry** 가 새로운 VM와 인스턴스를 위해 만들어졌는지 체크한다.

5. **nova-api**는 **rpc.call** 을 요청하면 **nova-scheduler** 는 **특정한 host id** 와 함께 **인스턴스 entry를 업데이트** 시킨다.

6. **nova-scheduler** 는 **queue** 에서 요청을 꺼낸다.

7. nova-scheduler는 알맞은 호스트에 있는 nova-database에게 요청한다.
  - **nova-scheduler** 는 필터링과 weighing을 거쳐 **알맞은 host id** 와 함께 업데이트된 **인스턴스 entry를 반환** 한다.
  - **nova-scheduler** 는 **nova compute** 에게 알맞은 호스트에 인스턴스 런칭을 위해 **rpc.cast 요청** 을 보낸다.

8. **nova-compute** 는 queue에서 request를 빼고, 이 요청은 rpc.call에게 보내져 **nova-conductor에 요청** 을 보낸다. nova-conductor는 **VM 또는 인스턴스의 정보** 를 가진다. (host id, flaver와 같은 정보)

9. **nova-conductor** 는 queue와 nova-database와 대화를 하면서 요청을 갖는다.
  - nova-conductor는 **Instance 정보** 를 갖는다.
  - nova-compute는 queue로부터 instance 정보를 고른다.

10. nova-compute는 **auth-token** 을 이용하여 REST call을 하기 위해 **glance-api** 와 연결되고 이후 nova-compute는 **image id** 를 이용하여 image 서비스와 image storage의 image url을 얻는다.

11. **glance-api** 는 auth-token을 keystone으로 validate하고 이후에 nova-compute는 **image metadata** 를 얻는다.

12. **nova-compute** 는 auth-token을 **network api (neutron)** 에 주어 vm이 **ip 주소를 할당** 받을 수 있는 네트워크 구성을 만든다.

13. **neutron server** 는 auth-token을 넘겨주고 validate되면 **nova-compute가 네트워크를 조회** 한다.

14. **nova-compute** 는 vloume api에 auth-token을 넘겨주어 **인스턴스에 vloume을 붙이게** 만든다.

15. **cinder-api** 는 auth-token을 인증하고 nova-compute는 **block storage 정보** 를 얻는다.

16. nova-compute는 hypervisor driver를 위해 데이터를 생성하고 libvirt 또는 API를 이용해 **hypervisor에게 요청을 실행** 한다. 그러면 마침내 VM이 hypervisor위에 생성된다. 우리는 vm이 dashboard에 있는 것을 확인할 수 있다.
