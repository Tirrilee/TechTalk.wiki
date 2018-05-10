## 스토리 보드(user stroy)

기능 테스트는 사람마다 다르게 부르지만 그 의미는 같다.
> 기능 테스트(Functional Test) == 합격 테스트(Acceptance Test) == 종단 테스트(End-to-End Test)

기능 테스트의 시작점은 스토리보드 또는 시나리오(user story)를 작성하는 것이다.
아래와 같이 `function_tests.py`파일에 주석으로 기술하는 것으로 시작한다.

## function_tests.py

```python
from selenium import webdriver

browser = webdriver.Firefox()

# 영애씨는 온라인 일정관리 앱을 알게 되어 홈페이지에 방문한다.
browser.get('http://localhost:8000')

# 홈페이지에 방문해 보니 제목이 "일정관리"인 것을 보고 홈페이지에 올바르게 방문한 것을 확인한다.
assert '일정관리' in browser.title

# 일정을 입력할 수 있는 페이지로 바로 이동한다.

# 영애씨는 생일날 미역국을 끓이기 위해 텍스트박스에 "시장에서 미역 사기"를 입력한다.
# 영애씨가 엔터를 입력하면 페이지를 새로고침해서 모든 일정 목록을 보여준다.
# "1: 시장에서 미역 사기"가 첫 번째 할일로 일정 목록에서 보여진다.

# 영애씨는 추가로 할일 텍스트박스에 입력할 수 있고
# "미역을 물에 불리기"라고 입력한다.

# 다시 페이지를 새로고침해서 입력한 일정 두 가지 모두 목록에 표시한다.

# 영애씨는 일정 목록이 사이트에 올바로 저장되었는지 궁금해서
# 고유 URL 생성을 확인한다.

# 영애씨는 URL을 방문하고 일정 목록이 올바르게 있음을 확인한다.

# 영애씨는 이제 만족하고 잠을 자러간다.

browser.quit()
```
 `function_tests.py`파일을 실행하면 Django 사이트의 기본 제목이 여전히 `Welcome to Django`이기 때문에 아래와 같이 에러가 발생한다.

```bash
$ python function_tests.py 
Traceback (most recent call last):
  File "function_tests.py", line 9, in <module>
    assert '일정관리' in driver.title
AssertionError
```
