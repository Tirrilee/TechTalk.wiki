## 1. EC2에서 Ubuntu 16.04 버전 서버를 준비
## 2. Nginx 설치

```
$ sudo apt-get update
$ sudo apt install nginx
$ sudo service nginx start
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

#### yarn 설치

```
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
$ sudo apt update
$ sudo apt install yarn
```

#### pm2 설치

```
$ sudo npm install -g pm2
$ sudo yarn global add pm2
```

## 4. git pull

> 화이팅

```
$ cd youwho-next && npm install
```

## 5. 권한 부여 (이부분 하지않아야함)

> git pull 한 디렉토리로 이동해서 `sudo chmod -R 777 .` 

## 6. pm2 실행

```
$ sudo pm2 start npm --name "{app_name}" -- run {script_name}
// 예시
$ sudo pm2 start npm --name "youwho" -- run deploy
$ sudo pm2 start ./src/index.js --name vhract
// 진행상황 확인
$ pm2 show youwho
```
여기까지 되면 [ip]:8081로 접속 가능... 여기서 부터 Nginx

## 7. NGINX 세팅

`/etc/nginx/conf.d` 여기로 가서 새로운 파일 생성 .. 아무거다 됨. 저의 경우 `youwho-next.conf`로 만듬

```
server {
  listen 80;
  server_name your_domain.com;
  location / {
    proxy_pass http://localhost:8081;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
   }
}
```
## 참고
- https://willandskill.se/en/setup-a-next-js-project-with-pm2-nginx-and-yarn-on-ubuntu-18-04/
- https://pm2.keymetrics.io/docs/usage/pm2-doc-single-page/
- https://medium.com/today-i-learned-chai/setup-node-js-application-with-pm2-and-nginx-72840f44ea73