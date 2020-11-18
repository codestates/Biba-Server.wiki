### :beer: 프로젝트 소개 문서 [@notion](http://bit.ly/2JWO96J)


### 송지명

- Role: Team Leader
- Position: Front-end
- Stack: `Typescript` `React` `React-Hooks` `Redux` `axios` `Styled-components` `Webpack` `AWS-CLI`

<details>
<summary>Works</summary>
<br/>

1. 공통(SR)
- 프로젝트 상세 기획 및 전체 아웃라인, 프로토타입 설계
- Client Flow Chart 작성
- Github Project 칸반보드 관리(프로젝트 일정 조율)
- `Typescript` + `Prettier` + `ESLint` 초기 개발 환경 세팅

2. Main
- Today's Beer(Masonry) Layout 구현
    <details>
    <summary> Main CSS </summary>
    Masonry Layout
    </details>

3. Left Side Nav
- State 변화를 이용한 Sub Routing 구현
- Left Side Nav Layout 구현

4. Category
- axios를 이용하여 Category별 맥주 리스트 data 세팅
- 모든 Page의 맥주 이미지에 상세 페이지로 연결 기능 구현
- Page별 List Slider(Carousel) Layout 구현
    <details>
    <summary> Main CSS </summary>
    Carousel(Slider)
    </details>
- Want Some Beer Page 구현
- Favorite Beer Page 및 정렬 기능(가나다순, 최신순) 구현
- Review Beer Page 구현

5. Search
- axios를 이용한 검색 기능 구현
- Search Page 구현
- Requst Beer Page 구현

6. CSS
- 웹 어플리케이션 전체 테마 기획 및 조율
- 전반적인 interactive action 과 animation
    <details>
    <summary> Main CSS </summary>
    css
    </details>

7. Debug
- 클라이언트, 서버를 넘나드는 디버깅
- 👀을 부릅뜨고  팀원들의 코드 리뷰 및 에러 핸들링 → 협업하여 해결을 도와줌
- (서버)HTTPS 환경에서의 session, cookie 설정 및 로그인 유지 구현
- passport를 활용한 Oauth2.0 기능 코드 작성(cors문제로 적용하지 못함)

8. Deploy
- Webpack을 사용하여 typescript project 번들링
- AWS-CLI를 통한 s3 배포 담당

</details>



### 윤연

- Role: Team Member
- Position: Front-end
- Stack: `Typescript` `React` `React-Hooks` `Redux` `axios` `Styled-components` `Route53` `ELB` `CloudFront`

<details>
<summary>Works</summary>
<br/>

1. 공통(SR)
- 프로젝트 상세 기획 및 전체 아웃라인, 프로토타입 설계
- Wireframe 작성 및 디자인 가이드라인 설계
- Issue Card, Team Wiki, 회의록 등 documentation 작성 및 관리 담당
- `Typescript` + `Prettier` + `ESLint` 초기 개발 환경 세팅

2. BeerDetail
- 토글 버튼 터치를 통한 맥주 즐겨찾기 On/Off 기능 구현
- 맥주별 태그 선택 시 검색 연동 기능 구현
- 맥주 특성 표현을 위한 Radar Chart 적용(`Chartjs2`)
    <details>
    <summary> Main CSS </summary>
    ✨ *Radar chart GIF*
    </details>
- 각각의 맥주 특성을 시각적으로 비교해서 볼 수 있는 맥주 비교하기 기능 구현
- 맥주 소개, 스토리, 상세 정보 Tab 기능 구현
- 로그인 시에만 사용할 수 있는 별점 주기 + 리뷰 작성 기능 구현
- 해당 맥주에 대한 다른 유저의 리뷰 보기 기능 구현

3. Modal
- 전역에서 호출 가능한 + 총 8가지의 Content Type을 보여줄 수 있는 모달 및 내부 콘텐츠 구현
    <details>
    <summary> Main CSS </summary>
   ✨ *Content Types*
    </details>

4. Login
- `axios`를 통해 서버에 사용자 정보 전달 후 `JWT` 토큰을 받아 redux store에 저장하는 flow 구현
- 로그인하지 않은 유저가 일부 페이지 또는 기능 사용을 시도할 경우 로그인 모달 호출되도록 설정
- 모달을 통한 로그인 절차 완료 후에도 이용 중이던 페이지의 정보가 유지 및 업데이트 되도록 설정

5. Signup
- 이메일 중복 확인, 닉네임 중복 확인 기능 구현
- 이메일, 닉네임, 비밀번호 유효성 검증 기능 구현

6. Mypage
- 닉네임 및 비밀번호 변경 기능 구현(유효성 검증 포함)
- `FormData` + `Multer` 사용을 통한 유저 프로필 등록/수정 기능 구현
- 즐겨찾기 추가한 맥주 리스트, 별점 부여 또는 리뷰를 작성한 맥주 리스트 조회 기능 구현

7. Search, Nav, Footer
- 검색 결과가 없을 경우 이용 가능한 맥주 등록 요청 기능 구현
- 유저의 로그인 상태에 따라 Nav Bar의 형태 및 구성이 달라지는 flow 구현
    - Search Bar 상태(검색 입력창 노출 여부), 버튼명, 버튼 기능, 프로필 이미지 등
- Visit Count 보여주는 요소 적용

