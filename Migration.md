# Migration

참고 : [Django Migration](https://docs.djangoproject.com/en/2.1/topics/migrations/)

- model의 변경 이력
- Database Version Control System

<br/><br/>

## Command

- `migrate` : 적용 안된 migrations 파일들을 적용시키는 명령어
- `makemigrations` : model에 변화된 것들을 기본으로 새로운 migration 파일을 생성하는 것
- `sqlmigrate` : migration을 sql 형식으로 보여주는 것 (DB에는 SQL로 적용된다.)
- `showmigrations` : migration의 적용 여부를 보여주는 것

<br/><br/>

## Backend Support

### PostgreSQL

- default 값과 함께 columns를 추가, table full rewrite 등 모든 변화 과정이 거의 지체없이 일어남

### MySQL

- schema를 변경하는 것 등의 처리가 시간이 걸릴 수 있다. 만약 몇개 되지 않으면 괜찮지만, 수만개라면 site를 down시킬 수 있다.

### SQLite

- 다양한 기능을 지원하나, 버그가 존재한다. 만약 서비스가 risk나 제약에 매우 민감하다면 사용하지 않는 것을 추천한다.
- Django는 local machine에서 full database가 필요없이 개발하게 하기 위해 SQLite를 사용한다.

<br/><br/>

## Version Control

- Django에서 쓰여진 Number는 단지 Developer를 위한 것이다. Django는 단지 migration 파일 간의 차이를 확인한다.
- migration간의 순서는 migration 파일에 작성된 의존성을 보고 확인한다.

<br/><br/>

## Initial Migration

- App에 있는 테이블을 적용한 첫번째 Version
- `initial = True` 가 있는 migration 파일
- `migrate --fake-initial` : Database에 해당 테이블이 있다면, Fake로 migration을 진행
- 해당 작업을 해야하는 이유는 table을 생성한 이후로 migration을 변경하지 않았어도, 이후 새로운 변경을 적용하려면 initial파일이 필요하기 때문이다. 

<br/><br/>

## Multiple Database

- Django에서는 각 Database의 역할에 따라 Multiple Database를 진행한다.
- Database Router에서 해당 Database의 역할을 지정해준 이후, 지정한 역할대로 Database가 실행된다.

<br/>

### 예시

#### settings.py 
settings.py에 사용할 여러 database specification을 작성해 놓는다.

```python
DATABASES = {
    'default': {},
    'auth_db': {},
}
```

#### Database Router

```python
class MultiDBRouter(object):
	def db_for_read(self, model, **hints):
		if model._meta.app_label == 'auth':
			return 'auth_db'
		return 'default'

	def db_for_write(self, model, **hints):
		if model._meta.app_label == 'auth':
			return 'auth_db'
		return 'default'

	# migrate 적용할 DB를 선택
    def allow_migrate(self, db, model):
	    if db == 'auth_db':
	        if model._meta.app_label == 'auth':
	            return True
	        else:
	            return False
	    return True
```

#### Database Router Settings

```python
DATABASE_ROUTERS = [
    '<router_path>',
]
```

<br/><br/>

## Custom Migrations

```python
from django.db import migrations, models

# 현재 해당 모델에 있는 값들에 적용
# 이후에 생성되는 값들에 대한 적용은 하지 않음
# Django Python2는 migrations 파일 안에 정의한 함수들에 대한 지원이 부족
def combine_names(apps, schema_editor):
    Profile = apps.get_model('app', 'Profile')
    for profile in Profile.objects.all():
        profile.first_name = '%s %s' % (profile.first_name, profile.last_name)
        profile.save()

class Migration(migrations.Migration):
    dependencies = [
        ('app', '0001_initial'),
    ]
    operations = [
        migrations.RunPython(combine_names),
    ]
```

<br/><br/>

## Squash Migration

- Migrations 파일이 너무 많을 때, 해당 파일을 최적화하여 하나로 합쳐주는 기능

`$ python manage.py squashmigrations app_name migrations_file_name` : migrations squash 

> 주의 : migrate 되지 않은 파일은 squashmigrations에 포함하지 않는다. 

Squash Migration을 진행하면 squash한 파일 이외의 다른 파일들은 삭제해도 에러가 나지 않는다.

<br/>

### 추가 : 그런데 에러가 났어요! :(

migrations 파일 안에 새로운 함수를 정의했는데 해당 파일을 가져오는데 계속해서 에러가 발생했다.

따라서 해당 파일의 함수를 직접 가져와서 suqsh한 파일에 재정의했다. 

<br/>

#### Squash File

```python 
from django.db import migrations, models

class Migration(migrations.Migration):
    replaces = [('app', '0001_initial'), ('app', '0002_custom_migrations'), ('app', '0003_profile_name')]
    initial = True
    dependencies = [
    ]
    operations = [
    	# 0001_initial
        migrations.CreateModel( ... ),
        # 0002_custom_migrations
        migrations.RunPython(
            code=app.migrations.0002_custom_migrations.combine_names,
        ),
        # 0003_profile_name
        migrations.AddField(...),
    ]
```

<br/>

#### Edited Squash File

```python
from django.db import migrations, models

def combine_names(apps, schema_editor):
    pass

class Migration(migrations.Migration):
    replaces = [('app', '0001_initial'), ('app', '0002_custom_migrations'), ('app', '0003_profile_name')]
    initial = True
    dependencies = [
    ]
    operations = [
    	# 0001_initial
        migrations.CreateModel( ... ),
        # 0002_custom_migrations
        migrations.RunPython(
            code=combine_names,
        ),
        # 0003_profile_name
        migrations.AddField(...),
    ]
```

<br/><br/>

## deconstruct

model migrations을 실행할 때 자동으로 system에 의해서 다뤄지지 못하는 것들을 위해 사용된다.

`customField` 를 생성하면, migrations시 해당 필드를 system이 읽지 못해 에러가 나게 된다.

따라서 해당 필드를 생성하고, System이 읽을 수 있게 Custom하는데 `deconstruct()` 는 Django가 custom한 class instance를 serialize하는 것을 그만 두게 하는 것이다.

이 함수는 어떤 argument도 없고, `path, args, kwargs` 를 반환한다.

(만약 superclass에 default value를 세팅했다면, 이 default value는 항상 포함되어있다는 것을 고려해야한다.)

예를 들어 

```python
class ExclusiveBooleanField(models.BooleanField):
    def __init__(self, on=None, *args, **kwargs):
        if isinstance(on, string_types):
            on = (on, )
        self._on_fields = on or ()
        super(ExclusiveBooleanField, self).__init__(*args, **kwargs)

    def deconstruct(self):
        name, path, args, kwargs = super(
            ExclusiveBooleanField, self).deconstruct()
        if self._on_fields:
            kwargs['on'] = self._on_fields
        return name, path, args, kwargs
```

<br/><br/>

# Writing database migrations

## automic

원자성이란, Transaction이 데이터베이스에 모두 반영되던가, 아니면 전혀 반영되지 않아야 한다는 것이다.

Postgresql, SQLite는 모두  **DDL Transaction** 을 지원한다.

DDL(Database Definition Language) Transaction 은 DDL을 진행하는 명령어 `CREATE, ALTER, DROP, RENAME, TRUNCATÈ` 의 명령어를 Transaction할 수 있는 기능이다.

Transaction이란 여러 명령어를 한번에 처리하고, 만약 한번에 되지 못한다면, Rollback을 하는 기능을 의미한다.

DDL Transaction을 Postgresql이 지원하는 이유는 `Write-ahead Log` 를 사용하기 때문이다.

Write-Ahaed Log란 Database에 작성하기 이전에 Log를 작성해 놓는 것을 의미한다.

단 `DROP` 과 같은 것들은 `Rollback` 이 불가능 하기 때문에 Transaction이 불가능하다.

```python
import uuid

from django.db import migrations, transaction

# Model의 값들을 Chunk로 나눠서 update
def gen_uuid(apps, schema_editor):
    MyModel = apps.get_model('myapp', 'MyModel')
    while MyModel.objects.filter(uuid__isnull=True).exists():
        # atomic을 유지
        with transaction.atomic():
            for row in MyModel.objects.filter(uuid__isnull=True)[:1000]:
                row.uuid = uuid.uuid4()
                row.save()

class Migration(migrations.Migration):
    # DDL Transaction을 지워하는 않는 DB에는 적용되지 않는다. 
    atomic = False

    operations = [
        migrations.RunPython(gen_uuid),
    ]
```

<br/><br/>

## runbefore

```python
class Migration(migrations.Migration):
    run_before = [
        ('third_party_app', '0001_do_awesome'),
    ]
```

<br/><br/>

## Migrating data between third party app 

```python
from django.apps import apps as global_apps
from django.db import migrations

def forwards(apps, schema_editor):
    try:
        OldModel = apps.get_model('old_app', 'OldModel')
    except LookupError:
        # The old app isn't installed.
        return

    NewModel = apps.get_model('new_app', 'NewModel')
    NewModel.objects.bulk_create(
        NewModel(new_attribute=old_object.old_attribute)
        for old_object in OldModel.objects.all()
    )

class Migration(migrations.Migration):
    operations = [
        migrations.RunPython(forwards, migrations.RunPython.noop),
    ]
    dependencies = [
        ('myapp', '0123_the_previous_migration'),
        ('new_app', '0001_initial'),
    ]

    if global_apps.is_installed('old_app'):
        dependencies.append(('old_app', '0001_initial'))
```

<br/><br/>

## Changing an unmanaged model to managed

기본적으로 True로 설정이 되어있고, True의 의미는 Django가 Database Table의 lifecycle을 관리할 수 있다는 의미이다. 

False라면, database tabel 생성 또는 삭제를 진행할 수 없다.

예를 들어 automatic primary key field를 model에 생성했는데, 만약 정의해 놓지 않았다면, 다음 개발자가 헷갈릴 것을 피하기위해, Database의 모든 Column 명은 적어놓지만 적용은 시키지 않는다.