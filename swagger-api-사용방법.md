### 먼저 **로그인**을 해주세요 그리고 jwt 토큰을 받아주세요. 
- swagger 에서 로그인 test

||fe|ios|
|------|---|---|
|swagger login|가능|**불가능**|

- ios는 ios의 앱에서 로그인한 후 받아지는 토큰 값으로 jwt토큰을 등록하면 swagger 테스트를 하실 수 있습니다.

### jwt 토큰 등록  

![image](https://user-images.githubusercontent.com/45054467/122905065-de64e080-d38b-11eb-9e28-9bee5e6fc572.png)

- jwt 토큰을 보내기 위해 web ui에서 authorization버튼을 눌러주세요

![image](https://user-images.githubusercontent.com/45054467/122906030-b033d080-d38c-11eb-81d6-e2ba94c89ce7.png)
- Bearer 작성해주시고 Authorize를 눌러서 토큰을 저장해 두시면 swagger web에서 api test 하실 때마다 header에 자동으로 보내집니다!



