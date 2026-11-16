# 배달한끼 API 명세서

## 공통 규약

- 기본 경로: /api
- 요청·응답 본문: application/json, UTF-8
- 인증: Spring Security 세션 쿠키(JSESSIONID) 방식 가정함. 로그인 이후 쿠키를 함께 전송함.
- 상태 변경 요청은 CSRF 토큰 검증 적용함. 토큰은 초기 HTML의 메타 태그로 제공하고 X-CSRF-TOKEN 헤더로 전달함. 로그인·로그아웃 후 갱신된 토큰 사용함.
- 회원가입·로그인 외 API는 인증 필요함. CUSTOMER와 OWNER 권한은 서버에서 검증함.
- 사장님 API는 현재 운영 음식점 1곳의 주문만 대상으로 함. 음식점 ID는 서버 설정으로 결정함.
- 경로 ID는 양의 정수임. 필수 문자열은 공백만 입력할 수 없음. 명세에 없는 요청 필드는 허용하지 않음.
- 금액은 원화 정수임. 상태는 PENDING / COOKING / DELIVERING / COMPLETED / CANCELED임.
- 성공 응답은 아래 명세의 본문을 직접 반환함. 204 응답은 본문 없음.
- 미인증은 401 UNAUTHENTICATED, 역할 불일치·CSRF 검증 실패는 403 FORBIDDEN임.
- 고객의 타인 주문 접근은 404 ORDER_NOT_FOUND로 응답함.

### 공통 오류 형식

```json
{
  "code": "INVALID_REQUEST",
  "message": "입력 내용을 확인해 주세요.",
  "fieldErrors": [
    {"field": "contactPhone", "message": "연락처 형식을 확인해 주세요."}
  ]
}
```

fieldErrors는 입력 검증 오류에만 포함함. 잘못된 JSON·타입·필수값·경로·쿼리 값은 400 INVALID_REQUEST임. 오류 안내는 존댓말 사용함.

### 응답 필드 타입

- orderId·restaurantId·menuId: 양의 정수(Long)
- price·unitPrice·itemAmount·itemsAmount·deliveryFee·totalAmount: 0 이상 정수(Integer), 원 단위
- quantity: 1 이상 정수(Integer), pendingCount: 0 이상 정수(Integer)
- role·status·paymentMethod: 문자열 코드
- name·restaurantName·menuName·deliveryAddress·addressDetail·contactPhone: 문자열
- menus·orders·items: 배열

성공 응답의 필드는 모두 필수이며 null을 반환하지 않음. 배열은 비어 있을 수 있으나 주문 상세의 items는 1개 이상임.

### 화면 연결

| 화면 | API |
| --- | --- |
| 로그인·역할 분기 | 02 로그인, 04 로그인 회원 조회 |
| C01 메뉴 | 05 음식점 조회, 06 메뉴 목록 |
| C02 장바구니 | 06 결과로 메뉴별 가격 × 수량 및 배달비 합산 |
| C03 주문 확정 | 07 주문 생성 |
| C04~C09 주문·상태·취소 | 08 내 주문 목록, 09 상세, 10 취소 |
| O01 가게 주문 목록 | 11 가게 주문 목록 |
| O02~O06 상세·상태 변경 | 12 상세, 13 접수, 14 배달 시작, 15 배달 완료 |

장바구니 수량 변경·삭제·빈 상태·취소 확인 팝업은 화면에서 처리함. 상태 새로고침은 상세 조회 사용함. 안내 문구·상태별 버튼 표시는 화면에서 상태 코드로 결정함.

## API 목록

