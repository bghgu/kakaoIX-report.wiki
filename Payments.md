# Payments

## 결제 목록 조회

| 메소드 | 경로                                                | 짧은 설명      |
| ------ | --------------------------------------------------- | -------------- |
| GET    | /api/payments?offset={offset}&limit={limit}&sort={sort}&order={order} | 결제 목록 조회 |

### QueryString 설명

| 파라미터 | 설명                            | 예시            | 값 범위                 |
| -------- | ------------------------------- | --------------- | ----------------------- |
| offset   | 시작 번호(기본값 = 0)           | offset=0        | 0이상 정수              |
| limit    | 가져올 데이터 갯수(기본값 = 10) | limit=10        | 1이상 정수              |
| sort     | 정렬 기준(기본값 = paymentIdx)  | sort=paymentIdx | paymentIdx, price, name |
| order    | 정렬 방법(기본값 = desc)        | order=desc      | asc, desc               |

### 요청 헤더

```
Content-Type: application/json
Authorization: token값
```

### 응답 바디

#### 결제 목록 조회 성공

```json
{
    "statusCode": 200,
    "responseMessage": "Success Find Payment List",
    "responseData": {
        "content": [
            {
                "paymentIdx": 4,
                "userIdx": 1,
                "productIdx": 1,
                "quantity": 4,
                "total_price": 0,
                "payment_at": "2018-09-01T22:01:12.000+0000",
                "product": {
                    "productIdx": 1,
                    "name": "공부노트 어피치",
                    "price": 3000,
                    "intro": "공부노트는 유선이라 필기하기에 적당합니다.</br>프렌즈와 함께 열공하세요!</br></br>-매수: 60매</br>-크기: 약 18.8*25.6*0.5cm",
                    "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EA%B3%B5%EB%B6%80%EB%85%B8%ED%8A%B8_%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
                }
            },
            {
                "paymentIdx": 3,
                "userIdx": 1,
                "productIdx": 2,
                "quantity": 3,
                "total_price": 0,
                "payment_at": "2018-09-01T22:01:12.000+0000",
                "product": {
                    "productIdx": 2,
                    "name": "무선키보드-어피치",
                    "price": 24900,
                    "intro": "책상 위에 지저분한 코드는 이제 그만! 사랑스러운 색감과 귀여운 디자인, 키보드 위에서도 사랑스러운 카카오프렌즈를 만나보세요.</br>깜찍하고 컴팩트한 사이즈로 책상이 넒어지고 환해지는 마법을 경험하세요.</br>안정적이고 깔끔함 무선 키보드, 컴퓨터에 USB 나노 수신기만 꽂으면 끝</br></br></br>◇ 약 10m의 무선 범위를 지원하며 안정적인 2.4GHz 대역의 무선 연결로 끊김이나 지연 없이 즐겁게 사용하세요.</br>◇ AAA 배터리 2개로 최대 36개월간 사용이 가능합니다.</br>◇ 액체 유입 대비 설계를 하여 생활 방수가 가능합니다.</br>◇ 키보드 높이 조절이 가능합니다.</br></br></br></br>-시스템 요구사항</br>Window Vista, Window XP, Window 7, Window 8, Window 10</br>연결 가능한 USB포트</br></br>-구성품: 무선 키보드, USB 나노수신기, AAA 배터리 2개, 사용 설명서",
                    "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EB%AC%B4%EC%84%A0%ED%82%A4%EB%B3%B4%EB%93%9C-%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
                }
            }
        ],
        "pageable": {
            "offset": 0,
            "sort": {
                "sorted": true,
                "unsorted": false
            },
            "pageNumber": 0,
            "pageSize": 2,
            "unpaged": false,
            "paged": true
        },
        "last": false,
        "totalPages": 2,
        "totalElements": 4,
        "number": 0,
        "size": 2,
        "sort": {
            "sorted": true,
            "unsorted": false
        },
        "numberOfElements": 2,
        "first": true
    }
}
```
#### 인증 실패

```json
{
    "statusCode": 401,
    "responseMessage": "UnAuthorization",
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
## 결제 내역 조회

| 메소드 | 경로                    | 짧은 설명      |
| ------ | ----------------------- | -------------- |
| GET    | /api/payments/{payment_idx} | 결제 내역 조회 |

### 요청 헤더

```
Content-Type: application/json
Authorization: token값
```

### 응답 바디

#### 결제 내역 조회 성공

```json
{
    "statusCode": 200,
    "responseMessage": "Success Find Payment",
    "responseData": {
        "paymentIdx": 1,
        "userIdx": 1,
        "productIdx": 4,
        "quantity": 1,
        "total_price": 6000,
        "payment_at": "2018-09-01T01:46:29.000+0000",
        "product": {
            "productIdx": 4,
            "name": "카카오프렌즈-계란쿠키",
            "price": 1500,
            "intro": "귀여운 어피치 쿠키 시리즈가 출시되었어요!</br>치즈, 계란, 초코 원하는 맛으로 골라 드세요~</br>친구, 동료들과 달콤한 휴식시간!",
            "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EC%B9%B4%EC%B9%B4%EC%98%A4%ED%94%84%EB%A0%8C%EC%A6%88_%EA%B3%84%EB%9E%80%EC%BF%A0%ED%82%A4.jpg"
        }
    }
}
```
#### 결제 내역 조회 실패

```json
{
    "statusCode": 404,
    "responseMessage": "Not Find Payment",
    "responseData": null
}
```
#### 인증 실패

```json
{
    "statusCode": 401,
    "responseMessage": "UnAuthorization",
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
## 결제

| 메소드 | 경로      | 짧은 설명 |
| ------ | --------- | --------- |
| POST   | /api/payments | 결제      |

### 요청 헤더

```
Content-Type: application/json
Authorization: token값
```
### 요청 바디

```json
{
	"productIdx" : "상품 번호",
	"quantity" : "수량"
}
```
```json
{
	"productIdx" : 2,
	"quantity" : "12"
}
```
### 응답 바디

#### 결제 성공

```json
{
    "statusCode": 201,
    "responseMessage": "Success Payment",
    "responseData": null
}
```
#### 결제 실패

```json
{
    "statusCode": 400,
    "responseMessage": "Fail Payment",
    "responseData": null
}
```
#### 존재 하지 않는 상품 결제 시도

```json
{
    "statusCode": 404,
    "responseMessage": "Not Find Product",
    "responseData": null
}
```
#### 인증 실패

```json
{
    "statusCode": 401,
    "responseMessage": "UnAuthorization",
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