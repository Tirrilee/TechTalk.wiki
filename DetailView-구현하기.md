## 정리
- DetailView를 사용해서 파라미터를 받을 경우 Default값으로 pk가 설정되며 멤버함수 `get_object`를 사용해서 커스텀 할 수 있다.

## FBV
```python
from django.shortcuts import get_object_or_404, render

def post_detail(request, pk):
    # post = Post.objects.get(pk=pk) # XXX:DoesNotExist 예외가 발생할 수 있음 -> 500 상태코드
    post = get_object_or_404(Post, pk=pk)
    return render(request, 'blog/post_detail.html',{
        'object' : post,
        'post' : post,
    })
```

## CBV
```python
from django.views.generic import DetailView

post_detail = DetailView.as_view(model=Post)
```