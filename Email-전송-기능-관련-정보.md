# Email 관련 Protocol     
이메일 전송 기능을 구현할 때 필요한 지식과 코드입니다.
C# 기반의 .NET Framework 4.5 Version으로 되어있습니다! :)

## SMTP란?
- Simple Mail Transfer Protocol의 약자로 메일을 송신하기 위한 TCP/IP Protocol
- 7 bit ASCII Code기반의 텍스트 형식으로 사용되야 하기 때문에 미디어 전송을 위해 MIME를 이용해야함
- SMTP 사용시 동일한 네트워크에 다른 프로세스로 메일을 전송할 수 있고 양쪽 네트워크에 접근할 수 있는 Relay나 Gateway 프로세스를 경유하면 다른 네트워크에 있는 프로세스에게도 메일이 전달 가능
- SMTP를 사용하나 수신측에서는 Queue Message 능력 제한으로 인해 POP3나 IMAP 중 하나의 프로토콜을 씀
- TCP Port 25 (Well - known Port)

### SMTP 과정
```
1. 사용자는 mail client와 같은 프로그램을 통해 mail 작성후 SMTP를 사용하여 mail deamon으로 메시지 전송
2. mail deamon은 client 주소를 분석하고 가장 가까운 mail server로 메시지와 정보 전송
3. 송신자 측의 전자 우편을 관리하는 Mail Server에 전달되면 Mail Server는 전자우편 주소를 분석해서 최단 경로를 찾아 근접한 Mail Server에 편지 전송
4. 최종 수신자 측의 Mail Server에 도달할 때까지 계속해서 반복
```

## POP3란?
- Post Office Protocol의 약자로 인터넷 서버가 사용자를 위해 Email을 수신하고 그 내용을 보관하기 위해 사용되는 Client/Server Protocol
- 주기적으로 자신의 메일 수신함을 점검하고 만약 수신된 메일이 있으면 Client 쪽으로 Download되고 서버에 더이상 남아있지 않음

## IMAP이란?
- 로컬 서버에서 전자우편을 엑세스 하기 위한 표준 프로토콜
- 인터넷 서버를 이용하여 전자 우편을 수신하고 보관하는 Client/Server Protocol
- 사용자는 편지의 제목과 송신자를 보고 메일을 실제로 다운로드 할 것인지 결정 가능
- 서버에 폴더나 우편함을 만들어 관리할 수 있으며 메시지를 지우거나 메시지의 일부 또는 전체 내용에 대해 검색을 수행가능

# Local에서 Email 전송하기

1) SMTP 서버 구축하기
[Window 에서 SMTP 서버 구축하기](http://blog.naver.com/PostView.nhn?blogId=choda100&logNo=220848908601&parentCategoryNo=&categoryNo=39&viewDate=&isShowPopularPosts=true&from=search)
를 읽으면서 Local Window에서 STMP 서버를 구축하시면 됩니다! :)

