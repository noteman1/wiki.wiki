```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Server
    participant Database

    User->>Client: 로그인 정보 입력
    Client->>Server: 로그인 요청
    Note right of Client: POST /api/login<br/>Request Body:<br/>{<br/>  "username": "user@example.com",<br/>  "password": "password123"<br/>}
    Server->>Database: 사용자 정보 조회
    Database-->>Server: 사용자 정보 반환
    Server->>Server: 비밀번호 검증
    alt 로그인 성공
        Server-->>Client: 로그인 성공 응답
        Note left of Server: Response (200 OK):<br/>{<br/>  "status": "success",<br/>  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",<br/>  "user": {<br/>    "id": 123,<br/>    "username": "user@example.com",<br/>    "name": "John Doe"<br/>  }<br/>}
        Client-->>User: 로그인 성공 표시
    else 로그인 실패
        Server-->>Client: 로그인 실패 응답
        Note left of Server: Response (401 Unauthorized):<br/>{<br/>  "status": "error",<br/>  "message": "Invalid credentials"<br/>}
        Client-->>User: 로그인 실패 메시지 표시
    end
```