# API 명세서

회원가입 신규 API는 [회원가입·로그인 설계](회원가입-로그인-설계)의 구현 전 연결안을 참고한다. 아래 로그인·회원 조회 명세는 현재 구현 기준이며, 회원가입은 아직 구현되지 않았다.

## 공통 규약

- 기본 경로: /api
- 요청·응답 본문: application/json, UTF-8
- 고객·사장님 계정은 사전 등록함.
- 인증: Spring Security 세션 쿠키(JSESSIONID) 방식 가정함. 로그인 이후 쿠키를 함께 전송함.
- 로그인 외 API는 인증 필요함. CUSTOMER와 OWNER 권한은 서버에서 검증함.
- 사장님 API는 인증 회원 ID로 restaurant.owner_id를 조회하여 해당 음식점의 주문만 대상으로 함. 현재 계정당 음식점 한 곳으로 연결하며 app.restaurant-id 설정은 사용하지 않음.
- 사장님 요청의 본문·쿼리에서 ownerId나 restaurantId를 받지 않음. OWNER 역할과 음식점 소유 관계를 서버에서 검증함.
- 경로 ID는 양의 정수임. 필수 문자열은 공백만 입력할 수 없음. 명세에 없는 요청 필드는 허용하지 않음.
- 금액은 원화 정수임. 상태는 PENDING / COOKING / DELIVERING / COMPLETED / CANCELED임.
- 성공 응답은 아래 명세의 본문을 직접 반환함.
- 미인증은 401 UNAUTHENTICATED, 역할 불일치는 403 FORBIDDEN임.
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
- quantity: 1 이상 정수(Integer), pendingCount: 0 이상 정수(Long)
- role·status·paymentMethod: 문자열 코드
- name·restaurantName·menuName·deliveryAddress·addressDetail·contactPhone: 문자열
- menus·orders·items: 배열

성공 응답의 필드는 모두 필수이며 null을 반환하지 않음. 배열은 비어 있을 수 있으나 주문 상세의 items는 1개 이상임.

### 화면 연결

| 화면 | API |
| --- | --- |
| 로그인·역할 분기 | 01 로그인, 02 로그인 회원 조회 |
| C01 메뉴 | 03 음식점 조회, 04 메뉴 목록 |
| C02 장바구니 | 04 결과로 메뉴별 가격 × 수량 및 배달비 합산 |
| C03 주문 확정 | 05 주문 생성 |
| C10 내 주문 목록·C10E 빈 목록 | 06 내 주문 목록 |
| C04~C09 주문·상태·취소 | 07 상세, 08 취소 |
| O01 가게 주문 목록 | 09 가게 주문 목록 |
| O02~O06 상세·상태 변경 | 10 상세, 11 접수, 12 배달 시작, 13 배달 완료 |

장바구니 수량 변경·삭제·빈 상태·취소 확인 팝업은 화면에서 처리함. 상태 새로고침은 상세 조회 사용함. 안내 문구·상태별 버튼 표시는 화면에서 상태 코드로 결정함.

## API 목록

