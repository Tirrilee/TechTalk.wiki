[React+Django PWA](https://github.com/milooy/react-django-pwa-kit)
# PWA 구현 방식
- [IndexedDB](https://developer.mozilla.org/ko/docs/IndexedDB)를 사용하여 클라이언트단에 데이터를 저장한다.
- [Service Worker](https://developers.google.com/web/fundamentals/primers/service-workers/?hl=ko)의 Cache API 기능을 활용해 html, css, js 등 소스들을 저장한다.

> 위 두개의 기능을 활용해서 PWA을 구현한다... 개꿀..

# 파일 구조

## Django (Backend)
```python
Project
├── BlogBack                           # Django Project 폴더
│   ├── __init__.py                    # 패키지 인식을 위한 초기 파일
│   └── settings.py                    # Project 전체에 대한 세팅을 하는 파일
│   └── urls.py                        # Project 전체의 url 경로를 지정하는 파일
│   └── wsgi.py                        # 
├── PostAPI                            # Django App 폴더
│   ├── api                            # api 설정 폴더
│   │   └── serializers.py             # api의 데이터 형태를 지정하는 파일 (Json)
│   │   └── urls.py                    # api의 url 경로를 지정하는 파일
│   │   └── views.py                   # api의 데이터, 구조, 기능을 클래스로 나타내는 파일
│   └── admin.py                       # 관리자 페이지에 보여줄 테이블을 설정하는 파일
│   └── apps.py                        #
│   └── models.py                      # 모델 테이블을 정의하는 파일
│   └── tests.py                       #
│   └── views.py                       #
├── static                             # Django의 스타일 및 자바스크립트를 모아둔 파일
│   ├── admin                          # 관리자페이지에 대한 스타일 및 자바스크립트
│   │   └── ...
│   └── rest_frameworkn                # DRF에 대한 스타일 및 자바스크립트
│       └── ...
└── manage.py                          # Django 실행파일
└── requirements.txt                   # 사용된 Python 라이브러리
└── blogfront                          # 아래 상세 설명..
```

## React (Frontend)
```bash
Project                               
├── blogfront                          # React Project 폴더
│   ├── build                          # npm run build 하면 나오는 폴더(Django Templates Url로 설정)
│   ├── config                         # 아래 상세 설명..
│   ├── public                         # 아래 상세 설명..
│   ├── scripts                        # 아래 상세 설명..
│   ├── src                            # 아래 상세 설명..
│   └── index.html                     # 아래 상세 설명..
├── package-lock.json                  # 아래 상세 설명..
├── package.json                       # 아래 상세 설명..
└── yarn.lock                          # 아래 상세 설명..
```