## API 주소 정리

- 슬랙이 가려버릴까봐 정리!! ~~**_슬랙 미워_**~~

### [1] POSTMAN docs (2021.06.09)

- https://documenter.getpostman.com/view/8052286/TzY7cDPK
- **로빈의 글**

  ```
  안녕하세요 백엔드입니다.
  mock api docs 완성하여 보내드립니다.

  부가적으로 말씀드릴 사항:
  • json (요청, 응답) key에 대한 이름짓기 직관적으로 변경
  • api형식은 전부 camelCase로 맞췄습니다. 혹시 적용이 안된 부분이 있다면 말씀해주세요 :)
  • commnet에 대한 부분 통일
      ◦ 생성 (url/api/issue/이슈아이디/commnet)
      ◦ 수정 (url/api/issue/이슈아이디/commnet/코멘트아이디)
      ◦ 삭제 (url/api/issue/이슈아이디/comment/코멘트아이디)
  • issue  내용에 대한 부분 contents로 key 이름 적용
  • comment 내용에 대한 부분 contents로 key 이름 적용
  • label
      ◦ bgColor -> 배경
      ◦ color -> 어두운 색, 밝은 색

  해당 내용 모두 확인 하시고, 의문점이 들거나 이해에 어려움이 있다면 어느 채널이든 문의해주세요:)
  문의 환영합니다 :)
  ```

### [2] API (2021.06.13)

- 배포주소: http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com
- 적용된 API
  - 로그인: http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com/api/user/login
  - 로그아웃: http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com/api/user/logout
- swagger api docs(api 상세정보): http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com/api/

- **로빈의 글**

  ```
  안녕하세요 백엔드입니다ㅎㅎ
  현재 api만 배포를 완료해서 슬랙을 보냅니당

  배포주소:
    http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com
  적용된 api
      • 로그인: http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com/api/user/login
      • 로그아웃: http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com/api/user/logout

  swagger api docs(api 상세정보):
    http://ec2-52-79-56-138.ap-northeast-2.compute.amazonaws.com/api/

  해당 주소에 들어가시면 현재 구현된 상세 api정보를 web에서 간단하게 테스트도 해볼 수 있고, 확인하실 수도 있어요 😄😄😄
  배포된 내용과 swagger api docs의 경우는 내일 한번 더 상세하게 말씀드릴게요 :)
  주말인데 잘 쉬고, 월요일에 즐겁게 만나요:)
  ```

# 우리 팀분들 다들 짱멋짐!!!