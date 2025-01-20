# 🔗 ERD
![ERD](https://github.com/user-attachments/assets/e85973ee-db9a-4375-8483-a63adbe5203b)

<br>
<br>

# 💡 프로토타입
![프로토타입](https://github.com/user-attachments/assets/c4e48a69-2900-4a2a-ba06-999053c118f9)

<br>
<br>

# 📁 패키지 구조
```
src
  ├── main
  │   ├── java
  │   │   └── com
  │   │       └── inconcert
  │   │           ├── common
  │   │           │   ├── auth
  │   │           │   │   ├── filter
  │   │           │   │   └── jwt
  │   │           │   │       ├── token
  │   │           │   │       │   ├── entity
  │   │           │   │       │   ├── repository
  │   │           │   │       │   └── service
  │   │           │   │       └── util
  │   │           │   ├── config
  │   │           │   │   ├── auth
  │   │           │   │   ├── aws
  │   │           │   │   ├── chat
  │   │           │   │   ├── notification
  │   │           │   │   ├── scraping
  │   │           │   │   └── swagger
  │   │           │   ├── controller
  │   │           │   ├── dto
  │   │           │   ├── entity
  │   │           │   ├── exception
  │   │           │   ├── handler
  │   │           │   ├── repository
  │   │           │   └── service
  │   │           └── domain
  │   │               ├── category
  │   │               │   ├── entity
  │   │               │   └── repository
  │   │               ├── certification
  │   │               │   ├── entity
  │   │               │   ├── provider
  │   │               │   ├── repository
  │   │               │   └── util
  │   │               ├── chat
  │   │               │   ├── controller
  │   │               │   ├── dto
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               ├── comment
  │   │               │   ├── controller
  │   │               │   ├── dto
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               ├── feedback
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               ├── like
  │   │               │   ├── controller
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               ├── notification
  │   │               │   ├── controller
  │   │               │   ├── dto
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               ├── post
  │   │               │   ├── controller
  │   │               │   ├── dto
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   ├── service
  │   │               │   └── util
  │   │               ├── report
  │   │               │   ├── controller
  │   │               │   ├── dto
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               ├── scraping
  │   │               │   ├── dto
  │   │               │   ├── entity
  │   │               │   ├── repository
  │   │               │   └── service
  │   │               └── user
  │   │                   ├── controller
  │   │                   ├── dto
  │   │                   │   ├── request
  │   │                   │   └── response
  │   │                   ├── entity
  │   │                   ├── repository
  │   │                   └── service
  │   └── resources
  │       ├── sql
  │       ├── static
  │       │   ├── css
  │       │   │   ├── board
  │       │   │   ├── chat
  │       │   │   ├── report
  │       │   │   └── user
  │       │   ├── images
  │       │   │   ├── sns
  │       │   │   └── uploads
  │       │   └── js
  │       │       ├── board
  │       │       └── chat
  │       └── templates
  │           ├── board
  │           ├── chat
  │           ├── fragments
  │           ├── report
  │           └── user
  └── test
      └── java
          └── com
              └── inconcert
                  ├── common
                  │   └── service
                  └── domain
                      ├── chat
                      ├── comment
                      │   └── controller
                      ├── like
                      │   ├── controller
                      │   └── service
                      ├── notification
                      ├── post
                      │   └── controller
                      ├── report
                      │   ├── controller
                      │   └── service
                      └── user
                          └── service

```

<br>
<br>


# 🛠️ 개발 기능

## 1. 게시판 기능
- 홈, 게시판, 카테고리, 게시물 단위로 확인 가능
- 키워드 검색
    - 카테고리 단위 검색: 성별, MBTI, 기간, 키워드 포함 형식
    - 게시판 전체 검색: 키워드가 제목 및 내용에 포함된 게시글
- 글 작성 및 수정 기능
    - 게시판, 카테고리, 모집 인원, 마감 날짜, 제목, 내용
    - 첫 번째 사진을 게시글 썸네일 사진으로 설정
- 글 삭제 기능
    - 글 작성자 또는 관리자만 삭제 가능

<br>

## 2. 로그인, 회원가입
- JWT로 일반 로그인, OAuth2로 네이버 로그인 구현
- 이메일 인증을 통한 회원가입

<br>

## 3. 아이디, 비밀번호 찾기
- 아이디 찾기
    - 이름과 이메일을 통해 아이디를 찾을 수 있음
- 비밀번호 찾기
    - 아이디와 이메일을 통해 해당 이메일로 임시 비밀번호 전송
    - 추후 내 정보 기능에서 비밀번호 변경 가능

<br>

## 4. 댓글 기능
- 댓글/답글 작성 기능
    - 로그인한 이용자만 댓글을 작성할 수 있음
- 댓글/답글 수정 기능
    - 댓글/답글 작성자 본인만 수정할 수 있음
- 댓글/답글 삭제 기능
    - 댓글/답글 작성자와 게시글 작성자만 삭제할 수 있음
- 비밀 댓글 기능
    - 댓글/답글 작성자와 게시글 작성자, 관리자만 확인할 수 있음
- 댓글 최신순/등록순 정렬
    - 답글은 정렬되지 않고 부모 댓글 아래에 위치함

<br>

## 5. 유저 프로필(팝업) 보기
- 게시글 상세 페이지에서 유저의 프로필 이미지 클릭 시 유저 프로필 팝업 노출
- 성별, 나이, MBTI, 매너점수 등 확인할 수 있음
- 유저 프로필 팝업에서도 1:1 채팅 신청 가능

<br>

## 6. 공연 정보 스크래핑
- PlayDB 사이트에서 카테고리 별(뮤지컬, 콘서트, 연극, 기타)로 스크래핑
    - 스크래핑 완료 후 메인 화면 상단에 카테고리 별로 가장 인기 있는 게시물 게시
    - 메인 화면 하단 `공연 소식`에 공연 정보 게시

<br>

## 7. 내 정보 기능, 수정
- 내 정보 확인: 본인의 프로필 이미지, 이름, 닉네임, 이메일, 전화번호, 소개글, MBTI, 매너점수 확인 가능
- 내 정보 수정: 본인의 프로필 이미지, 닉네임, 전화번호, 소개글, MBTI 수정 가능
- 본인이 작성한 게시글, 댓글과 좋아요한 게시글, 내 동행 목록을 확인할 수 있음
- 회원 탈퇴 기능

<br>

## 8. 채팅 기능
- 동행 게시판에 글 작성 시 글 제목으로 채팅방 생성
- 타인은 동행 요청을 통해 채팅방 참여 요청
    - 동행 요청시 상대방에게 채팅방 알림 전송
    - 동행 거절시 거절 알림 전송
- 호스트가 수락/거절을 통해 채팅방 입장 승인 여부 설정
- 포스트의 `1:1 채팅` 버튼이나 유저 프로필을 통해 1:1 채팅 가능

<br>

## 9. 알림 기능
- 실시간으로 알림이 전송
- 전체 알림: 모든 알림을 확인 가능
- 키워드 알림: 키워드 등록, 등록한 키워드 알림
- 댓글 알림: 본인 게시글의 댓글 알림
- 좋아요 알림: 본인 게시글의 좋아요 알림

<br>

## 10. 신고 기능
- 게시글 신고 시 관리자에게 신고 내역 저장
- 관리자는 게시글 수위에 맞는 정지 기간을 정해 징계 처리

<br>

## 11. 동행 매칭 시스템
- 동행 게시글에 있는 ‘동행 요청’ 버튼을 클릭시 게시글 Host에게 알림 전송
    - 사용자의 자세한 정보는 프로필을 눌러서 확인 (MBTI , 성별, 나이 등..)
- 요청 승인 시, 동행 요청자의 채팅방 입장 가능
- 동행이 종료됐을 시 상호평가 가능

<br>

## 12. 상호 평가 시스템
- 동행이 완료되면 동행자 간 상호 평가를 진행할 수 있음
- 상호 평가가 완료되면 해당 점수는 상대방의 매너 점수에 반영됨

<br>

## 13. 이미지 업로드
- 게시글을 작성하거나 프로필 변경 시 S3에 이미지 업로드
- 글 수정이나 삭제가 이루어지면 S3 버킷에서도 수정이나 삭제가 진행됨
- Cloudfront를 통해 S3 버킷 접근 우회