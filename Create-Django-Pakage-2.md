## Overview

현재 Python 가상환경에 Django가 설치되었다고 가정하고 개발을 진행했다.
> [How to create your first Django library](http://hirokiky.org/tech/create_django_library.html) 블로그를 참고했다.

## Application 생성하기
Contact-Form 파일을 생성하고 `Tirrilee_Contact_Form`이라는 Django App을 생성한다. 
```bash
$ mkdir Contact-Form && cd Contact-Form
$ django-admin.py startapp Tirrilee_Contact_Form
```
README 파일과 LICENSE 파일을 추가한다.
```bash
$ touch README.md
$ touch LICENSE
```

## Contact Form 만들기
Django App을 만들면 자동으로 생성되는 `admin.py`, `apps.py`, `models.py`는 삭제한다.
### Tirrilee_Contact_Form/forms.py
템플릿에 뿌려주는 폼을 설정하고, form.save 기능을 통해 템플릿에서 입력받은 정보를 메일로 보내는 역할
```python
from django.template.loader import render_to_string  # 메일로 전송될 HTML/txt폼을 String으로 변화시켜주는
from smtplib import SMTPException
from django.core import mail
from django import forms
```
### Tirrilee_Contact_Form/views.py
```python
```
### Tirrilee_Contact_Form/urls.py
```python
```
## 패키징
다른 패키지 처럼 본인이 생성한 가상환경 폴더 하위에 있는 `/lib` 폴더에 패키지를 추가하기 위해서 setup.py를 만들어야 한다.
> setup.py에는 이름, 버전, 설명, 필요한 패키지와 같은 패키지에 정보가 들어가게 된다.

```python
import os
from setuptools import setup

here = os.path.abspath(os.path.dirname(__file__))
README = open(os.path.join(here, 'README.md')).read()

setup(
    name='Tirrilee-Contact-Form',
    version='0.1',
    packages=['Tirrilee_Contact_Form'],
    description='Contact Form Package From Tirrilee',
    long_description=README,
    author='Aiden',
    author_email='aiden@tirrilee.io',
    url='https://github.com/Tirrilee/Django-Packages/Contact-Form/',
    license='MIT',
    install_requires=[
        'Django>=2.0',
    ]
)
```
- name : `pip install` 할 때 사용되어지는 이름
- version : 해당 패키지의 버전
- packages : 패키지를 위해 생성한 앱의 이름
- description : 패키지에 대한 간단 설명
- long_description : README 파일로부터 읽어온 상세 설명
- author : 패키지 제작자
- author_email : 패키지 제작자 메일
- url : 깃헙 주소
- license : 라이센스 (MIT)
- install_requires : 사용 가능한 Django 버전 

`setup.py` 파일을 만들고나면, 배포할 파일을 지정하는 `MANIFEST.in` 파일을 생성합니다.
```
include *.txt *.ini *.cfg *.md
recursive-include myapp *.ico *.png *.css *.gif *.jpg *.txt *.js *.html *.xml
```
설정이 완료되면, setup.py를 사용해 패키지 정보를 세팅합니다.
```
python setup.py develop
```
PyPI에 패키지를 업로드 합니다.
```
python setup.py register
python setup.py sdist upload
```

## 테스트 하기

### Contact-Form/test_settings.py
서버를 실행시키기 위한 가장 기본적인 세팅 값들만 입력합니다.
```python
DEBUG = True

ALLOWED_HOSTS = []

ROOT_URLCONF = 'Tirrilee_Contact_Form.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
            ],
        },
    },
]

INSTALLED_APPS = (

    'Tirrilee_Contact_Form',
)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': ':memory:',
    }
}
SECRET_KEY = "secret_key_for_testing"
```
## 결과
```
Contact-Form
└── Tirrilee_Contact_Form              # 
│   ├── migrations                     #
│   │   └── ...                        # 
│   ├── __init__.py                    # 패키지 인식을 위한 초기 파일
│   ├── forms.py                       # 새로 생성한 파일
│   ├── urls.py                        #
│   ├── settings.py                    # 메일 전송을 위한 디폴트 값 세팅
│   ├── urls.py                        #
│   └── view.py                        #
├── LICENSE                            # 패키지의 라이센스 정보를 갖는 파일 
├── MANIFEST.in                        # 
├── README.md                          # 해당 패키지를 설명하는 README 파일
├── setup.py                           # 패키지에 대한 전체 정보를 갖는 파일
├── test_settings.py                   # 패키지를 테스트하기 위한 환경설정 파일
└── tox.ini                            # 패키지의 다양한 버전 지원을 위한 파일
```