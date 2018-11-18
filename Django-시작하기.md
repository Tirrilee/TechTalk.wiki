아으 수박 겉핥기..

<br/>

## Django 환경 설치하기

``$ pip install django~=2.1.2`` : **django 2.1.2** 버전으로 설치

``$ python3 -m venv myvenv`` : 가상 환경 생성

<br/>

## Django 환경 설정하기

### _setting.py_ 수정하기

```python

# TIME_ZONE을 서울로 설정하기
TIME_ZONE = 'Asia/Seoul'

# 정적 파일 경로 추가하기
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static')

# 만약 Debug가 True이고 ALLOWED_HOSTS가 비어있으면 ['localhost', '127.0.0.1', '[::1]']
ALLOWED_HOSTS = ['127.0.0.1', '.pythonanywhere.com']

# Database 설정 > sqlite3 사용
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

### 데이터베이스 생성하기

``$ python manage.py migrate``

### 웹서버 시작하기

``$ python manage.py runserver``

### 새 어플리케이션 생성

``$ python manage.py startapp app_name``

새로운 app이 생성되었다고 ``settings.py`` 에 알려줘야한다.

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'app_name',
]
```

### blog와 migration

``$ python manage.py makemigrations app_name`` : migration을 할 수 있도록 migration file을 생성

``$ python manage.py migrate app_name`` : 실제 데이터베이스에 모델 추가

### 관리자 한국어 변경

settings.py 에서 ``LANGUAGE_CODE = 'ko'`` : 한국어 설정

### login page settings

login 페이지를 만들때, Django의 기본 Redirect url이 아닌 다른 url로 설정해준다는 의미이다.

```
LOGIN_REDIRECT_URL = '/'
```

### ALLOWED_HOSTS

모든 요청을 허용한다는 뜻이다.

```
ALLOWED_HOSTS = ['*']
```

### Database Configuration

만약 Postgresql을 사용하면 아래와 같이 해당 Database의 Configuration을 입력해야한다.

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'djangogirls',
        'USER': 'postgres',
        'PASSWORD': 'honglee9466',
        'HOST': '54.180.2.111',
        # 'HOST' : 'localhost',
        'PORT' : '',
    }
}
```

<br/>

## 에러 해결

### static 경로 해결

Django에서는 각 파일에서 경로가 있어야한다고 했는데, 나는 경로를 설정해주지 않아 Css 파일을 불러오는데 에러가 났었다.

```python
STATIC_URL = '/static/'
STATIC_DIR = os.path.join(BASE_DIR, 'static')
STATICFILES_DIRS = [
    STATIC_DIR,
]
STATIC_ROOT = os.path.join(BASE_DIR, '.static_root')
```

static파일을 app이 아닌 전체 경로로 옮기고 위와 같이, 변경하였다.

- ``STATICFILES_DIRS`` : 정적 파일들이 위치한 경로

- ``STATIC_URL`` : 웹 페이지에서 사용할 정적 파일의 최상위 URL 경로

- ``STATIC_ROOT`` : 모든 정적 파일을 한 곳에 모아넣는 경로

단 ``STATIC_ROOT`` 는 **settings.py** 의 **DEBUG가 True로 설정** 되어 있으면 **STATIC_ROOT 설정은 작용하지 않으며** , STATIC_ROOT는 실 서비스 환경을 위한 설정 항목이다. 그래서 개발 과정에선 STATIC_ROOT에 지정한 경로가 실제로 존재하지 않거나 아예 STATIC_ROOT 설정 항목 자체가 없어도 문제없이 동작한다.

### admin css 야매

``$ python manage.py collectstatic`` 를 하면 static 파일을 모두 모아온다.

이 파일 중 ``admin`` 이라는 파일을 현재 내 static 폴더에 넣는다.

### migrate

python에서 DB Configuration을 변경했을 때, ``migrations`` 를 제대로 해주지 않아, 문제가 생겼다.

DB 설정이 변경되면 다시 superuser & migration 을 해야 적용이 된다!!!

<br/>

### .gitignore

가상 환경 제외

```
# Elastic Beanstalk Files
.elasticbeanstalk/*
!.elasticbeanstalk/*.cfg.yml
!.elasticbeanstalk/*.global.yml

.static_root/
```