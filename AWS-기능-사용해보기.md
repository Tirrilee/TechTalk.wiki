## Elastic Beanstalk 사용하기

<br/>

### pip 설치하기

``$ yum install python-pip``

<br/>

### awsebcli install

``$ pip install awsebcli --upgrade --user``

<br/>

### python 환경변수 설정

``$ ls -al ~``

``$ vi .bashrc``

bash 파일에 추가
``$ export PYTHON_HOME=${APP_HOME}/src/Python/python export PATH=${PYTHON_HOME}/bin:$PATH``
 
``$ source .bashrc``

<br/>

### Elastic Beanstalk Version

``$ eb --version``

<br/>

### git에 push하기

``$ git init``

``$ vi .gitignore``

#### .gitignore 파일
```
.elasticbeanstalk/*
!.elasticbeanstalk/*.cfg.yml
!.elasticbeanstalk/*.global.yml

node_modules/
.gitignore
```

``$ git add .``

``$ git commit -m "message"``

``$ git push origin master``

만약 origin이 없다면

``$ git remote add origin github_url``

<br/>

### Elastic Beanstalk Start

``$ eb init``

<br/>

#### 1. eb init시 사용자 정보 설정하기

위의 init을 하면 aws 관련 정보를 넣어야한다.

1. region : instance의 가용 영역

2. access key & secret key : ``내 계정`` > ``보안 자격 증명`` > ``Access 키``

<br/>

#### 2. aws configure로 설정하기

1. aws configure

```
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

2. aws configure profile

```
$ aws configure --profile username
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

이후 profile을 이용하여 init을 시도한다.

``$ eb init --profile username``

혹은 export로 기본 AWS Profile을 설정한다.

``$ export AWS_EB_PROFILE=username``

``$ eb create``

``$ eb deploy``

를 하면 성공!
