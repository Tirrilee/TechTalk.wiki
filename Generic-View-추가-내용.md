## CBV에서 공통적으로 지원하는 옵션
- 템플릿을 사용하는 CBV
    - template_name : Default로 설정된 템플릿 경로를 변경하고자 할 경우
- 리스트 형
    - allow_empty(Default False) : 조회할 테이터가 없을 경우, 404 에러 처리
    - paginate_by(Default None) : 페이지당 갯수 지정
        - 지정시 페이징 처리(페이지 인자 예 : **?page=1**)
- 페이징 관련 클래스 : django.core.paginator.Page, django.core.paginator.Paginator