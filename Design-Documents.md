# System Design

## System Architecture

![System Architecture](https://github.com/snuhcs-course/swpp-2023-project-team-11/blob/56e339f5c9bb779250e7759e6f3b3501a2cff57b/assets/system_architecture.png)
<img width="749" alt="Internal Architecture" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/11360982/bc0a0151-ea4e-4256-b45d-09ab6239c40f">

## UML

### FrontEnd

Class Diagram

![Frontend Class Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/blob/fc6e44655c95f94c8109fb4b3c3160a00fb13ce6/assets/class_no_presentation.svg)

### Backend

Class Diagram

![Backend Class Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/11360982/78944d16-7842-459d-8202-dada4078958f)

E-R Diagram

![Backend E-R Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/100170301/eab71954-2341-481e-9feb-b7fc811233bf)

# Implementation Details

## Frontend

In the frontend, we have embraced a layered app architecture, commonly referred to as clean architecture. This structure comprises three distinct layers:

1. Presentation Layer: This layer, also known as the UI layer, is where user interactions take place. Users engage with different screens, initiating actions such as starting a chat or viewing lists of other users.
2. Domain Layer: At the heart of the app lies the domain layer, housing abstracted models and business logic. This layer defines the essential structures and rules that govern the application's behavior.
3. Data Layer: Serving as the data source, this layer communicates with the server to execute CRUD (Create, Read, Update, Delete) operations based on user requests. Raw data fetched from the server is then transformed and rendered into the models specified by the domain layer.

As users interact with the presentation layer, requests are seamlessly processed by the data layer, ensuring a smooth flow of information between the frontend and the server. The models defined in the domain layer act as a bridge, facilitating the transformation and presentation of data to the end user. This clean architecture fosters modularity and maintainability in our frontend implementation.

## Backend

Our backend architecture, designed with a domain-driven approach,
encompasses two distinct domains: user and chatting.

In the user domain, the service is responsible for managing CRUD operations related to user accounts, including authentication processes.

In the chatting domain, the service oversees CRUD operations pertaining to chatting rooms.
Additionally, it facilitates chatting sessions through the WebSocket protocol,
ensuring real-time communication capabilities.

This bifurcation of functionality allows for a modular and focused approach to handling user-related operations and the intricacies of the chatting system.

### Technical Features: Chatting

The implementation of the chatting feature is facilitated through a WebSocket-based approach.
In particular, the `WebSocketManager` class within the chatting service plays a crucial role.
This class is structured according to the mediator pattern,
which shares similarities with the observer pattern.
However, a key distinction lies in the nature of communication:

* Mediator Pattern: In the `WebSocketManager` class, it serves as a mediator,
allowing two-way communication. Unlike the observer pattern,
where subscribers can only receive messages, in the mediator pattern,
each socket possesses the capability to both send and receive messages to and from other sockets.

To enhance the reliability of the chatting system and mitigate the risk of system failures, a dedicated task,
functioning as an asynchronous version of a thread, is allocated to each socket connection. Following the authentication process,
the task incorporates its socket into the socket manager and returns a handle.

This handle adheres to the RAII(Resource Acquisition is Initialization) pattern,
implemented as a Python Asynchronous Context Manager with `__aenter__` and `__aexit__` methods.
This design ensures proper resource cleanup whenever the task concludes or encounters an abortion,
thereby preventing dangling references to socket objects within the socket manager.

### Technical Features: Roadmap

Another distinctive feature is our roadmap, serving as the unique selling point that differentiates our app from other language exchange applications.
The activation of language exchange sessions is measured using our intimacy system. Leveraging this index, we offer three-tiered conversation topic recommendations.
The subsequent paragraphs detail the workings of our intimacy system.

The 7 indicators used for intimacy measurement are as follows:

* `Sentiment Analysis`: Analyzes the emotions in the most recent 20 conversation contents. CLOVA API is utilized for sentiment analysis.
The more positive the text, the more positively it affects intimacy.
* `Frequency`: Measures the time it takes for the most recent 20 transactions to occur.
* `Frequency Delta`: Measures whether the frequency has increased or decreased compared to the existing frequency.
* `Balance Rate`: Indicates the transaction ratio between the two participants in the most recent 20 transactions. The further this value deviates from 0.5, the more imbalanced the transactions are.
* `Balance Rate Delta`: Measures whether the balance rate has increased or decreased compared to the existing balance rate.
* `Length`: Analyzes the length of the most recent 20 conversation contents.
* `Length Delta`: Measures whether the length has increased or decreased compared to the existing length.

These indicators are combined through a weighted sum to obtain the intimacy index. The weights are set heuristically in this process.

## Internal API (Backend <-> Frontend)

### REST API

We leverage the OpenAPI Specification (OAS) for documentation purposes.
To maintain a clean and concise document,
we refrain from including the complete OAS within this text. Nevertheless,
you can readily access the full specification through our backend server.

* To see raw OAS as JSON format: http://3.35.9.226:8000/openapi.json
* To see OAS with Swagger UI: http://3.35.9.226:8000/docs
* To see OAS as an API docs(Redoc): http://3.35.9.226:8000/redoc

Below are the list of endpoints provided by the backend.

* Sign In / Sign Out
* Get / Start / Approve / Terminate Chatting
* Get Recent Text
* Get Topics (Topic Recommendation)
* Create Intimacy (Chat Activation Score)
* Send Verification Code via Email / Verify Code
* Create User
* Get User Profile
* Get User Recommendations (User to start language exchange session)
* Add / Delete User Tags

Below are the list of error responses.

|Status Code|msg|erroneous endpoints|
|:-:|:-|:-|
|400|user does not exist|non-existing user on signIn / createChatting|
|400|wrong password|signIn|
|400|session does not exist|invalid session key on all authenticated endpoints|
|400|chatting does not exist|wrong chatting id on approve/terminate Chatting|
|500|intimacy does not exist|server error: user intimacy(activation) must always exist|
|400|{email} is not a valid email|not SNU email on createToken|
|400|invalid email code|wrong email code on createVerification|
|400|{email} is already in use|user exists on createVerification, createUser|
|400|invalid email token|wrong verification token on createUser|
|400|invalid food/movie/hobby/location/language(s)|wrong tags on createUser, add/delete Tag|
|500|internal server error|server error|
|502|translation|Papago API Error|
|502|sentiment|Clova API Error|

### WebSocket API

* Authentication via Session Key (Login)
* Send / Receive Message

Below are the custom protocol we've defined.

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
            "proxy_id": <Proxy ID>,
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
            "proxy_id": <Proxy ID>,
            "chatting_id": <Chatting ID>,
            "sender": <User name>,
            "email": <User email>,
            "msg": <Message>,
            "timestamp": <Timestamp>
        }
    }
    ```

## External API (Backend <-> External Services)

* **`Papago`** API - Chatting Translation for Analysis Purpose
* **`Clova`** API - Sentimental Analysis on Chatting

### Backend External Library

* **`FastAPI`** as Web Application Framework
* **`SQLAlchemy`** as ORM (w/ psycopg2, asyncpg to connect to PostgreSQL)
* **`Alembic`** as Migration Tool

### Frontend External Library

* **`GetX`** for both state management & routing
> <img width="796" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/0e84803a-d08a-47b1-836a-333d2ca0f34a">

* **`Dio`** as HTTP client
> <img width="821" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/b17927f2-1867-4305-abc1-706e082599a5">

# Testing

## Unit Test 

The majority of SNEK's business logic is centralized on the backend.
Consequently, our unit testing focuses exclusively on the backend.
We strictly follow Test-Driven Development (TDD) principles,
and our backend is constructed with a domain-driven approach.
Each domain comprises two distinct layers:

1. Router Layer
2. Dependency Layer & Service Layer (including repository) at the same level

Our testing strategy involves conducting unit tests for layers other than the router layer.
The testing of the router layer falls under the scope of integration testing,
and as such, we concentrate our testing efforts on the remaining layers.

### Test Coverage

<img width="426" alt="Unit Test Coverage" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/11360982/731b2b3c-ded3-4285-b196-f7c4339bd68d">

## Integration Test

We perform integration tests on our application to validate the functionality of the **Login Flow**, **Chatting Flow**, and **Roadmap Flow** in sequential order.

For both production and integration test purposes,
we have developed a deployment script that orchestrates the setup of the backend environment on the host machine.
The script adheres to the following steps:

1. Initialize PostgreSQL Docker Image (skipping this step if using native PostgreSQL).
2. Execute Migrations via Docker Image.
3. Run Backend Docker Image.
4. Create a dummy user specifically for testing purposes (applies only to Integration Tests).
5. Establish chatting and intimacy data (applies only to Integration Tests).

### Test Result

<img width="2132" alt="Integration Test Result" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/11360982/ad50acd7-0d65-4d10-b659-90ac0ef5c1d4">

## User Test

We conducted a User Test based on the following questions:

1. Is the UI user-friendly?
2. Is the topic recommendation useful?
3. Is the chat delay minimal?
4. Is it handled well when messages fail to send?
5. How effective is the overall app?

Participants in the user test rated each question on a scale of 1 to 5. A total of 14 participants took part, and the average score from the test results was 4.36.

Here are some comments left by the participants:

* The design and quality are decent. It is anticipated that not only topic recommendations but also sentence recommendations would be helpful to users.  
(디자인, 퀄리티가 준수하다. 주제 추천이 아닌 문장 추천 기능도 유저들에게 도움이 될 것으로 예상된다.)
* It would be more convenient if there were back and profile picture features.  
(뒤로가기 기능과 프로필 사진 기능이 있었으면 더욱 편리할 것 같다.)
* Overall, it's well-rounded. It serves its original purpose of language exchange well.  
(전체적으로 완성도있다. 언어교환이라는 본래 목적에 충실하게 사용할 수 있는 어플이다.)
* Considering it's created by an undergraduate, it's not bad. The conversations seem to get deeper when the conversation activity is high, even though the topics are heavy.  
(학부생이 만든 것 치고는 나쁘지 않다. 대화 활성도가 높을 때 주제가 무거워서 더 깊은 대화가 가능해보인다.)
* It seems to have all the necessary features. It would be better if profile editing were more intuitive.  
(필요한 기능은 전부 있는 것 같다. 프로필 수정이 조금 더 직관적이면 좋겠다.)
* It would be nice to have a friend adding feature to manage followings like Instagram.  
(친구 추가기능을 해서 인스타그램처럼 팔로잉 관리를 할 수 있었으면 좋겠다.)
* The conversation activity showed a tendency to rise a bit quickly during the test, but overall, it's excellent.  
(대화 활성도?가 테스트 할 때는 조금 빨리 오르는 경향이 있었지만 전체적으로 훌륭하다.)
* The UI was clean and easy to use. Personally, it's not useful for me as I am in the United States.  
(UI가 깔끔해서 보기가 편했다. 나는 미국에 있어서 효용이 없다.)
* It looks a bit lacking, but it seems sufficient.  
(조금 부족해보이긴 하지만 충분해 보인다.)
* It was a bit inconvenient that the app shuts down when using the back button. If a similar app existed in the past, I might have used it frequently.  
(뒤로가기를 하면 앱이 꺼지는 게 조금 불편했다. 비슷한 앱이 옛날에도 있었으면 자주 사용했을 것 같다.)
* The clean UI made it easy to use.  
(UI가 깔끔해서 사용하기 편리했다.)
* It's a bit difficult to distinguish people if the profile picture and nickname are the same, but it's not necessary for the purpose of language exchange.  
(프로필 사진이랑 닉네임이 같아버리면 사람을 구분하기가 조금 어렵지만 언어교환이라는 목적에서는 꼭 필요하지 않아서 괜찮았다.)
* The app looks beautiful and has excellent usability. However, it would be better if the topic recommendation reflected my conversation content more. Still, it's fascinating how it recommends based on familiarity.  
(앱이 이쁘고 사용성이 뛰어난 것 같기는 하다. 그러나 주제추천이 좀 더 내 대화내용을 반영했으면 좋겠다. 그래도 친밀도 기반해서 이래 추천하는건 신기하긴 하다. 역시 인공지능인가 싶다.)
* The conversation recommendation feature is very convenient! However, it would be nice if tapping the profile picture in the chat would show that person's profile. Being able to check the information of the person shown at the beginning of the chat at any time would make the conversation smoother.  
(대화 추천 기능은 너무 편함! 근데 채팅에서 프로필사진 누르면 그사람 프로필 떴으면 좋겠음. 채팅 시작할때 보였던 그 사람의 정보를 언제든지 확인할 수 있으면 좀 더 대화를 스무스하게 할 수 있지 않을까싶음)

Test Result sheet: https://docs.google.com/spreadsheets/d/1KmZdqh9V5ar2xVr5Kvryxn4epJqobBaJ/edit#gid=1797654749

# References

## Roadmap Implementation & Reference

### Purpose

For successful language exchange, selecting appropriate topics is crucial.
Jeong (2010) suggests that providing suitable activity topics and engaging in communication in a comfortable environment can enhance the learning experience in language exchange. Therefore, situations where conversations cannot smoothly continue act as hindrances to a successful language exchange. Analyzing users' recent conversation history, we recognized the value of a feature that recommends suitable topics. In this application, we have curated a diverse set of hundreds of conversation topics. These topics are categorized into three levels based on the degree of an activation of the conversation. The application analyzes the user's recent conversation history and recommends conversation topics based on how actively the participants have been engaging in conversations.

### "Intimacy" Parameter

It's important to note that the term "intimacy" in this context differs slightly from its everyday usage. In this context, intimacy serves as an indicator not only of the level of familiarity between two users but more importantly, as a gauge of whether the language exchange between them is progressing favorably. Therefore, when the intimacy score is low, the recommended conversation topics are not merely for less familiar situations but rather for moments when conversations may not be flowing smoothly. Conversely, when the intimacy score is high, the recommended conversation topics are geared towards more serious and profound discussions.

In the measurement of intimacy, we consider four key elements as core factors:
"Sentiment Analysis," "Frequency," "Balance," and "Length."

### Sentiment Analysis

The reason for utilizing sentiment analysis results in intimacy measurement is rooted in the fact that two users engaging in language exchange are in the initial stages of forming a new relationship. According to Reddon (1987), communication can be classified into six types based on relational contexts. The "acquaintance" relationship type primarily involves conversations focused on forming and maintaining relationships, rather than those between friends or close acquaintances. At this stage, serious or profound topics are often avoided, and individuals may refrain from expressing critical opinions on subjects. This phase of communication is distinct from deeper trust-based conversations.

Applying this to language exchange situations, when conversing with a foreigner in an exchange scenario, one is more likely to engage in light-hearted topics rather than serious discussions. Positive reactions from the conversation partner can be anticipated, as individuals tend to avoid serious or critical topics. Therefore, when sentiment analysis indicates a positive tone, it can be inferred that language exchange is progressing more smoothly than in cases where a negative sentiment is detected.

### Frequency, Balance

Frequency and Balance are prominent metrics used to assess whether a conversation is progressing smoothly. These two indicators can be considered intuitive measures when contemplating the meaning of a conversation. Since a conversation involves interaction with the other party, and bidirectional communication is desirable, Frequency and Balance serve as meaningful metrics. In previous research, Emma (2023) found that in conversations, quick responses had a positive impact on social connection compared to delayed responses. This tendency was particularly pronounced when conversing with strangers rather than friends. Additionally, A. See (2019) considered balance in conversations when defining metrics for a good conversation in NLP models. In a successful conversation, maintaining balance among participants is crucial, and this includes a balance in contributions from each participant.

### Length

The length of text is a newly introduced metric that reflects the nature of language exchange. In typical chats between friends, there may not be a significant correlation between intimacy and the length of text. However, in the context of language exchange, where the fundamental purpose is language learning, users often construct mostly complete sentences. If there is a high frequency of excessively short sentences, it can be inferred that the language exchange is not progressing optimally.

Analyzing KakaoTalk conversation records of 65,575 couples in South Korea revealed that, regardless of the stage of the relationship, the average length of one message was around 20 characters. Similar to couples who share their daily lives and express themselves, users engaged in language exchange are likely to participate in conversations with more complete sentences. This observation led to the inclusion of text length as a new metric.

### Reference

- [김기웅, 애인이 이렇게 카톡하면 꼭 한 번 따져보세요](https://scienceoflove.co.kr/%EC%97%B0%EC%95%A0/%EC%B9%B4%ED%86%A1%EC%9C%BC%EB%A1%9C-%EB%B3%B4%EB%8A%94-%EC%97%B0%EC%95%A0/%EC%95%A0%EC%9D%B8%EC%9D%B4-%EC%9D%B4%EB%A0%87%EA%B2%8C-%EC%B9%B4%ED%86%A1%ED%95%98%EB%A9%B4-%EA%BC%AD-%ED%95%9C-%EB%B2%88-%EB%94%B0%EC%A0%B8%EB%B3%B4%EC%84%B8%EC%9A%94/)
- 이정이, 2010, Role of Dyadic Language Proficiency: Qualitative Analysis of Korean Language Learners’ Conversations with Their Conversation Partners
- 정민주, 2007, 첫 대면에서의 화제 선택과 대화 전개에 관한 연구-남녀 대학생을 중심으로
- Abigail See, 2019, What makes a good conversation? How controllable attributes affect human judgments
- Emma M. Templeton, 2023, What Makes Conversation Good? How Responsivity, Topics, and Insider Language Predict Feelings of Connection
- Reardon, K.K, 1987, Interpersonal communication: where minds meet
- Erin Walsh, Jay K Brinker. Short and Sweet? Length and Informative Content of Open-Ended Responses Using SMS as a Research Mode. Journal of Computer Mediated Communication:{publisher},2016
- Avi Rosenfeld, Sigel Sina, David Warne. WhatsApp Usage Patterns and Prediction Models, Figure 6. 

# UAT Feedback

As a result of the UAT, a minor issue was identified where, after a user attempting to register successfully authenticated the email verification code, an attempt with an incorrect code resulted in duplicated authentication result messages appearing alongside the previous ones. Therefore, we have made a modification to replace the message with "Email already verified" when attempting additional verification after a successful authentication.
