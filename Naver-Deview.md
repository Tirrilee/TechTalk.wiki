# Naver Deview 2018 Day1

<br/>

## 네이버에서 사용되는 여러가지 Data Platform 그리고 MongoDB

<br/>

### 1. 네이버에서의 Data Platform

1. 초창기에는 거의 모든 서비스가 ``Web Server`` > ``RDBMS Server`` 인 2tier 구조.

2. 서비스가 점점 커지면서 DB Query가 복잡하고 무거워져 DB앞에 ``Cache (Redis)`` 추가

3. 지표를 저장하기엔 RDBMS에서 공간과 비용에서 문제가 발생 > 원활한 데이터처리를 위해 ``HBASE (Hadoop)`` 사용

<br/>

### 2. MongoDB가 네이버에서 어떤 경우 대안이 되고 있는가?

<br/>

#### 2.0 지원 Coverage 확대

기존에 지원하고 있던 Data Platform에서 Cover되지 않는 영역이 늘어남 > MongoDB를 설치해서 자체적으로 운영하는 팀이 많아짐

따라서

1. Schema-less
2. Sharding
3. Secondary Index
4. Transaction

처리가 가능한 MongoDB도 지원하게 됨

<br/>

#### 2.1 Schema less

사전에 **데이터에 대한 구조나 정의를 하지 않아도 됨**

서비스의 종류가 많아지면서 여러 서비스에서 공통적으로 쓰이는 부분을 플랫폼화하여 각 서비스의 요구사항에 따른 스키마 처리와 데이터 처리가 고민됨

RDBMS라면 각 서비스 별 별도의 table로 관리해야하거나 Column 추가 & 삭제 등의 서비스 중 overhead 발생

table을 생성하는 것을 보면 **RDBMS가 MongoDB보다 더 적은 Byte(메모리)를 사용하는 것** 을 알 수 있음

그 이유는 MongoDB는 컬럼이 없기 때문에 컬럼명까지 함께 저장해야함 따라서 컬럼명이 포함된 값이 더 byte가 클수밖에 없음

그리고 MongoDB는 각 컬럼마다 PK를 잡아 저장해놓기 때문에 사실상 한개를 저장해도 여러개를 저장하는 효과

따라서 **Read, Write I/O가 증가** 할 수 있고 Memory Buffer에도 상대적으로 적은 수의 document가 존재

즉 **성능상 취약해질 가능성** 이 큼

<br/>

#### 2.2 Sharding

서비스 규모가 커지면서 데이터 사이즈가 증가하여 Scale up의 한계가 있음

RDBMS는 Sharding으로 Scale out을 구현할 수 있지만, 확장성이 딸어지고, 개발 및 관리의 Overhead가 발생

즉 **Auto Sharding이 가능한 DataPlatform 필요 > MongoDB**

<br/>

#### 2.3 Secondary Index

단순 Bigdata 성 데이터는 Hbase를 사용하고 있음 (인프라 운영비용 절감)

조회 조건이 다양해짐에 따라 Secondary Index의 기능이 필요해짐

HBase는 Secondary Index를 지원해주지 않지만 Coprocessor, HIndex, Phoenix를 통해 Secondary Index와 비슷하게 구현은 가능

HBase Rowid가 아닌 조건으로의 조회는 region full scan으로 처리되어야함

즉 그 많은 DB를 모두 full scan해야한다!

HBase는 리전별로 별도의 Hfile에 데이터가 저장되는데 그 모든 파일이 물리적으로 분리되어있어 Secondary Index를 만들 수 없다.

하지만 MongoDB는 Collection의 Data file에 가상으로 Chunk로 분리되어있어, Secondary Index를 생성하기 용이하다. 하지만 chunk migration시 부하가 있어, 조심해야한다.

<br/>

#### 2.4 Transaction

NoSQL을 사용하면서 Transaction 기능을 원하는 경우가 있는데, MongoDB는 WiredTiger Storage Engine을 이용할 경우 높은 수준의 ACID를 지원한다.

<br/>

#### 2.5 Json 지원

메시지 포맷을 Json으로 사용 가능

가끔 쥬니어 개발자 중에 쿼리를 짜는 것에 대해 불편함을 느끼는 사람이 있음.

<br/>

#### 2.6 IDC DR

