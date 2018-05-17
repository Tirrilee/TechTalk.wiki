## Overview

Ask Django 커스텀 위젯 내용을 정리하였습니다.

## Widget

- UI 입력 요소
- class Widget(attrs=None)
    - attrs : 해당 tag의 property 지정
    - self.attrs 를 통해 접근 가능

```python
from django import forms
name = forms.TextInput(attrs={'size':10, 'title':'Your name',})
name.render('name','value',attrs=None)

# <input title='Your name' type='text' name='name' value='A name' size='10' required />
```

