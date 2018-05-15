# Protocol과 Socket 통신

TCP/IP, UDP에 관련된 통신의 개념과 Socket 통신의 예제를 공부했습니다.

## Protocol

간단하게 Socket 통신을 구현하기 위해 필요한 Protocol을 공부해보았습니다.

### OSI7계층과 TCP/IP 4계층

OSI 7계층은 워낙 유명하기 때문에 Google에 한번 찾아보시길 바랍니다. TCP/IP 4계층은 OSI 7계층을 단순화 시켜서 4개의 계층으로 만든 것입니다.

```
1. Application Layer : 네트워크를 사용하는 응용프로그램 (FTP, Telnet, SMTP 등)
2. Transport Layer    : 도착을 원하는 시스템까지 데이터를 전송하기 위한 일을 하는 계충
3. Internet Layer       : 데이터를 정의하고 데이터 경로를 배정하는 일(Routing)을 담당
4. Physical Layer       : 물리적 계층 즉 이더넷 카드와 같은 하드웨어
```

### TCP/IP 4계층에 의한 데이터 전송

그럼 실제로 어떻게 데이터가 전송되는 지 간단하게 알아보겠습니다.

```
1. Mozilla나 IE 같은 브라우저를 사용해서 URL을 입력을 통해  웹페이지 요청한다.
2. 사용자의 요청을 전달되기 용이한 패킷으로 만들기 위해 TCP 패킷으로 만든다.
3. 인터넷상에서 원하는 주소로 이동할 수 있도록 IP 패킷으로 만든다.
4. 이더넷 카드로 보내져서 Internet으로 나간다.

1. TCP/IP 패킷을 보내기 위한 여러 장치들을 통해  다른 이더넷 카드로 TCP/IP 패킷이 전달되게 된다.
2. 이 패킷은 Internet Layer로 보내지고 IP 패킷을 분석해 정보를 파악하게 된다.
3. 목적지가 자신이면 다시 Transport Layer로 보내고 누락된게 있으면 다시 요청한다.
4. 이후 Application Layer로 보낸다.
5. Application Layer는 Web Server(IIS, Apache 등) 통신메시지를 HTTP Protocol에 준하여 검사를 하고 
   사용자가 요청한 웹페이지를 읽어들여 Transport 계층으로 보내며 다시 정반대의 순서를 거친다.
6. 최종적으로 웹 브라우저는 웹페이지를 받아서 HTTP Protocol에 준하여 Rendering 작업을 거친 후 화면에 뿌려준다.
```
### 그렇다면  TCP, IP, UDP란?

#### IP (Internet Protocol)

이해하기쉽게 컴퓨터와 컴퓨터 간의 데이터 패킷을 전송하기 각 node에 쓰여진 주소라고 볼 수 있습니다. IP는 4byte로 이루어진 주소번호로 이를 이용해서 node를 구분하고 목적지를 찾아가게 됩니다.  한 번 패킷을 전송하면 이후로는 재전송, 전송 중 오류등에 관여하지 않습니다.

+) 숫자로 된 인터넷 주소를 사람이 식별하는 건 쉽지 않기 때문에 IP주소를 인간이 식별하기 쉬운 Domain Name으로 변환시켜주는 것이 ``Domain Name Service`` 입니다.

#### TCP (Transmission Control Protocol)

Server와 Client 간의 데이터를 신뢰성있게 전달하기 위해 만들어진 프로토콜입니다. 데이터는 네트워크 선로를 통해 전달되는 과정에서 손실되거나 순서가 뒤바뀔 수 있는 데 TCP는 손실을 검색해서 교정하고 순서를 재조합할 수 있습니다.

하지만 Network Overhead가 날 위험이 있고 이로 인해 속도가 느려질 수 있습니다.

#### UDP (User Datagram Protocol)

TCP와는 다르게 테이터를 패킷으로 나누고 반대편에서 재조립하는 과정을 거치지 않으며 수신지에서 재대로 받던 받지 않던 신경을 쓰지 않고 데이터만 보냅니다. 목적지에 도달해서 순서 뒤바꿈이나 에러, 재전송에 관련된 사항은 어플리케이션에서 처리해주어야합니다.

속도가 빠르고, 별도의 연결이 필요하지 않으며 ACK를 이용해 확인을 받는 것이 없기 때문에 TCP 프로토콜보다는 빠른 속도를 낼 수 있습니다.

즉 TCP와 UDP의 특징을 정리해보자면

> TCP
- Connection Oriented Protocol : 연결 설정 후 통신 가능
- 신뢰성 있는 데이터 전송 : 데이터 재전송 등을 통해 손실된 패킷 처리
- 1:1 통신 (unicast)
- 데이터 경계를 구분(유지)하지 않음 ("이재연" 이라고 전송해도 "이" "재연" 이렇게 수신 가능함 - byte로 구분)

> UDP
- Connectionless Protocol : 연결 설정 없이 통신 가능
- 신뢰성 없는 데이터 전송
- 1:1 통신 / 1:N 통신 (Broadcast, Multicast)
- 데이터 경계 구분(유지) ("안녕""나는 재연이야" 라고 전송하면 "안녕" "나는 재연이야" 로 구분해서 수신)

### 그렇다면 Connection Oriented와 Connectionless란?