서비스가 커지고 중요도가 높아짐에 따라 DR(Disaster Recovery)를 위해 IDC이중화가 필요해짐

MongoDB는 IDC간 **Auto Failover** 가 가능한 Data Platform으로 한쪽의 DB가 죽으면 다른쪽의 DB가 자동으로 살아남

<br/>

### 3. 네이버에서 MongoDB를 사용하면서 겪은 에피소드들

<br/>

#### 3.1 Mongos 관리

제조사 권장은 Mongos(Router)를 Client와 같이 배포 권장

**Mongos는 WebServer와 같이 배포되어 각 Mongos가 알맞은 Shard DB를 찾아가 쿼리를 돌림**

하지만 naver에는 수백대의 서버가 있으며, 모든 서버에 Mongos 데몬을 설치하여 사용할 수 없음 & 관리의 어려움 따라서 사용하고 있지 않음

<br/>

#### 3.2 L4와 getmore

Sharding에서의 L4 (Network Switch) 사용을 초기에는 권장했으나, **getmore 이슈** 가 있었음

MongoDB에서는 한번에 모든 데이터를 가져오는 것이 아니라 (예를 들어) 20개씩 불러오는데 처음에는 쿼리를 날리고 이후에는 getmore를 날려서 받아옴

**getmore는 세션처럼 연결됬던 곳에 또 연결이 되야 받아올수 있음.**

하지만 L4는 로드 밸런서이므로 해당 기능의 문제점이 생길 수 있음.

따라서 L4 사용을 중단.

<br/>

#### 3.3 mongos <-> Shard Commection

**mongos와 Shard사이 커넥션 문제가 있었음**

이 문제는 매우 중요한 문제이고 평소에도 많이 일어날 수 있기 때문에 해당 사에서는 이 문제를 꼭 고려해보길 바람.

원래 mongos는 최소 1개 그리고 최대 unlimited로 connection을 맺을 수 있게 되어있음.

**connection은 query보다 우선순위가 높아 connection이 들어오면 query는 lock에 걸림**

만약 서비스가 몰렸을 때 connection 요청이 많아 query에 lock이 걸려 몇 십초가 아닌 최대 몇 분까지 데이터가 조회되지 않았을 때가 있었음

이는 **default된 configuration을 변경하는 작업으로 처리** 할 수 있는데, 현재 네이버에서는 min 1 max 20으로 두어 사용하고 있음.

이렇게 사용하면 connection을 최대 20개만 맺고 이후의 connection은 무시함.

따라서 데이터 조회 동작이 빨라지는 효과를 얻을 수 있음.

이 configuration은 해당 사의 서버 사양, 데이터 크기 등등 여러가지 환경을 고려해 수정해야함.

<br/>

#### 3.4 nod.js driver

**node.js 모듈인 mongoose는 성능이슈로 권장하지 않음.**

node.js 3.x version은 커넥션 반환 이슈가 있기 때문에 node.js driver 2.x 사용을 권장

<br/>

#### 3.5 Storage Engine

WiredTiger Storage Engine만을 사용 & MMAPV1 및 3rd Party는 지원하지 않음

MMAPv1은 성능상의 문제가 있으며 3rd Party는 트러블 슈팅의 문제가 있음

<br/>

#### 3.6 Storage Engine - eviction problem

3.0, 3.2.x 이하 버전에서 WiredTiger 엔진 사용시 eviction 이슈가 발견

+) **eviction이란 Memory Buffer에서 오래된 데이터를 삭제하는 작업**

따라서 이슈가 해결된 3.2.11또는 3.4 버전 이상을 권장하며, 만약 3.2 이하라면 WiredTiger가 아닌 MMAPv1을 권장

<br/>

#### 3.7 Storage Engine - CheckPoint

**checkpoint란 memory buffer와 disk 사이의 데이터 불일치를 해소하기 위해 memory > disk로 data sync를 하는 작업**

WiredTiger 스토리지 엔진, 샤프 체크포인트 방식

체크포인트가 실행되는 시점에 **한번에 디스크 쓰기가 발생하여, Write Heavy한 환경에서는 Checkpoint 성능이 하락**

주기적으로 disk i/o가 높아진다면 checkpoint 문제일 가능성이 높음

<br/>

