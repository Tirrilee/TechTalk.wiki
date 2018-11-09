# VirtualBox Linux를 localhost에서 연결하기

<br/>

## 1. local의 ip확인

``$ ipconfig`` 의 **Ipv4 주소** 를 가져온다

<br/>

## 2. VirtualBox

VirtualBox에서 localhost에서 연결을 원하는 것에서 오른쪽 클릭 > 설정 > 네트워크

``NAT 네트워크`` 의 고급으로 가면 ``포트포워딩`` 을 할 수 있다.

- 호스트 ip: 에 위에서 찾은 ip
- 호스트 포트 : 자신이 원하는 포트
- 게스트 ip : 비워놓는다.
- 게스트 포트 : 22

<br/>

## 3. Virtual Box에서 인터넷 연결 확인

``$ ping 8.8.8.8`` 을 했을 때 ``Network is unreachalbe`` 이라는 문구가 뜨면 연결되지 않은 것이다.

``$ ip addr`` 을 입력해서 현재 어떤 네트워크 장치가 실행되고 있는지 알 수 있다.

``eth0`` 는 랜카드가 연결된 네트워크 장치인데 보통 한개의 서버에는 최대 2개의 네트워크 장치가 연결될 수 있기 때문에 최대 2개까지 즉 ``eth0`` ``eth1`` 이 연결될 수 있다.

``$ cat /etc/sysconfig/network-scripts/ifcfg-enp0s3``

을 치면 현재 네트워크의 정보를 받을 수 있는데 부팅시에 eth0가 시작되지 않도록 하는 ``ONBOOT=no`` 로 설정되어있다.

이를 ``on`` 으로 변경시켜주고, ``$ service restart network`` 를 해서 network 재설정을해 설정이 완료되도록한다.

``$ ifup enp0s3``

를하면 ``enp0s3`` 을 up 즉 실행시키는 것이다.

``enp0s3`` 은 가상서버의 네트워크 디바이스이다.

> enp0s8 : 인터넷과 외부에서 접속할 수 있는 유동 IP / VirtualBox에 할당된 IP
> enp0s3 : 관리용 네트워크로 Dashboard와 접속 가능 (openstack에서) / 실제로 네트워크와 연결되는 장치

+) ``enp0s3`` 과 ``eth0`` 의 차이?

ubuntu 15 version 이상부터는 ``eth0`` 가 사라지고 ``enp0s3`` 이 사용된다.
즉 eth0와 enp0s3은 **같은 의미** 이다!!!!

``$ ip a``

을 입력하면 현재 ``enp0s3`` 이 실행된것을 볼 수 있다. 즉 ``eth0`` 가 up이 된것을 확인할 수 있다.

``enp0s3`` 에서 inet을 보면 virtualbox의 기본 ip인 ``10.0.2.15`` 로 잡혀있는 것을 볼 수 있다.

자 이제 모든 설정을 완료했으니, 다시 vm을 다시 시작한다!!

<br/>

## 4. localhost에서 ping을 날려 접속 확인하기

``$ tcping ip port`` : tcping 을 설치하여 해당 포트로 ping을 날려보았다.

그렇면 port가 열려있는 것을 확인할 수 있다!!!!

그럼 이제 접속을 해보자!!!

``$ ssh root@ip -pPort`` (예 : ``$ ssh root@192.168.0.8 -p1022`` )

접속 성공!!!!