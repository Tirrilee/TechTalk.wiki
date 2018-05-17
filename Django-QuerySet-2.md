## Overview

Ask Django에서 Query 추가/수정/삭제 부분을 공부한 내용을 정리하였습니다.

## 데이터 생성하기(Create)

### 방법 1) 각 Model Instance의 save 함수를 통해 저장

```python
model_instance = ModelCls(필드명1=값1, 필드명2=값2) # 새로운 모델 Instance
print(model_instance.id) # 데이터베이스 저장 전이므로, None 값을 출력

####### 결과값 #####
None

model_instance.save() # 데이터 베이스에 저장을 한다.
print(model_instance.id) # 자동으로 할당된 id값을 출력
```

### 방법 2) 각 Model Manger의 create 함수를 통해 저장

```python
model_instance = ModelCls.objects.create(필드명1=값1, 필드명2=값2) # DB에 저장
print(model_instance.id) # 자동으로 할당된 id값을 출력
```

### Tip : 데이터베이스에는 **INSERT SQL**이 전달
```mysql
INSERT INTO ModelCls ('필드명1', '필드명2') VALUES ('값1', '값2');
```

## 데이터 수정하기(Update)

### 방법 1) 각 Model Instance 속성을 변경하고, save 함수를 통해 저장
- 각 Model Instance 별로 SQL 수행
- 다수 Row에 대해서 수행 시에는 성능저하가 발생할 수 있음

```python
instance = ModelCls.objects.get(id=1) # id가 1인 Instance 호출
instance.tags = 'Python, Django' # 해당 Instance에 tags 필드명 변환
instance.save() # Instance 저장
```

### 방법 2) QuerySet의 update 함수에 업데이트 할 속성값을 지정하여 일괄 수정
- 하나의 SQL로 동작하므로, 동작이 빠르다.

```python
queryset = ModelCls.objects.all()
queryset.update(tags="Python, Django") # 일괄 update 요청
```

### Tip : 데이터베이스에는 **UPDATE SQL**이 전달
```mysql
UPDATE ModelCls SET tags='Python, Django';
```

## 데이터 삭제하기(Delete)

### 방법 1) 각 Model Instance의 delete 함수를 호출하여, 데이터베이스 측의 관련 데이터 삭제
- 각 Model Instance 별로 SQL 수행
- 다수 Row에 대해서 수행 시에는 성능저하가 발생할 수 있음

```python
instance = ModelCls.objects.get(id=1) # id가 1인 Instance 호출
instance.delete() # Instance 삭제
```

### 방법 2) QuerySet의 delete 함수를 호출하여, 관련 데이터를 삭제
- 하나의 SQL로 동작하므로, 동작이 빠르다.

```python
queryset = ModelCls.objects.all()
queryset.delete() # 일괄 delete 요청
```

### Tip : 데이터베이스에는 **DELETE SQL**이 전달
```mysql
DELETE FROM ModelCls;
```

## 웹 서비스, 각 요청 반응속도에서의 병목

- 데이터베이스 : 아주 중요
    - DB로 전달/실행되는 SQL 갯수를 줄이고
    - 각 SQL의 성능/처리속도 최적화가 필요
- 로직의 복잡도 : 중요
- 프로그래밍 언어의 종류 : 대개는 미미

### django-debug-toolbar(디버깅 라이브러리)
- 현재 request/response에 대한 다양한 디버깅 정보를 보여줍니다.
- **SQLPanel**을 통해 각 요청 처리 시에 발생한 SQL 내역 확인 가능 
- 웹 서비스 성능과 직결 = 응답속도