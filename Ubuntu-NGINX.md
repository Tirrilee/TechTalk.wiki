## update ubuntu instance

```bash
$ sudo apt-get update && sudo apt-get upgrade -y
```

## Installing Python3.6.x on AWS EC2 (ubuntu 16.04)

We will download the tar.xz file from official site and than manually install it. Before that we need to install some required dependencies.

### 패키지 설치

```bash
$ sudo apt install build-essential checkinstall
$ sudo apt install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
```

### Python 3.6 버전 설치

```bash
$ cd /opt && sudo wget https://www.python.org/ftp/python/3.6.6/Python-3.6.6.tar.xz
$ sudo tar -xvf Python-3.6.6.tar.xz
$ cd Python-3.6.6/
$ sudo ./configure
$ sudo make && sudo make install
```

### 다운로드 파일 삭제

```bash
$ sudo rm -rf Python-3.6.6.tar.xz
```

### Python 버전 확인

```bash
$ python3 -V
Python 3.6.6
```

## 어플리케이션을 위한 우분투 유저 세팅

Django itself is very secure framework, I agree. But web applications are still vulnerable. It is good practice to run your application as system users with limited privileges which has limited access to resources on your server. So in this section, we will be adding a new user & permission group to our EC2 instance.

### 우분투 시스템 그룹(RSP-dev)을 추가 하고 유저(Jangwon) 등록

```bash
$ sudo groupadd --system RSP-dev
$ sudo useradd --system --gid RSP-dev --shell /bin/bash --home /RSP-dev/Rspirit Jangwon
$ sudo passwd Jangwon
```
> 여기서 `Rspirit`은 Django 프로젝트 생성시 설정할 프로젝트 이름이다.

### 프로젝트를 저장할 폴더 생성

```
$ sudo mkdir -p /RSP-dev/Rspirit/
$ sudo chown Jangwon /RSP-dev/Rspirit/
```

### 설정한 그룹 외 유저들이 해당 폴더에 접근하지 못하도록 설정

```bash
$ sudo chown -R Jangwon:users /RSP-dev/Rspirit
$ sudo chmod -R g+w /RSP-dev/Rspirit
```

### 설정한 유저로 변경

```bash
$ sudo su - Jangwon

// 콘솔이 아래처럼 변경됩니다
Jangwon@ip-172-31-5-231:~$
```

## EC2에서 Python 가상환경에 Git을 통해 Django 앱 배포하기

Deploying your app using a virtual environment allows your app and its requirements to be handled separately. It is good practice to keep your app isolated.

Using the environment concept is handy when you are deploying more than one Django app on a single instance to keep them and their dependencies isolated from each other.

We will be creating a virtual environment in our system user (bunny) directory. Before that we will be installing git as a sudo user.

### Git을 설치하고 저장소에서 소스 불러오기

```bash
$ sudo apt-get install git
$ sudo su - Jangwon
// change to your repo https or ssh link
Jangwon@ip-172-31-5-231:~$ git init
Jangwon@ip-172-31-5-231:~$ git remote add origin https://github.com/wkddnjset/RSP-Django
Jangwon@ip-172-31-5-231:~$ git pull origin master
```

### 동일한 디렉토리에 Python 3.6 가상환경 설치

```bash
Jangwon@ip-172-31-5-231:~$ python3.6 -m venv .
Jangwon@ip-172-31-5-231:~$ source bin/activate
(Rspirit)Jangwon@ip-172-31-5-231:~$ pip install -r requirements.txt
```

### Django 환경 설정 및 실행

```bash
(Rspirit)Jangwon@ip-172-31-5-231:~$ python manage.py migrate
(Rspirit)Jangwon@ip-172-31-5-231:~$ python manage.py createsuperuser
(Rspirit)Jangwon@ip-172-31-5-231:~$ python manage.py collectstatic
(Rspirit)Jangwon@ip-172-31-5-231:~$ python manage.py runserver 0.0.0.0:8000
```

> http://[Your-IP]:8000

> 위 링크에서 정상 작동하는 것을 확인 할 수 있습니다.

## uWSGI 어플리케이션 서버 설정

Now that we’ve got our project set up and ready to go, we can configure uWSGI to serve our app to the web instead of the lightweight development server provided by Django.

If you’re thinking of running the runserver command on a screen, drop it. The dev server with Django is terribly lightweight, highly insecure, and not scalable.

You can install uWSGI either in virtualenv or globally and configure it accordingly.

In this tutorial, we’ll be installing uWSGI in virtualenv. Before we can install uWSGI, we need the Python development files that the software relies on.

### 가상환경 내부에서 패키지 설치

```bash
$ sudo apt-get install python3-dev
$ sudo su - Jangwon
Jangwon@ip-172-31-5-231:~$ source bin/activate
(Rspirit)Jangwon@ip-172-31-5-231:~$ pip install uwsgi
```

#### uwsgi 실행하기

