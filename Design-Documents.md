### Document Revision History
* system architecture diagram 수정
* iteration 2, iteration 3 backend updates below
* iteration 4 roadmap docs update
* iteration 5 E/R diagram, Class Diagram update
* 2023 12 06: frontend class diagram update

# System Design
## System Architecture

![Design_Document_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-11/blob/56e339f5c9bb779250e7759e6f3b3501a2cff57b/assets/system_architecture.png)

## Class Diagram
### Front

![Frontend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/blob/fc6e44655c95f94c8109fb4b3c3160a00fb13ce6/assets/class_no_presentation.svg)

[comment]: <> (old version: https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/78ad6565-0ca2-48f9-adef-e65ce06fa8d7)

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

# Iteration 2 - Updates

## E-R Diagram
### Backend(revised)
![Backend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/100170301/39bc93f1-17df-4399-8a40-1418fa67f64c)
### Backend(revised_v2)
![Backend-ER drawio](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/100170301/8533f327-da44-4593-bb9e-6b47799a633d)
## Internal API Spec (w/o chatting domain)

보안문제로 OAS를 static site로 호스팅하지 않고 여기에 json 원본을 올렸으니 Swagger UI 등으로 보시기 바랍니다.


```json
{"openapi":"3.1.0","info":{"title":"FastAPI","version":"0.1.0"},"paths":{"/auth/sign_in":{"post":{"tags":["auth"],"summary":"Create Session","operationId":"create_session_auth_sign_in_post","requestBody":{"content":{"application/x-www-form-urlencoded":{"schema":{"$ref":"#/components/schemas/Body_create_session_auth_sign_in_post"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/SessionResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/auth/sign_out":{"delete":{"tags":["auth"],"summary":"Delete Session","operationId":"delete_session_auth_sign_out_delete","responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{}}}}},"security":[{"OAuth2PasswordBearer":[]}]}},"/user/email/code":{"post":{"tags":["user"],"summary":"Create Verification Code","operationId":"create_verification_code_user_email_code_post","requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/EmailRequest"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/user/email/verify":{"post":{"tags":["user"],"summary":"Create Email Verification","operationId":"create_email_verification_user_email_verify_post","requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/VerificationRequest"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/VerificationResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/user/sign_up":{"post":{"tags":["user"],"summary":"Create User","operationId":"create_user_user_sign_up_post","requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/CreateUserRequest"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/SessionResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/user/me":{"get":{"tags":["user"],"summary":"Get Me","operationId":"get_me_user_me_get","responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/UserResponse"}}}}},"security":[{"OAuth2PasswordBearer":[]}]}},"/user/all":{"get":{"tags":["user"],"summary":"Get All Users","operationId":"get_all_users_user_all_get","responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"items":{"$ref":"#/components/schemas/UserResponse"},"type":"array","title":"Response Get All Users User All Get"}}}}},"security":[{"OAuth2PasswordBearer":[]}]}}},"components":{"schemas":{"Body_create_session_auth_sign_in_post":{"properties":{"grant_type":{"anyOf":[{"type":"string","pattern":"password"},{"type":"null"}],"title":"Grant Type"},"username":{"type":"string","title":"Username"},"password":{"type":"string","title":"Password"},"scope":{"type":"string","title":"Scope","default":""},"client_id":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"Client Id"},"client_secret":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"Client Secret"}},"type":"object","required":["username","password"],"title":"Body_create_session_auth_sign_in_post"},"CreateUserRequest":{"properties":{"email":{"type":"string","format":"email","title":"Email"},"token":{"type":"string","title":"Token"},"password":{"type":"string","title":"Password"},"profile":{"$ref":"#/components/schemas/ProfileData"},"main_language":{"type":"string","title":"Main Language"},"languages":{"items":{"type":"string"},"type":"array","title":"Languages"}},"type":"object","required":["email","token","password","profile","main_language","languages"],"title":"CreateUserRequest"},"EmailRequest":{"properties":{"email":{"type":"string","format":"email","title":"Email"}},"type":"object","required":["email"],"title":"EmailRequest"},"HTTPValidationError":{"properties":{"detail":{"items":{"$ref":"#/components/schemas/ValidationError"},"type":"array","title":"Detail"}},"type":"object","title":"HTTPValidationError"},"ProfileData":{"properties":{"name":{"type":"string","title":"Name"},"birth":{"type":"string","format":"date","title":"Birth"},"sex":{"type":"string","title":"Sex"},"major":{"type":"string","title":"Major"},"admission_year":{"type":"integer","title":"Admission Year"},"about_me":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"About Me"},"mbti":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"Mbti"},"nation_code":{"type":"integer","title":"Nation Code"},"foods":{"items":{"type":"string"},"type":"array","title":"Foods"},"movies":{"items":{"type":"string"},"type":"array","title":"Movies"},"hobbies":{"items":{"type":"string"},"type":"array","title":"Hobbies"},"locations":{"items":{"type":"string"},"type":"array","title":"Locations"}},"type":"object","required":["name","birth","sex","major","admission_year","about_me","mbti","nation_code","foods","movies","hobbies","locations"],"title":"ProfileData"},"SessionResponse":{"properties":{"access_token":{"type":"string","title":"Access Token"},"token_type":{"type":"string","title":"Token Type"}},"type":"object","required":["access_token","token_type"],"title":"SessionResponse"},"UserResponse":{"properties":{"name":{"type":"string","title":"Name"},"email":{"type":"string","format":"email","title":"Email"},"profile":{"$ref":"#/components/schemas/ProfileData"},"type":{"type":"string","title":"Type"},"main_language":{"type":"string","title":"Main Language"},"languages":{"items":{"type":"string"},"type":"array","title":"Languages"}},"type":"object","required":["name","email","profile","type","main_language","languages"],"title":"UserResponse"},"ValidationError":{"properties":{"loc":{"items":{"anyOf":[{"type":"string"},{"type":"integer"}]},"type":"array","title":"Location"},"msg":{"type":"string","title":"Message"},"type":{"type":"string","title":"Error Type"}},"type":"object","required":["loc","msg","type"],"title":"ValidationError"},"VerificationRequest":{"properties":{"email":{"type":"string","format":"email","title":"Email"},"code":{"type":"integer","title":"Code"}},"type":"object","required":["email","code"],"title":"VerificationRequest"},"VerificationResponse":{"properties":{"token":{"type":"string","title":"Token"}},"type":"object","required":["token"],"title":"VerificationResponse"}},"securitySchemes":{"OAuth2PasswordBearer":{"type":"oauth2","flows":{"password":{"scopes":{},"tokenUrl":"/auth/sign_in"}}}}}}
```

