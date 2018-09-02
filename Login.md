# Login

## 로그인

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | /login | 로그인    |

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
    "resultCode": 2040,
    "resultMessage": "Success Update User",
    "result": {
        "user_idx": 1,
        "name": "baedaseul",
        "email": "dsbae@naver.com"
    }
}
```
#### 회원 정보 수정 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail Update User",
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