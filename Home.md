Welcome to the natsna_v2 wiki!

목적: SPA 아키텍쳐 맛보기
1. angularjs1 | node.js or java:spring4 | mysql (3개월)
2. angularjs1 | node.js or java:spring4 | mysql | redis (3개월)
3. angularjs2 + d3js | node.js or scala:actor | postgresql | redis (6개월)

웹서비스 목표:
개인 가게부 웹페이즈 제작

요구사항 정의:
1. 오늘 쓴 돈이나, 쓸 돈을 기입하는 insert page 를 만들어달라
2. insert page에 들어간 데이터의 list를 보여주는 page를 만들어달라 (비동기)
3. 다른 user도 쓸수있는 회원 관리를 만들어달라 / super admin 을 만들어서 user를 탈퇴시킬수 있는 super page 를 만들어달라
4. 2의 list를 달력처럼 볼 수 있는 gui 로 만들어달라
5-1. 1에 태그를 달 수 있는 것을 만들어달라
5-2. 1에 이제 영수증(jpg,png) 도 등록할 수 있는 옵션을 만들어달라
6. 관리자에게 이메일을 보낼 수 있는 기능을 만들어달라
7. 접속한 user끼리 채팅을 할 수 있는 채팅을 만들어달라




















API 인터페이스 명세


* 회원조회 *
/user/search/{$userNum}  [GET]

$userNum : int, user의 id number 

return data type: json

json_ keyset

userName:  유저이름
userEmail: 유저 이메일
userAdd: 유저 주소



* 회원가입 *
/user/join/     [POST]

input data type: json 

json_ keyset

userName:  유저이름
userEmail: 유저 이메일
userAdd: 유저 주소





