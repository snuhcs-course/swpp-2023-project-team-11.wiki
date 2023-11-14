### Document Revision History
* system architecture diagram 수정
* iteration 2, iteration 3 backend updates below

# System Design
## System Architecture

![Design_Document_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-11/blob/56e339f5c9bb779250e7759e6f3b3501a2cff57b/assets/system_architecture.png)

## Class Diagram
### Front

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

## Roadmap reference

### Message Length

Erin Walsh, Jay K Brinker. Short and Sweet? Length and Informative Content of Open-Ended Responses Using SMS as a Research Mode. Journal of Computer Mediated Communication:{publisher},2016

Avi Rosenfeld, Sigel Sina, David Warne. WhatsApp Usage Patterns and Prediction Models, Figure 6. 

