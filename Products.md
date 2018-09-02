# Products

## 상품 목록 조회

| 메소드 | 경로                                                | 짧은 설명      |
| ------ | --------------------------------------------------- | -------------- |
| GET    | /products?offset={offset}&limit={limit}&sort={sort} | 상품 목록 조회 |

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
            },
            {
                "productIdx": 8,
                "name": "프렌즈랜드 봉제팔찌-어피치",
                "price": 5500,
                "intro": "프렌즈 랜드의 ‘소확행’ 봉제 팔찌를 소개합니다.</br>도저히 감출 수 없는 매력쟁이 프렌즈와 함께 놀이동산의 기분을 만끽해보세요.</br>컬러풀한 디자인의 팔찌가 시선을 집중시켜 줄 거예요.</br>소소하지만 확실한 프렌즈랜드의 행복!</br>아이들에게도 인기 만점이랍니다.</br></br>-권장사용연령: 3세 이상",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%ED%94%84%EB%A0%8C%EC%A6%88%EB%9E%9C%EB%93%9C+%EB%B4%89%EC%A0%9C%ED%8C%94%EC%B0%8C_%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            },
            {
                "productIdx": 7,
                "name": "프렌즈랜드 미니인형-어피치",
                "price": 12000,
                "intro": "놀이공원 갈 때 이만큼 멋 안내는 프렌즈 있어요? </br>프렌즈랜드로 떠나는 오늘,</br>우리의 프렌즈들은 과즙미 팡팡! 풍기며 각자의 큐트 포인트로 무장했답니다.</br>한 손에 들어오는 귀요미 프렌즈들의</br>통통한 자태가 어쩐지 더욱 매력적이지 않나요? ",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%ED%94%84%EB%A0%8C%EC%A6%88%EB%9E%9C%EB%93%9C+%EB%AF%B8%EB%8B%88%EC%9D%B8%ED%98%95_%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            },
            {
                "productIdx": 6,
                "name": "프렌즈랜드 뚜껑머그-어피치",
                "price": 14000,
                "intro": "바쁜 일상은 잠시 멈추고 프렌즈와 함께 차 한 잔의 여유를 즐겨보는 건 어떨까요?</br>여러분의 티타임을 즐겁게 해줄 이 뚜껑 머그는 따뜻한 티나 차가운 음료에 모두 적격이예요.</br>뚜껑에는 간식을 담아 먹을 수도 있답니다.</br>아마 집콕, 방콕을 즐기는 프렌즈에게 최고의 선물 아이템이 되어 줄 거예요!",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%ED%94%84%EB%A0%8C%EC%A6%88%EB%9E%9C%EB%93%9C+%EB%9A%9C%EA%B2%85%EB%A8%B8%EA%B7%B8_%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            },
            {
                "productIdx": 5,
                "name": "케이블바이트-어피치",
                "price": 9000,
                "intro": "귀여워서 숨 막히는 옆태! 소중한 케이블을 위해 준비했어요~</br>아이폰 라이트닝 케이블 전용 케이블 바이트입니다.</br>분리된 구멍에 케이블을 넣으면 안전하게 케이블을 보호할 수 있어요.</br></br>※ 아이폰 케이블만 호환됩니다.</br></br>-사이즈: 38*25*23mm / 28g",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EC%BC%80%EC%9D%B4%EB%B8%94%EB%B0%94%EC%9D%B4%ED%8A%B8-%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            },
            {
                "productIdx": 4,
                "name": "카카오프렌즈-계란쿠키",
                "price": 1500,
                "intro": "귀여운 어피치 쿠키 시리즈가 출시되었어요!</br>치즈, 계란, 초코 원하는 맛으로 골라 드세요~</br>친구, 동료들과 달콤한 휴식시간!",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EC%B9%B4%EC%B9%B4%EC%98%A4%ED%94%84%EB%A0%8C%EC%A6%88_%EA%B3%84%EB%9E%80%EC%BF%A0%ED%82%A4.jpg"
            },
            {
                "productIdx": 3,
                "name": "봉제볼펜-어피치",
                "price": 7000,
                "intro": "동글동글 커다란 머리가 귀여운 프렌즈 랜드 봉제볼펜입니다.</br>눈에 띄는 귀여움, 보기만 해도 기분이 좋아져요~</br></br>-펜 길이: 약 18cm</br></br>※ 안내사항: 볼펜 심은 리필이 불가합니다.",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EB%B4%89%EC%A0%9C%EB%B3%BC%ED%8E%9C-%EC%96%B4%EC%B9%98%EC%A7%80.jpg"
            },
            {
                "productIdx": 2,
                "name": "무선키보드-어피치",
                "price": 24900,
                "intro": "책상 위에 지저분한 코드는 이제 그만! 사랑스러운 색감과 귀여운 디자인, 키보드 위에서도 사랑스러운 카카오프렌즈를 만나보세요.</br>깜찍하고 컴팩트한 사이즈로 책상이 넒어지고 환해지는 마법을 경험하세요.</br>안정적이고 깔끔함 무선 키보드, 컴퓨터에 USB 나노 수신기만 꽂으면 끝</br></br></br>◇ 약 10m의 무선 범위를 지원하며 안정적인 2.4GHz 대역의 무선 연결로 끊김이나 지연 없이 즐겁게 사용하세요.</br>◇ AAA 배터리 2개로 최대 36개월간 사용이 가능합니다.</br>◇ 액체 유입 대비 설계를 하여 생활 방수가 가능합니다.</br>◇ 키보드 높이 조절이 가능합니다.</br></br></br></br>-시스템 요구사항</br>Window Vista, Window XP, Window 7, Window 8, Window 10</br>연결 가능한 USB포트</br></br>-구성품: 무선 키보드, USB 나노수신기, AAA 배터리 2개, 사용 설명서",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EB%AC%B4%EC%84%A0%ED%82%A4%EB%B3%B4%EB%93%9C-%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            },
            {
                "productIdx": 1,
                "name": "공부노트 어피치",
                "price": 3000,
                "intro": "공부노트는 유선이라 필기하기에 적당합니다.</br>프렌즈와 함께 열공하세요!</br></br>-매수: 60매</br>-크기: 약 18.8*25.6*0.5cm",
                "image": "https://s3.ap-northeast-2.amazonaws.com/kakaoix-report/%EA%B3%B5%EB%B6%80%EB%85%B8%ED%8A%B8_%EC%96%B4%ED%94%BC%EC%B9%98.jpg"
            }
        ],
        "pageable": {
            "offset": 0,
            "sort": {
                "sorted": true,
                "unsorted": false
            },
            "pageNumber": 0,
            "pageSize": 10,
            "unpaged": false,
            "paged": true
        },
        "last": true,
        "totalPages": 1,
        "totalElements": 10,
        "number": 0,
        "size": 10,
        "sort": {
            "sorted": true,
            "unsorted": false
        },
        "numberOfElements": 10,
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
| GET    | /products?offset={offset}&limit={limit}&sort={sort} | 상품 목록 조회 |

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