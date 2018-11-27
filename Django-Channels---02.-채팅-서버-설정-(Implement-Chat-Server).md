# Django Channels - 02. 채팅 서버 설정 (Implement Chat Server)
## 목표 : 양자간 커뮤니케이션 가능한 채팅방 개설
### 1. `chat/templates/chat/room.html` 채팅방 view 템플릿 만들기
```
chat/
    __init__.py
    templates/
        chat/
            index.html
            room.html
    urls.py
    views.py
```
#### `chat/templates/chat/room.html` 파일에 아래의 템플릿 코드 입력
```
<!-- chat/templates/chat/room.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8"/>
    <title>Chat Room</title>
</head>
<body>
    <textarea id="chat-log" cols="100" rows="20"></textarea><br/>
    <input id="chat-message-input" type="text" size="100"/><br/>
    <input id="chat-message-submit" type="button" value="Send"/>
</body>
<script>
    var roomName = {{ room_name_json }};

    var chatSocket = new WebSocket(
        'ws://' + window.location.host +
        '/ws/chat/' + roomName + '/');

    chatSocket.onmessage = function(e) {
        var data = JSON.parse(e.data);
        var message = data['message'];
        document.querySelector('#chat-log').value += (message + '\n');
    };

    chatSocket.onclose = function(e) {
        console.error('Chat socket closed unexpectedly');
    };

    document.querySelector('#chat-message-input').focus();
    document.querySelector('#chat-message-input').onkeyup = function(e) {
        if (e.keyCode === 13) {  // enter, return
            document.querySelector('#chat-message-submit').click();
        }
    };

    document.querySelector('#chat-message-submit').onclick = function(e) {
        var messageInputDom = document.querySelector('#chat-message-input');
        var message = messageInputDom.value;
        chatSocket.send(JSON.stringify({
            'message': message
        }));

        messageInputDom.value = '';
    };
</script>
</html>
```
### 2. chat/views.py 파일에 room.html 뷰 함수 만들기
```
# chat/views.py
from django.shortcuts import render
from django.utils.safestring import mark_safe
import json

def index(request):
    return render(request, 'chat/index.html', {})

def room(request, room_name):
    return render(request, 'chat/room.html', {
        'room_name_json': mark_safe(json.dumps(room_name))
    })
```

### 3. chat/urls.py 파일에 URL 설정 코드 입력
# chat/urls.py
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^$', views.index, name='index'),
    url(r'^(?P<room_name>[^/]+)/$', views.room, name='room'),
]

### 4. django 서버 실행
`$ python3 manage.py runserver`

### 5. 채팅방 개설
`http://127.0.0.1:8000/chat/` 경로로 이동 후 방이름 란에 `lobby` 입력

##### 채팅방에 접속 시 room 뷰에 의해서 웹소켓에 접속을 시도하지만 아직 컨슈머를 만들지 않음
웹소켓에 접속을 시도하는 코드는 room.html 의 자바스크립트 코드 임.

웹소켓 URL = ws://127.0.0.1:8000/ws/chat/lobby/
![image](https://user-images.githubusercontent.com/35215439/49091990-59cd8680-f2a4-11e8-83e2-a01085667290.png)
