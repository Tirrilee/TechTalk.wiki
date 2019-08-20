## 배포하기

- #### Refer

- [Nginx, uWSGI 배포-WIKIDOCS](https://wikidocs.net/6611)
- [배포하기-digital ocean](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-16-04)
- [Nginx 보안(우분투에서 암호화하기)](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04)
- [리버스 프록시란?](https://ko.wikipedia.org/wiki/%EB%A6%AC%EB%B2%84%EC%8A%A4_%ED%94%84%EB%A1%9D%EC%8B%9C)

- #### 시스템 환경

```
- Ubuntu 16.04

- Django 1.11

- nginx

- uwsgi
```

- ### Step

1. ##### 기본 스크립트 설정 및 가상환경 준비 

```shell
# 기본적인 명령어 alias 등록
$ echo "alias python='python3'" >> ~/.bashrc
$ echo "alias pip='pip3'" >> ~/.bashrc
$ source ~/.bashrc # 쉘 스크립트 적용

# 파이썬 가상환경 패키지 설치
$ sudo apt-get update
$ sudo apt-get install python3-pip
$ sudo apt-get install python3-venv
$ sudo pip3 install --upgrade pip

# 가상환경 준비
$ python -m venv [venv_name]
```

2. ##### 장고 프로젝트 준비

- python package 설치, 셋팅 파일 분기 등

3. ##### uWSGI 설치

```shell
# uWSGI 설치
$ sudo apt-get install python3-dev
$ pip install uwsgi

# uWSGI 서버 테스트
$ uwsgi --http :8080 --home /home/[user]/[env] --chdir /home/[user]/[project] -w [project].wsgi
uwsgi --http :8080 --home /home/ubuntu/movedot/venv --chdir /home/ubuntu/movedot/api-v1/project -w project.wsgi.dev
```

4. ##### uWSGI 옵션 파일(.ini) 추가 

```shell
$ sudo mkdir -p /etc/uwsgi/sites
$ sudo vi /etc/uwsgi/sites/[project].ini

# dir: /etc/uwsgi/sites/[project].ini -> 한 서버에 여러 Django 앱을 둘 경우 
# dir: /home/[user]/run/uwsgi/[project].ini -> 하나만 있을 경우 run 폴더에 바로 설정해도 무관 
```

```
[uwsgi]

base=/home/ubuntu/movedot
project=project
name=movedot

chdir=%(base)/api-v1
home=%(base)/venv
module=project.wsgi.dev

master=true
processes=2

socket=/tmp/%(name).sock
chmod-socket = 666
vacuum=true

daemonize = /var/log/uwsgi/access.log.@(exec://date +%%Y-%%m-%%d).gz
log-reopen = true
log-date = [%%H:%%M:%%S]
logfile-chown = ubuntu
logfile-chmod = 666
```

5. ##### uWSGI에 대한 서비스 스크립트 생성

`--emperor` 옵션으로 `uwsgi.ini` 파일이 들어있는 디렉토리를 지정한다.

```shell
$ sudo vi /etc/systemd/system/[project].service
```
```
[Unit]
Description=uWSGI Emperor service

[Service]
Environment = LANG=ko_KR.utf8
Environment = LC_ALL=ko_KR.utf8
Environment = LC_LANG=ko_KR.utf8

ExecStart=/home/ubuntu/movedot/venv/bin/uwsgi --emperor /etc/uwsgi/sites
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```

6. ##### uWSGI 서비스 등록 및 구동 확인

```shell
$ sudo systemctl start uwsgi
$ sudo systemctl enable uwsgi
$ systemctl status uwsgi
```
uwsgi 구동할 때 log 폴더 있는지 확인하고 구동하세요!!!!!!!!

7. ##### nginx 설정

1. nginx를 socket 서버로 설치하고 구성한다.

2. Server-block 설정 파일 추가

```shell
$ sudo apt-get install nginx
$ sudo vi /etc/nginx/sites-available/[project]
```
```
server {
  listen 80;

  server_name api.sinamon.io admin.sinamon.io sinamon.io;

  location = /favicon.ico { access_log off; log_not_found off; }

  location /media {
    proxy_http_version     1.1;
    proxy_set_header       Connection '';
    proxy_set_header       Authorization '';
    proxy_set_header       Host sinamonstaticserve.s3.amazonaws.com;
    proxy_hide_header      x-amz-id-2;
    proxy_hide_header      x-amz-request-id;
    proxy_hide_header      x-amz-meta-server-side-encryption;
    proxy_hide_header      x-amz-server-side-encryption;
    proxy_hide_header      Set-Cookie;
    proxy_ignore_headers   Set-Cookie;
    proxy_intercept_errors on;
    add_header             Cache-Control max-age=31536000;
    proxy_pass             https://sinamonstaticserve.s3.amazonaws.com/media;
  }

  location /static {
    proxy_http_version     1.1;
    proxy_set_header       Connection '';
    proxy_set_header       Authorization '';
    proxy_set_header       Host sinamonstaticserve.s3.amazonaws.com;
    proxy_hide_header      x-amz-id-2;
    proxy_hide_header      x-amz-request-id;
    proxy_hide_header      x-amz-meta-server-side-encryption;
    proxy_hide_header      x-amz-server-side-encryption;
    proxy_hide_header      Set-Cookie;
    proxy_ignore_headers   Set-Cookie;
    proxy_intercept_errors on;
    add_header             Cache-Control max-age=31536000;
    proxy_pass             https://sinamonstaticserve.s3.amazonaws.com/static;
  }

  location / {
    include        uwsgi_params;
    uwsgi_pass     unix:/tmp/sinabro.sock;
  }
}
```

```
server {
    listen 80;
    server_name api.dev.jangwon.io admin.dev.jangwon.io dev.jangwon.io;

    location = /favicon.ico { access_log off; log_not_found off; }

    location /media {
        alias /home/ubuntu/MoveDot/media;
    }

    location /static {
        alias /home/ubuntu/MoveDot/static;
    }

    location / {
        include        uwsgi_params;
        uwsgi_pass     unix:/tmp/mustrip.sock;
    }
}
```

3. 설정 파일 심볼릭 링크 연결

```shell
$ sudo ln -s /etc/nginx/sites-available/[project] /etc/nginx/sites-enabled
```

4. 구문 오류 체크 후 nginx 재시작

```shell
$ sudo nginx -t
$ sudo systemctl restart nginx
$ sudo systemctl enable nginx
```

5. 방화벽 액세스 허용

```shell
$ sudo ufw allow 'Nginx Full'
```

8. ##### SSL/ TLS를 사용 트래픽 보호하기.

- #### log Check

```
- syslog 파일 위치: /var/log/syslog

$ sudo systemctl status uwsgi
$ sudo tail -F /var/log/nginx/error.log
$ sudo tail -F /var/log/nginx/access.log
$ sudo journalctl -u uwsgi
```

- #### Trouble shotting

- ##### systemctl error시

- $ sudo systemctl status uwsgi 로 에러 확인 후 fix

```
Failed to start uwsgi.service: Unit uwsgi.service is not loaded properly: Invalid argument.
See system logs and 'systemctl status uwsgi.service' for details.
```

- ##### 502 bad gateway error시

- $ sudo tail -F /var/log/nginx/error.log 로 에러 확인

```
connect() to unix:/run/uwsgi/firstsite.sock failed (2: No such file or directory)
```

- #### 알아야 할 것!

```shell
$ pip install -U setuptools
$ sudo apt-get install build-dep python-psycopg2
$ pip install psycopg2-binary # 예전 버전에서 오류 발생
```

Postgresql : https://blog.leop0ld.org/posts/ubuntu-use-postgresql/

- ### Error

만약 Socket 파일이 생성되지 않는다! 하면 **uwsgi.service** 를 실행할 때 어떤 오류가 났는지 한번 보세요!

- ### Ubuntu 한글 세팅

https://beomi.github.io/2017/07/10/Ubuntu-Locale-to-ko_KR/

**한글 세팅을 하지 않으면 로그가 한글로 찍힐 때 오류가 납니다..**

- ### Ubuntu 외부 접속

1. AWS 5432 뚫기
2. https://moomini.tistory.com/90

- ### [VI 환경 변경](https://byd0105.tistory.com/7)
`$ sudo apt-get install vim`

`vi ~/.vimrc`

```
set autoindent
set smartindent
set cindent
set number
set showmatch
set tabstop=3
set shiftwidth=3
syntax enable
syntax on
```

- ### Magic install
```
$ pip install python-magic==0.4.15
$ sudo apt-get install libmagic-dev
```