#### 3.6 & 7 eviction & CheckPoint

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/MongoDB%20Logic.png" height="300px"/>

위의 그림을 보면 어떻게 DB가 동작하는지 설명되어있다.

우선 Client가 쓰기 쿼리를 보내면 DB는 바로 Disk로 가는게 아닌, Buffer Memory에 써놓는다.

이때 **Buffer Memory에 있는 데이터와 Disk 데이터의 차이를 Dirty Page라고 부른다.**

그리고 Buffer Memory에 써 놓는 것 뿐만 아니라 **Journal log** 에 따로 파일에 데이터를 써놓는다.

Journal log는 만약 buffer의 데이터를 잃었다면 역으로 Journal log를 buffer에 써 데이터 복구가 가능하다.

여기서 Checkpoint가 발생하면 WiredTiger는 Buffer Memory에 있는 데이터를 모두 Disk로 복제한다.

밑에 Eviction에서 사용하지 않는 데이터들을 모두 삭제한다.

<br/>

### 3.8 Background Index

Mongodb는 Background Index가 가능하다. 이것은 RDBMS의 online index create와 같다.

Background Index는 Indexing을 Background에서 하는 작업이다.

**내부적으로 매우 짧은 시간을 주기로 인덱스 생성, 생성 중단, 쿼리 수행 과정을 반복한다.**

인덱스 생성 process시 db lock이 유발되어 쿼리 지연이 발생하므로 background Index는 새벽에 진행해야한다.

<br/>

### 3.9 Compact

컬렉션의 모든 데이터와 인덱스를 다시 작성하고 조각모음을 수행하여 불필요한 디스크 공간을 해제하는 작업이다.

작업 중 질의 수행이 안되기 때문에 서비스를 제외하고 진행해야한다.

하지만 네이버에서는 이 활동을 진행하지 않고 있다. (권장하고 있지만)

<br/>

### 3.10 Balancer

MongoDB의 Chunk Migration은 많은 비용이 든다.

여러 이유로 Balancing 작업이 실패할 수 있어 Config Server에서 Change log를 자주 확인해야하고, 응답속도에 민감한 서비스는 새벽시간에만 수행해야한다.

<br/>

### 3.11 Clustered Indexing

Clustered Index 란 해당 key값을 기준으로 실제 데이터가 정렬되어있는 것인데

예를 들어 네이버 라는 조회가 많다면, 네이버를 기준으로 데이터를 정렬하여, 네이버로 clustered된 데이터들을 순서대로 따라들어가서 조회하는 것이다.

원래의 쿼리는 네이버라는 값을 full scan하여 데이터를 조회한다.

**하지만 Mongodb에서는 Clustered Index가 없기 때문에 Clustered Index 조회 방식에는 사용하지 않는다.**

<br/>

### 3.12 Unique Index

**Sharding 환경에서 unique Index는 전체 Shard에서 Unique하지 않다.**

왜냐하면 Shard 끼리는 독립적이므로 Shard 안에있는 Index는 중복될 수 있다.

**따라서 DB내에서 Unique를 보장하기 위해서는 Sharding Key값이 필요하다.**

<br/>

### 3.13 개인 정보 - 전자금융거래법

법적 조치 대상에 해당하는 Data Platform으로 MongoDB를 사용하고 있음

법적 요건을 지키기 위해서는 여러 영역을 확인해야하는데, DB영역의 법적 조건 (IP 기반 access control)을 지키기 위해서 MongoDB 3.6 Version의 **AuthenticaitonResitrictions 기능** 을 사용중이다.

bind_ip라는 것을 혼동하는 사람이 많은데, **Bind_IP는 해당 IP가 DB접속이 가능한 걸 파악하는 것뿐** 이다.

**DB ACL이 해당 ip를 막아주는 기능** 이다.

<br/>

### 4. 개인적으로 바라보는 MongoDB의 장단점과 전망

- 2018-10-11 아직까지는

- Checkpoint 등 일부 성능상의 문제점 해결이 시급

- Mongos <->  Shard 사이의 커넥션 안정화

- 한글 전문 검색 문제 해결 필요

- wiredtiger 엔진에서 B-tree 이외의 LSM도 지원이 필요

<br/>
<hr/>
<br/>

## 쿠팡 서비스 클라우드 마이그레이션

