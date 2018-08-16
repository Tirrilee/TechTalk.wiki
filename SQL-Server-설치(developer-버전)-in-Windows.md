## SQL Server 설치파일 다운로드
1. https://www.microsoft.com/ko-kr/sql-server/sql-server-downloads
2. 위 URL 접속해서 "Developer 에디션" 다운로드
3. SQLServer2017-SSEI-Dev.exe 실행
![image](https://user-images.githubusercontent.com/28642458/37649799-55d316de-2c76-11e8-9ea0-ea09cb6d5676.png)
4. 미디어 다운로드 선택 후 다운로드 시작
![image](https://user-images.githubusercontent.com/28642458/37649827-6e21e1c0-2c76-11e8-9366-7668e9d37a54.png)
5. 다운로드 폴더에서 SQLServer2017-x64-KOR-Dev.iso 다운로드 완료 확인

## SQL Server 설치
1. 다운로드 받은 SQLServer2017-x64-KOR-Dev.iso 파일을 드라이브로 탑재(마우스 우클릭 후 탑재 선택)
2. 탑재된 드라이브 내 setup.exe 실행 (예: E:\seteup.exe)
3. 설치 구성 요소 선택 
  - 제품키 : 무료버전 Developer 선택
  - 기능선택 
      - *데이터베이스 엔진 서비스*
      - *Fulltext 인덱스*
      - *클라이언트 도구 연결*
![image](https://user-images.githubusercontent.com/28642458/37650928-c55a0d34-2c79-11e8-882b-48b990043900.png)
  - 데이터베이스 엔진 구성
      - 인증모드 : 혼합모드 선택 (강력한 패스워드 입력 & 현재 사용자 추가 버튼 클릭)
      - 데이터 디렉터리 : D드라이브로 변경 추천
![image](https://user-images.githubusercontent.com/28642458/37651303-0f0993fe-2c7b-11e8-876a-890ceed992b1.png)
  - 설치진행 & 완료

## SQL Server 관리도구 설치
1. SQL Server Management Studio(SSMS) 다운로드
https://docs.microsoft.com/ko-kr/sql/ssms/download-sql-server-management-studio-ssms
위 사이트에서 한글용 다운로드
![image](https://user-images.githubusercontent.com/28642458/37650796-59e3e7b4-2c79-11e8-9e08-e0918e0c2c03.png)
2. SSMS-Setup-KOR.exe 실행해서 설치

## 추가설정(TCP 포트로 수신)
외부에서 연결을 받으려면 TCP 포트를 사용하도록 구성을 변경해야 함.
1. SQL Server 2017 구성 관리자 실행
![image](https://user-images.githubusercontent.com/28642458/37650209-9ab369a6-2c77-11e8-91e7-150ba5286007.png)
2. SQL 서버 네트워크 구성 > 프로토콜 -> TCP/IP 사용으로 변경(마우스 우클릭 -> 사용 클릭)
![image](https://user-images.githubusercontent.com/28642458/37650248-bd4e0962-2c77-11e8-86c7-92585b092089.png)
3. SQL Server 서비스 재시작(아래 그림참조. SQL Server 선택해서 마우스 우클릭 -> 다시시작 클릭)
![image](https://user-images.githubusercontent.com/28642458/37650625-cc9df9ee-2c78-11e8-9e5b-8f1e08ab3578.png)

## 윈도우 방화벽 오픈
https://docs.microsoft.com/ko-kr/sql/sql-server/install/configure-the-windows-firewall-to-allow-sql-server-access
위 포스트 참조
