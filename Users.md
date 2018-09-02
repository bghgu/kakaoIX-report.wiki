# Users

## 회원 조회

| 메소드 | 경로              | 짧은 설명             |
| ------ | ----------------- | --------------------- |
| GET    | /api/users/{user_idx} | 회원 번호로 회원 조회 |

### 응답 바디

#### 회원 조회 성공

```json
{
    "statusCode": 200,
    "responseMessage": "Success Find User",
    "responseData": {
        "userIdx": 1,
        "email": "bghgu@naver.com",
        "name": "배다슬"
    }
}
```
#### 회원 조회 실패

```json
{
    "statusCode": 404,
    "responseMessage": "Not Find User",
    "responseData": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "statusCode": 500,
    "responseMessage": "Fail",
    "responseData": null
}
```
------
## 회원 가입

| 메소드 | 경로       | 짧은 설명 |
| ------ | ---------- | --------- |
| POST   | /api/users | 회원 가입 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "email": "bghgu@naver.com",
    "password": "1234",
    "name" : "배다슬"
}
```

### 응답 바디

#### 회원 등록 성공

```json
{
    "statusCode": 201,
    "responseMessage": "Success Save User",
    "responseData": null
}
```
#### 중복된 이메일

```json
{
    "statusCode": 204,
    "responseMessage": "Already User",
    "responseData": null
}
```
#### INTERNAL SERVER ERROR

```json
{
    "statusCode": 500,
    "responseMessage": "Fail",
    "responseData": null
}
```
------