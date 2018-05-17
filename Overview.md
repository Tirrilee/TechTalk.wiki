
프레임워크에 기본이 되는 내용을 이해하기 위해서 [Document](https://docs.djangoproject.com/ko/1.11/)를 읽어보고, 추가로 코드 분석을 하는 방식으로 Django를 파헤쳐보려고 한다.

## 목차

- The Model Layer(모델 계층)
- The View Layer(뷰 계층)
- The Template Layer(템플릿 계층)
- Forms(폼)
- The Development Process(개발 프로세스)
- The Admin(관리자)
- Security(보안)
- Internationalization and localization(국제화와 지역화)
- Performance and Optimization(성능과 최적화)
- Python Compatibility(파이썬 호환성)
- Geographic Framework(지오그래픽 프레임워크)
- Common Web Application tools(일반적인 웹 어플리케이션 도구)
- Other Core Functionalities(다른 핵심 기능들)
- The Django open-source Project(Django 오픈 소스 프로젝트)

## 개요

### Django의 MTV

<img src="https://raw.githubusercontent.com/wkddnjset/wkddnjset.github.io/master/_posts/images/2018-05/MTV.png" style="width: 200px; margin:auto;">

- **Model(모델)**
    - DB구조를 설정하는 컴포넌트로, ORM 방식을 사용하여 SQL문을 직접 사용하지 않고 파이썬 객체로 접근하기 때문에 실제 DB와 거의 완벽하게 분리된다.
- **View(뷰)**
    - 데이터를 입력받거나 표시하는 컴포넌트로, MVC 패턴에서 Contraller에 속한다.
- **Template(템플릿)**
    - 디자인 영역의 분리 및 재사용성을 높이기 위해, HTML 구조만을 따로 모아놓은 곳으로 `템플릿 태그`를 사용하여 데이터를 제어한다.

### Django의 기본 구조

<img src="https://raw.githubusercontent.com/wkddnjset/wkddnjset.github.io/master/_posts/images/2018-05/DjangoFlow.png" style="width: 500px; margin:auto;">
