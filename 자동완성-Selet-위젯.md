## Overview

[Select2](https://select2.org/) jQuery 라이브러리를 사용하여 자동완성 Select 위젯을 구현하기.

## 실습

### widget.py

```python
class AutoCompleteSelect(forms.Select):
    template_name = 'widget/autocomplete_select.html'

    class Media:
        css = {
            'all' : [
                '//cdnjs.cloudflare.com/ajax/libs/select2/4.0.6-rc.0/css/select2.min.css'
            ],
        }
        js = {
            '//code.jquery.com/jqeury-2.2.4.min.js',
            '//cdnjs.cloudflare.com/ajax/libs/select2/4.0.6-rc.0/js/select2.min.js'
        }

    def build_attrs(self, *args, **kwargs):
        context = super().build_attrs(*args, **kwargs);
        context['style'] = 'min-width:200px;'
        return context
```

### widget/autocomplete_select.html

```html
{% include "django/forms/widgets/select.html %}
<script>
$(function() {
    var options = { minimumInputLength : 1 };
    $('#{{ widget.attrs.id }}').select2(options);
});
</script>
```

### forms.py

```python
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = '__all__'
        widgets = {
            'country' : AutoCompleteWidget,
            'rating' : RateitjsWidget, # 별점 위젯..
        }
```

## Ajax를 사용한 자동완성

- Select Option의 수가 많을 경우 속도가 느려질 수 있기에, Ajax로 필요한 데이터만 가져온다.

### views.py

```python
from django.http import JsonResponse
from .models import Country

def country_list(request):
    qs= Country.objects.all()
    q = request.GET.get('q')
    qs = qs.filter(name__icontains=q)
    results = [{ 'id':country.id, 'text':country.name } for country in qs]
    return JsonResponse({
        'results':results,
    })
```
### urls.py

```python
from django.conf.urls import url
from .views import *

urlpatterns = [
    url(r'^country/$', country_list, name='country_list'),
]
```
### forms.py

```python
from django.url import reverse_lazy
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = '__all__'
        widgets = {
            'country' : AutoCompleteWidget(ajax_url=reverse_lazy('country_list'),
            'rating' : RateitjsWidget, # 별점 위젯..
        }
```

### widget.py

```python
class AutoCompleteSelect(forms.Select):
    template_name = 'widget/autocomplete_select.html'

    """
    내용입력
    """
 
    # ajax_url 파라미터를 받아오기
    def __init__(self, ajax_url, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.ajax_url = ajax_url

    # ajax_url을 템플릿으로 넘겨주기
    def get_context(self, *args, **kwargs):
        context = super().get_context(*args, **kwargs)
        context['ajax_url'] = self.ajax_url
        return context

    # 관리자 페이지에 초기 리스트를 불러오는 것 방지
    def optgroups(self, name, value, attrs=None):
        existed_ids = [_id for _id in value if _id]
        self.choices.queryset = self.choices.queryset.filter(id__in=existed_ids)
        return super().optgroups(name, value, attrs=None)
```

### widget/autocomplete_select.html

```html
{% include "django/forms/widgets/select.html %}

<script>
$(function() {
    var options = { minimumInputLength : 1 }; 
    var = '{{ ajax_url|default:"" }}';

    if ( ajax_url.length > 0 ){
        options['ajax'] = {
        'url': ajax_url,
        'dataType : 'json',
        };
    }
    $('#{{ widget.attrs.id }}').select2(options);
});
</script>
```