2) ASP.NET MVC5 Code
```cs
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Diagnostics;
using System.Linq;
using System.Net;
using System.Net.Configuration;
using System.Net.Mail;
using System.Net.Mime;
using System.Text;
using System.Web;
using System.Web.Mvc;

namespace Email.Controllers
{
    public class HomeController : Controller
    {
        public ActionResult Index()
        {
            sendGmail2();
            return View();
        }

        public ActionResult About()
        {
            ViewBag.Message = "Your application description page.";

            return View();
        }

        public ActionResult Contact()
        {
            ViewBag.Message = "Your contact page.";

            return View();
        }

        /*
        Google에 SMTP를 사용하려면 이곳으로 보내야합니다! :)

        < Google SMTP Email Configuration >
        - Gmail Address : smtp.gmail.com
        - Port Number   : 587
        */

        // Google에 매일 보내기 Version 1
        // Web.config에 설정해놓기
        /*
        <!-- 이메일 전송 관련 Configuration -->
         <system.net>
           <mailSettings>
             <smtp from="ljyeon9466@gmail.com">
               <network host="smtp.gmail.com" port="587" userName="사용자 이름" password="비밀번호 defaultCredentials="false"/>
             </smtp>
           </mailSettings>
         </system.net>
        */
        public void sendGmail_WebConfig()
        {
            // Web.config에서 SMTP 설정 읽음
            SmtpSection smtpConfig = (SmtpSection)ConfigurationManager.GetSection("System.net/mailSettings/smtp");

            // 발신자 및 수신자 메일 설정
            string senderName = "이재연 테스트";
            string senderId = "wkddnjset@gmail.com";
            string receiveId = "ljyeon9466@gmail.com";
            string msgTitle = "Test Mail Title";
            string msgContent = "<div> <h1> Test Mail </h1> </div>";

            // 메일 컨텐츠 설정
            MailMessage message = new MailMessage();
            message.From = new MailAddress(senderId, senderName);
            message.To.Add(new MailAddress(receiveId));
            message.Subject = msgTitle;
            message.Body = msgContent;
            message.SubjectEncoding = System.Text.Encoding.UTF8;
            message.BodyEncoding = System.Text.Encoding.UTF8;
            message.IsBodyHtml = true;

            // 첨부 파일 설정
            Attachment at = new Attachment(@"C:\Test_image.png", MediaTypeNames.Image.Jpeg);
            at.ContentId = "ContentIDO"; // Attachment의 ContentID를 통해 메일 내용의 Img Tag에서 접근 가능함
            message.Attachments.Add(at);

            // SMTP 설정
            SmtpClient smtpClient = new SmtpClient(smtpConfig.Network.Host, smtpConfig.Network.Port);
            smtpClient.UseDefaultCredentials = false;

            // SMTP서버로부터 인증을 받기 위한 Credentials 생성
            NetworkCredential networkCred = new NetworkCredential(smtpConfig.From, smtpConfig.Network.Password);
            smtpClient.Credentials = networkCred;

            // SSL 접속을 할 수 있도록 EnableSsl을 True로 설정 (구글은 필수, 미 설정시 메일이 발송되지 않음)
            smtpClient.EnableSsl = true;
            smtpClient.DeliveryMethod = SmtpDeliveryMethod.Network;

            // send Method를 이용하여 전송
            smtpClient.Send(message);
        }

        // Google에 Mail 보내기 Version 2
        // Web.config 파일 설정 하지 않음
        public void sendGmail2()
        {
            SmtpClient client = new SmtpClient("smtp.gmail.com", 587);
            client.UseDefaultCredentials = false;                      // 시스템에 설정된 인증 정보를 사용하지 않는다.
            client.EnableSsl = true;                       // SSL(Secure Socket Layer)-전송 보안 계층 을 사용한다.
            client.DeliveryMethod = SmtpDeliveryMethod.Network; // 이걸 하지 않으면 Gmail에 인증을 받지 못한다.
            client.Credentials = new System.Net.NetworkCredential("ljyeon9466@gmail.com", "비밀번호");

            MailAddress from = new MailAddress("ljyeon9466@gmail.com", "이재연", System.Text.Encoding.UTF8);
            MailAddress to = new MailAddress("ljyeon9466@gmail.com");

            MailMessage message = new MailMessage(from, to);

            message.Body = "This is a test e-mail message sent by an application. ";
            message.Body += Environment.NewLine;
            message.BodyEncoding = System.Text.Encoding.UTF8;
            //message.Subject                     = "test message 2";
            //message.SubjectEncoding             = System.Text.Encoding.UTF8;

            try
            {
                // 동기로 메일을 보낸다.
                client.Send(message);

                // Clean up.
                message.Dispose();
            }
            catch (Exception Ex)
            {
                Debug.Write(Ex.Message);
            }
        }

        // daum으로 메일 보내기
        public void SendDaumEmail()
        {
            // pop.daum.net 995
            SmtpClient client = new SmtpClient("smtp.daum.net", 465);
            client.UseDefaultCredentials = false;
            client.EnableSsl = true;
            client.DeliveryMethod = SmtpDeliveryMethod.Network;
            client.Credentials = new System.Net.NetworkCredential("ljyeon9466@daum.net", "비밀번호");

            MailAddress from = new MailAddress("ljyeon9466@daum.net", "이재연", System.Text.Encoding.UTF8);
            MailAddress to = new MailAddress("ljyeon9466@daum.net");

            MailMessage message = new MailMessage(from, to);

            message.Body = "This is a test e-mail message sent by an application. ";
            message.Body += Environment.NewLine;
            message.BodyEncoding = System.Text.Encoding.UTF8;

            try
            {
                // 동기로 메일을 보낸다.
                client.Send(message);

                // Clean up.
                message.Dispose();
            }
            catch (Exception Ex)
            {
                Debug.Write(Ex.Message);
                Debug.Write(Ex.StackTrace);
                Debug.Write(Ex.InnerException);
            }
        }

        // Naver로 메일 보내기
        public void sendNaverEmail()
        {
            const string SMTP_SERVER = "smtp.naver.com"; // SMTP 서버 주소
            const int SMTP_PORT = 587; // SMTP 포트
            const string MAIL_ID = "ljyeon9466@naver.com"; // 보내는 사람의 이메일
            const string MAIL_ID_NAME = "ljyeon9466"; // 보내는사람 계정 ( 네이버 로그인 아이디 )
            const string MAIL_PW = "비밀번호";  // 보내는사람 패스워드 ( 네이버 로그인 패스워드 )

            try
            {
                MailAddress mailFrom = new MailAddress(MAIL_ID, MAIL_ID_NAME, Encoding.UTF8); // 보내는사람의 정보를 생성
                MailAddress mailTo = new MailAddress("ljyeon9466@daum.net"); // 받는사람의 정보를 생성
                SmtpClient client = new SmtpClient(SMTP_SERVER, SMTP_PORT); // smtp 서버 정보를 생성
                MailMessage message = new MailMessage(mailFrom, mailTo);

                message.Subject = "CSDP000 테스트"; // 메일 제목 프로퍼티
                message.Body = "반갑습니다"; // 메일의 몸체 메세지 프로퍼티
                message.BodyEncoding = Encoding.UTF8; // 메세지 인코딩 형식
                message.SubjectEncoding = Encoding.UTF8; // 제목 인코딩 형식
                client.EnableSsl = true; // SSL 사용 유무 (네이버는 SSL을 사용합니다. )
                client.DeliveryMethod = SmtpDeliveryMethod.Network;
                client.Credentials = new System.Net.NetworkCredential(MAIL_ID, MAIL_PW); // 보안인증 ( 로그인 )
                client.Send(message);  //메일 전송
            }

            catch (Exception ex)
            {
                Debug.Write(ex.Message);
            }
        }
    }
}
```

#### 주의!!!!) Gmail에서 2단계 인증 사용을 풀어야 합니다

+) [보안 수준이 낮은 앱에서 계정에 액세스하도록 허용](https://support.google.com/accounts/answer/6010255?hl=ko) 을 사용하지 않음에서 사용함으로 변경하세요.
아니면
```
The SMTP server requires a secure connection or the client was not authenticated
```
 이런 에러가 떠서 저처럼 2시간을 낭비할 수 있습니다 :)

+) Gmail 관련된 글이 당연하게도 가장 많습니다. 

## 실무에서는?
[안정된 의존관계](http://woowabros.github.io/study/2018/03/05/sdp-sap.html)를 읽다가 Email Service를 이후에 이렇게 발전시키면 좋을 것 같아서 적어놓습니다! :) 
```
대체로 우리가 웹서비스를 만들 때 Email 발송은 매우 많이 하게 됩니다. 최초의 시작은 SMTP 서버에 의존하겠지만 나중에는 DB에 메일 내용을 넣고 배치작업으로 메일을 보내거나 아니면 MQ를 통해 메일 내용을 전달하고 다른 프로그램에서 실제 메일 발송을 하게 하는 경우도 있는등 변동성이 매우 큰 것이 Email 발송입니다.
```