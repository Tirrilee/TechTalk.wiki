- [Celery 기본 세팅](https://m.blog.naver.com/PostView.nhn?blogId=c_ist82&logNo=220777045214&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)
- [Celery 스케줄링](https://blog.naver.com/c_ist82/220777624611)
- [RabbitMQ 우분투 설치](https://openmind8735.com/aws/rabbitmq/2017/07/17/AWS-EC2%EC%97%90-RabbitMQ-%EC%84%9C%EB%B2%84%EC%98%AC%EB%A6%AC%EA%B8%B0/)

## Celery 란?

Celey는 백엔드에서 발생하는 병목현상을 해결하기 위해서 비동기 처리를 도와주는 놈이고, Django 에서 주로 사용된다.

> 메일을 보내거나, 큰 파일을 저장할 경우 처리시간이 길어지는데 이를 비동기 처리 함으로써 병목현상 해결

## Broker 란?

Broker는 Celery에 작업을 요청할 때 사용된다. 기본적으로 Broker로 사용되는 툴은 RabbitMQ와 Redis가 있다.
- [RabbitMQ](https://www.rabbitmq.com/)
  - Celery를 사용하는 유저들 중 사용 비율이 제일 높아보인다.
  - Window, Celery 최신 버전에서 RabbitMQ 지원을 안한다.
- [Redis](https://redis.io/)
  - Amazon ElastiCache에서 지원하기에 Aws를 사용할 경우 함께 사용하면 좋을 것 같다.
  - 다만, EC2에서 자체적으로 구축하면 좀 더 저렴하게 사용가능해 보인다.

### RabbitMQ 설치
- window
  - [RabbitMQ 설치](https://www.rabbitmq.com/install-windows.html)
  - [플러그인 설치](http://yi-chi.tistory.com/74)
  - http://localhost:15672/ `id:guest, pw:guest`

> window의 경우 erlang을 따로 설치해야 하는데 RabbitMQ 최신 버전에서는 erlang을 설치할 수 있는 페이지로 리다이렉트 시켜준다. 다른 OS에 대한 설치도 [[RabbitMQ 설치](https://www.rabbitmq.com/install-windows.html)] 이곳에서 확인 가능합니다.

