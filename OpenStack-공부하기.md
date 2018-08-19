# Open Stack

Contributhon 2018에서 추천한 강의를 정리했습니다.

저는 Open Stack을 공부하고 있고, Open Stack 관련하여 총 16강의 강의를 정리할 예정입니다 :)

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

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/OpenStack%20%E1%84%80%E1%85%AE%E1%84%89%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%AD%E1%84%89%E1%85%A9.png"/>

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
<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Hybrid%20Cloud%20Platform.png"/>

<br/><hr/><br/>