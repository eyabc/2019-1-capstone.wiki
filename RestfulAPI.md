## 회원관리 member.js
* POST 
  * 회원가입 : /api/member/signup
  * 로그인 : /api/member/signin
  * 회원정보 찾기 : /api/member/forgot-password
  * 나의 친구 검색 : /api/member/search-friend
  * 유저 검색 : /api/member/search-member
* DELETE
  * 회원탈퇴 : /api/member
* PUT
  * 회원정보수정 : /api/member
  * 회원위치수정 : /api/member-place
  



## 친구 관리 
* POST
  * 친구 추가 : /api/friend
* GET friend.js [from ~의 , to ~친구]
  * 친구 목록 : /api/friend
  * 
  
* DELETE
  * 친구 삭제 : /api/friend
* PUT
  * 즐겨 찾기 추가 : /api/friend

## 그룹 관리 group.js
* POST
  * 장소 검색 : /api/search-place
    * 채팅의 위도 경도를 데이터 베이스에 저장된것을 가져온다
    * google map api 를 사용하여 vue 에서 위치를 표시한다. 
  * 채팅방 이름 검색 : /api/search-group
  * 위치기반 채팅방 이름 검색 : /api/search-group/:place
  * 주제별 검색 : /api/search-theme
  * 새 그룹 생성 : /api/group
* GET   
  * 그룹목록 : /api/group
* DELETE
  * 그룹 삭제 : /api/group
* PUT
  * 그룹 수정 : /api/group
  * 그룹 참여 : /api/group-partipant

## 채팅 관리 chating.js


## 환경 설정 setting.js


## 
