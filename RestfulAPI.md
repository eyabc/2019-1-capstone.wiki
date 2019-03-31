# Ver1.0
### 회원관리 member.js
* GET 
  * 친구 정보 가져오가 : /api/member/:friend

* POST 
  * 회원가입 : /api/member/signup
    * 이메일 체크 : /api/member/signup/email
  * 로그인 : /api/member/signin
  * 회원정보 찾기 : /api/member/forgot-password
  * 나의 친구 검색 : /api/member/search-friend
  * 유저 검색 : /api/member/search-member
 

* DELETE
  * 회원탈퇴 : /api/member
* PUT
  * 회원정보수정 : /api/member
  * 회원위치수정 : /api/member-place
  
### 친구 관리  member-friend.js
* POST
  * 친구 추가 : /api/friend
* GET friend.js [from ~의 , to ~친구]
  * 친구 목록 : /api/friend/:midx

* DELETE
  * 친구 삭제 : /api/friend/:midx/:friend
* PUT
  * 즐겨 찾기 설정 : /api/friend/favorite/:midx/:friend

### 그룹 관리 chatting_group.js
* POST
  * 장소 검색 : /api/search-place
    * 채팅의 위도 경도를 데이터 베이스에 저장된것을 가져온다
    * google map api 를 사용하여 vue 에서 위치를 표시한다. 
  * 채팅방 이름 검색 : /api/search-group
  * 위치기반 채팅방 이름 검색 : /api/search-group/:place
  * 주제별 검색 : /api/search-theme
  * 새 그룹 생성 : /api/group
* GET   
  * 그룹목록 : /api/group/:midx
* DELETE
  * 그룹 삭제 : /api/group
* PUT
  * 그룹 수정 : /api/group
  * 그룹 참여 : /api/group-partipant

### 채팅그룹 participant.js
* POST 
  * 참여요청 : /api/participant
* DELETE
  * 퇴장 : /api/participant
* PUT
  * 참여권한변경 : /api/participant
* GET
  * 참여자 목록 : /api/participant

### 채팅 관리 chat.js
* POST 
  * 채팅 입력 : /api/chat
* DELETE
  * 채팅 삭제 : /api/chat
* PUT
  * 채팅 카테고리 수정 : /api/chat
* GET
  * 채팅 목록 : /api/chat

### 카테고리 category.js
* POST 
  * 카테고리 생성: /api/category
* DELETE
  * 카테고리 삭제 : /api/category
* PUT
  * 카테고리 수정 : /api/category
* GET
  * 카테고리 목록 : /api/category
