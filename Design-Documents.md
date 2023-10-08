### Document Revision History

# System Design
## System Architecture

<img width="1000" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/blob/1d9ac2b4d76c999db0222e230858cc2701e11371/docs/Design_Document_architecture.png">

The specifics of implementing ML features are yet to be determined. 

## Class Diagram
### Front
아직, ERD 나 도메인 모델 구조가 확정이 아니라서, 추상적인 형태로 어떤 엔티티가 존재하는가에 대한 것만 파악할 수 있는 수준으로 다이어그램을 그렸습니다. 
![Frontend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/78ad6565-0ca2-48f9-adef-e65ce06fa8d7)

### Backend
![Backend-Class-Diagram](https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/11360982/8ced7df4-975e-40ef-a223-d08c803c7b54)

## Implementation Details
### 내부 API (Backend <-> Frontend)

### External Api ( ex. 외부 API)
We do not provide any external APIs.

### Backend External Library
* Use FastAPI as a Backend Framework
* Use PyTorch as an ML Framework

### Frontend External Library
* 상태관리, 라우팅 관리 모두 get_x 사용 
> <img width="796" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/0e84803a-d08a-47b1-836a-333d2ca0f34a">

* 외부 http 소통은 Dio라는 외부 패키지 사용
> <img width="821" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/b17927f2-1867-4305-abc1-706e082599a5">

# Test Plan



