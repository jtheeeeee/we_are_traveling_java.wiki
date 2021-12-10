# 🔥프로젝트 SA
## 📌 API
* 로그인 POST /api/login {‘id’:’id’, ‘password’:’password’} url 리다이렉트(main)
* 좋아요 POST /api/like {‘userid’:’userid’, ‘content_id’:’content_id’} {‘like’:’Boolean’} 
* 스크랩 POST /api/scrap {‘userid’:’userid’, ‘content_id’:’content_id’} {‘scrap’:’Boolean’} 
* 댓글 POST /api/comment {‘userid’:’userid’, ‘content_id’:’content_id’, ‘comment’:’comment’} 저장된내용

<br/>

## 📌 와이어프레임
- 로그인/회원가입/프로필 이미지 & 닉네임 입력
- 메인 페이지
- 상세 페이지

![1119172533312407](https://user-images.githubusercontent.com/37091602/142590196-ae37dd6d-ac56-47f6-b4af-196af760fdf6.jpg)

<br/>

## 📌 프로젝트 추가 예정 기능
- 게시물 필터링 : 게시된 글들을 최신수/인기수/경비 범위로 필터 처리 기능 구현
- 게시물 검색 : 게시글 이름/여행지로 검색 기능 구현
- 게시물 공유하기 : 카카오톡 메시지 공유 기능 구현
- 이메일 & 소셜 회원가입/로그인 : 이메일,카카오,네이버로 회원가입/로그인 기능 구현
- 관리자페이지 : 전체 게시물 삭제, 회원 삭제 기능 구현 