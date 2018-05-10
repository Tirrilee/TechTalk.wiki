# Javascript Event Handler 기능 구현

Image를 등록할 때
1) Main Image의 경우(1개만 존재)는 이미지를 찾는 버튼을 누르면 현재 등록된 Main Image를 삭제하고 새로운 이미지로 Update합니다.
2) Sub Image(1개 이상 존재)의 경우는 이미지를 찾는 버튼을 누르고 이미지 선택이 완료되면 새로운 이미지를 Update하고, 이미지 삭제 버튼을 따로 두어 이미지를 삭제버튼을 클릭했을 때 바로 삭제하게 됩니다.

이러한 방법을 사용할 경우 View단에서 javascript으로 button event를 읽어야하는데 javascript에 event 등록 방식에 대해서 더 공부하고 싶어 글을 작성하게 되었습니다. (자알못..) 앞으로 View단을 많이 구현할텐데 javascript을 좀 더 꼼꼼히!!!!

## Event  등록 방식

### inline 방식

button을 누르면 onclick event가 발생하여 Hello World 메시지가 있는 알림창을 띄울 수 있습니다.

```html
<input type="button" onclick="alert('Hello world');" value="button" />
```
이벤트가 발생한 대상을 필요로하는 경우 this를 통해 참조할 수 있습니다.

```html
<!--자기 자신을 참조하는 불편한 방법-->
<input type="button" id="target" onclick="alert('Hello world, '+document.getElementById('target').value);" value="button" />

<!--this를 통해서 간편하게 참조할 수 있다-->
<input type="button" onclick="alert('Hello world, '+this.value);" value="button" />
```

### property listener 방식

이벤트 대상에 해당하는 객체의 프로퍼티(id)로 이벤트를 등록하는 방식입니다.

```html
<input type="button" id="target" value="button" />

<!-- 프로퍼티를 이용해서 등록 -->
<script>
    var t = document.getElementById('target');
    t.onclick = function(){ alert('Hello world'); }
</script>

<!-- 이벤트 객체 -->
<script>
    var t = document.getElementById('target');
    t.onclick = function(event){ alert('Hello world, '+event.target.value) }
</script>
```

### addEventListener 방식

가장 권장하는 방식 중 하나입니다.
이 방식을 이용하면 여러개의 이벤트 핸들러를 등록할 수 있습니다.
ie8이하에서는 호환되지 않지만 우리는 그건 생각하지 않기로 합시다. (chrome 쓰세여 chrome)

```html
<input type="button" id="target" value="button" />

<input type="button" id="target1" value="button1" />
<input type="button" id="target2" value="button2" />

 <script>
    var t = document.getElementById('target');
    var t1 = document.getElementById('target1');
    var t2 = document.getElementById('target2');

    // 여러 개의 Event 등록
    t.addEventListener('click', function(event){ alert('Hello world, '+event.target.value); });
    t.addEventListener('click', function(event){ alert(2); });

    // Event를 Function으로 만들어 실행
    function btn_listener(event)
    { switch(event.target.id)
      { case 'target1': alert(1); break;
        case 'target2': alert(2); break; } }
  t1.addEventListener('click', btn_listener);
</script>
```