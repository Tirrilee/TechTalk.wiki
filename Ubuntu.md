### 버전 확인

```bash
$ lsb_release -a
```

### pip & Django 설치

> 우분투 내부에 파이썬 2.7, 3.5 버전이 설치되어 있기 때문에 파이썬 설치는 하지 않아도 된다. `python`, `python3` 명령어로 확인 가능

```bash
$ sudo apt-get -y install python3-pip
$ sudo pip3 install django==2.1.1
```

### Django 프로젝트 생성

```bash
$ cd /var/www/
$ django-admin.py startproject RSP
```

### django.wsgi 파일 생성

```bash
$ vi /var/www/RSP/django.wsgi
```

```python
import os
import sys

path='/var/www/RSP'

if path not in sys.path:
  sys.path.append(path)

os.environ['DJANGO_SETTINGS_MODULE'] = 'RSP.settings'

import django.core.handlers.wsgi
application = django.core.handlers.wsgi.WSGIHandler()
```

### Apache 설정

```bash
$ sudo apt-get install libapache2-mod-wsgi
$ sudo apt-get install apache2
$ sudo a2enmod wsgi
$ vi /etc/apache2/sites-available/django.conf
```

```
<VirtualHost *:80>
    #My site Name
    ServerName RSP.com

    #Demon process for multiple virtual hosts
    WSGIDaemonProcess RSP threads=5

    #Pointing wsgi script to config file
    WSGIScriptAlias / /var/www/RSP/django.wsgi
    WSGIProcessGroup RSP

    #Your static files location
    Alias /static/ "/var/www/RSP/static/"
    <Location "/media">
        SetHandler None
    </Location>
    <LocationMatch "\.(jpg|gif|png|js|css)$">
        SetHandler None
    </LocationMatch>
    <Directory /var/www/RSP/ >
        WSGIProcessGroup RSP
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```

### Apache 재실행

```bash
$ sudo /etc/init.d/apache2 restart
```