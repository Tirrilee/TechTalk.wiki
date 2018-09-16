## VLAN이란?

VLAN과 함께 HUB & Switch 를 알아보자

### HUB

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Network/hub.png" height="200px"/>

한개의 허브에 여러개의 컴퓨터가 묶여 있다면

힌개의 컴퓨터에서 다른 특정 컴퓨터로 리소스를 보내야할 때

허브는 연결된 모든 컴퓨터에 리소스를 보내고

받은 컴퓨터는 자신이 필요가 없는 자원이면 무시하게 된다.

### Switch

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Network/Switch.png" height="200px"/>

한개의 스위치에 여러개의 컴퓨터가 묶여있다면

한개의 컴퓨터에서 다른 특정 컴퓨터로 리소스를 보내야할 때

스위치는 연결된 컴퓨터중 자신이 보내야할 컴퓨터에만 리소스를 보낸다.

### VLAN

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Network/VLAN.png" height="200px"/>

VLAN은 각각의 컴퓨터가 각각의 VLAN에 묶여있고,

VLAN이 같으면 같은 VLAN에서 움직이지만 VLAN이 다르면 Router를 이용해서 통신해야한다.

위의 그림에서 파란색 상자를 빨간색으로 옮길 수 있고, 빨간색 박스를 초록색 박스로 옮길수도 있어서, 유동성이 높아 편리하다.

 <img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Network/VLAN*2.png" height="200px"/>
 
VLAN은 여러개의 컴퓨터를 묶어야될때 유용한데, 위와 같이 여러개의 컴퓨터가 묶여있더라도 Router로 통신하면 편리하게 사용이 가능하디.

만약 다른 빌딩에 있는 컴퓨터라면 router로 묶으면 되고, 사람들이 자리를 변경하더라도, switch cable을 변경할 필요없이 손쉼게 변경이 가능하다.

<br/><hr/><br/>

## NAT (Network Address Translation)

<img src="https://github.com/Tirrilee/TechTalk/blob/master/img/Network/NAT.png" height="200px"/>

``10.0.0.2`` 즉 10으로 시작하는 ip의 경우 사설 ip이다. 

이 아이피는 주로 회사에서 많이 사용하는데, 회사의 내용이 외부에 노출되면 안될 때 사용한다.

이 아이피대역에서는 외부와 연결이 불가능한데, 만약 외부와 연결을 하게하려면  ``NAT``를 사용해야한다.

``사설 ip`` > ``NAT`` > ``Internet`` 으로 가는데 NAT에서 사설 ip 대역에 임시로 ip를 부여한다.

그럼 반대로 ``Internet`` > ``NAT`` > ``사설 ip`` 로 갈 때 NAT에서는 들어오는 ip와 사설 ip가 매칭된 것을 보고 알맞은 사용자에게 정보를 전송해준다.