| 번호 | API | 메서드 | 경로 |
| --- | --- | --- | --- |
| 01 | [회원가입](#01-회원가입) | POST | `/api/members` |
| 02 | [로그인](#02-로그인) | POST | `/api/auth/login` |
| 03 | [로그아웃](#03-로그아웃) | POST | `/api/auth/logout` |
| 04 | [로그인 회원 조회](#04-로그인-회원-조회) | GET | `/api/members/me` |
| 05 | [음식점 정보 조회](#05-음식점-정보-조회) | GET | `/api/restaurants/{restaurantId}` |
| 06 | [음식점 메뉴 목록 조회](#06-음식점-메뉴-목록-조회) | GET | `/api/restaurants/{restaurantId}/menus` |
| 07 | [주문 생성](#07-주문-생성) | POST | `/api/orders` |
| 08 | [내 주문 목록 조회](#08-내-주문-목록-조회) | GET | `/api/orders` |
| 09 | [내 주문 상세·현재 상태 조회](#09-내-주문-상세현재-상태-조회) | GET | `/api/orders/{orderId}` |
| 10 | [접수 전 주문 취소](#10-접수-전-주문-취소) | PATCH | `/api/orders/{orderId}/cancel` |
| 11 | [가게 주문 목록 조회](#11-가게-주문-목록-조회) | GET | `/api/owner/orders` |
| 12 | [가게 주문 상세 조회](#12-가게-주문-상세-조회) | GET | `/api/owner/orders/{orderId}` |
| 13 | [주문 접수](#13-주문-접수) | PATCH | `/api/owner/orders/{orderId}/accept` |
| 14 | [배달 시작](#14-배달-시작) | PATCH | `/api/owner/orders/{orderId}/dispatch` |
| 15 | [배달 완료](#15-배달-완료) | PATCH | `/api/owner/orders/{orderId}/complete` |

## 01. 회원가입

**POST /api/members**

권한: 비로그인

### 요청

```json
{
  "loginId": "customer01",
  "password": "example-password",
  "name": "홍길동"
}
```

loginId: 영문·숫자 4~50자, 대소문자 구분함. password: 8~72 UTF-8 바이트. name: 1~100자.

role은 서버에서 CUSTOMER로 지정함. 가입 후 로그인 필요함. 비밀번호 해시·회원 엔티티는 반환하지 않음.

### 응답

HTTP 201

본문 없음.

### 오류

409 LOGIN_ID_DUPLICATED — 이미 사용 중인 아이디임.

## 02. 로그인

**POST /api/auth/login**

권한: 비로그인

### 요청

```json
{
  "loginId": "customer01",
  "password": "example-password"
}
```

성공 시 Set-Cookie로 세션 발급함. CUSTOMER는 메뉴 화면, OWNER는 사장님 주문 목록으로 이동함.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

### 오류

401 INVALID_CREDENTIALS — 아이디 또는 비밀번호가 올바르지 않음.

## 03. 로그아웃

**POST /api/auth/logout**

권한: CUSTOMER / OWNER

### 요청

본문 없음.

세션 무효화 및 세션 쿠키 만료 처리함.

### 응답

HTTP 204

본문 없음.

### 오류

공통 오류 규약 적용함.

## 04. 로그인 회원 조회

**GET /api/members/me**

권한: CUSTOMER / OWNER

### 요청

본문·쿼리 없음.

화면 재진입 시 로그인 유지 여부와 역할 분기에 사용함. 역할 값은 CUSTOMER 또는 OWNER임.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

### 오류

공통 오류 규약 적용함.

## 05. 음식점 정보 조회

**GET /api/restaurants/{restaurantId}**

권한: CUSTOMER / OWNER

### 요청

경로: restaurantId — 음식점 ID. 본문·쿼리 없음.



### 응답

HTTP 200

```json
{
  "restaurantId": 1,
  "name": "한끼식당",
  "deliveryFee": 3000,
  "paymentMethod": "PAY_ON_DELIVERY"
}
```

### 오류

404 RESTAURANT_NOT_FOUND — 음식점 없음.

## 06. 음식점 메뉴 목록 조회

**GET /api/restaurants/{restaurantId}/menus**

권한: CUSTOMER / OWNER

### 요청

경로: restaurantId — 음식점 ID. 본문·쿼리 없음.

활성 메뉴만 반환함. 메뉴가 없으면 menus는 빈 배열임. 장바구니는 이 가격으로 예상 금액 계산함.

### 응답

HTTP 200

```json
{
  "menus": [
    {
      "menuId": 1,
      "name": "제육덮밥",
      "price": 9000
    },
    {
      "menuId": 2,
      "name": "김치찌개",
      "price": 8000
    }
  ]
}
```

### 오류

404 RESTAURANT_NOT_FOUND — 음식점 없음.

## 07. 주문 생성

**POST /api/orders**

권한: CUSTOMER

### 요청

```json
{
  "restaurantId": 1,
  "items": [
    {
      "menuId": 1,
      "quantity": 2
    },
    {
      "menuId": 2,
      "quantity": 1
    }
  ],
  "deliveryAddress": "서울시 마포구 한끼로 12",
  "addressDetail": "101동 202호",
  "contactPhone": "010-1234-5678"
}
```

restaurantId: 음식점 ID. items: 1개 이상, menuId 중복 불가. quantity: 양의 정수.

deliveryAddress·addressDetail: 각각 1~255자. contactPhone: 하이픈 선택 입력 가능한 국내 휴대전화 번호(010 및 숫자 8자리), 저장·응답은 010-1234-5678 형식으로 정규화함.

customerId는 인증 회원으로 지정함. 메뉴 소속·활성 여부 확인 후 서버에서 단가·배달비·총액 계산함. 계산 결과는 INT 범위 내여야 함. 주문과 항목을 함께 저장하고 메뉴명·단가·배달 정보를 주문 당시 값으로 보존함. 결제 방식은 PAY_ON_DELIVERY로 지정함. 성공 후 09 상세 조회로 이동함.

### 응답

HTTP 201

```json
{
  "orderId": 1001,
  "status": "PENDING"
}
```

### 오류

404 RESTAURANT_NOT_FOUND / MENU_NOT_FOUND — 음식점 또는 메뉴 없음.

409 MENU_UNAVAILABLE — 비활성 메뉴임.

400 INVALID_REQUEST — 메뉴 소속 불일치·중복 메뉴·수량·주소·연락처·금액 범위 오류.

## 08. 내 주문 목록 조회

**GET /api/orders**

권한: CUSTOMER

### 요청

본문·쿼리 없음.

인증 회원의 주문만 orderId 내림차순으로 반환함. 주문이 없으면 orders는 빈 배열임. 각 항목 선택 시 09 상세 조회함.

### 응답

HTTP 200

```json
{
  "orders": [
    {
      "orderId": 1001,
      "restaurantName": "한끼식당",
      "status": "PENDING",
      "items": [
        {
          "menuName": "제육덮밥",
          "quantity": 2
        },
        {
          "menuName": "김치찌개",
          "quantity": 1
        }
      ],
      "totalAmount": 29000
    }
  ]
}
```

### 오류

공통 오류 규약 적용함.

## 09. 내 주문 상세·현재 상태 조회

**GET /api/orders/{orderId}**

권한: CUSTOMER

### 요청

경로: orderId — 본인 주문 ID. 본문·쿼리 없음.

저장된 주문 당시 메뉴·금액·배달 정보와 현재 상태를 반환함. 취소·완료 상태도 같은 형식임. itemAmount는 unitPrice × quantity임. status가 PENDING일 때만 취소 버튼 활성화함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "restaurantName": "한끼식당",
  "status": "PENDING",
  "items": [
    {
      "menuName": "제육덮밥",
      "unitPrice": 9000,
      "quantity": 2,
      "itemAmount": 18000
    },
    {
      "menuName": "김치찌개",
      "unitPrice": 8000,
      "quantity": 1,
      "itemAmount": 8000
    }
  ],
  "itemsAmount": 26000,
  "deliveryFee": 3000,
  "totalAmount": 29000,
  "paymentMethod": "PAY_ON_DELIVERY",
  "deliveryAddress": "서울시 마포구 한끼로 12",
  "addressDetail": "101동 202호",
  "contactPhone": "010-1234-5678"
}
```

### 오류

404 ORDER_NOT_FOUND — 주문 없음 또는 본인 주문이 아님.

## 10. 접수 전 주문 취소

**PATCH /api/orders/{orderId}/cancel**

권한: CUSTOMER

### 요청

경로: orderId — 본인 주문 ID. 본문·쿼리 없음.

본인 주문이며 현재 상태가 PENDING일 때만 취소함. 성공 후 상태 표시 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "CANCELED"
}
```

### 오류

404 ORDER_NOT_FOUND — 주문 없음 또는 본인 주문이 아님.

409 ORDER_NOT_CANCELABLE — 취소 가능한 상태가 아님. “이미 접수되어 취소할 수 없어요” 등 안내 후 09 상세 재조회함.

## 11. 가게 주문 목록 조회

**GET /api/owner/orders**

권한: OWNER

### 요청

본문·쿼리 없음.

운영 음식점의 전체 상태 주문을 orderId 내림차순으로 반환함. 취소·완료 주문도 포함함. pendingCount는 PENDING 주문 수임. 주문이 없으면 orders는 빈 배열, pendingCount는 0임. 목록 새로고침에 사용함.

### 응답

HTTP 200

```json
{
  "restaurantName": "한끼식당",
  "pendingCount": 1,
  "orders": [
    {
      "orderId": 1001,
      "restaurantName": "한끼식당",
      "status": "PENDING",
      "items": [
        {
          "menuName": "제육덮밥",
          "quantity": 2
        },
        {
          "menuName": "김치찌개",
          "quantity": 1
        }
      ],
      "totalAmount": 29000,
      "paymentMethod": "PAY_ON_DELIVERY",
      "deliveryAddress": "서울시 마포구 한끼로 12",
      "addressDetail": "101동 202호",
      "contactPhone": "010-1234-5678"
    }
  ]
}
```

### 오류

공통 오류 규약 적용함.

## 12. 가게 주문 상세 조회

**GET /api/owner/orders/{orderId}**

권한: OWNER

### 요청

경로: orderId — 운영 음식점 주문 ID. 본문·쿼리 없음.

메뉴별 단가·수량·금액, 메뉴 합계·배달비·총액, 결제 방식, 배달 주소·상세 주소·연락처를 반환함. status로 접수·배달 시작·배달 완료 버튼 표시 결정함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "restaurantName": "한끼식당",
  "status": "PENDING",
  "items": [
    {
      "menuName": "제육덮밥",
      "unitPrice": 9000,
      "quantity": 2,
      "itemAmount": 18000
    },
    {
      "menuName": "김치찌개",
      "unitPrice": 8000,
      "quantity": 1,
      "itemAmount": 8000
    }
  ],
  "itemsAmount": 26000,
  "deliveryFee": 3000,
  "totalAmount": 29000,
  "paymentMethod": "PAY_ON_DELIVERY",
  "deliveryAddress": "서울시 마포구 한끼로 12",
  "addressDetail": "101동 202호",
  "contactPhone": "010-1234-5678"
}
```

### 오류

404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

## 13. 주문 접수

**PATCH /api/owner/orders/{orderId}/accept**

권한: OWNER

### 요청

경로: orderId — 운영 음식점 주문 ID. 본문·쿼리 없음.

현재 상태가 PENDING인 주문만 COOKING로 변경함. 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "COOKING"
}
```

### 오류

404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임. “현재 주문 상태에서는 처리할 수 없어요” 안내 후 12 상세 재조회함.

## 14. 배달 시작

**PATCH /api/owner/orders/{orderId}/dispatch**

권한: OWNER

### 요청

경로: orderId — 운영 음식점 주문 ID. 본문·쿼리 없음.

현재 상태가 COOKING인 주문만 DELIVERING로 변경함. 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "DELIVERING"
}
```

### 오류

404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임. “현재 주문 상태에서는 처리할 수 없어요” 안내 후 12 상세 재조회함.

## 15. 배달 완료

**PATCH /api/owner/orders/{orderId}/complete**

권한: OWNER

### 요청

경로: orderId — 운영 음식점 주문 ID. 본문·쿼리 없음.

현재 상태가 DELIVERING인 주문만 COMPLETED로 변경함. 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "COMPLETED"
}
```

### 오류

404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임. “현재 주문 상태에서는 처리할 수 없어요” 안내 후 12 상세 재조회함.