<br/>

### * 2016년 여름

#### 쿠팡 서버 상태
- 100개의 microservice
- 목동 IDC, 분당 IDC

#### 문제점
- 추가 및 확장 진행 시간
  - 확장을 하려면 서버 구매, 요청 등 최소 6개월의 시간이 걸림
- 확장하지 못해서 장애 발생

<br/>

### * 클라우드 이전의 원칙

- 확장성을 위해 클라우드로 이전 (Scalability)
- 서비스는 무중단으로 이전한다. (Availability)
- 고객에게 만족도에 영향을 주지 않는다. (Performances)

<br/>

### * 클라우드 이전 전략

- **Roman Ride**
  - Roman Ride란 두개의 말에 다리를 올려놓고 말을 타는 것
  - 데이터 센터와 클라우드 동시 운영
- 리스크 최소화
  - 작은 변경
  - 변경에 이상이 있을 시 바로 rollback

<br/>

### * 클라우드 이전 준비

#### Dynamic Routing

##### DB Connection Manager

- 공통 라이브러리 형태
- Dynamic Config
- 상태모니터링과 조작을 위한 Admin
- 빠른 rollback 지원

##### DB 이관 순서

- DB Replication
- Read DB 연결 이동
- Write DB 연결 이동

##### Write 기능 일시 실패

- Conflict를 막기 위한 전략
- microservice들의 retry를 활용
- Long Transaction 강제 실패

##### API G/W를 이용한 트래픽 조절

조금씩 데이터를 옮기고 그걸 테스트 해보는 형식

기존의 데이터에서 일부분의 데이터를 불러오는 API만 변경

그렇게 변경하려면 API G/W가 필요

- 기존 API G/W를 활용
- 2개의 Domain Name을 사용해 트래픽 조절
- 빠른 rollback 지원

##### 마이크로서비스 클라우드 이관

- 트래픽이 작고 영향도가 낮은 것부터 이관
- 0~100%까지 트래픽 Ramp-up
- 빠른 rollback
- instance size 이슈
- load balancer warm-up 이슈

<br/>

#### Canary Testing

Canary란 꽃 종류 중 하나인데, 탄광 작업시 일산화탄소가 많으면 Canary를 이용하여 테스트 하는 것으로 비롯된 테스트 방식

##### Blue Green Deployment

최신 버전의 서버와 오래된 버전의 서버를 두어 그 서버 앞에 Load Balancer (HA Proxy)를 두고 최신 버전의 서버로 옮겼다가, 만약 에러가 나면 바로 오래된 버전으로 변경하는 배포 방법

- 무중단 배포
- 빠른 rollback 지원

- 기존 환경과 비교하여 테스트 진행
- 10분간 테스트를 진행
  - metric 정보 비교
  - cpu, memory, load 등 비교

<br/>

#### Log 수집 및 저장

##### ELK Stack

- Elastic Search, Logstack, Kibana Dashboard
- docker image 형태
- app, metric, syslog 수집
- custom log는 공통 디렉터리 수집

##### 로그 저장 & 분석

- Object Storage
- 압축, 라이프 사이클 적용

<br/>

### * 현재 쿠팡 서비스 상태

- 클라우드 이동 완료
- 200개의 microservice
- 5000대의 인스턴스

- 추가 및 확장 리드 타임 감소
- 확장관련 장애 감소

- 313 release/day
- 300개의 micro microservice
- 10000대의 instance
- 18000000 metric/Day
- 7000000000 req/day

#### 새로운 문제 발생
- 전파되는 장애
  - 낮아지는 SLA
  - 해당 장비에서 장애가 발생하는 것이 아니라 장애가 전파됨
- 예상치 못한 곳에서 발생하는 장애
  - Noisy Neighbor problem
    - 공용 자원, 클라우드 서비스 제공 자원
  - 자동화와 장애

```
Noisy Neighbor problem
: Noisy neighbor is a phrase used to describe a cloud computing infrastructure co-tenant
that monopolizes bandwidth, disk I/O, CPU and other resources
and can negatively affect other users' cloud performance
```

<br/>

### * 마이크로서비스와 클라우드를 통해 배운 것들

#### 모든 곳에서 실패 가능

**모든 것을 리소스로 생각하고 대피 필요**