# Iteration 3 - Updates

## WebSocket API

### Protocol Definition

* Session 당 Connection 1개
  * 최초 Connection 생성 시 session key를 통한 인증

### Message 

- Initial Message (Authentication, C -> S)

    ```json
    {
        "type": "system",
        "body": {
            "session_key": <Session key>
        }
    }
    ```

- System Message (S -> C)

    ```json
    {
        "type": "system",
        "body": {
            "msg": "invalid chatting"
        }
    }
    {
        "type": "system",
        "body": {
            "msg": "authentication succeeded"
        }
    }
    ```

- Send Message (C -> S)

    ```json
    {
        "type": "message",
        "body": {
            "chatting_id": <Chatting ID>,
            "msg": <Message>
        }
    }
    ```

- Receive Message (S -> C)

    ```json
    {
        "type": "message",
        "body": {
            "seq_id": <Sequence ID>,
            "chatting_id": <Chatting ID>,
            "sender": <User name>,
            "email": <User email>,
            "msg": <Message>,
            "timestamp": <Timestamp>
        }
    }
    ```
## OAS (w/ chatting domain, w/o intimacy & topic)

```json
{"openapi":"3.1.0","info":{"title":"FastAPI","version":"0.1.0"},"paths":{"/auth/sign_in":{"post":{"tags":["auth"],"summary":"Create Session","operationId":"create_session_auth_sign_in_post","requestBody":{"content":{"application/x-www-form-urlencoded":{"schema":{"$ref":"#/components/schemas/Body_create_session_auth_sign_in_post"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/SessionResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/auth/sign_out":{"delete":{"tags":["auth"],"summary":"Delete Session","operationId":"delete_session_auth_sign_out_delete","responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{}}}}},"security":[{"OAuth2PasswordBearer":[]}]}},"/user/email/code":{"post":{"tags":["user"],"summary":"Create Verification Code","operationId":"create_verification_code_user_email_code_post","requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/EmailRequest"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/user/email/verify":{"post":{"tags":["user"],"summary":"Create Email Verification","operationId":"create_email_verification_user_email_verify_post","requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/VerificationRequest"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/VerificationResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/user/sign_up":{"post":{"tags":["user"],"summary":"Create User","operationId":"create_user_user_sign_up_post","requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/CreateUserRequest"}}},"required":true},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/SessionResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/user/me":{"get":{"tags":["user"],"summary":"Get Me","operationId":"get_me_user_me_get","responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/UserResponse"}}}}},"security":[{"OAuth2PasswordBearer":[]}]}},"/user/all":{"get":{"tags":["user"],"summary":"Get All Users","operationId":"get_all_users_user_all_get","responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"items":{"$ref":"#/components/schemas/UserResponse"},"type":"array","title":"Response Get All Users User All Get"}}}}},"security":[{"OAuth2PasswordBearer":[]}]}},"/chatting/":{"get":{"tags":["chatting"],"summary":"Get All Chattings","operationId":"get_all_chattings_chatting__get","security":[{"OAuth2PasswordBearer":[]}],"parameters":[{"name":"is_approved","in":"query","required":true,"schema":{"type":"boolean","title":"Is Approved"}}],"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"type":"array","items":{"$ref":"#/components/schemas/ChattingResponse"},"title":"Response Get All Chattings Chatting  Get"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}},"post":{"tags":["chatting"],"summary":"Create Chatting","operationId":"create_chatting_chatting__post","security":[{"OAuth2PasswordBearer":[]}],"requestBody":{"required":true,"content":{"application/json":{"schema":{"$ref":"#/components/schemas/CreateChattingRequest"}}}},"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/ChattingResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}},"put":{"tags":["chatting"],"summary":"Update Chatting","operationId":"update_chatting_chatting__put","security":[{"OAuth2PasswordBearer":[]}],"parameters":[{"name":"chatting_id","in":"query","required":true,"schema":{"type":"integer","title":"Chatting Id"}}],"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/ChattingResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}},"delete":{"tags":["chatting"],"summary":"Delete Chatting","operationId":"delete_chatting_chatting__delete","security":[{"OAuth2PasswordBearer":[]}],"parameters":[{"name":"chatting_id","in":"query","required":true,"schema":{"type":"integer","title":"Chatting Id"}}],"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"$ref":"#/components/schemas/ChattingResponse"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}},"/chatting/text":{"get":{"tags":["chatting"],"summary":"Get All Texts","operationId":"get_all_texts_chatting_text_get","security":[{"OAuth2PasswordBearer":[]}],"parameters":[{"name":"seq_id","in":"query","required":false,"schema":{"type":"integer","default":-1,"title":"Seq Id"}},{"name":"limit","in":"query","required":false,"schema":{"anyOf":[{"type":"integer"},{"type":"null"}],"title":"Limit"}},{"name":"chatting_id","in":"query","required":false,"schema":{"anyOf":[{"type":"integer"},{"type":"null"}],"title":"Chatting Id"}}],"responses":{"200":{"description":"Successful Response","content":{"application/json":{"schema":{"type":"array","items":{"$ref":"#/components/schemas/TextResponse"},"title":"Response Get All Texts Chatting Text Get"}}}},"422":{"description":"Validation Error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/HTTPValidationError"}}}}}}}},"components":{"schemas":{"Body_create_session_auth_sign_in_post":{"properties":{"grant_type":{"anyOf":[{"type":"string","pattern":"password"},{"type":"null"}],"title":"Grant Type"},"username":{"type":"string","title":"Username"},"password":{"type":"string","title":"Password"},"scope":{"type":"string","title":"Scope","default":""},"client_id":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"Client Id"},"client_secret":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"Client Secret"}},"type":"object","required":["username","password"],"title":"Body_create_session_auth_sign_in_post"},"ChattingResponse":{"properties":{"chatting_id":{"type":"integer","title":"Chatting Id"},"initiator":{"$ref":"#/components/schemas/UserResponse"},"responder":{"$ref":"#/components/schemas/UserResponse"},"is_approved":{"type":"boolean","title":"Is Approved"},"is_terminated":{"type":"boolean","title":"Is Terminated"},"created_at":{"type":"string","format":"date-time","title":"Created At"}},"type":"object","required":["chatting_id","initiator","responder","is_approved","is_terminated","created_at"],"title":"ChattingResponse"},"CreateChattingRequest":{"properties":{"counterpart":{"type":"string","title":"Counterpart"}},"type":"object","required":["counterpart"],"title":"CreateChattingRequest"},"CreateUserRequest":{"properties":{"email":{"type":"string","format":"email","title":"Email"},"token":{"type":"string","title":"Token"},"password":{"type":"string","title":"Password"},"profile":{"$ref":"#/components/schemas/ProfileData"},"main_language":{"type":"string","title":"Main Language"},"languages":{"items":{"type":"string"},"type":"array","title":"Languages"}},"type":"object","required":["email","token","password","profile","main_language","languages"],"title":"CreateUserRequest"},"EmailRequest":{"properties":{"email":{"type":"string","format":"email","title":"Email"}},"type":"object","required":["email"],"title":"EmailRequest"},"HTTPValidationError":{"properties":{"detail":{"items":{"$ref":"#/components/schemas/ValidationError"},"type":"array","title":"Detail"}},"type":"object","title":"HTTPValidationError"},"ProfileData":{"properties":{"name":{"type":"string","title":"Name"},"birth":{"type":"string","format":"date","title":"Birth"},"sex":{"type":"string","title":"Sex"},"major":{"type":"string","title":"Major"},"admission_year":{"type":"integer","title":"Admission Year"},"about_me":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"About Me"},"mbti":{"anyOf":[{"type":"string"},{"type":"null"}],"title":"Mbti"},"nation_code":{"type":"integer","title":"Nation Code"},"foods":{"items":{"type":"string"},"type":"array","title":"Foods"},"movies":{"items":{"type":"string"},"type":"array","title":"Movies"},"hobbies":{"items":{"type":"string"},"type":"array","title":"Hobbies"},"locations":{"items":{"type":"string"},"type":"array","title":"Locations"}},"type":"object","required":["name","birth","sex","major","admission_year","nation_code","foods","movies","hobbies","locations"],"title":"ProfileData"},"SessionResponse":{"properties":{"access_token":{"type":"string","title":"Access Token"},"token_type":{"type":"string","title":"Token Type"}},"type":"object","required":["access_token","token_type"],"title":"SessionResponse"},"TextResponse":{"properties":{"seq_id":{"type":"integer","title":"Seq Id"},"chatting_id":{"type":"integer","title":"Chatting Id"},"sender":{"type":"string","title":"Sender"},"email":{"type":"string","title":"Email"},"msg":{"type":"string","title":"Msg"},"timestamp":{"type":"string","format":"date-time","title":"Timestamp"}},"type":"object","required":["seq_id","chatting_id","sender","email","msg","timestamp"],"title":"TextResponse"},"UserResponse":{"properties":{"name":{"type":"string","title":"Name"},"email":{"type":"string","format":"email","title":"Email"},"profile":{"$ref":"#/components/schemas/ProfileData"},"type":{"type":"string","title":"Type"},"main_language":{"type":"string","title":"Main Language"},"languages":{"items":{"type":"string"},"type":"array","title":"Languages"}},"type":"object","required":["name","email","profile","type","main_language","languages"],"title":"UserResponse"},"ValidationError":{"properties":{"loc":{"items":{"anyOf":[{"type":"string"},{"type":"integer"}]},"type":"array","title":"Location"},"msg":{"type":"string","title":"Message"},"type":{"type":"string","title":"Error Type"}},"type":"object","required":["loc","msg","type"],"title":"ValidationError"},"VerificationRequest":{"properties":{"email":{"type":"string","format":"email","title":"Email"},"code":{"type":"integer","title":"Code"}},"type":"object","required":["email","code"],"title":"VerificationRequest"},"VerificationResponse":{"properties":{"token":{"type":"string","title":"Token"}},"type":"object","required":["token"],"title":"VerificationResponse"}},"securitySchemes":{"OAuth2PasswordBearer":{"type":"oauth2","flows":{"password":{"scopes":{},"tokenUrl":"/auth/sign_in"}}}}}}
```

