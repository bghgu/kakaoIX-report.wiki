# Products

## 상품 목록 조회

| 메소드 | 경로                                                | 짧은 설명      |
| ------ | --------------------------------------------------- | -------------- |
| GET    | /api/products?offset={offset}&limit={limit}&sort={sort}&order={order} | 상품 목록 조회 |

### QueryString 설명

| 파라미터 | 설명                            | 예시            | 값 범위                 |
| -------- | ------------------------------- | --------------- | ----------------------- |
| offset   | 시작 번호(기본값 = 0)           | offset=0        | 0이상 정수              |
| limit    | 가져올 데이터 갯수(기본값 = 10) | limit=10        | 1이상 정수              |
| sort     | 정렬 기준(기본값 = productIdx)  | sort=productIdx | productIdx, price, name |
| order    | 정렬 방법(기본값 = desc)        | order=desc      | asc, desc               |

### 응답 바디

#### 상품 목록 조회 성공

```json
{
    "statusCode": 200,
    "responseMessage": "Success Find Product List",
    "responseData": {
        "content": [
            {
                "productIdx": 10,
                "name": "프루티 캔텀블러-어피치",
                "price": 15000,
                "intro": "과즙미가 팡!팡! 프렌즈가 새콤달콤한 과일과 함께 찾아왔어요.</br>시원한 탄산 음료를 마시는 듯, 스테인리스 재질의 시원한 빨대 텀블러입니다.</br>무더운 여름 짐 같은 큰 텀블러 대신 한 손에 쏙 들고 다니기 좋아요!</br></br>-용량: 350ml",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%ED%94%84%EB%A3%A8%ED%8B%B0+%EC%BA%94%ED%85%80%EB%B8%94%EB%9F%AC-%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            },
            {
                "productIdx": 9,
                "name": "프렌즈랜드 카드지갑-어피치",
                "price": 15000,
                "intro": "한 손에 딱 들어오는 크기의 카드지갑입니다.</br>목걸이형이 부담스러웠던 분들을 위해 만들었어요.</br>얇아서 휴대하기 편리하죠! 꼭 필요한 카드만 쏙쏙 넣어서 다니세요.</br>키링이 달려있어 잃어버릴 염려도 없어요!",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%ED%94%84%EB%A0%8C%EC%A6%88%EB%9E%9C%EB%93%9C%EC%B9%B4%EB%93%9C%EC%A7%80%EA%B0%91-%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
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
        "totalPages": 5,
        "totalElements": 10,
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
| GET    | /api/products/{productIdx} | 상품 정보 조회 |

### 응답 바디

#### 상품 정보 조회 성공

```json
{
    "statusCode": 200,
    "responseMessage": "Success Find Product",
    "responseData": {
        "productIdx": 1,
        "name": "공부노트 어피치",
        "price": 3000,
        "intro": "공부노트는 유선이라 필기하기에 적당합니다.</br>프렌즈와 함께 열공하세요!</br></br>-매수: 60매</br>-크기: 약 18.8*25.6*0.5cm",
        "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EA%B3%B5%EB%B6%80%EB%85%B8%ED%8A%B8_%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
    }
}
```
#### 상품 정보 조회 실패

```json
{
    "statusCode": 404,
    "responseMessage": "Not Find Product",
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