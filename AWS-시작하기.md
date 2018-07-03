# AWS 시작하기

자 이제 AWS를 시작해봅시당!

<br/>

## 환경 생성 (.NET Framework 기준)

일단 기본적으로 ``계정을 생성 > 콘솔에 로그인 > 웹앱 구축``으로 들어갑니다.

이후부터는 
[자습서: AWS Elastic Beanstalk를 사용하여 .NET 샘플 애플리케이션을 배포하는 방법](https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/create_deploy_NET.quickstart.html)에서 정보를 가져왔습니다.

<br/>

먼저 Elastic Beanstalk 콘솔에서 새 애플리케이션 생성 마법사를 사용하여 애플리케이션 환경을 생성합니다. **[Platform]** 에서 **[.NET]** 을 선택합니다.

<br/>

### 환경을 시작하려면(콘솔)

1. 미리 구성된 다음 링크를 사용하여 **[Elastic Beanstalk 콘솔](console.aws.amazon.com/elasticbeanstalk/home#/newApplication?applicationName=tutorials&environmentType=LoadBalanced)** 을 엽니다. 

2. **[Platform]** 에서 애플리케이션에서 사용하는 언어에 맞는 플랫폼을 선택합니다.

3. **[Application code]** 에서 **[Sample application]** 을 선택합니다.

4. **[Review and launch]** 를 선택합니다.

5. 사용할 수 있는 옵션을 검토하십시오. 옵션에 만족하는 경우 **[Create app]** 을 선택합니다.

환경이 가동되어 실행 중인 경우, 해당 애플리케이션이 데이터 저장에 사용하는 Amazon RDS 데이터베이스 인스턴스를 추가합니다. **[DB engine]** 의 경우, **[sqlserver-ex]** 를 선택합니다.

<br/>

### 환경에 DB 인스턴스를 추가하려면

1. Elastic Beanstalk 콘솔을 엽니다.

2. 해당 환경의 관리 페이지로 이동합니다.

3. **[Configuration]** 을 선택합니다.

4. [데이터베이스] 구성 카드에서 [수정]을 선택합니다.

5. DB 엔진을 선택하고 사용자 이름과 암호를 입력합니다.

6. [Save]를 선택한 후 [Apply]를 선택합니다.

<br/>

### mysql workbench에 연결하기

일단 AWS를 만들면 자신의 연습용 디비를 백업해서 올려야 합니다. 하지만 아무런 설정도 하지 않으면 mysql workbench에 연결되지 않습니다. 이는 **inbound** 즉 밖에서 안으로 들어오는, 외부의 사용자가 내 서버에 접속하는 bound를 열어 놓지 않았기 때문입니다.

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/1.%20AWS%20%E1%84%89%E1%85%B5%E1%84%8C%E1%85%A1%E1%86%A8%E1%84%92%E1%85%A1%E1%84%80%E1%85%B5.png"/>


1. 위의 그림이 뜨는 페이지에서 ``모든 서비스 > EC2`` 를 클릭합니다.

2. EC2 대시보드에서 ``네트워크 및 보안 > 보안 그룹`` 을 선택합니다.

3. 여러가지 그룹들이 나오는데 Database 관련 그룹명을 클릭하면 아래에 설정을 하는 탭이 나타나게 됩니다.

4. ``인바운드 규칙`` 에서 ``유형 : 모든 트래픽``, ``프로토콜 : 모두``, ``포트 범위 : 모두``, ``소스 : 0.0.0.0``으로 설정해줍니다. (소스는 0.0.0.0/0, ::/0 이렇게 두개가 생성됩니다.)

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/2.%20DB%20%E1%84%8B%E1%85%B5%E1%86%AB%E1%84%87%E1%85%A1%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%83%E1%85%B3%20%E1%84%80%E1%85%B2%E1%84%8E%E1%85%B5%E1%86%A8.png"/>


5. 적용을 하고 DB에 들어갑니다.

6. DB 정보는
```
host : AWS RDB endpoint (endpoint에서 뒤에 붙은 :3306은 포트번호이기 때문에 :와 함께 제외하고 넣어줘야합니다.)
id   : 개발자가 만든 계정
pw   : 개발자가 설정한 패스워드
```

7. 완성!

테스트 용도로 인바운드 규칙을 모두 열어놓았지만, **Product에서는 어플리케이션이 있는 서버의 IP만 열어놓고 모두 닫아야** 합니다.