# Iteration 4 - Updates

## Error Responses

|Status Code|msg|description|
|:-:|:-|:-|
|400|user does not exist|signIn시 user 존재 X / createChatting시 counterpart user 존재 X|
|400|wrong password|signIn시 password 틀림|
|400|session does not exist|authenticated endpoint들에서 session key가 invalid|
|400|chatting does not exist|approve/terminate Chatting에서 chatting id 잘못됨|
|500|intimacy does not exist|createTopic시 user intimacy값이 원래 존재해야 하는데 존재하지 않는 경우(서버 에러)|
|400|{email} is not a valid email|createToken시 SNU email이 아닌 경우|
|400|invalid email code|createVerification시 email 인증 코드 틀림|
|400|{email} is already in use|createVerification, createUser시 이미 해당 이메일로 회원가입한 유저가 존재|
|400|invalid email token|createUser시 email 인증 토큰 틀림|
|400|invalid food/movie/hobby/location/language(s)|createUser, updateUserTag시 존재하지 않는 음식/영화/취미/장소/언어|
|500|internal server error|서버 에러|
|502|translation|파파고 API 에러|
|502|sentiment|클로바 API 에러|

## Roadmap Implementation & Reference
### 목적
언어 교환이 성공적으로 이루어지기 위해서는 적절한 주제 선정이 필수적이다. 이정이(2010)는 언어 교환에서 활동 주제가 적절히 주어지고 편안한 상태에서 의사 소통을 한다면 학습 증진을 기대할 수 있다고 하였다. 즉, 대화를 원활히 이어나가지 못하는 상황은 성공적인 언어 교환 경험을 저해하는 요소이므로, 유저들의 최근 대화 목록을 분석하여 적절한 주제를 추천해주는 기능이 매우 유용할 것이라고 생각하게 되었다. 본 어플리케이션에서는 수백 개의 다양한 대화 주제들을 확보한 뒤, 대화 주제의 내용에 따라 상대방과 많이 친할 때, 조금 친할 때, 친하지 않을 때의 세 경우로 나누었다. 어플리케이션에서는 유저의 최근 대화 목록을 분석하여, 대화 참여자들이 대화를 얼마나 활발하게 하는지에 따라 대화 주제를 추천해 준다.

