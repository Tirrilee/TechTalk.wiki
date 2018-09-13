## [참고](http://sharadchhetri.com/2014/03/24/install-xampp-centosrhel-6-5/)

### 준비 사항
> 서버에 22, 21, 3306 포트의 인바운드, 아웃바운드 설정을 확인하자

### 버전 확인

```bash
$ cat /etc/centos-release
```

### XAMPP 설치

```bash
$ sudo yum install wget
$ sudo wget http://downloads.sourceforge.net/project/xampp/XAMPP%20Linux/1.8.3/xampp-linux-x64-1.8.3-3-installer.run
$ sudo chmod +x xampp-linux-x64-1.8.3-3-installer.run
$ sudo ./xampp-linux-x64-1.8.3-3-installer.run
```

### XAMPP에 네트워크 접근 허용 (이미 된 경우도 있음)

```bash
$ sudo vi /opt/lampp/etc/extra/httpd-xampp.conf
```
- 아래 내용 추가
```bash
<LocationMatch "^/(?i:(?:xampp|security|licenses|phpmyadmin|webalizer|server-status|server-info))">
    # Require local
    Require all granted
    ErrorDocument 403 /error/XAMPP_FORBIDDEN.html.var
</LocationMatch>
```

### XAMPP 실행

```bash
$ /opt/lampp/lampp restart
```

### XAMPP에서 Mysql 실행

- root에 모든 ip가 접근가능하도록 설정
```bash
$ sudo /opt/lampp/lampp startmysql
$ /opt/lampp/bin/mysql -u root
mysql> GRANT ALL PRIVILEGES ON * . * TO 'root'@'%';
```

### XAMPP에서 FTP 설정

- config 파일 설정

```bash
$ sudo vi proftpd.conf
# UseFtpUsers off > UseFtpUsers on
```
- 유저 생성
```bash
$ sudo useradd ftpuser
$ sudo passwd ftpuser
```

- ftp 그룹에 유저 입력
```bash
$ usermod -G ftp susan
```

- root.ftp 생성 
```bash
$ cd /opt/lampp
$ sudo chown root.ftp htdocs
$ sudo chmod 775 htdocs
```

### Composer 설치

```bash
$ sudo /opt/lampp/bin/php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
$ sudo /opt/lampp/bin/php -r "if (hash_file('SHA384', 'composer-setup.php') === '544e09ee996cdf60ece3804abc52599c22b1f40f4323403c44d44fdfdd586475ca9813a858088ffbc1f233e9b180f061') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
$ sudo /opt/lampp/bin/php composer-setup.php
$ sudo /opt/lampp/bin/php -r "unlink('composer-setup.php');"
```

- Composer 실행
```bash
$ sudo /opt/lampp/bin/php /composer.phar --version
```

### Slim Framework 설치
```bash
$ sudo /opt/lampp/bin/php /composer.phar create-project slim/slim-skeleton RSP-WEB
```

### library 설치

- JWT 설치
```bash
$ sudo /opt/lampp/bin/php /composer.phar require tuupola/slim-jwt-auth
```
### 가상호스트 생성
```bash
$ sudo /opt/lampp/etc/extra/httpd-vhosts.conf
```

- 추가
```bash
<VirtualHost *:80>
    DocumentRoot "/opt/lampp/htdocs/RSP-WEB/public"
    ServerName localhost
</VirtualHost>
```

### 권한설정

```bash
$ chmod 777 -R /opt/lampp/htdocs/
```