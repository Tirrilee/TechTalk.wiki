## [Celery 기본 세팅](https://m.blog.naver.com/PostView.nhn?blogId=c_ist82&logNo=220777045214&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)
## [Celery 스케줄링](https://blog.naver.com/c_ist82/220777624611)
 

웹앱을 개발하다 보면 종종 시간이 오래 걸리는 작업들을 처리할 필요가 생긴다. 이미지를 변환하고 페이지 내용을 PDF로 저장하거나 사용자의 모바일앱에 푸시 알람을 보내는 작업들이 이런 경우다. 이렇게 오래 걸리는 작업들을 서버에서 수행할 때 사용자들은 뱅글뱅글 돌고 있는 스피너나 늘어나다만 로딩 바를 하염없이 바라보고 있어야 한다. 사용자들이 이 작업이 끝날 때까지 차분히 않아서 기다려준다면 별문제가 없겠지만 그런 경우는 아마 없지 않을까? 그래서 태스크 큐(task queue)를 만들어 필요한 작업이 있을 때마다 작업을 등록해두고 백그라운드에서 처리하도록 구현해야 한다.

   Celery는 파이썬으로 구현된 분산 작업 큐(Distributed task queue)다. 백그라운드에서 작업을 수행하기 위해 필요한 많은 기능을 제공하고 있다. 이 글에서는 Celery를 설정하고 Django 웹 프레임워크와 연동하여 Django 웹앱에서 백그라운드 작업을 수행할 수 있는 가장 간단한 방법을 정리해본다.

  ※ 기본적으로 생성된 Django 프로젝트가 있다는 전제하에 설명을 진행할 예정이니 작업 중인 프로젝트가 없다면 연습용 프로젝트를 추가로 생성하도록 한다.
