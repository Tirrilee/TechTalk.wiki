# Realtime Service 구현 시 Delay 줄이기

이 글은 [우아한 형제들 기술블로그 - RealTime Service](http://woowabros.github.io/woowabros/2017/09/12/realtime-service.html)를 읽고 필요한 부분만 정리한 글입니다.

## 우아한 형제들은 지금

우아한 형제들에서는 배민 라이더스 주문 처리 건을 위해서 주문 관련 웹 서비스를 구동하고 있습니다.
이 웹서비스의 경우
```
1) 콜센터 직원이 바로 주문 발생을 알아야함
2) 라이더는 즉시 배달 건의 존재를 알아야함
3) 배달의 상태와 라이더의 실시간 위치가 업데이트 되어야함
```
이라는 사명을 가진 웹사이트입니다. 즉 RealTime Service를 해야한다는 것이죠
주문 건이 급증할 수록 DB Select Traffic이 많아져 서비스가 위험해 진 적도 있었다고 합니다.

따라서 우아한 형제들에서는 실시간 이벤트 서버를 도입했습니다.

## Angular JS 양방향 바인딩 과 Socket.io를 이용한 실시간 데이터 동기화

주문과 배달의 생성 상태 변경이 있을 때마다 socket.io 실시간 이벤트를 전송하고 수신 시 api를 호출하여 배달 리스트를 갱신하는 방식을 사용했지만 peek time에는 select의 요청이 많아지게 됩니다.

angularjs model 변경은 angular가 알아서 view에 반영하기 때문에 실시간 이벤트를 송 수신 할 때마다 배달 리스트를 호출하지 않고 배달데이터를 CRUD한 후 실시간 이벤트 메시지로 angularjs model에 반영하면 view는 자동으로 실시간으로 반영됩니다!

> 데이터의 생성, 업데이트, 삭제를 database에 반영하고 곧바로 socket.io 서버의 실시간 이벤트 메시지로 데이터를 전송 angularjs model에 반영, 뷰는 모델의 변경에 자동 갱신 되기 때문에 client수에 관계없이 사실상 database를 주기적으로 select하는 행위는 거의 일어나지 않으며 배달데이터는 실시간으로 관제 및 라이더에게 반영됩니다.

이는 어쩌면 완벽해 보일 수도 있는 로직이지만 Brower의 상태는 그렇지 못했습니다

## Browser의 성능

실시간으로 화면이 Rendering 되는 것은 문제가 없으나 버튼을 클릭한다는 행위를 하면 0.5초 정도의 Delay가 발생했다고 합니다. 일반적인 초기 화면 진입 이후 View의 Rendering이 거의 없는 Static한 페이지와 달리 배민 라이더 현황 페이지는 javascript가 실시간으로 이벤트를 수신받고 모델에 반영하고 View에 Rendering 하는 등을 하기 때문에 Delay가 발생할 수 밖에 없는 환경이었습니다.

이를 해결하기 위해 아래의 해결 방법을 이용하였습니다.

+) 이는 Ajax를 이용해서 실시간으로 대량의 데이터를 가져와야 할 때 매우 유용할 것으로 생각됩니다!! :)

> 1) 모든 loop를 native for로 변경
순수 javascript의 역행 루프로 루프문을 변경하였습니다.
```js
// length를 지역 변수에 미리 선언(매번확인하지 않는다), 루프 순서를 역으로
for (var i = delivery.length-1; i >= 0; i--) {
  	// for문 내부에 배열을 지역변수에 할당
    var deliveryItem = delivery[i];
    deliveryItem.deliveryStatus = "pickup";
};
```
위와 같이 코드를 구성하면 delivery.length를 매번 확인 하지 않아도 되고
delivery[i] 또한 매번 확인하지 않아도 되는 장점이 있습니다.

> 2) setTimeout을 사용하여 로직을 큐로 넘긴다.

javascript은 단일 Thread이므로 먼저 수행된 작업이 끝날 때까지 다음 작업은 대기하게 됩니다. 무거운 작업이 있다면 사용자는 당연히 delay를 느낍니다.

이러한 점을 해결하기 위해 setTimeout을 이용하여 작업 실행 시 javascript engine에서 UI 작업 큐로 작업을 넘기고 event loop가 큐의 쌍여있는 task를 처리하여 blockin을 감소하게 만들면 성능은 더욱 향상 될 수 있습니다.

> 3) App 처럼 화면에 나타나는 리스트만 Rendering

 v-repeat이라는 angular js용 오픈소스 모듈을 사용하면 scroll up & down 할 때 화면에 나타는 tr를 Rendering하여 사라지는 tr은 제거되도록 처리합니다. 이는 리스트가 수백 수천개라고 할 지라도 화면에 보이는 데이터만 존재하기 때문에 실질적으로 digest loop가 관리하는 모델의 개수가 현저히 줄어듭니다.

+) 오류 발생 시 바로 이메일로 오류 전송!!!