### 친밀도 지표 설명
대화 주제 추천에 "친밀도"라는 지표가 사용된다. 친밀도는 유저들의 최근 20여 개의 채팅을 분석하여 유저들이 성공적으로 언어 교환을 수행하고 있는지를 측정하는 지표이다. 친밀도는 0~100 사이의 점수로 표시되며, 기본값은 36.5이다. 일정 주기마다 친밀도는 업데이트되며, 유저가 대화 주제 추천을 원할 때 그 시점의 친밀도를 기반으로 대화 주제를 추천받게 된다.
여기서의 친밀도는 일상 생활에서 사용하는 의미와는 조금 차이가 있다. 친밀도는 단순히 두 사용자 간의 친밀감을 나타내는 지표 이상으로, 두 사람의 언어 교환이 바람직하게 이루어지고 있는지를 나타내는 지표이다. 따라서 친밀도가 낮을 때 추천되는 대화 주제는 단순히 친하지 않을 때 추천하는 대화 주제라기보다는 대화가 원활히 이루어지지 않을 때 말하기 좋은 대화 주제라는 의미이다. 반대로 친밀도가 높을 때 추천되는 대화 주제는 좀 더 진지하고 심오한 대화를 할 수 있는 대화 주제이다.

### 친밀도 구현 설명
친밀도 측정에 사용하는 7가지 지표는 다음과 같다.

