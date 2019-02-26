<br/>

# Git Commit 내역 정리하기

## rebase

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/1.develop_branch_deploy.png" width="300px"/>

<br/><br/>

위와 같이 commit 내역이 있다고 가정하자. 

갑자기 배포 날짜가 정해져 1차 기능까지 즉 commit id 중 중간인 `b977977`까지 master에 merge 해야 했다. 

하지만 배포를 위한 작업을 안해놓아서 작업을 또해서 중간에 커밋을 넣어야하는 상황이 생겼다.

<br/>

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/2.develop_branch_new_commit.png" width="300px"/>

<br/><br/>

따라서 새로운 기능을 생성하고 해당 branch에 올렸다. 그럼 위와같이 맨 위에 `4a605bf`라는 새로운 커밋이 쌓인게 보일것 이다.

위의 커밋을 이제 배포할 커밋 즉 `b977977` 위로 올리고 `4a605bf`까지 master에 merge하면 된다.

`$ git rebase -i HEAD~20` : HEAD부터 이전 20개의 Commit 내역을 보여준다. 

```
pick 4a605bf 새기능
pick b7f1e83 Message
pick 66c8fb5 Message
pick b977977 1차 배포 기능
... 등등
```

이런 식으로 변경하고 싶은 곳으로 옮긴다.

```
pick b7f1e83 Message
pick 66c8fb5 Message
pick 4a605bf 새기능
pick b977977 1차 배포 기능
... 등등
```

<br/>

그러면 Conflict 가 나거나 rebase를 할 수 있거나 등등 파일이 변경될 것이다. 

이렇게 Rebase를 하면 `4a605bf` 내역이 하나씩 위의 커밋과 충돌나는 것이 있는지 확인한다고 한다.

Confilct를 해결하면 아래의 명령어를 실행한다.

`$ git add`

`$ git rebase —continue` : 계속해서 Rebase를 진행한다.

`$ git push` : 모든 문제가 해결됬으면 github에 올려준다.

이제 원하는 커밋 내역으로 돌아왔다.

<br/>

## merge

이제 해당 커밋을 master로 merge해야한다.

물론 처음에도 공부했지만, 까먹은 나의 머리를 위하여.. 

git merge option에 관련한 이미지가 아래에 있다. 

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/git_merge_option.png" height="700px"/>

<br/><br/>

우리의 master branch에서는 `--no-ff` 를 이용하여 merge한다.

`$ git checkout master` : master branch로 checkout한다.

`$ git merge --no-ff commit-id` : --no-ff 옵션을 주어 해당 커밋을 merge한다.

위와 같이 수행하면 아래처럼 그래프가 그려진것을 볼 수있다. 

아래의 commit 내역은 위의 커밋과는 다르지만, 그려진 그래프만 보면된다.

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/3.branch_merge_result.png"  width="300px"/>

<br/><br/>

merge하면서 커밋내용을 잘못 작성하여 변경해야했다. 

`$ git commit --amend` : 이전의 커밋 내용을 수정한다.

`$ git push` : 수정 후 다시 올려준다.

<br/><hr/><br/>

# EC2

1. Instance를 생성한다.
2. Route53 : Domain을 할당한다. 

> CNAME : Canonical Name의 줄임말로 하나의 **도메인 이름의 또 다른 이름** 으로 생각하면 됩니다.

> A Record : domain name에 하나의 IP Address가 있음(새로운 IP 할당)을 의미합니다. 

3. ElasticIP 부여 : 탄력적 주소로 외부에서 Public IP로 쓸 고정적 IP가 필요한대 EC2는 인스턴스를 중지하거나 재부팅하면 새로운 IP가 할당된다. 이를 방지하기 위해 **고정적 IP** 인 ElasticIP를 할당한다.

4. 보안 그룹 (인바운드)
    - SSH : 22 port
    - HTTP : 80 port
    - Postgresql : 5432 port

<br/>

# RDS

1. 보안 그룹 (인바운드)
    - Postgresql : 5432 port

<br/><hr/><br/>

# nginx, wsgi 개념

