# Products

## 상품 목록 조회

| 메소드 | 경로                                                | 짧은 설명      |
| ------ | --------------------------------------------------- | -------------- |
| GET    | /products?offset={offset}&limit={limit}&sort={sort} | 상품 목록 조회 |

### 응답 바디

#### 상품 목록 조회 성공

```json
{
    "resultCode": 2040,
    "resultMessage": "Success Delete User",
    "result": null
}
```
#### 상품 목록 조회 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail delete User",
    "result": null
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
## 상품 정보 조회

| 메소드 | 경로                                                | 짧은 설명      |
| ------ | --------------------------------------------------- | -------------- |
| GET    | /products?offset={offset}&limit={limit}&sort={sort} | 상품 목록 조회 |

### 응답 바디

#### 상품 목록 조회 성공

```json
{
    "resultCode": 2040,
    "resultMessage": "Success Delete User",
    "result": null
}
```
#### 상품 목록 조회 실패

```json
{
    "resultCode": 4000,
    "resultMessage": "Fail delete User",
    "result": null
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