- Sentiment Analysis: 최근 20개 대화 내용의 감정을 분석한다. 감정 분석에는 CLOVA API를 이용한다. 텍스트가 긍정적일수록 친밀도에 긍정적인 영향을 미친다.
- Frequency: 최근 20개 트랜잭션이 발생하는 데 걸린 시간을 측정한다.
- Frequency Delta: 기존 Frequency에 비해 Frequency가 증가했는지 감소했는지를 측정한다.
- Balance Rate: 최근 20개 트랜잭션 중 두 참여자의 트랜잭션 비율을 나타낸다. 이 수치가 0.5에서 벗어날수록 트랜잭션이 불균형함을 의미한다.
- Balance Rate Delta: 기존 Balance Rate에 비해 Balance Rate이 증가했는지 감소했는지를 측정한다.
- Length: 최근 20개의 대화 내용의 길이를 분석한다.
- Length Delta: 기존 Length에 비해 Length가 증가했는지 감소했는지를 측정한다.

위의 지표들을 가중합하여 친밀도 지표를 구한다. 이 때 가중치는 Heuristic하게 설정하였다.

### 친밀도 지표 선정 이유

친밀도 측정에는 "Sentiment Analysis", "Frequency", "Balance", "Length"의 4가지를 핵심 요소로서 상정하였다.

