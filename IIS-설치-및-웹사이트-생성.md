## 1. IIS 설치 방법
  OS 설치시 IIS 를 설치하지 않았으면 아래 방법으로 설치해 줘야 한다.
  (Windows 7,8,10 기준. 서버 버전은 UI가 약간 다름)
  - 제어판 > 프로그램 > Windows 기능 켜기/끄기 선택
  - ``인터넷 정보 서비스`` 선택

![image](https://user-images.githubusercontent.com/28642458/38241705-e01af6fc-376d-11e8-9d0d-a5dfa1f7220d.png)

<br/>

## 2. IIS 관리콘솔 열기

 - 실행 대화 상자에서 IIS 관리자를 시작하려면
    - 실행창 (윈도우키 + R) 실행
    - 열기 상자에 ``inetmgr`` 를 입력한 다음 확인을 클릭합니다.

  - 관리 서비스 콘솔에서 IIS 관리자를 시작하려면
    - 실행창 (윈도우키 + R) 실행
    - 실행 텍스트 상자에 ``control panel`` 을 입력한 다음 확인을 클릭합니다.(제어판)
    - 제어판 창에서 클래식 보기를 클릭하고 ``관리 도구`` 를 두 번 클릭합니다.
    - 관리 도구 창에서 ``인터넷정보 서비스`` 를 두 번 클릭합니다.

![image](https://user-images.githubusercontent.com/28642458/38242079-d5257f78-376e-11e8-9bf7-6d14a5194dfa.png)

<br/>

## 3. 웹사이트 생성
  좌측 연결창에서 사이트 폴더에 마우스 우클릭해서 웹사이트 추가 선택
  필수정보 입력 (아래 이미지 참조)
  
![image](https://user-images.githubusercontent.com/28642458/38242600-29a1cc40-3770-11e8-8e44-8e9f9420391b.png)

* 여러사이트에서 **동일한 포트(80)를 사용** 하는 경우 반드시 **호스트이름(Host Header) 를 설정** 해야 한다.

<br/>

## 4. 웹사이트 정상 실행을 위한 필수 설정

- 실행 권한 설정
Web app directory > Properties > Security > Give permisions(read, execute, etc.) to IIS_IUSRS & IUSR.
You could find more information about ``IIS_IUSRS`` and ``IUSR`` by searching.

(웹소스 폴더에 권한 추가)

![image](https://user-images.githubusercontent.com/28642458/38242865-da02fdf2-3770-11e8-8a26-86c7b8ddab81.png)

<br/>

### IIS 8.0인 경우 (500.19 에러 나는 경우 해결 방법)
IIS > Server Name > Feature Delegation > Modules > Set Feature Delegation to ``Read/Write``

![image](https://user-images.githubusercontent.com/28642458/38242774-9bb55856-3770-11e8-9e2e-0209d8372a80.png)
![image](https://user-images.githubusercontent.com/28642458/38242780-a54f4354-3770-11e8-8415-830669cf1701.png)
![image](https://user-images.githubusercontent.com/8119328/44086936-23a1bfd4-9ff9-11e8-9b06-bed972ac5fda.png)

<br/>

### 혹시 .NET이 설치가 안됬다고 하면 확인

![image](https://user-images.githubusercontent.com/8119328/44086988-517954f8-9ff9-11e8-93cb-3b93ae0079ce.png)

<br/>

## localhost에서 설정하기

localhost에서는 위의 일을 모두 진행한 후에,

``C:\Windows\System32\drivers\etc\hosts`` 에서 서버에서 설정한 domain을 ``127.0.0.1`` 에 mapping 해준다.