참고 : [nginx, wsgi 개념](https://wayhome25.github.io/django/2018/03/03/django-deploy-02-nginx-wsgi/)

<br/><hr/><br/>

# Ubuntu에 환경 설정하기

<br/>

## alias 설정

`$ echo "alias python='python3'" >> ~/.bashrc`

`$ echo "alias pip='pip3'" >> ~/.bashrc`

`$ source ~/.bashrc` : 쉘 스크립트에 적용한다.

<br/>

##  파이썬 가상환경 패키지 설치

`$ sudo apt-get update`

`$ sudo apt-get install python3-pip -y`

`$ sudo apt-get install python3-venv -y`

`$ sudo pip3 install --upgrade pip`

<br/>

## Django 파일 가져오기
`$ git clone github-url`

<br/>

## 가상환경 준비
(프로젝트 안에서 가상환경을 생성했다.)

`$ python -m venv [venv_name]`

`$ pip install -r requirements.txt`

`$ python manage.py makemigrations`

`$ python manage.py migrate`

`$ python manage.py createsuperuser`

`$ python manage.py collectstatic`

<br/>

현재 경로는

```
$ home/ubuntu/sinabro-django : 이 경로에 manage.py, project, app, 가상환경 등이 있다.

$ home/ubuntu/sinabro-django/sinabro : settings.py, wsgi.py 등이 있는 프로젝트 폴더이다. (startproject로 생성한 프로젝트)
```

`sinabro-django` 를 **장고폴더**,

`sinabro` 를 **프로젝트**, 

`/home/ubuntu`를 **기본경로**라고 명명한다.

<br/><hr/><br/>

## uWSGI 설치 및 설정

`$ sudo apt-get install python3-dev`

`$ pip install uwsgi` : 가상 환경 안에서 실행한다.

아래의 cli 명령어를 입력하여 해당 서버에서 실행되는지 확인한다. 

```
uwsgi \
--http :8000 \
--home 기본경로/장고폴더/가상환경이름 \
--chdir 기본경로/장고폴더 \
-w 프로젝트.wsgi
```

`$ sudo mkdir -p /etc/uwsgi/sites` : `-p` 옵션 > 상위 경로도 함께 생성

`$ sudo vi /etc/uwsgi/sites/프로젝트.ini`

```
[uwsgi]

base=기본경로
project=프로젝트

chdir=%(base)/장고폴더
home=%(base)/장고폴더/venv
module=%(project).wsgi:application

master=true
processes=2

socket=/tmp/%(project).sock
chmod-socket = 666
vacuum=true
```

`$ uwsgi --ini /etc/uwsgi/sites/프로젝트.ini` : 해당 파일을 한번 실행시켜 본다.

<br/>

### 파일 설명

- chdir: project root 경로

- module : wsgi:applicaion

- home: 가상 환경의 경로

- vacuum: 서버가 멈췄을 때 자동으로 sock 파일을 삭제하는 옵션

- master: 마스터 프로세스 세팅 여부

- processes: 프로세스 수

<br/>

## uWSGI Service 실행

`$ sudo vi /etc/systemd/system/uwsgi.service` 

```
[Unit]
Description=uWSGI Emperor service

[Service]
Environment = LANG=ko_KR.utf8
Environment = LC_ALL=ko_KR.utf8
Environment = LC_LANG=ko_KR.utf8

ExecStart=/home/ubuntu/장고폴더/가상환경/bin/uwsgi --emperor /etc/uwsgi/sites
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```

`$ sudo systemctl start uwsgi.service` 

`$ sudo systemctl enable uwsgi.service` 

`$ systemctl status uwsgi.service` 

만약 위를 실행하다가 오류가 날 경우 로그를 확인한다. 

`$ journalctl -xe` 

<br/><hr/><br/>

## nginx

`$ sudo apt-get install nginx -y`

`$ sudo vi /etc/nginx/sites-available/프로젝트` 

```
server {
    listen 80;
    server_name 서버도메인 www.서버도메인;

    location = /favicon.ico { access_log off; log_not_found off; }

    location /static {
        alias /home/ubuntu/장고폴더/프로젝트/static;
    }

    location /media {
        alias /home/ubuntu/장고폴더/프로젝트/media;
    }

    location / {
        include        uwsgi_params;
        uwsgi_pass     unix:/tmp/프로젝트.sock;
    }
}
```

현재 Django에 아래와 같이 STAIC과 MEDIA 경로가 잡혀있기 때문에 static과 media가 경로와 위와 같이 설정된다.

```
STATIC_ROOT = os.path.join(BASE_DIR, 'static')

MEDIA_ROOT = MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

<br/>

`$ sudo ln -s /etc/nginx/sites-available/프로젝트 /etc/nginx/sites-enabled/` 

`$ sudo nginx -t` : nginx를 test 한다. 

`$ sudo systemctl start nginx`

`$ sudo systemctl enable nginx`

`$ sudo ufw allow 'Nginx Full'`: nginx 방화벽을 열어준다. 

<br/>

### nginx log 확인

`$ sudo tail -f /var/log/nginx/error.log`

`$ sudo tail -f /var/log/nginx/access.log` 

<br/><hr/><br/>

## Welcome To nginx 의 지옥

배포를 했는데 계속 Welcome to nginx가 나왔다.

처음에는 nginx와 uwsgi socket의 연결문제라고 생각했다. 

하지만 구글에 쳐보니 nginx 설정이 잘못되었다고 했다.

무조건 설정은 잘했는데, 왜 잘못됬지.. 생각해보니 거기 default 파일이 있었다.

들어가서 확인해보니 welcome to nginx가 있는 index.html파일이 있었다. 

즉 nginx는 지금까지 이 파일만 서빙했던 것이다.

그래서 어떻게 default가 아닌 내가 설정한 파일을 잡을까 검색해본 결과 정답이 나왔다.

`$ sudo rm /etc/nginx/sites-enabled/default`

바로 site-enabled의 default를 지워버리는 것이다.

그러면 서빙이 잘된다.

오 하느님..

<br/><hr/><br/>

### [ubuntu 한글 세팅](http://blog.naver.com/PostView.nhn?blogId=david_shkim&logNo=220920954409&categoryNo=0&parentCategoryNo=0&viewDate=&currentPage=1&postListTopCurrentPage=1&from=postView)

`$ sudo apt-get install language-pack-ko` : 한글팩 설치

`$ sudo locale-gen ko_KR.UTF-8` : locale-gen 한글로 세팅

`$ sudo vi /etc/environment` 수정 

```
LANG="ko_KR.UTF-8"
LANGUAGE="ko_KR:ko:en_GB:en"
```

`$ sudo vi /etc/profile` 파일 가장 마지막 줄

```
LANG="ko_KR.UTF-8"
```

`$ sudo vi /etc/default/locale`

```
LANG="ko_KR.UTF-8"
LANGUAGE="ko_KR_UTF-8"
LANG_ALL="ko_KR.UTF-8"
`
``