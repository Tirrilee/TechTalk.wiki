## Overview

Django Package를 만들기 위한 정보들을 정리한 내용이다. <br>[Django Packages 사이트](https://djangopackages.org/)와 [Create Django Packages 블로그](http://hirokiky.org/tech/create_django_library.html)를 참고하여 내용을 정리했다.

## Django Packages 종류

- App
> Django App 단위의 패키지로 Rest Framework, django-cors-headers 와 같은 패키지가 있고,<br>Django 프로젝트 settings.INSTALLED_APPS에 삽입하여 사용할 수 있다.

- Framework
> Django도 Framework 중에 하나이다. Django를 활용해서 새로운 Framework를 만들어 패키지화 시켰다.<br>예로는 Django CMS, Django shop 등이 있다.

- Other
> Django에 클래스, 함수들을 사용한 것이 아닌 Python 기능을 통해 Django를 돕는 패키지들이다.<br>Selenium, Django Timezone Field 등이 있다.

- Project
> App 보다는 크고, Framework 보다 작은 Project 단위의 패키지들이다.<br>위에 3가지 패키지들 보다 사용도가 낮은것 같고, Stable 하지도 않다.

## 목표

[Contact Form Packages](https://djangopackages.org/grids/g/contact-form/)에 있는 Django에서 Contact Form 패키지를 뜯어보고, Tirrilee에 커스텀화 되어진 Contact Form 패키지를 만들어보자.

## 패키지 선정

[DJANGO-ENVELOPE](https://github.com/zsiciarz/django-envelope)와 [DJANGO-CONTACT-FORM](https://github.com/ubernostrum/django-contact-form)를 뜯어보자.
- 내가 사용하는 Python 버전에 맞는 패키지
- 최근 업데이트 기록이 있는 패키지
- 현재 개발 상태가 `Production/Stable`인 패키지

### DJANGO-ENVELOPE

#### 사용방법 [[Docs 참고](http://django-envelope.readthedocs.io/en/latest/)]
1. `pip install django-envelope`로 설치
2. `settins.INSTALLED_APPS`에 `envelope`을 추가
3. 템플릿 폴더에 `envelope/contact.html`을 추가한 다음 템플릿 태그 `{% render_contact_form %}`를 불러온다.<br>해당 템플릿 태그는 `envelope/contact.html` 최상단에 `{% load envelope_tags %}`를 선언해야 가져올 수 있다.
4. `urls.py`에 다음과 같이 추가한다.
```python
urlpatterns = patterns('',
    #...
    (r'^contact/',    include('envelope.urls')),
    #...
)
```
#### 아키텍쳐
```
App
├── envelope                           # 
│   ├── templates                      #
│   │   ├── contact_form.html          # 
│   │   ├── email_body.html            # 이메일 메세지를 HTML을 통해 렌더링 하기 위한 파일
│   │   └── email_body.txt             # 이메일 메세지를 txt를 통해 렌더링 하기 위한 파일
│   ├── __init__.py                    # 패키지 인식을 위한 초기 파일
│   ├── forms.py                       #
│   ├── models.py                      # 
│   ├── settings.py                    # 기본적인 setting을 해주는 파일
│   ├── signals.py                     # Django 내장함수 Signal을 사용해 Form Valid 조건 정의
│   ├── spam_filters.py                # django-honeypot 패키지를 사용해 폼 자동생성 막기
│   ├── urls.py                        #
│   └── view.py                        #
├── LICENSE                            # 패키지의 라이센스 정보를 갖는 파일 
├── MANIFEST.in                        # 
├── README.rst                         # 해당 패키지를 설명하는 README 파일
├── setup.py                           # 패키지에 대한 전체 정보를 갖는 파일
└── tox.ini                            # 패키지의 다양한 버전 지원을 위한 파일
```

### DJANGO-CONTACT-FORM

#### 사용방법 [[Docs 참고](http://django-contact-form.readthedocs.io/)]
1. `pip install django-contact-form`로 설치
> spam_filtering form class를 사용하기 위해서는 `pip intsall akismet`로 Python `akismet` 라이브러리를 설치해야한다.<br>다른방법 : `pip install django-contact-form[akismet]`

2. `settins.INSTALLED_APPS`에 `django-contact-form`을 추가

3. 템플릿 폴더에 `contact_form/contact_form.html` 파일과 `contact_form/contact_form_sent.html` 파일을 추가한다.
>  `contact_form/contact_form.html` : Contact Form을 Display하는 화면<br>`contact_form/contact_form_sent.html` : 성공적으로 Submit 되었을때 유저에게 보여지는 화면
* 추가로 최소 2개의 파일을 추가해서 전송되는 메세지를 렌더링 해야한다.
    - `contact_form/contact_form_subject.txt`
    - `contact_form/contact_form.txt`
4. `urls.py`에 다음과 같이 추가한다.
```python
from django.conf.urls import include, url

urlpatterns = [
    # ... other URL patterns for your site ...
    url(r'^contact/', include('contact_form.urls')),
]
```

#### 아키텍쳐
```
App
├── contact_form                       # 
│   ├── tests                          # 패키지 테스트를 위한 템플릿 모음
│   │   └── ...                        # 
│   ├── __init__.py                    # 패키지 인식을 위한 초기 파일
│   ├── akismet_url.py                 # 스팸 필터링을 위한 URL
│   ├── forms.py                       #
│   ├── runtests.py                    # 패키지 테스트를 위한 실행 파일
│   ├── urls.py                        # 스팸 필터링을 제외한 URL
│   └── view.py                        # 
├── LICENSE                            # 패키지의 라이센스 정보를 갖는 파일 
├── MANIFEST.in                        # 
├── README.rst                         # 해당 패키지를 설명하는 README 파일
├── setup.py                           # 패키지에 대한 전체 정보를 갖는 파일
└── tox.ini                            # 패키지의 다양한 버전 지원을 위한 파일
```
### 참고
- [django-honeypot 패키지](https://pypi.org/project/django-honeypot/)
- [Dispatch Signal](https://docs.djangoproject.com/en/2.0/topics/signals/#defining-and-sending-signals)
- [tox](https://pypi.org/project/tox/)

## 정리

- url, views, forms를 이용해 Contact Form을 구현
- 스팸 필터링을 위해 각각 django-honeypot 또는 akismet 라이브러리 사용
- 전송 메세지를 HTML과 txt로 랜더링해서 사용

두 패키지간 큰 차이는 없었고, 스팸 필터링에 사용되는 라이브러리가 달랐다. akismet 라이브러리는 [akismet API](https://akismet.com/plans/)를 사용해서 스팸 필터링을 하고 있어 기능적인 측면은 우수해보이지만, 유료이다. 반면 django-honeypot 라이브러리는 프로그램으로 인한 자동입력 부분에 대해서만 스팸 필터링을 하고 있으며 무료이다. 스팸 필터링을 할 정도로 사이트 유입량이 많지 않기에 우선 django-honeypot를 사용해 개발을 진행해보도록하자.

