### 유저 이름 가져오기
- Porvider[제공업체]에 따른 유저이름 가져오는 방법이다.

### allauth/models.py
```python
@python_2_unicode_compatible
class SocialAccount(models.Model):
    # 이 부분을 ForeignKey 에서 OneToOneField로 바꾼다.
    user = models.OneToOneField(allauth.app_settings.USER_MODEL,
                             on_delete=models.CASCADE)
    provider = models.CharField(verbose_name=_('provider'),
                                max_length=30,
                                choices=providers.registry.as_choices())
    ...
```

### template
```html
{% if user.socialaccount.provider == 'kakao' %}
    {{ user.socialaccount.extra_data.properties.nickname }}
{% elif user.socialaccount.provider == 'naver' %}
    {{ user.socialaccount.extra_data.name }}
{% else %}
    {{ user }}
{% endif %}
```