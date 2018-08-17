# Web API 오류 해결

## Version 호환성 문제

1. MAC에서 Project 와 Library를 생성하였을 때 Project와 Library의 Version이 맞지 않아 고생했다.


이때 해결방법은 Visual Studio Code Editor를 이용해서 프로젝트를 연 후 ``이름.csproj`` 이라는 파일을 찾아 ``<TargetFrameworkVersion>v4.7</TargetFrameworkVersion>``을 맞춰주면 된다.

2. package의 Version Error는 낮은 Version을 install하거나 Version 호환성을 검색해서 적용시키면 된다.

3. package를 설치할 때 Compiler의 Version Error가 날때가 있다.
```
Install-Package Microsoft.Net.Compilers -Version 2.8.2
```
로 새로 Install해주면 에러가 사라진다.

<br/><hr/><br/>

## MySql Connection 문제

1. 처음에는 SqlConnection을 이용해서 개발하여 Sql Server로 자꾸 연결을 했다.
Mysql Connection을 이용하면 완벽하게 돌아간다.
2. Mysql은 Configuration을 작성하는 방법이 다르다.
```
server=localhost;port=3306;database=dbName;user=root;password=password
```
3. Mysql Connection에서 host를 찾지 못한다는 에러가 떴다.
Configuration을
```
Server=127.0.0.1;Port=3306;Database=db;Uid=root;Pwd=password
```
로 변경하였더니 됬다.
위의 방법이 좀더 보편적이라는데 내가 보기에는 지멋대로..
이렇게 개발해도 되려나.. 싶다..
왜 갑자기 되지..? 이해가 안가네