#### Sentiment Analysis
감정 분석 결과를 친밀도 측정에 사용하는 이유는 언어 교환에 참여하는 두 유저는 처음 만나 관계를 새롭게 형성하고 있는 단계이기 때문이다. 레어돈(1987)은 의사소통을 관계 국면에 따라 여섯 가지 유형으로 분류하였다. 그 중 "아는 사이" 관계 유형은 친구나 친밀한 사이가 아닌, 주로 관계 형성 및 유지를 목적으로 하는 대화가 주가 된다. 이 단계에서는 심각하거나 진지한 주제를 피하고, 주제에 대한 자신의 비판적인 견해를 드러나지 않는 경우가 많기 때문에 상대방과의 깊은 신뢰를 바탕으로 대화를 나누는 단계의 의사소통과 구별된다.
언어 교환 상황에 적용해 본다면, 낯선 외국인과 대화를 해야 하는 언어교환의 경우 더더욱 심각한 대화 주제보다는 가벼운 대화 주제로 대화를 나눌 것이며, 대화에서 상대에게 호의적인 반응을 표출할 것으로 예상할 수 있다. 따라서 대화 내용을 감정분석했을 때 긍정인 경우가 부정인 경우보다 언어 교환이 원활하게 이루어지고 있다고 판단할 수 있다.