1. Celery 설치
   아주 간단하다. PyPI(Python Package Index)를 사용하면 너무나도 손쉽게 설치할 수 있다. pip 명령으로 설치한다. pip에 익숙하지 않은 파이썬 개발자들은 꼭 pip를 익혀두길 바란다. 신세계를 경험할 수 있을 것이다.(참조 링크: https://pip.pypa.io/en/stable/)

```bash
$ pip install celery
```

  패키지의 설치가 완료되었다. 기존에는 Django와 Celery를 연동하기 위해서 django-celery라는 라이브러리를 추가로 설치해야 했다. 하지만 현재는 Celery에 Django 연동 모듈이 기본적으로 탑재가 되었다.
2. 메세지 브로커(Message broker) 연동
2-1. 메세지 브로커(Message broker)에서 사용할 저장소 선택
   메세지 브로커(message broker)는 Celery에 작업을 요청할 때 사용된다. 우리가 만드는 앱에서 브로커에 필요한 작업 메세지를 전달하면 그 작업을 Celery가 수행하는 구조다. 브로커는 앱으로부터 전달받은 작업 메세지들을 저장할 저장소를 필요로 한다. RabbitMQ, Redis 그리고 우리가 사용하게 될 데이터베이스가 있다. 데이터베이스를 브로커로 사용하는 이유는 간단하다. 추가로 브로커를 설치하려면 그만큼의 시간과 노력이 필요하기 때문이다. 이 글에서는 Celery를 경험해보는데 최대한의 초점을 맞춰 부가적인 작업을 최소화하려 한다. 웹앱을 구축하는 경우 대부분 데이터베이스가 구축된 상태일 것이라는 전제하에 이를 사용하여 Celery와 연동해보도록 한다. 실제로 Celery는 데이터베이스를 브로커로 사용하는 것을 추천하지 않는다. 개발 단계나 규모가 아주 작은 경우를 제외하곤 RabbitMQ나 Redis와 같은 더 전문적인 브로커를 사용하는 것을 권장한다. 그렇기 때문에 이 예제의 다음 과정으로 별도의 브로커를 구축해보는 과정을 추천한다. 일단 오늘은 데이터베이스를 사용하여 시스템을 구축해보도록 하자.
2-2. kombu 설치 - 메세징 라이브러리(Messaging library)
   kombu는 RabbitMQ, Redis, 데이터베이스 등을 저장소로 사용하여 메세징 시스템을 구현하도록 해주는 라이브러리다.

```bash
$ pip install kombu
```

2-3. Django 프로젝트의 settings.py에 Celery를 위한 설정 추가
Django와 Celery를 연동하려면 생성된 Django 프로젝트의 settings.py에 몇 가지 필요한 설정을 입력해야 한다.
2-3-1. Broker URL 추가
Django의 데이터베이스 백엔드를 브로커로 사용한다는 설정을 아래와 같이 입력한다.
BROKER_URL = 'django://'
2-3-2. INSTALLED_APPS에 kombu 메세징 라이브러리 추가
INSTALLED_APPS의 마지막에 'kombu.transport.django'를 추가하여 해당 라이브러리가 사용될 수 있도록 설정한다.

```python
INSTALLED_APPS = (
    ...
    'kombu.transport.django',
)
```

2-3-3. Celery 용 브로커 테이블 생성
Celery의 브로커로 Django의 데이터베이스 백엔드가 설정되면 브로커에서 수신한 메세지를 저장하기 위해서 다음의 명령어를 사용하여 데이터베이스에 테이블을 생성한다.

```bash
$ python manage.py migrate kombu_transport_django
```
정상적으로 완료되면 다음 두 개의 테이블이 데이터베이스에 생성되었을 것이다.

```python
djkombu_message
djkombu_queue
```

3. celery.py 작성
   Celery를 구동시키기 위해서는 몇몇 설정이 필요하다. 기본적으로 아래와 같은 설정들이 포함하여 celery.py 파일을 작성하면 된다. 일반적으로 프로젝트 폴더에 settings.py 파일과 동일한 위치에 만들기를 추천한다.

```python
from __future__ import absolute_import

import os

from celery import Celery
from celery.schedules import crontab

os.environ.setdefault('DJANGO_SETTINGS_MODULE', '프로젝트이름.settings')

from django.conf import settings


app = Celery('프로젝트이름',       # 첫번째 값은 현재 프로젝트의 이름을 설정하고
             broker='django://')  # broker: 브로커에 접속할 수 있는 URL을 설정.
                                  # Django 데이터베이스 백엔드를 사용하려면 'django://'로 설정한다.
                                                                 
app.config_from_object('django.conf:settings')
app.autodiscover_tasks(lambda: settings.INSTALLED_APPS)
app.conf.update(
    BROKER_URL='django://',
    CELERY_TASK_SERIALIZER='json',
    CELERY_ACCEPT_CONTENT=['json'],  # Ignore other content
    CELERY_RESULT_SERIALIZER='json',
    CELERY_TIMEZONE='Asia/Seoul',
    CELERY_ENABLE_UTC=False,
)
```

4. tasks.py 작성
   실제 설정이 완료되었으면 실제로 Celery로 어떤 작업들을 수행할지 정의해야 한다. tasks.py 파일을 생성하고 다음과 같은 코드를 추가한다. celery.py 파일은 프로젝트 폴더에 넣었지만 tasks.py 파일은 프로젝트 경로 밑에 생성된 앱 경로에 models.py, views.py 파일들과 같이 위치시키길 권고한다.

```python
from __future__ import absolute_import

from 프로젝트이름.celery import app


@app.task
def say_hello():     # 실제 백그라운드에서 작업할 내용을 task로 정의한다.
    print("Hello, celery!")
```

5. Celery 구동 및 테스트
   위의 설정과 예제 태스크의 작성이 완료되었으면 이제 celery를 구동시키고 태스크가 실행되는지 테스트를 해볼 수 있다. celery.py 파일이 제 위치에 없다면 아래 명령으로 celery를 구동할 때 모듈을 찾을 수 없다는 ImportError를 보게 될 수 있다. 전체 프로젝트 패키지 경로 내에 프로젝트명으로 된 디렉터리 안에 정상적으로 생성이 되었는지 확인해보길 바란다.

```bash
$ celery -A 프로젝트이름 worker
 -------------- celery@호스트명 v3.1.23 (Cipater)
---- **** -----
--- * ***  * -- Windows-10-10.0.10586
-- * - **** ---
- ** ---------- [config]
- ** ---------- .> app:         gsonar:0x3f3ddf0
- ** ---------- .> transport:   django://localhost//
- ** ---------- .> results:
- *** --- * --- .> concurrency: 4 (prefork)
-- ******* ----
--- ***** ----- [queues]
 -------------- .> celery           exchange=celery(direct) key=celery

...
[2016-08-01 17:07:24,361: WARNING/MainProcess] celery@호스트명 ready.
```

   위와 같이 Celery가 구동된 것이 확인되면 Django 환경들이 로드된 파이썬 쉘에서 실제 Celery가 동작하는지 확인해볼 수 있다.

```bash
$ python manage.py shell
>>> from 앱이름.tasks import say_hello                 # 작성된 task를 import.
>>> say_hello.delay()                                 # delay 메소드를 사용하여 task를 실행.
<AsyncResult: 687ee93c-c144-4078-ac7a-a30e8eaa885e>   # AsyncResult 인스턴스가 리턴됨을 확인.
>>> ar = add.delay()
>>> ar.result

>>> ar.state
u'SUCCESS'
```

   구동을 시키고 별다른 에러가 뜨지 않는 것으로 봐선 어떤 식으로든 구동이 된 것 같다. 리턴된 AsyncResult 인스턴스의 state 값을 살펴보면 프로세스가 성공했는지, 실패했는지 값을 확인할 수 있다. 그런데 정작 출력한 문자열이 화면에 나오지 않는데 이는 Celery의 로그를 보면 정상적으로 구동이 되는지 확인할 수 있다.

```bash
[2016-08-01 17:26:33,923: WARNING/MainProcess] celery@호스트명 ready.
[2016-08-01 17:26:44,079: WARNING/Worker-1] Hello, celery!
```

   워커 1번이 작업을 수행하여 로그를 출력한 것을 확인할 수 있다. 추가로, 태스크 실행시 필요한 값이 있다면 아래와 같이 추가로 넘겨받을 아규먼트를 정의하고 delay 메서드를 통하여 값을 전달할 수 있다.

```python
def say_hello(name):
  print("Hello, %s" % name)

>>> say_hello.delay("SANG MIN")
```

   기타 다른 구체적인 사용법과 태스크의 흐름을 어떤 식으로 디자인할 것인가에 대한 내용은 이곳 링크에 상세하게 나와있으니 필독하기 바란다.
6. 정리
   위의 과정을 별다른 무리 없이 겨쳤다면 지금부터 Celery를 사용하여 기본적인 백그라운드 작업이 가능하다. 콘솔에서 실행시킨 것처럼 tasks.py에 작성한 태스크를 views.py나 다른 앱 코드에 import 하여 delay 메서드를 사용하여 구동시키면 백그라운드에서 구동되고 있는 Celery에게 일을 시킬 수 있다. 데이터베이스에 생성된 celery_taskmeta, djkombu_message 테이블을 확인하면 어떤 메세지들이 전달되었는지, 구동이 성공했는지 실패했는지 확인해볼 수 있다.
7. Next step
   서두에 적은 대로 안정적인 서비스를 위해서는 데이터베이스 백엔드를 사용하는 것보다는 RabbitMQ나 Redis 같은 솔루션들을 브로커로 사용해보길 권장한다. 이 글에서는 추가 솔루션을 설치하지 않기 위해서 Django의 데이터베이스 백엔드를 브로커로 사용하여 진행하였는데 하다 보니 오히려 이쪽이 설정할 것이 더 많은 것 같다는 느낌을 받았다. 사실 Redis 같은 솔루션은 설치와 구동이 비교적 간단한 편이라 크게 손댈 것이 없다.(물론 더 잘 사용하기 위해서는 수많은 설정과 시행착오와 최적화가 필요하겠지만 간단한 테스트를 위해서는 비교적 설정이 쉽다.) 다음엔 RabbitMQ나 Redis도 한번 설치해 보고 이를 Celery와 연동하는 과정도 진행해보려 한다.
   또한, Celery를 이용하면 crontab과 같이 주기적으로 태스크를 구동하는 것도 가능한데 Celery에 포함되어 있는 beat라는 모듈을 사용하면 되니 필요한 개발자들은 한 번씩 테스트, 적용해보길 바란다.