```bash
(project_name)Jangwon@ip-172-31-5-231:~$ uwsgi --http :8000 --home <path-to-virtualenv> --chdir <path-to-manage.py-dir> -w <project-name>.wsgi
```
> uwsgi --http :8000 --home /RSP-dev/Rspirit/ --chdir /RSP-dev/Rspirit/ -w Rspirit.wsgi

### uWSGI configuration 파일 생성하기

```bash
(Rspirit)Jangwon@ip-172-31-5-231:~$ mkdir conf
(Rspirit)Jangwon@ip-172-31-5-231:~$ cd conf
(Rspirit)Jangwon@ip-172-31-5-231:~$ nano uwsgi.ini
```
#### uwsgi.ini

> 본인 프로젝트에 맞춰 디렉토리 설정을 바꿔야합니다.

```
[uwsgi]

# telling user to execute file
uid = Jangwon

# telling group to execute file
gid = RSP-dev

# name of project you during "django-admin startproject <name>"
project_name = Rspirit

# building base path to where project directory is present [In my case this dir is also where my virtual env is]
base_dir = /RSP-dev/%(project_name)

# set PYTHONHOME/virtualenv or setting where my virtual enviroment is
virtualenv = %(base_dir)

# changig current directory to project directory where manage.py is present
chdir = %(base_dir)

# loading wsgi module
module =  %(project_name).wsgi:application

# enabling master process with n numer of child process
master = true
processes = 4

# enabling multithreading and assigning threads per process
# enable-threads  = true
# threads = 2

# Enable post buffering past N bytes. save to disk all HTTP bodies larger than the limit $
post-buffering = 204800

# Serialize accept() usage (if possibie).
thunder-lock = True


# Bind to the specified socket using default uwsgi protocol.
uwsgi-socket = %(base_dir)/run/uwsgi.sock

# set the UNIX sockets’ permissions to access
chmod-socket = 666

# Set internal sockets timeout in seconds.
socket-timeout = 300

# Set the maximum time (in seconds) a worker can take to reload/shutdown.
reload-mercy = 8

# Reload a worker if its address space usage is higher than the specified value (in megabytes).
reload-on-as = 512

# respawn processes taking more than 50 seconds
harakiri = 50

# respawn processes after serving 5000 requests
max-requests = 5000

# clear environment on exit
vacuum = true

# When enabled (set to True), only uWSGI internal messages and errors are logged.
disable-logging = True

# path to where uwsgi logs will be saved
logto = %(base_dir)/log/uwsgi.log

# maximum size of log file 20MB
log-maxsize = 20971520

# Set logfile name after rotation.
log-backupname = %(base_dir)/log/old-uwsgi.log

# Reload uWSGI if the specified file or directory is modified/touched.
touch-reload = %(base_dir)

# Set the number of cores (CPUs) to allocate to each worker process.
# cpu-affinity = 1

# Reload workers after this many seconds. Disabled by default.
max-worker-lifetime = 300
```

> http-socket = :8000 을 통해 서버IP로 접속 가능하도록 설정가능 하지만, 데몬을 실행시킬 때 충돌이 일어나기에 제거한 상태로 진행

#### 파일 생성

```bash
(Rspirit)Jangwon@ip-172-31-5-231:~$ mkdir log
(Rspirit)Jangwon@ip-172-31-5-231:~$ mkdir run
(Rspirit)Jangwon@ip-172-31-5-231:~$ touch log/uwsgi.log
```

#### 권한 설정

> 해당 파일에 모든 사용자가 접근 가능하도록 권한 설정을 해줍니다.

```bash
$ sudo chmod 777 /RSP-dev/Rspirit/run
$ sudo chmod 777 /RSP-dev/Rspirit/log
```

#### `uwsgi.ini` 파일을 통해 서버 실행하기

```bash
(Rspirit)Jangwon@ip-172-31-5-231:~$ uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini
```
- 에러발생 시
    - https://stackoverflow.com/questions/21669354/rebuild-uwsgi-with-pcre-support

#### uWSGI 백그라운드에서 실행하기 위해 Systemd 설정

**sudo 권한으로 이동**

```bash
$ sudo vi /etc/systemd/system/uwsgi.service
```

> User, Group, Directory.. 등 본인 프로젝트에 맞게 수정합니다.

```
[Unit]
Description=uWSGI instance to serve updateMe project
After=network.target

[Service]
User=Jangwon
Group=RSP-dev
WorkingDirectory=/RSP-dev/Rspirit
Environment="PATH=/RSP-dev/Rspirit/bin"
ExecStart=/RSP-dev/Rspirit/bin/uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```

**systemctl 데몬을 다시 로드하여 systemd Manager 구성을 다시 로드합니다.**

```bash
$ sudo systemctl daemon-reload
```

**Uwsgi 서비스를 System Reboot에서 시작할 수 있도록 설정**

```bash
$ sudo systemctl enable uwsgi
```

