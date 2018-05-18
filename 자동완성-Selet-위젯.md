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

## Ajax를 위한 자동완성

- Select Option의 수가 많을 경우 속도가 느려질 수 있기에, Ajax로 필요한 데이터만 가져온다.

### views.py

```python
from django.http import JsonResponse
from .models import Contry

def contry_list(request):
    qs= Country.objects.all()
    q = request.GET.get('q')
    qs = qs.filter(name__icontains=q)
    results = [{ 'id':country.id, 'text':country.name } for country in qs]
    return JsonResponse({
        'results':results,
    })
```