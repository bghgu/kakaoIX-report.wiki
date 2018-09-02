# Login

## 로그인

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /api/login | 로그인    |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "email": "bghgu@naver.com",
    "passsword": "1234",
}
```

### 응답 바디

#### 로그인 성공

```json
{
    "statusCode": 200,
    "responseMessage": "Login Success",
    "responseData": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJrYWthb0lYIiwidXNlcl9pZHgiOjJ9.tx4VPpI00QwlhZK_u5NeUUAjNB0AABCUoy83NprUXME"
    }
}
```
#### 로그인 실패

```json
{
    "statusCode": 400,
    "responseMessage": "Login Fail",
    "responseData": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "resultCode": 5000,
    "resultMessage": "Fail",
    "result": null
}
```
------