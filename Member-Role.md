--- 

## Role 🧑🏼‍💻
- `Front-End`: 박정환, 이종혁
- `Back-End`: 강희석, 이재원

--- 

## Detail

<details>
<summary>이재원 [Team Leader]</summary>

- #### Position: `Back-End`

- #### Stack: `Node.js`, `Express`, `TypeScript`, `MongoDB`, `Mongoose`, `Nginx`, `Docker`, `AWS`

#### [공통 작업]

- 레퍼런스 조사
- 설계
  - 와이어 프레임
  - 플로우 차트
  - DB 스키마
  - API
  - mongoDB 와 mongoose를 사용한 DB 모델링

#### [서버 & 배포]

- API 개발
  - 게시판과 댓글 생성, 읽기, 수정, 삭제
  - 페스티벌 참석자 명단 생성, 읽기, 삭제
  - 페스티벌 카테고리 렌더링
  - Google Oauth
- AWS EC2 상의 공동 작업 공간 : Jupyter Notebook 환경 구축
- Nginx 프록시 서버 환경 설정
- Docker를 사용하여 EC2에 배포
- 프록시 서버와 도커 컨테이너 연결

<br></br>

</details>

<details>
<summary>박정환 [Team Member]</summary>

- #### Position: `Front-End`

- #### Stack: `React`, `React-Hooks`, `Redux`, `Redux-saga`, `TypeScript`, `Styled-components`

#### [공통 작업]

- 레퍼런스 조사
- Design
  - 와이어-프레임
  - 플로우차트
  - DB 스키마
  - API

#### [클라이언트]
- Fessport CI
- Deployment
  - HTTPS 환경 배포 (AWS S3 & Route53 & Cloudfront)
- Navigation bar 
  - 반응형 디자인 및 슬라이드 버튼 구현
- 로그인, 회원가입
  - Modal 창을 통해 구현
  - React-spring - 모달 애니메이션
- 동행 페이지
  - 페스티벌 별 게시판 필터링
  - Companion (동행)
  - 코멘트 기능
  - 반응형 디자인 
- 사고 팔기 페이지 
  - 페스티벌 별 게시판 필터링
  - 코멘트  기능
  - 반응형 디자인 
- 리뷰 페이지
  - 키보드 이벤트 - 모달창내에 이미지 선택
  - 반응형 디자인 
- 포스팅 페이지
  - 페스티벌 별 카테고리 선택 작성
- Redux-saga Business logic 
  - 게시판 saga
  - 코멘트 saga
  - Sign in & out & up saga
  - 동행 saga

</details>

<details>
<summary>이종혁 [Team Member]</summary>

- #### Position: `Front-End`

- #### Stack: `React`, `React-Hooks`, `Redux`, `Redux-saga`, `TypeScript`, `Styled-components`

#### [공통 작업]

- 레퍼런스 조사
- 설계
  - 와이어 프레임
  - 플로우 차트
  - DB 스키마
  - API

#### [클라이언트]

- 프론트엔드 사이드 개발 환경 구축
  - Typescript & React
  - ESLint & Prettier
- Redux-saga 비즈니스 로직 구축
  - category, userInfo, image upload 등…
  - map, festival, artist, wish and like 등…
- Main Page
  - 반응형 메인 지도 설계 및 구현
  - 포스터 모달 구현
- Festival and Artist List Page
  - 리스트 비즈니스 로직 및 출력
  - 카테고리 및 필터링, 검색 기능 구현
  - 반응형 웹 디자인
- Festival and Artist Detail Page
  - 디테일 정보 비즈니스 로직 및 출력
  - 'like' & 'visit' 버튼 기능
  - 콘텐츠 슬라이더, 비디오 플레이 모달, 타 DB 테이블 연결
- Fessport Page
  - 이미지 업로드 및 회원정보 수정
  - 'Collector visit' 스탬프 구현
  - 'Badge challenge' 구현
- Wish List Page
  - 페스티벌 & 아티스트 ‘like’ 리스트 출력


</details>

<details>
<summary>강희석 [Team Member]</summary>

- #### Position: `Back-End`

- #### Stack: `Node.js`, `Express`, `TypeScript`, `MongoDB`, `Mongoose`, `Nginx`, `Docker`

#### [공통 작업]

- 레퍼런스 조사
- 디자인
  - wire-frame
  - flow-chart
  - DB Schema
  - API
  - DB models using mongoDB and mongoose

#### [서버]

- 메인 MAP 나라 별 페스티별 API
- 페스티벌 및 아티스트 리스트, 상세 페이지
- 페스티벌 및 아티스트 좋아요 및 취소 기능
- 페스티벌 방문 API
- 사용자 뱃지 획득 기능 API
- 회원가입 / 로그인 / 로그아웃 / Kakao Oauth 기능
- 마이페이지
  - 사용자 정보 요청(토큰) 페이지 및 수정 API
  - 내가 쓴 글 기능

</details>

--- 