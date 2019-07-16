## EC2 HTTPS 설정 방법

<br/>

### 1. Certificate Manager

- 인증서 요청
- 공인 인증서 요청
- 도메인 이름 추가 > **subdomain** 이 있을 경우 해당 도메인을 다 입력해주어야 한다.
```
*.mustrip.io
admin.dev.mustrip.io
api.dev.mustrip.io
```
- `DNS 검증` 후 `요청`
- **CName** 을 설정

<br/>

### 2. Load Balance

- Application Load Balancer 생성
- `이름` 입력 > `리스너` 에 HTTPS 설정 추가하기 > `가용 영역` 에 `2a, 2b, 2c` 추가하기
- `ACM 인증서 (기존) 추가`
- `보안 그룹` (보안 그룹에 HTTP, HTTPS 두 개 추가해야함)
- `라우팅 구성` > HTTP, 80, 경로 /
- `대상 등록` > 인스턴스 선택하고 추가
- 설정 완료

<br/>

### 3. HTTP > HTTPS Redirection

- 로드 밸런서에서 방금 생성한 곳으로 들어감
- `리스너` : HTTP 80 & HTTPS 443 두개가 모두 설정되어있는지 확인

<br/>

### 4. Route53

- domain 뿐만 아니라 subdomain CNAME까지 모두 설정되어있는지 확인
- 해당 subdomain에 들어가서 (subdomain이면 A Type) `별칭 : 예` > `별칭 대상 : 아까 생성한 ELB`

<br/>

+) 안되면 기다립니다.. 30분정도는 기다려주세요
