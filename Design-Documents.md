### Document Revision History

# System Design
## System Architecture

## Class Diagram

## Implementation Details
### 내부 API (Backend <-> Frontend)

### External Api ( ex. 외부 API)

### Backend External Library

### Frontend External Library
* 상태관리, 라우팅 관리 모두 get_x 사용 
> * <img width="796" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/0e84803a-d08a-47b1-836a-333d2ca0f34a">

* 외부 http 소통은 Dio라는 외부 패키지 사용
> * <img width="821" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-11/assets/83792264/b17927f2-1867-4305-abc1-706e082599a5">

> * interceptor라는 기능을 통해 response와 request 에 원하는 세팅(헤더, 액세스 토큰 등)을 손쉽게 추가하고 관리할 수 있음. 

# Test Plan



