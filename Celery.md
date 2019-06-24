## Celery

Python에서 비동기 동작을 위해 사용하는 라이브러리

>Celery version 4.3 runs on, **Python (2.7, 3.4, 3.5, 3.6, 3.7)**, **PyPy2.7 (6.0)**, **PyPy3.5 (6.0)**

> **Celery 4.0** supports **Django 1.8 and newer versions**. Please use **Celery 3.1** for versions **older than Django 1.8**

<br/>

## Celery 사용법

<br/>

## 1. Install Celery
`$ pip instll celery==4.3.0`
`$ brew install redis`

<br/>

## 2. Setting Celery Configuration

### Project Layout
```
- Django Project
	- project
		- settings 
			- local
			- dev
			- prod
```

<br/>

### project/setting/celery.py

**파일 경로가 중요합니다!!**

```python
from __future__ import absolute_import, unicode_literals
from django.conf import settings

from celery import Celery
import os


# set the default Django settings module for the 'celery' program.
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'project.settings.local')

app = Celery('project') # 프로젝트 이름이여야 함

# Using a string here means the worker doesn't have to serialize
# the configuration object to child processes.
# - namespace='CELERY' means all celery-related configuration keys
#   should have a `CELERY_` prefix.
app.config_from_object('django.conf:settings', namespace='CELERY') # Version 4 이상

# Load task modules from all registered Django app configs.
# a common practice for reusable apps is to define all tasks in a separate tasks.py module,
# and Celery does have a way to auto-discover these modules
app.autodiscover_tasks() # Version 4 이상
```

<br/>

### project/__init__.py

```python
from __future__ import absolute_import, unicode_literals

# This will make sure the app is always imported when
# Django starts so that shared_task will use this app.
from .settings.celery import app as celery_app


__all__ = ('celery_app',)

```

<br/>

### project/apps/tasks.py

```python
from __future__ import absolute_import

from project.settings.celery import app

@app.task
def say_hello():
    print("hellow world!")
```

<br/>

### Shell

**Shell을 실행하는 경로는 project의 위의 단계의 directory에서 실행**

`$ celery -A project -l info`