Connection Oriented와 Connectionless는 그 자체의 의미보다는 TCP/UDP의 특징 중 하나라고 볼 수 있습니다.

#### Connection Oriented

- 패킷에 상태 정보를 유지한다. 마치 전화처럼. 누구와 통화를 하는지 알고 있고 전화가 연결 되어있는 동안 상대방의 전화번호를 다시 누를 필요가 없다.
- **TCP**
- Segment
- Protocol에 의해 연속적으로 **Packet의 상태 정보 유지**
- reliable
- 1:1 (Unicast)

#### Connectionless

- 각각의 패킷이 독립적이다. 마치 편지처럼. 서로간의 정보를 유지하지 않고 편지를 전송하면 배달 순서가 바뀌는 것을 보증하지 않는다.
- **IP, UDP**
- Datagram
- 패킷들이 독립적
- unreliable
- 1:N, N:M

### TCP는 Connectionless IP 위에서 어떻게 연결형 서비스를 할까

TCP는 Segment라고 불리는 패킷을 unreliable한 IP Datagram을 통해 순서대로 목적지에 도달하도록 합니다.

```
1. TCP에서 Checksum 제공 : 데이터가 전송 도중에 손상되지 않음을 증명
2. 각 바이트마다 일정한 Sequence Number 할당 : 순서대로 도착하지 않을 경우
3. Acknowledgment & Retransmission Mechanism 제공 (ex) Three Handshaking)
```

따라서 신뢰성을 보장하기 위해 신뢰성이 없는 IP와 신뢰성이 있는 TCP를 함께 사용하는 Protocol을 TCP/IP Protocol이라고 부릅니다.

## Socket 통신

Server에 Socket 통신을 구현하여 TCP/IP 통신을 하게 만들기 위해 공부한 내용입니다.

### Socket이란?

두 프로그램이 네트워크를 통해 서로 통신을 수행할 수 있도록 양족에서 생성되는 링크 단자입니다. 두 소켓이 연결되면 서로 다른 프로세스 끼리 데이터를 전달할 수 있습니다.

+) WebSocket과 Socket 통신의 차이
WebSocket : Client와 Server 통신
Socket : Server와 Server 통신

#### Blocking mode (동기) / UnBlocking mode (비동기)

Blocking mode는 데이터가 도착하지 않은 상태에서 데이터를 수신하고자 했을 때 데이터를 기다리는 것입니다.

UnBlocking mode는 데이터가 올때까지 대기하지만 다른 프로세스를 실행시킬 수 있습니다.

#### Socket의 종류

- Stream (TCP)

양방향으로 byte stream을 전송할 수 있는 연결지향형소켓으로 양쪽 어플리케이션이 모두 데이터를 주고 받을 수 있습니다. 오류 수정, 전송 처리, 흐름 제어 등을 보장해주며 송신된 순서에 따라 중복되지 않은 데이터를 수신하게 됩니다. 대량의 데이터를 보낼 때 유용합니다.

- Datagram (UDP)

비 연결형 소켓이라고 합니다. 메시지는 대상 소켓으로 전송되며 대상 소켓은 메시지를 적절히 수신합니다. 메시지의 크기에 따라 제한이 있지만 메시지의 확실한 전달 역시 보장되지 않으며, 통신 중 데이터를 잃어도 오류가 발생하지 않습니다.

- RAW

Raw Socket은 TCP,UDP 계층을 우회하여 바로 어플리케이션으로 송신하는 소켓입니다. 원형 그대로의 패킷을 볼 수 있지만 모든 데이터를 적절히 처리하거나 헤더를 제거하고 파싱하는 과정 모두 수신 어플리케이션에서 담당해야합니다. (사용하는 경우가 거의 드뭅니다.)

#### Socket 통신 예제 (C#)

Server.cs
```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Net;
using System.Net.Sockets;


namespace SocketServerPractice
{
    class Program
    {
        static byte[] Buffer { get; set; }
        static Socket sck;

        static void Main(string[] args)
        {
            sck = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
            sck.Bind(new IPEndPoint(IPAddress.Any, 1234));
            sck.Listen(100);

            Socket accepted = sck.Accept();

            Buffer = new byte[accepted.SendBufferSize];
            int bytesRead = accepted.Receive(Buffer);
            byte[] formatted = new byte[bytesRead];
            for (int i = 0; i < bytesRead; ++i)
            {
                formatted[i] = Buffer[i];
            }

            string strdata = Encoding.UTF8.GetString(formatted);
            Console.Write(strdata + "\r\n");
            Console.Read();

            accepted.Close();
            sck.Close();
        }
    }
}
```

Client.cs
```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Net;
using System.Net.Sockets;

namespace SocketClientPractice
{
    class Program
    {
        static Socket sck;

        static void Main(string[] args)
        {
            sck = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
            IPEndPoint localEndPoint = new IPEndPoint(IPAddress.Parse("127.0.0.1"), 1234);

            try
            {
                sck.Connect(localEndPoint);
            }
            catch
            {
                Console.Write("Unable to connect to remote end point!\r\n");
                Main(args);
            }

            Console.Write("Enter Text: ");
            string text = Console.ReadLine();
            byte[] data = Encoding.UTF8.GetBytes(text);

            sck.Send(data);
            Console.Write("Data Sent!\r\n");
            Console.Write("Press any key To continue...");
            Console.Read();
            sck.Close();

        }
    }
}
```