## HASH KEY 가져오기 (디버깅모드)
``` 
keytool -exportcert -alias androiddebugkey -keystore debug.keystore | openssl sha1 -binary | openssl base64
```