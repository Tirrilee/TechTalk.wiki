## Overview

Ask Django에서 Query 조회 부분을 공부한 내용을 정리하였습니다.

## Model Manager

- 데이터베이스 질의 인터페이스를 제공
- 디폴트 Manager로서 **ModelCls.objects**가 제공 

```python
ModelCls.objects.all() # 특정 모델의 전체 데이터 조회
ModelCls.objects.all().order_by('id')[:10] # 특정 모델의 10개 데이터를 id를 기준으로 정렬하여 조회
ModelCls.objects.create(title='New Title') # 특정 모델의 새 Row 저장
```
## QuerySet

- Django에서 SQL을 생성해주는 인터페이스
- Model Manger를 통해, 해당 Model에 대한 QuerySet을 획득
    - Post.objects.all()는 `"SELECT * FROM post;"`와 같은 SQL을 생성
    - Post.objects.create()는 `"INSERT INTO ...;"` 와 같은 SQL을 생성
- Chaining 지원 : QuerySet 수행 리턴값이 다시 QuerySet으로 사용
  
### Django Shell
```python
Post.objects.all() # Post모델 전체 조회
form django.db import connection # 실행된 SQL을 보기 위한 함수 import
connection.queries[-1] # 쿼리 조회

#################### 결과 값 #####################

{'sql':'SELECT "..." FROM "...", 'time':'0.000'}
```
### QuerySet을 통한 **AND 조건 조회**
- Chaining 
```python
queryset = ModelCls.objects.all() # 모델 전체 조회
queryset = queryset.filter(조건필드1=조건값1, 조건필드2=조건값2) # 모델 전체에서 조건필드1, 2 추가
queryset = queryset.filter(조건필드3=조건값3) # 조건필드 1,2에 조건필드 3 추가
```
> 조건필드 1~3 조건이 모두 AND로 지정

### OR조건 지정

```python
from django.db.models import Q

queryset = ModelCls.objects.all()
queryset.filter(Q(조건필드1=조건값1)|Q(조건필드2=조건값2)) # OR 조건
queryset.filter(Q(조건필드1=조건값1)&Q(조건필드2=조건값2)) # AND 조건
```

### 정렬 조건
- 기본 정렬 설정
```python
class Post(models.Model):
    # 필드 정의
    class Meta:
        ordering = ['id']
      # ordering = ['id', 'name'..] 이렇게 조건을 추가할 수 있지만 쿼리 성능 문제상 많은 조건은 피하자
```