#### Frequency, Balance
Frequency와 Balance는 대화가 원활히 이루어지고 있는지를 판단하는 데 사용하는 대표적인 지표이다. 이 두 지표는 대화의 의미를 생각해 본다면 직관적인 지표라고 할 수 있다. 대화란 상대방과의 상호 작용이며, 양방향적인 소통이 바람직하기 때문이다. 선행 연구에서는 Emma(2023)은 대화에서 신속한 응답이 느린 응답보다 Social Connection에 긍정적인 영향을 미쳤으며, 특히 친구보다 낯선 사람과 대화할 때 신속한 응답의 경향이 두드러진다고 밝혔다. 또한 A.See(2019)는 NLP 모델에서 좋은 대화를 위한 메트릭을 정의할 때 대화의 밸런스를 고려하였다. 좋은 대화에서는 대화 참여자 간의 균형이 중요하며, 이에는 발화의 균형 또한 포함된다.


#### Length
텍스트의 길이는 언어 교환이라는 특성을 반영하여 새롭게 추가한 지표이다. 일반적인 친구 사이의 채팅이라면 친밀도와 텍스트의 길이가 큰 상관관계가 없을 가능성이 높지만, 언어교환의 경우 본질적인 목적이 언어를 학습하는 데 있으므로 유저의 문장이 대부분 완결된 문장인 경우가 많다. 만약 지나치게 짧은 문장의 빈도가 높은 경우, 언어 교환이 바람직하게 이루어지지 않고 있다고 판단할 수 있다.
우리나라 연인 65,575명의 카카오톡 대화 내역을 분석한 결과, 연애 기간에 관계 없이 메시지 1개의 평균 길이는 20자 내외였다. 자신의 일상을 공유하고 표현하는 연인 사이와 유사하게, 언어교환을 하는 사용자들도 보다 완결된 문장으로 대화에 참여할 가능성이 높다는 점에서 텍스트의 길이를 새로운 지표로 사용하게 되었다.


### Reference
- [김기웅, 애인이 이렇게 카톡하면 꼭 한 번 따져보세요](https://scienceoflove.co.kr/%EC%97%B0%EC%95%A0/%EC%B9%B4%ED%86%A1%EC%9C%BC%EB%A1%9C-%EB%B3%B4%EB%8A%94-%EC%97%B0%EC%95%A0/%EC%95%A0%EC%9D%B8%EC%9D%B4-%EC%9D%B4%EB%A0%87%EA%B2%8C-%EC%B9%B4%ED%86%A1%ED%95%98%EB%A9%B4-%EA%BC%AD-%ED%95%9C-%EB%B2%88-%EB%94%B0%EC%A0%B8%EB%B3%B4%EC%84%B8%EC%9A%94/)
- 이정이, 2010, Role of Dyadic Language Proficiency: Qualitative Analysis of Korean Language Learners’ Conversations with Their Conversation Partners
- 정민주, 2007, 첫 대면에서의 화제 선택과 대화 전개에 관한 연구-남녀 대학생을 중심으로
- Abigail See, 2019, What makes a good conversation? How controllable attributes affect human judgments
- Emma M. Templeton, 2023, What Makes Conversation Good? How Responsivity, Topics, and Insider Language Predict Feelings of Connection
- Reardon, K.K, 1987, Interpersonal communication: where minds meet
- Erin Walsh, Jay K Brinker. Short and Sweet? Length and Informative Content of Open-Ended Responses Using SMS as a Research Mode. Journal of Computer Mediated Communication:{publisher},2016
- Avi Rosenfeld, Sigel Sina, David Warne. WhatsApp Usage Patterns and Prediction Models, Figure 6. 

# Iteration 5 - updates

## E-R diagram

### Backend

![Backend-E-R-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/100170301/eab71954-2341-481e-9feb-b7fc811233bf)

## Class diagram

### Backend

<img width="821" alt="Backend Class diagram1" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/75728717/e95066ff-aecf-4634-8b16-bdbc7acb6da0">
<img width="761" alt="Backend Class diagram2" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/75728717/3069fbc9-1d9b-46f1-a3b6-ae12390f13d5">
<img width="587" alt="Backend Class diagram3" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/75728717/004b7a29-4cf4-4be2-8cee-c4a266d8f383">

