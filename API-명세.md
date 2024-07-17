# 회원가입 생략..

# 메인
### 경기 전체 조회

### 검색

### 팀 리스트(select)
- url : /teams
- method : GET
- success_res
```java
{
    "code": 0,
    "message": null,
    "body": {
        "teams": [
            {
                "code": "HT",
                "name": "KIA 타이거즈",
                "stadiumCode": "KJ"
            },
            {
                "code": "KT",
                "name": "KT wiz",
                "stadiumCode": "SU"
            }
        ]
    }
}
```


### 특정 구단 
- url : /teams
- method : GET
- success_res
```java
```


### 특정 구단 홈 경기장의 좌석별 요금
- url : /stadium/{stadiumId}/seats-price
- method : GET
- success_res
```java
{
    "code": 0,
    "message": null,
    "body": {
        "seats": [
            {
                "id": 1201,
                "level": "NORMAL",
                "price": 9000
            },
            {
                "id": 1495,
                "level": "EXCITING",
                "price": 19000
            }
        ]
    }
}
```


### 특정 구단 홈 경기장의 좌석 목록
- url : /stadium/{stadiumId}/seats-location
- method : GET
- success_res
```java
{
    "code": 0,
    "message": null,
    "body": {
        "seats": [
            {
                "id": 1201,
                "seatX": 10.0,
                "seatY": 0.0,
                "seatZ": 0.0,
                "level": "NORMAL"
            },
            {
                "id": 1202,
                "seatX": 9.980267284282716,
                "seatY": 0.6279051952931337,
                "seatZ": 0.0,
                "level": "VIP"
            }
        ]
    }
}
```


### 좌석 선택
- 경기 정보
- url : /teams
- method : GET
- success_res
```java
```


### 좌석정보(등급별)
- url : /teams
- method : GET
- success_res
```java
```


### 좌석정보(블록별)
- url : /teams
- method : GET
- success_res
```java
```


- 좌석정보(예약가능한 좌석 위치)

- 예약

# 권종/매수 선택
- 인증 동의

- 티켓 종류 리스트

# 배송선택 및 예매
- 주문자 정보

- 예매자 확인 약관

- 선택한 좌석 정보

- 취소에 따른 약관

# 결제
- 티켓 생성

- 주문 생성

# 예매 확인 및 취소
- 예매 내역

- 상세

- 취소 내역

- 주문 췻속

- 티켓 삭제

