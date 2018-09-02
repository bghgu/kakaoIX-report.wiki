# Users

## 회원 조회

| 메소드 | 경로              | 짧은 설명             |
| ------ | ----------------- | --------------------- |
| GET    | /users/{user_idx} | 회원 번호로 회원 조회 |

### 응답 바디

#### 회원 조회 성공

```json
{
    "resultCode": 2000,
    "resultMessage": "Success Find User",
    "result": {
        "name": "배다슬",
        "email": "dsbae@smilegate.net",
        "user_idx": 1
    }
}
```
#### 회원 조회 실패

```json
{
    "resultCode": 4040,
    "resultMessage": "Not Find User",
    "result": null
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
## 회원 가입

| 메소드 | 경로       | 짧은 설명 |
| ------ | ---------- | --------- |
| POST   | /users | 회원 가입 |

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```json
{
    "email": "bghgu@naver.com",
    "password": "1234",
}
```

### 응답 바디

#### 회원 등록 성공

```json
{
    "resultCode": 2010,
    "resultMessage": "Success Save User",
    "result": {
        "user_idx": 2,
        "name": "bghgu",
        "email": "dsbae@smilegate.net"
    }
}
```
#### 회원 등록 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail Save User",
    "result": null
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