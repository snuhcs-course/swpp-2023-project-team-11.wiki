### Document Revision History

# System Design
## System Architecture

![Design_Document_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/26d40609-b62d-4a53-8a01-f6b1345c3287)


The specifics of implementing ML features are yet to be determined. 

## Class Diagram
### Front
아직, ERD 나 도메인 모델 구조가 확정이 아니라서, 추상적인 형태로 어떤 엔티티가 존재하는가에 대한 것만 파악할 수 있는 수준으로 다이어그램을 그렸습니다. 

![Frontend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/78ad6565-0ca2-48f9-adef-e65ce06fa8d7)

### Backend
![Backend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/11360982/8ced7df4-975e-40ef-a223-d08c803c7b54)

## Implementation Details
### 내부 API (Backend <-> Frontend)
추후 OAS를 업로드 예정입니다.

#### REST API
* Request Verification: 이메일 인증 코드 요청
* Verify Email: 이메일 인증 (회원가입 첫 단계)
* Create User: 유저 계정 생성 (회원가입 마지막 단계)
* Create Session: 유저 로그인 세션 생성 (로그인)
* Delete Session: 유저 로그인 세션 삭제 (로그아웃)
* Get User Recommendations: 추천 유저 목록 불러오기
* Get Chattings: 채팅 목록 불러오기
* Get Texts: 채팅내역 불러오기

#### WebSocket API
* Send Message: 메세지 송신
* Receive Message: 메세지 수신
* Receive Intimacy: 변경된 친밀도 값 수신
* Receive Topic Recommendation: 새로운 추천 topic 요청

### External Api ( ex. 외부 API)
We do not provide any external APIs.

### Backend External Library
* Use FastAPI as a Backend Framework
* ML Framework: TBD

### Frontend External Library
* 상태관리, 라우팅 관리 모두 get_x 사용 
> <img width="796" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/0e84803a-d08a-47b1-836a-333d2ca0f34a">

* 외부 http 소통은 Dio라는 외부 패키지 사용
> <img width="821" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/b17927f2-1867-4305-abc1-706e082599a5">

# Test Plan

우리가 설계한 알고리즘이 유저간 친밀도를 얼마나 잘 반영하는지 테스트하기 위해서 GPT4를 이용할 예정입니다.
예시 대화내역을 GPT4에게 보여주고 GPT4가 알려주는 친밀도 점수와 우리의 친밀도 점수를 비교할 예정입니다.

## Class Diagram
### Backend(revised)
![Backend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/100170301/39bc93f1-17df-4399-8a40-1418fa67f64c)
