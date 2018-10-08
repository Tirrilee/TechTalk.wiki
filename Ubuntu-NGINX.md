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