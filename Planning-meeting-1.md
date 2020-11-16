## 📅 2020.11.16 기획 회의
## Github

- Repo명: Project09-C-Uber-Clone
- 4명 다 admin
    - 이헌준 : kkirico
    - 김진관 : kkole3897
    - 박인서 : passwd10
    - 양아림 : ahrimy
- 코드 리뷰 및 PR Merge
    - 7시 이전에 PR
    - 다음날 코어 타임 시작 전까지 Review 및 수정
    - Conflict 나면 코드 작성자 이외의 사람이 해결하고 Merge
- 브랜치 전략
    - Fork
    - upstream dev, master (git flow 변형)
    - origin, local은 마음대로 해도 상관 없음
    - feature/issues -> origin -> develop(upstream) -> master(upstream)
- 깃헙 액션
- 이슈관리
    - 효용이 없었다. 나중에 변경이 너무 많다.
    - 백로그의 단위가 너무 세세할 필요는 없을 것 같다.
    - 전체적인 흐름 단위는 짜놓는 게 좋을 것 같다.

## 팀 규칙 논의 및 결정

- [그라운드 룰](https://github.com/boostcamp-2020/Project09-C-Uber-Clone/wiki/Ground-Rules)
- [컨벤션](https://github.com/boostcamp-2020/Project09-C-Uber-Clone/wiki/Conventions)

## 기술 스택

- Typescript
- React
- Express
- MongoDB
- Redux
- GraphQL
- Apollo

## 디렉토리 구조

- 공부하고 나중에 고민
    - redux
    - graphql
    - apollo

## 추가 논의 사항

- 개발 순서(top -> down)
- 프로토타입을 만들지 않으면 프론트 태스크 분리가 어려울거 같아요...

## Feature 

### 페이지
- 네비게이션 화면(드라이버)
- 경로 설정 페이지(from => to), 하단에 지도로 경로 표시(사용자)
- 근처 드라이버의 픽업 요청 확인 팝업(드라이버)
- 드라이버 정보를 보여주고(별점,사진 등) 사용자의 허가를 받는 화면(사용자)
- 요청을 받은 드라이버의 현위치가 보이는 지도 화면(사용자)
- 요청을 받은 드라이버와 채팅 페이지(사용자)
- 탑승 확인 알림 화면(사용자)
- 탑승 후 지도화면(경로 표시, 자동차 현위치 표시)
- 회원가입, 로그인 페이지
- 드라이버 페이지
- 채팅 페이지