- Retry, Fallback, Circuit Breaker

+) Circuit Breaker

여러 서비스가 API나 RPC로 연결되어있을 때, 이 네트워크 중 하나라도 응답을 하지 않는다면, **의존성이 있는 서비스 모두가 멈출 가능성** 이 있다.

그리고 그 근본적인 원인을 찾을 때까지 오랜 시간이 걸린다.

따라서 네트워크 장애시, **가장 중요한 기능에는 영향이 가지 않도록 장애 서비스가 발생한 서비스에 대한 접속을 차단할 필요** 가 있다.

이 접속을 차단하는 시스템을 자동화 한것이 Circuit Breaker이다.

#### 오작동 하는 서비스 연동 중지

- 장애 전파 방지
- 빠르게 실패하고 자동 회복
- 자체 솔루션 Hystrix (Netflix에서 개발해 사용 중인 오픈소스로, 원격 시스템이나 서비스를 호출하는 구간을 격리해 관리하고 모니터링해주는 라이브러리)
  - 중앙 관리, 분산

#### 예측 못하는 것들을 예측하라

##### Fault Injection Testing

- 복구 기능 테스트
- 약점 찾아내기
- Chaos Engineering
  - **Chaos Monkey (AWS 에서 제공되는 서비스로 클라우드 내에서 Auto Scaling Group 을 찾고, Instance 를 종료하는 서비스)**

<br/>

### * 혼돈 속에서 살기

#### 장애 채널 스케치
- 복잡한 시스템 상황에서 상태 확인이 어려움
- 모든 서비스 관계를 알기 어려움
- 각자가 개발한 시스템을 각자가 운영하고 있기 때문에 자신의 서버가 아니면 해당 상황을 실시간으로 알기 어려움

#### 안정 상태 찾기
- 주문 결제가 가장 중요한 서비스 이므로 주문 결제 카운트
- 서비스의 건강도를 측정
- 주기 적극 활용
  - 매달 1일 00시
  - 일요일 밤 23:59
  - 매일 23:59
에 체크하여 확인

#### 변경 내역 확인하기
- 각 서비스의 상태
- 배포 이력
- 인프라 변경 이력 (dns, security, auth)

<br/>

### * Auto Scaling

원래는 이벤트가 있을 때마다 scale out을 사람이 직접 함

그리고 이벤트 이후 scale down 또한 수동으로 진행

따라서 요청에 따라 자동으로 scale이 조절되는 것이 필요

- 요청에 따라 자동 조절
- 이벤트 준비 시간 단축
- Target Tracking Policy
  - 매트릭 정보 (CPU, Request 등)

#### 폐기 가능

- 빠른 시작과 빠른 정상 종료 보장
  - 시작이 오래 걸리면 Auto Scaling이 Traffic을 따라가지 못함
  - 정상 종료가 오래 걸리면 새로운 배포시 리소스 문제 발생
- 빠르게 늘리고 천천히 줄인다.

<br/>

### * 다른 장애로 부터 배우기

- 대용량의 복잡한 분산 시스템
- 끊임없는 변화
- 지속적 안정화

<br/>

### * 장애 리포트

#### 타임라인
- Detection에 걸리는 시간
- 원인을 찾는데 걸리는 시간
- 복구에 걸린 시간

#### 원인 찾기
- 고객 관점에서 5 why작성
  - 왜 고객이 주문을 하지 못했는가
  - 왜 고객이 주문 페이지에 접근하지 못했는가 등등

#### 재발 방지
- Poka-Yoke : 품질 관리의 측면에서 실수를 방지하도록 행동을 제한하거나 정확한 동작을 수행하게끔 하도록 강제하는 여러 가지 제한점을 만들어 실패를 방지하는 방법

#### Site Reliability Engineering
- Service Reliability를 책임
- 복잡한 장애 상황에서 컨트롤 타워
- 장애에 대한 지식 공유
- 장애 재발 방지 및 복구 자동화를 위한 노력

<br/>

### * 잘한것
- 작은 변화와 빠른 rollback
- 공통 배포 파이프라인 유지
- 만든 사람이 운영하는 문화
- 장애 관리 문화

<br/>

### * 다르게 해보고 싶은 것
- 복잡도 관리
- 도커 오케스트레이션 적용
- 클라우드 네이티브
