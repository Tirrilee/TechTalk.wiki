[React+Django PWA](https://github.com/milooy/react-django-pwa-kit)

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
│   └── admin.py
│   └── admin.py
│   └── admin.py
│   └── admin.py
│   └── admin.py
│   └── admin.py
├── static
│   ├── App.test.js
│   ├── actions
│   │   └── index.js
│   ├── components
│   │   ├── App.js
│   │   ├── Home.js
│   │   └── Moim.js
│   ├── containers
│   │   └── MoimList.js
│   ├── index.css
│   ├── index.js
│   ├── logo.svg
│   ├── reducers
│   │   ├── index.js
│   │   └── reducer_lists.js
│   ├── registerServiceWorker.js
│   ├── static
│   │   └── styles
│   │       └── App.less
│   └── store
│       ├── configureStore.dev.js
│       ├── configureStore.js
│       └── configureStore.prod.js
└── manage.py                          # Django 실행파일
└── requirements.txt                   # 사용된 Python 라이브러리
└── blogfront                          # React 쪽
```

```bash
app
├── README.md
├── package.json
├── node_modules
├── public
│   ├── favicon.ico
│   └── index.html
├── src
│   ├── App.test.js
│   ├── actions
│   │   └── index.js
│   ├── components
│   │   ├── App.js
│   │   ├── Home.js
│   │   └── Moim.js
│   ├── containers
│   │   └── MoimList.js
│   ├── index.css
│   ├── index.js
│   ├── logo.svg
│   ├── reducers
│   │   ├── index.js
│   │   └── reducer_lists.js
│   ├── registerServiceWorker.js
│   ├── static
│   │   └── styles
│   │       └── App.less
│   └── store
│       ├── configureStore.dev.js
│       ├── configureStore.js
│       └── configureStore.prod.js
└── yarn.lock
```