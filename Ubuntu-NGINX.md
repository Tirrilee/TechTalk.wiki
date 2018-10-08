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