**Uwsgi 서비스 시작하기**

```bash
$ sudo service uwsgi start
# $ sudo service uwsgi restrat
```

**Uwsgi 서비스 상태확인**


```bash
$ sudo service uwsgi status
```

```bash
● uwsgi.service - uWSGI instance to serve updateMe project
   Loaded: loaded (/etc/systemd/system/uwsgi.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2018-10-10 16:39:55 UTC; 36s ago
 Main PID: 3987 (uwsgi)
   Status: "uWSGI is ready"
    Tasks: 5
   Memory: 24.3M
      CPU: 288ms
   CGroup: /system.slice/uwsgi.service
           ├─3987 /RSP-dev/Rspirit/bin/uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini
           ├─3991 /RSP-dev/Rspirit/bin/uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini
           ├─3992 /RSP-dev/Rspirit/bin/uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini
           ├─3993 /RSP-dev/Rspirit/bin/uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini
           └─3994 /RSP-dev/Rspirit/bin/uwsgi --ini /RSP-dev/Rspirit/conf/uwsgi.ini

Oct 10 16:39:55 ip-172-31-21-103 systemd[1]: Starting uWSGI instance to serve updateMe project...
Oct 10 16:39:55 ip-172-31-21-103 uwsgi[3987]: [uWSGI] getting INI configuration from /RSP-dev/Rspirit/conf/uwsgi.ini
Oct 10 16:39:55 ip-172-31-21-103 systemd[1]: Started uWSGI instance to serve updateMe project.
```

## EC2에서 uWSGI를 위한 NGINX 세팅하기

### 시작하기에 앞서 nginx를 설치합니다.

- [재설치 방법](https://stackoverflow.com/questions/12362967/how-can-i-restore-etc-nginx)

```bash
$ sudo apt-get install nginx
```

> 설치 후 http://[Your-IP] 해당 링크에서 `Welcome to nginx` 페이지를 확인 할 수 있습니다.

nginx는 2개의 폴더를 갖고 있다. 상황에 따라 두 파일을 수정하기도 하지만, 세팅을 위해 삭제를 하도록 한다.
- `sites-available`
  - 특정 인스턴스의 사용 가능한 모든 사이트에 대한 모든 config 파일을 저장한다.
- `sites-enabled `
  - `sites-available` 폴더에 있는 사이트에 심볼 링크를 저장한다.

```bash
$ sudo rm -rf /etc/nginx/sites-available/default
$ sudo rm -rf /etc/nginx/sites-enabled/default
```

`site-available` 폴더에 **nginx-uwsgi.conf** 파일을 생성한다.

```bash
$ sudo vi /etc/nginx/sites-available/nginx-uwsgi.conf
```

```
upstream RSP_dev {
    server unix:/RSP-dev/Rspirit/run/uwsgi.sock;
}

server {
    listen 80;
    server_name 13.209.88.232;
    charset utf-8;

    client_max_body_size 128M;

    location /static {
    # exact path to where your static files are located on server 
    # [mostly you won't need this, as you will be using some storage service for same]
        alias /RSP-dev/Rspirit/static;
    }

    location /media {
    # exact path to where your media files are located on server 
    # [mostly you won't need this, as you will be using some storage service for same]
        alias /RSP-dev/Rspirit/media;
    }

    location / {
        include uwsgi_params;
        uwsgi_pass RSP_dev;
        uwsgi_read_timeout 300s;
        uwsgi_send_timeout 300s;
    }

    access_log /RSP-dev/Rspirit/log/dev-nginx-access.log;
    error_log /RSP-dev/Rspirit/log/dev-nginx-error.log;
}
```

`sites-enabled` 폴더에 동일한 파일을 생성한다.

```bash
$ sudo ln -s /etc/nginx/sites-available/nginx-uwsgi.conf /etc/nginx/sites-enabled/nginx-uwsgi.conf
```

**Daemon을 실행한다.**

```bash
$ sudo systemctl daemon-reload
$ sudo systemctl enable nginx
$ sudo service nginx start
```

nginx를 테스트 하고, 에러가 발생했을 경우 로그파일을 확인한다.

```bash
$ sudo nginx -t
...
$ tail -f /webapps/updateMe/log/nginx-error.log
$ tail -f /webapps/updateMe/log/nginx-access.log
```

nginx 서버 재시작

```bash
$ sudo service nginx restart
```

nginx 상태 확인

```bash
$ sudo service nginx status
```

```
● nginx.service - A high performance web server and a reverse proxy server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2018-10-11 09:14:33 UTC; 17min ago
 Main PID: 15896 (nginx)
   CGroup: /system.slice/nginx.service
           ├─15896 nginx: master process /usr/sbin/nginx -g daemon on; master_process on
           └─15897 nginx: worker process
```

> nginx가 정상작동 할 경우 http://[Your-IP] 여기로 작업한 내용들을 확인 할 수 있다.