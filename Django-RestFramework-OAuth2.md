## Django RestFramework OAuth2

- [django-rest-framework-social-oauth2 Document](https://github.com/RealmTeam/django-rest-framework-social-oauth2)
- [python-social-auth Pipeline](https://python-social-auth-docs.readthedocs.io/en/latest/pipeline.html#extending-the-pipeline)

<br/>

### Facebook 연동 방법

- [Facebook App](https://developers.facebook.com/apps/2016323308668246/fb-login/quickstart/)
- [Get Access Token For Test](https://developers.facebook.com/tools/accesstoken/?locale=es_LA)
- [Facebook API 탐색기](https://developers.facebook.com/tools/explorer/2016323308668246?method=GET&path=353993755388423&version=v3.2)

```python
INSTALLED_APPS = (
    ...
    # OAuth
    'oauth2_provider',
    'social_django',
    'rest_framework_social_oauth2',
)

REST_FRAMEWORK = {
    ...
    'DEFAULT_AUTHENTICATION_CLASSES': (
        ...
        # OAuth
        # 'oauth2_provider.ext.rest_framework.OAuth2Authentication',  # django-oauth-toolkit < 1.0.0
        'oauth2_provider.contrib.rest_framework.OAuth2Authentication',  # django-oauth-toolkit >= 1.0.0
        'rest_framework_social_oauth2.authentication.SocialAuthentication',
    )
}

REST_FRAMEWORK = {
    ...
    'DEFAULT_AUTHENTICATION_CLASSES': (
        ...
        # OAuth
        'oauth2_provider.contrib.rest_framework.OAuth2Authentication',  # django-oauth-toolkit >= 1.0.0
        'rest_framework_social_oauth2.authentication.SocialAuthentication',
    )
}

AUTHENTICATION_BACKENDS = (

    # Facebook OAuth2
    'social_core.backends.facebook.FacebookAppOAuth2',
    'social_core.backends.facebook.FacebookOAuth2',

    # django-rest-framework-social-oauth2
    'rest_framework_social_oauth2.backends.DjangoOAuth2',

    # Django
    'django.contrib.auth.backends.ModelBackend',
)

# Facebook configuration
SOCIAL_AUTH_FACEBOOK_KEY = '<your app id goes here>'
SOCIAL_AUTH_FACEBOOK_SECRET = '<your app secret goes here>'

# Define SOCIAL_AUTH_FACEBOOK_SCOPE to get extra permissions from facebook. 
# Email is not sent by default, to get it, you must request the email permission:
SOCIAL_AUTH_FACEBOOK_SCOPE = ['email']
SOCIAL_AUTH_FACEBOOK_PROFILE_EXTRA_PARAMS = {
    'fields': 'id, name, email'
}
```

<br/>

### KakaoTalk 연동 방법

- [Kakao Developer](https://developers.kakao.com/)

```python
AUTHENTICATION_BACKENDS = (
    # KAKAO OAuth2
    'social_core.backends.kakao.KakaoOAuth2',
)

# Kakao configuration
SOCIAL_AUTH_KAKAO_KEY = '<your kakao key goes here>'
SOCIAL_AUTH_KAKAO_SCOPE = ['email']
```

<br/>

### pipeline

```python
SOCIAL_AUTH_PIPELINE = (
    # user에 대해서 얻을 수 있는 정보와, 이후에 user instance를 생성할 수 있는 간단한 format
    'social_core.pipeline.social_auth.social_details',

    # 우리가 권한을 준 어떤 서비스로부터 얻은 social uid
    'social_core.pipeline.social_auth.social_uid',

    # 현재 auth process의 validation을 확인
    # email이나 domain이 whitelists에 적용이 되는지 등 
    'social_core.pipeline.social_auth.auth_allowed',

    # social-account가 이미 site에 속해있는지 여부를 체크
    'social_core.pipeline.social_auth.social_user',

    # username을 만들고 마지막에 random string을 붙임 (충돌이 있을 때)
    'social_core.pipeline.user.get_username',

    # email address를 확인하기 위해 validation email을 보냄
    # 'social_core.pipeline.mail.mail_validation',

    # 현재 할당된 social detail에 비슷한 이메일을 가진 다른 사용자를 추가
    # 'social_core.pipeline.social_auth.associate_by_email',

    # 사용자를 찾지 못했다면 User 생성
    'social_core.pipeline.user.create_user',

    # 중간에 Profile을 등록해야하기 때문에 
    'profiles.pipeline.create_profile', # 새로 만들어서 등록한 pipeline

    # social account에 할당된 record 생성
    'social_core.pipeline.social_auth.associate_user',

    # social record 에서 할당된 값과 함께 extra_data field를 덧붙임
    'social_core.pipeline.social_auth.load_extra_data',

    # auth service에서 바뀐 데이터 정보를 업데이트
    'social_core.pipeline.user.user_details',
)
```

<br/>

### Custom Pipeline

```python
from urllib.request import urlopen
from django.core.files.base import ContentFile
from django.contrib.auth.models import User
from profiles.models import Profile

def create_profile(backend, user, response, *args, **kwargs):
    profile = Profile(user=user) if kwargs['is_new'] else Profile.objects.get(user__username=user.username)
    if backend.name == 'facebook':
        profile.email = response.get('email', '')
    elif backend.name == 'kakao':
        properties = response.get('properties', '')
        if properties != '':
            profile.nick_name = properties.nickname
    else:
        return 0
    profile.save()

```

<br/>

### urls

```python
urlpatterns = [
    path('auth/', include('rest_framework_social_oauth2.urls')),
] 
```

<br/>

### Application 등록

django admin의 ``Application model`` 에 새로운 Application 한 개를 등록한다.

- Client ID : 카카오톡에서 얻어온 Key, Facebook에서 얻어온 APP ID
- User 선택
- Client Type : Public
- Authorization Grant Type : Client credentials

<br/>

### Test

``localhost:8000/auth/convert-token``  에서 ``POST`` 로 

```
{
	"grant_type" : "convert_token",
	"client_id" :"kakaotalk client id",
	"backend":"kakao",
	"token":"access token"
}
```

를 보내면 response가 온다.

<br/>

## 배포 (elatic beanstalk)

- [Elastic Beanstalk Django 배포하기](https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/create-deploy-python-django.html)

### .ebextensions 생성

``$ mkdir .ebextensions``

``$ vi django.config``

```
option_settings:
  aws:elasticbeanstalk:container:python:
    WSGIPath: sinabro/wsgi.py # wsgi.py 파일이 있는 경로
```

### eb deploy

``$ eb init``

``$ eb create``

``$ eb deploy``

<br/>

## 배포시 주의할 점

``WSGIPassAuthorization``는 기본적으로 **OFF** 되어있는데 이 값을 **ON** 으로 변경해야한다.

만약 OFF로 해놓으면 ``401 UnAuthorized`` /  ``Invalid token header. No credentials provided`` 에러가 발생한다.

[WSGIPassAuthorizaion 문제 해결 방법](https://stackoverflow.com/questions/22279301/authorization-credentials-stripped-django-elastic-beanstalk-oauth)

**.ebextensions** 아래에 **wsgi_custom.config** (이름은 상관없음) 을 만들고

```
files:
  "/etc/httpd/conf.d/wsgihacks.conf":
    mode: "000644"
    owner: root
    group: root
    content: |
      WSGIPassAuthorization On
```

해당 값을 추가한다.

<br/>

### Request 

#### GET Access Token

```
{
"grant_type" : "convert_token",
"client_id" :"429241181710-4nqtahldutrv2ahm368u36vg3ih45egm.apps.googleusercontent.com",
"backend":"google-oauth2",
"token":"ya29.GlyCBha5vkQ_r2vok-dMeC1gyNFOVGpkgx_OA_-On1pw0…n-YEQ3G8amzhonFw8kWiew4SOQ5HkLZWFF8mg2EjfeIimUiEg"
}
```

```
{
"grant_type" : "convert_token",
"client_id" :"6PJ762YVv7Vn02tguP2J1W9k2CuByH8pBobLwsNE",
"backend":"facebook",
"token":"EAAcp1dqQxVYBAHC4BV2FskQigFMlP4qv3nO2sFAOZAkS8X1nZBTd3XTcLQzoDDuAq9RKh9ZBKa79FZAekrz5TSHl49iI2eNF3L1qUihqmomC7jTNRci9UyoEas6CZCCApbIo7XIcVCGM4g3mhkqiNXyILZAZBX3OWNJzYKP4kUxKW1CL8oMhYS8yTDgSdtS0YoZD"
}
```

```
{
"grant_type" : "convert_token",
"client_id" :"918ca089db005843e234c95be017b77f",
"backend":"kakao",
"token":"Kev3-by9CquBv17E7cIo9eC2MEyb-OJIno6cWQoqAuYAAAFoZyx2AA"
}
```

<br/>

#### Refresh Token

```
{
"grant_type":"refresh_token",
"client_id":"918ca089db005843e234c95be017b77f",
"refresh_token":"fMDnbxKxvtiuSZFuvDElyGR15Ybe3N"
}
```