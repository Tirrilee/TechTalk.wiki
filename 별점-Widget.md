## Overview

Ask Django 별점 위젯 만들기 강의를 보고 정리한 내용입니다.

## 실습
- 관리자 페이지에서 별점 부분을 커스텀 위젯을 사용해 구현해보겠습니다.
- [Rateit.JS](https://github.com/gjunge/rateit.js/) 라이브러리를 사용합니다.

### admin.py
```python
form .forms import PostForm

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    form = PostForm
```

### forms.py
```python
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = '__all__'
        widgets = {
            'rating':'RateitjsWidget'
        }
```

### widget.py

```python
from django import forms

class RateitjsWidget(forms.TextInput):
    input_type = 'rating'
    template_name = 'widgets/rateitjs_number.html'

    class Media: # {{ forms.media }}로 템플릿에 삽입
        css = {
            'all':[
                'rateit.js/rateit.css',
            ]
        },
        js = [
            '//code.jquery.com/jquery-2.2.4.min.js', # 제이쿼리 CDN //배포시 설치해서 사용하는것이 좋음
            'widgets/rateit.js/jquery.rateit.min.js',
        ]
    
    # Rating Step 지정하기
    def build_attrs(self, *args, **kwargs):
        attrs = super().build_attrs(*args, **kwargs)
        attrs.update({
            'min':0,
            'max':5,
            'step':1,
        })
        return attrs
```

### rateitjs_number.html
```html
{% include "django/forms/widgets/input.html" %}

<div id="rateit_{{ widget.attrs.id }}" class="rateit" data-rateit-backingfld="#{{ widget.attrs.id }}"></div>
```