8. CSS
- 지명님 리드의 톤앤매너 기획에 맞추어 세부 디자인 조율 및 드라이버 담당
    - 특히 텍스트, 이미지 등이 들어가는 컨텐츠 내부 디자인 구현

9. Deployment
- AWS 관련 이슈 해결, 배포 환경 세팅 보조(Route 53, ELB, CloudFront 등)

10. 콘텐트 보조
- Database에 들어가는 콘텐츠 이미지 편집(템플릿화

</details>



### 김지욱

- Role: Team Member
- Position: Back-end
- Stack : `Nodejs` `Express` `MySQL` `Sequelize` `Typescript` `multer`  `dotenv`
    - deploy: `EC2` `route53` `RDS` `S3`

<details>
<summary>Works</summary>
<br/>

1. 공동 작업(SR)
- 초기 개발 환경 세팅

  - 프로젝트 상세 기획 및 전체 아웃라인, 프로토타입 설계
  - `Typescript` + `Prettier` + `ESLint` 초기 개발 환경 세팅
  - DB 스키마 구조 설계
  - Multer 개발 환경 세팅

2. 컨텐츠 기획
- DB 데이터 저장

  - 맥주 정보 리서치 및 데이터 구축
  - 마트와 편의점에서 쉽게 접할수 있는 맥주 위주로 선별
  - 각 맥주별 평가 기준(5가지)과 태그와 스타일 등 설정 및 관계 구성

3. API 구현
- 맥주 상세보기 페이지

  - 유저 로그인 확인
  - 북마크 등록 유무 확인
  - 코멘트 작성 유무 확인
  - 실시간 평균 별점 계산
  - 위의 정보들을 반영한 해당 맥주의 상세 정보 전달

- 검색 기능

  - 기본적으로 맥주 이름으로 검색할 수 있도록 구현
  - 해당 맥주의 검색 키워드 필드를 따로 추가해서 유저의 검색어와 키워드 필드 값이 비슷하거나 일치하는 맥주 검색할수 있도록 구현

- 추천 리스트

  - 유저의 관심 맥주 확인을 위해 맥주 페이지에 들어갈 때마다 방문 횟수 기록
  - 코멘트와 별점으로 비슷한 태그와 스타일을 가진 맥주들 분류
  - 유저가 한 번도 방문하지 않은 페이지와 많이 방문한 페이지 비교
  - 위 내용들로 찾은 정보를 비교, 유저와 연관이 가장 높을 것으로 추정되는 맥주 리스트 전달

- 카테고리별 맥주 리스트

  - 메인 리스트: 특정 기준에 따른 맥주를 선별해서 리스트 전달
  - 최근 방문 리스트: 최근에 찾아본 맥주 리스트 전달
  - 인기 맥주: 별점이 높고 방문 횟수가 많은 맥주 리스트 전달
  - 특정 국가별, 스타일 별 맥주 리스트 전달

- 유저 코멘트

  - 코멘트 생성, 수정 삭제 기능 구현
  - 코멘트와 별점을 따로 관리(코멘트 없이 별점만 줄 수 있도록)할 수 있는 구조 구현
  - 맥주에 등록되어 있는 모든 코멘트 전달
  - 내가 작성한 코멘트 리스트 전달

- 태그, 스타일 리스트

  - 맥주에 따른 스타일과 태그 리스트 전달

- 건의사항

  - 등록되지 않은 맥주 검색시 유저가 원하는 맥주를 등록 요청 받을 수 있도록 구현

</details>



### 민재현

- Role: Team Member
- Position: Back-end
- Stack : `Nodejs` `Express` `Mysql` `Sequelize` `Typescript` `multer` `jwt` `dotenv`
    - deploy: `aws-cli` `s3` `cloudFrond` `route53` `RDS`

<details>
<summary>Works</summary>
<br/>

1. 공동 작업(SR)
- `Typescript` + `Prettier` + `ESLint` 초기 개발 환경 세팅
- 프로젝트 상세 기획 및 전체 아웃라인, 프로토타입 설계
- DB 스키마 
- multer 개발 환경 세팅

2. User 컨트롤러(feat. 윤연님, 지욱님, 지명님)
- signup , 회원가입
- login , 로그인
- logout, 로그아웃
- changepassword , 비밀번호 변경
- changenickname , 닉네임 변경
- checkemail , 이메일 중복 체크
- checknickname, 닉네임 중복 체크
- googleSocialLogin , 소셜로그인 진행하였으나 중단, 이후 팀장님(송지명)이 주도!

3. multer (s3 에 image 등록 및 삭제) (feat. 지욱님)
- profile upload : 선택한 사진을 s3에 업로드하며, aws rds 에 profile 에 location 을 저장한다.
- profile/delete : DB 의 profile 삭제 && s3 img 삭제

4. AWS(aws-cli, s3, cloudFrond, route53, RDS, certification Manager)(feat. 윤연님, 지욱님)
- aws-cli 설치 
- s3 구축 및 cloudFront 연동
- cloudFront 와 route 53 연동
- route 53 과 구입한 도메인의 연동
- certification 을 cloudFront 에 사용
- 그외: loadbanler 와 cloudFront 에 사용되는 certification 관계 이해

5. User 관련 API 문서 작성
- https://app.gitbook.com/@biba-server-disunite-1/s/server-user/
