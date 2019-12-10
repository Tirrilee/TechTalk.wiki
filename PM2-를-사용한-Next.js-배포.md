## 1. EC2에서 Ubuntu 16.04 버전 서버를 준비
## 2. Nginx 설치

```
$ sudo apt install nginx
$ service nginx start
```

## 3. node, npm 라이브러리 설치

#### node 설치

```
// node 12.x 버전 설치
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

#### npm 설치

```
// yarn 으로 해도되는거 같음
$ sudo apt-get install npm
```

#### pm2 설치

```
$ sudo npm install -g pm2
```

## 4. git pull

> 화이팅

## 5. 권한 부여

> git pull 한 디렉토리로 이동해서 `sudo chmod -R 777 .` 

## 6. pm2 실행

```
$ pm2 start npm --name "{app_name}" -- run {script_name}
$ pm2 start npm --name "youwho" -- run deploy
// 진행상황 확인
$ pm2 show youwho
```
여기까지 되면 [ip]:8081로 접속 가능... 여기서 부터 Nginx

## 참고
- https://willandskill.se/en/setup-a-next-js-project-with-pm2-nginx-and-yarn-on-ubuntu-18-04/
- https://pm2.keymetrics.io/docs/usage/pm2-doc-single-page/
