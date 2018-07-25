### 유저 이름 가져오기
- Porvider[제공업체]에 따른 유저이름 가져오는 방법이다.

### template
```html
{% if user.socialaccount_set.all.0.provider == 'kakao' %}
  {{ user.socialaccount_set.all.0.extra_data.properties.nickname }}
{% elif user.socialaccount_set.all.0.provider == 'naver' %}
  {{ user.socialaccount_set.all.0.extra_data.name }}
{% else %}
  {{ user }}
{% endif %}
```