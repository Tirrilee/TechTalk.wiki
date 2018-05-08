## 정리
- 클래스형 뷰는 재사용성을 위해 만들어졌다.
- 함수형 뷰 보다는 클래스형 뷰가 복잡하기 때문에 적절하게 섞어 사용하는 것이 좋다.
- 개발 시 함수형 뷰로 구현을 한 다음 클래스형 뷰로 리펙토링 하는 것을 추천한다.

## Fuction Base View 예시

#### Style 1
```python
def greeting(request, message='Good Day'):
  return HttpResponse(message)

def morning_greeting(request):
  return greeting(request, 'Good Morning')

def evening_greeting(request)
  return greeting(request, 'Good Evening')
```
#### Style 2
```python
def greeting_view(message):
  def view_fn(request):
    retunr HttpResponse(message)
  return view_fn

greeting = greeting_view('Good Day')
morning_greeting = greeting_view('Good Morning')
evening_greeting = greeting_view('Good Evening')
```

## Class Base View 예시
```python
from django.http import HttpResponse
from django.views import View

class GreetingView(View):
  message = 'Good Day'  # Class Variable
  
  def get(self, *args, **kwargs):
    return HttpResponse(self.message)
    
greeting = GreetingView.as_view()
    
class MorningGreetingView(View):
  message = 'Good Morning'  # Class Variable 재정의
  
morning_greeting = MorningGreetingView.as_view()
evening_greeting = GreetingView.as_view(message='Evening to ya')
```

## 실제로 사용해보기

### FBV
```python
def post_edit(request, id):
    instance = get_object_or_404(Post, id=id)    # Case 1) 인스턴스 획득 조건을 커스텀   
 
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES, instance=instance)
        if form.is_valid():
            post = form.save()
            return redirect('/success_url/')     # Case 2) 이동할 URL 변경
    else:
        form = PostForm()
    return render(request, 'templates/post_form.html', {'form' : form})  # Case 3) 추가 파라미터 지정

def article_edit(request, id):
    # 위 post_edit 뷰와 비슷한 루틴인데, 중복을 최소화하고 재사용성을 어떻게 높일 수 있을까요?
    raise NotImplementedError
```

### CBV
```python
form django.views import View

class EditFormView(View):
    model = None
    success_url = None
    template_name = None
   
    def get_object(self):
        pk = self.kwargs['pk']
        return get_object_or_404(self.model, id=pk)

    def get_success_url(self):
        return self.success_url

```