| 번호 | API | 메서드 | 경로 |
| --- | --- | --- | --- |
| 01 | [로그인](#01-로그인) | POST | `/api/auth/login` |
| 02 | [로그인 회원 조회](#02-로그인-회원-조회) | GET | `/api/members/me` |
| 03 | [음식점 정보 조회](#03-음식점-정보-조회) | GET | `/api/restaurants/{restaurantId}` |
| 04 | [음식점 메뉴 목록 조회](#04-음식점-메뉴-목록-조회) | GET | `/api/restaurants/{restaurantId}/menus` |
| 05 | [주문 생성](#05-주문-생성) | POST | `/api/orders` |
| 06 | [내 주문 목록 조회](#06-내-주문-목록-조회) | GET | `/api/orders` |
| 07 | [내 주문 상세·현재 상태 조회](#07-내-주문-상세현재-상태-조회) | GET | `/api/orders/{orderId}` |
| 08 | [접수 전 주문 취소](#08-접수-전-주문-취소) | PATCH | `/api/orders/{orderId}/cancel` |
| 09 | [가게 주문 목록 조회](#09-가게-주문-목록-조회) | GET | `/api/owner/orders` |
| 10 | [가게 주문 상세 조회](#10-가게-주문-상세-조회) | GET | `/api/owner/orders/{orderId}` |
| 11 | [주문 접수](#11-주문-접수) | PATCH | `/api/owner/orders/{orderId}/accept` |
| 12 | [배달 시작](#12-배달-시작) | PATCH | `/api/owner/orders/{orderId}/dispatch` |
| 13 | [배달 완료](#13-배달-완료) | PATCH | `/api/owner/orders/{orderId}/complete` |

## 01. 로그인

**POST /api/auth/login**

권한: 비로그인

### 요청

```json
{
  "loginId": "customer01",
  "password": "example-password"
}
```

- 성공 시 Set-Cookie로 세션 발급함.
- CUSTOMER는 메뉴 화면, OWNER는 사장님 주문 목록으로 이동함.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

### 오류

- 401 INVALID_CREDENTIALS — 아이디 또는 비밀번호가 올바르지 않음.

## 02. 로그인 회원 조회

**GET /api/members/me**

권한: CUSTOMER / OWNER

### 요청

- 본문·쿼리 없음.

- 화면 재진입 시 로그인 유지 여부와 역할 분기에 사용함.
- 역할 값은 CUSTOMER 또는 OWNER임.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

### 오류

- 공통 오류 규약 적용함.

## 03. 음식점 정보 조회

**GET /api/restaurants/{restaurantId}**

권한: CUSTOMER / OWNER

### 요청

- 경로: restaurantId — 음식점 ID.
- 본문·쿼리 없음.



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

- 404 RESTAURANT_NOT_FOUND — 음식점 없음.

## 04. 음식점 메뉴 목록 조회

**GET /api/restaurants/{restaurantId}/menus**

권한: CUSTOMER / OWNER

### 요청

- 경로: restaurantId — 음식점 ID.
- 본문·쿼리 없음.

- 활성 메뉴만 반환함.
- 메뉴가 없으면 menus는 빈 배열임.
- 장바구니는 이 가격으로 예상 금액 계산함.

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

- 404 RESTAURANT_NOT_FOUND — 음식점 없음.

## 05. 주문 생성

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

- restaurantId: 주문 대상 음식점 ID. 존재하는 음식점을 조회하며 특정 ID로 제한하지 않음.
- items: 1개 이상.
- menuId: items 내 중복 불가.
- quantity: 양의 정수.

- deliveryAddress: 1~255자.
- addressDetail: 1~255자.
- contactPhone: 국내 휴대전화 번호(010 및 숫자 8자리).
- contactPhone: 하이픈 선택 입력 가능.
- contactPhone: 저장·응답은 010-1234-5678 형식으로 정규화함.

- customerId는 인증 회원으로 지정함.
- 모든 메뉴가 요청한 restaurantId에 속하는지와 활성 여부를 확인한 후 서버에서 단가·배달비·총액 계산함.
- 계산 결과는 INT 범위 내여야 함.
- 주문과 항목을 함께 저장하고 메뉴명·단가·배달 정보를 주문 당시 값으로 보존함.
- 결제 방식은 PAY_ON_DELIVERY로 지정함.
- 성공 후 07 상세 조회로 이동함.

### 응답

HTTP 201

```json
{
  "orderId": 1001,
  "status": "PENDING"
}
```

### 오류

- 404 RESTAURANT_NOT_FOUND / MENU_NOT_FOUND — 음식점 또는 메뉴 없음.

- 409 MENU_UNAVAILABLE — 비활성 메뉴임.

- 400 INVALID_REQUEST — 메뉴 소속 불일치·중복 메뉴·수량·주소·연락처·금액 범위 오류.

## 06. 내 주문 목록 조회

**GET /api/orders**

권한: CUSTOMER

### 요청

- 본문·쿼리 없음.

- 인증 회원의 주문만 orderId 내림차순으로 반환함.
- 주문이 없으면 orders는 빈 배열임.
- C01의 내 주문에서 C10 목록으로 이동함.
- 각 항목 선택 시 07 상세를 조회하고 현재 상태에 해당하는 C04~C09 화면으로 이동함.
- 주문이 없으면 C10E 빈 목록 안내와 메뉴 보기 버튼을 표시함.
- 목록 새로고침 시 이 API를 재조회함.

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

- 공통 오류 규약 적용함.

## 07. 내 주문 상세·현재 상태 조회

**GET /api/orders/{orderId}**

권한: CUSTOMER

### 요청

- 경로: orderId — 본인 주문 ID.
- 본문·쿼리 없음.

- 저장된 주문 당시 메뉴·금액·배달 정보와 현재 상태를 반환함.
- 취소·완료 상태도 같은 형식임.
- itemAmount는 unitPrice × quantity임.
- status가 PENDING일 때만 취소 버튼 활성화함.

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

- 404 ORDER_NOT_FOUND — 주문 없음 또는 본인 주문이 아님.

## 08. 접수 전 주문 취소

**PATCH /api/orders/{orderId}/cancel**

권한: CUSTOMER

### 요청

- 경로: orderId — 본인 주문 ID.
- 본문·쿼리 없음.

- 본인 주문만 취소 가능함.
- 현재 상태가 PENDING일 때만 취소 가능함.
- 성공 후 상태 표시 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "CANCELED"
}
```

### 오류

- 404 ORDER_NOT_FOUND — 주문 없음 또는 본인 주문이 아님.

- 409 ORDER_NOT_CANCELABLE — 취소 가능한 상태가 아님.
- “이미 접수되어 취소할 수 없어요” 등 안내 후 07 상세 재조회함.

## 09. 가게 주문 목록 조회

**GET /api/owner/orders**

권한: OWNER

### 요청

- 본문·쿼리 없음.

- 인증된 사장님에게 연결된 음식점의 전체 상태 주문을 orderId 내림차순으로 반환함.
- 취소·완료 주문도 포함함.
- pendingCount는 PENDING 주문 수임.
- 주문이 없으면 orders는 빈 배열, pendingCount는 0임.
- 목록 새로고침에 사용함.
- restaurantName은 화면 상단 표시용으로 최상위에 한 번만 반환하며 orders 항목에는 포함하지 않음.

### 응답

HTTP 200

```json
{
  "restaurantName": "한끼식당",
  "pendingCount": 1,
  "orders": [
    {
      "orderId": 1001,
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

- 404 RESTAURANT_NOT_FOUND — 인증된 사장님에게 연결된 음식점 없음. 기존 음식점의 owner_id 미설정도 포함함.

- 공통 오류 규약 적용함.

## 10. 가게 주문 상세 조회

**GET /api/owner/orders/{orderId}**

권한: OWNER

### 요청

- 경로: orderId — 인증된 사장님에게 연결된 음식점의 주문 ID.
- 본문·쿼리 없음.

- 메뉴별 단가·수량·금액, 메뉴 합계·배달비·총액, 결제 방식, 배달 주소·상세 주소·연락처를 반환함.
- status로 접수·배달 시작·배달 완료 버튼 표시 결정함.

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

- 404 RESTAURANT_NOT_FOUND — 인증된 사장님에게 연결된 음식점 없음. 기존 음식점의 owner_id 미설정도 포함함.

- 404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

## 11. 주문 접수

**PATCH /api/owner/orders/{orderId}/accept**

권한: OWNER

### 요청

- 경로: orderId — 인증된 사장님에게 연결된 음식점의 주문 ID.
- 본문·쿼리 없음.

- 현재 상태가 PENDING인 주문만 COOKING로 변경함.
- 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "COOKING"
}
```

### 오류

- 404 RESTAURANT_NOT_FOUND — 인증된 사장님에게 연결된 음식점 없음. 기존 음식점의 owner_id 미설정도 포함함.

- 404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

- 409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임.
- “현재 주문 상태에서는 처리할 수 없어요” 안내 후 10 상세 재조회함.

## 12. 배달 시작

**PATCH /api/owner/orders/{orderId}/dispatch**

권한: OWNER

### 요청

- 경로: orderId — 인증된 사장님에게 연결된 음식점의 주문 ID.
- 본문·쿼리 없음.

- 현재 상태가 COOKING인 주문만 DELIVERING로 변경함.
- 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "DELIVERING"
}
```

### 오류

- 404 RESTAURANT_NOT_FOUND — 인증된 사장님에게 연결된 음식점 없음. 기존 음식점의 owner_id 미설정도 포함함.

- 404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

- 409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임.
- “현재 주문 상태에서는 처리할 수 없어요” 안내 후 10 상세 재조회함.

## 13. 배달 완료

**PATCH /api/owner/orders/{orderId}/complete**

권한: OWNER

### 요청

- 경로: orderId — 인증된 사장님에게 연결된 음식점의 주문 ID.
- 본문·쿼리 없음.

- 현재 상태가 DELIVERING인 주문만 COMPLETED로 변경함.
- 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "COMPLETED"
}
```

### 오류

- 404 RESTAURANT_NOT_FOUND — 인증된 사장님에게 연결된 음식점 없음. 기존 음식점의 owner_id 미설정도 포함함.

- 404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

- 409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임.
- “현재 주문 상태에서는 처리할 수 없어요” 안내 후 10 상세 재조회함.
