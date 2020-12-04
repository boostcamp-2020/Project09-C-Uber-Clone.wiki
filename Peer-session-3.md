# 피어세션 16

참여자
- J059 김학준
- J083 박인서 
- J113 양아림 
- J118 오지훈 
- J163 이진우 
- J167 이호영 

# Q&A

Q. subscription을 어떻게 끊을 수 있나요?
A. A팀 - 잘 작동해서 고려를 해보지 않았다.
A. C팀 - useSubscription을 사용안하고, subscribe와 unsubscribe 함수를 사용한다.

Q. 배포 시 geolocationApi 문제 어떻게 하셨나요?
A. https 연결 설정 필요. 이 때 styled-components가 적용되지 않는 문제 발생. A팀은 emotion으로 변경하는 작업 했음. 

Q. 배포 시 위치정보 갱신 안되는 문제
A. https 설정을 적용해야 됨.

Q. https 설정 시 API, 웹 소켓 서버도 https 적용해야 원할하게 통신이 되는 문제
A. 클라이언트의 https 요청을 프록시 서버로 잡고 http api 서버랑 연결해 주는 형태로 해결

Q. subscription을 얼마나 사용하셨는지?
A. A팀-4개
A. B팀-3개
A. C팀-4개

Q. 역할 분장 어떻게 하고 계시는지?
A. 하나를 작게 분리해서 작업. 회의하고 conflict 해결하는 데 시간이 좀 필요하지만 서로 뭘 하는지 알고 있어서 좋은 것 같음
A. 기능 단위로 나눠서 작업하는편. 충돌이 적게 나는 편이지만 3명다 해당 기능 코드를 이해할 수 있게 리뷰를 남기고 머지하는 식으로 하고있음


