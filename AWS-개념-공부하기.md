##  ELB

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/ELB.PNG"/>

<br/>

ELB란 AWS가 제공하는 Cloud Service용 Software Load Balancer이다.

L4 Switch (Hardward Load Balancer) 지만 ELB는 Software Load Balancer 이다.

현재 TNDN에서 사용하는 HAProxy와 비슷하나 HAPoxy는 단독서비스이다.

ELB가 훨씬더 많은 기능을 제공하고 있는 데 그 기능은 아래와 같다.

```
1. 트래픽 분산
2. 자동 확장
3. 인스턴스 상태를 자동 감지해서 오류가 있는 시스템은 배제
4. 사용자 세션을 특정 인스턴스에 고정
5. SSL 암호화 지원
```
<br/>

이 중에서 ``사용자 세션을 특정 인스턴스에 고정`` 하는 부분이 궁금했다.

그 이유는 

1. 메모리를 재사용하는 경우
2. 한 개의 기능을 처리하는데 2개 이상의 Controller를 사용하는 경우

에 인스턴스를 고정한다고 한다.

<br/>

예를 들어 다운로드 기능을 사용할 때 A Controller를 사용하고 이후 B Controller를 사용해야한다고 가정하자.

만약 A Server에서 A Controller를 사용했다가 B Server로 바꾸게 되면 B Server에서는 A Server에서 처리했던 부분이 (메모리가) 존재하지 않아 해당 사항을 처리할 수 없게 된다.

따라서 위의 기능이 필요하다.

고정된 인스턴스를 연결할 때는 해당 브라우저를 닫을 때까지 연결하며

만약 cookie가 남아있다면 남아있는 곳으로 이동한다.

cookie가 남아있는 서버가 죽는다면 cookie와 관계없이 살아있는 서버로 옮기게 된다.

<br/><hr/><br/>