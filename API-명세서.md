# API 명세서

온라인 결제 추가 계약은 [결제 시스템](결제-시스템)을 기준으로 한다. 결제 준비·승인·조회, 주문 상태 확장, 음식점의 paymentMethods와 내 주문 목록의 paymentMethod 추가 및 DB 설계를 포함한다. 현재 feature/ohahoo/payment 브랜치에 구현했으며 토스 실제 테스트 결제 검증은 남아 있다.

회원가입·로그인은 [화면 및 플로우 설계](회원가입-로그인-설계)를 기준으로 명세한다. 14 회원가입은 신규 구현 예정이며, 01 로그인과 02 로그인 회원 조회는 현재 구현된 API다. 회원가입 규칙과 오류 코드는 구현 시 적용할 계약으로 작성했다.

## 공통 규약

- 기본 경로: /api
- 요청 본문과 본문이 있는 응답은 application/json, UTF-8을 사용함. 회원가입 성공 201은 응답 본문을 두지 않음.
- 회원가입 구현 후 공개 가입은 CUSTOMER 역할로 저장함. OWNER 계정은 사전 등록하며 회원가입 요청에서 역할을 받지 않음. 현재 코드는 회원가입 구현 전이므로 데모·사전 등록 계정으로 로그인함.
- 인증은 Spring Security 세션 쿠키(JSESSIONID) 방식임. 로그인 이후 쿠키를 함께 전송함.
- 로그인과 회원가입은 비로그인 접근을 허용하는 계약임. 현재 Security 설정에는 로그인만 공개되어 있으므로 회원가입 구현 시 공개 경로에 추가해야 함. 그 외 API는 인증 필요하며 CUSTOMER와 OWNER 권한을 서버에서 검증함.
- 사장님 API는 인증 회원 ID로 restaurant.owner_id를 조회하여 해당 음식점의 주문만 대상으로 함. 현재 계정당 음식점 한 곳으로 연결하며 app.restaurant-id 설정은 사용하지 않음.
- 사장님 요청의 본문·쿼리에서 ownerId나 restaurantId를 받지 않음. OWNER 역할과 음식점 소유 관계를 서버에서 검증함.
- 경로 ID는 양의 정수임. 필수 문자열은 공백만 입력할 수 없음. 명세에 없는 요청 필드는 허용하지 않음.
- 금액은 원화 정수임. 주문 상태는 WAITING_PAYMENT / PENDING / COOKING / DELIVERING / COMPLETED / CANCELING / CANCELED임. 결제 상태는 별도 관리하며 [결제 시스템](결제-시스템)을 참고함.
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

본문이 있는 성공 응답의 필드는 모두 필수이며 null을 반환하지 않음. 배열은 비어 있을 수 있으나 주문 상세의 items는 1개 이상임.

### 화면 연결

| 화면 | API |
| --- | --- |
| A02~A04 회원가입·검증·완료 | 14 회원가입 (구현 예정) |
| A01·A05 로그인·실패 | 01 로그인 |
| A06 세션 만료·역할 복원 | 02 로그인 회원 조회 |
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
| 14 | [회원가입 — 구현 예정](#14-회원가입) | POST | `/api/auth/signup` |
| 15 | [온라인 결제 준비](#15-온라인-결제-준비) | POST | `/api/orders/{orderId}/payments` |
| 16 | [온라인 결제 승인](#16-온라인-결제-승인) | POST | `/api/orders/{orderId}/payments/confirm` |
| 17 | [온라인 결제 조회](#17-온라인-결제-조회) | GET | `/api/orders/{orderId}/payments` |

## 01. 로그인

**POST /api/auth/login**

- 구현 상태는 기존 구현임.
- 비로그인 접근을 허용함. 기존 인증 세션이 있으면 로그인 성공 시 세션 ID를 변경함.
- A01 로그인과 A05 로그인 실패 화면에 대응함.

### 요청

```json
{
  "loginId": "customer01",
  "password": "example-password"
}
```

| 필드 | 타입 | 필수 | 검증 |
| --- | --- | --- | --- |
| loginId | String | 예 | 공백만 입력 불가, 최대 50자 |
| password | String | 예 | 공백만 입력 불가, 최대 100자. 원문 그대로 비교 |

- 기존 계정 로그인을 위해 신규 가입의 아이디 정규식이나 비밀번호 최소 길이를 로그인에 강제하지 않음.
- 로그인 비밀번호가 정상 UTF-8로 인코딩되지 않거나 72바이트를 초과하면 401 INVALID_CREDENTIALS로 처리함. DTO의 최대 100자 제한과 별도로 BCrypt의 비교 가능 범위를 확인함. 기존에 72바이트를 초과하는 비밀번호로 만들어진 계정도 이 정책에서는 인증이 거절됨.
- 회원 조회와 PasswordEncoder.matches로 검증함. 존재하지 않는 아이디도 더미 해시와 비교하도록 구성함.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

- role은 CUSTOMER 또는 OWNER임. CUSTOMER는 C01 메뉴, OWNER는 O01 가게 주문으로 이동함.
- 인증 정보는 서버 세션에 저장하고 쿠키로 세션 ID를 전달함. 기존 세션이면 변경된 ID를 사용함.
- 이후 요청에 JSESSIONID 쿠키를 포함함. JWT 토큰 응답은 정의하지 않음.
- passwordHash·비밀번호·세션 ID는 JSON 응답 본문에 포함하지 않음.

### 오류

| HTTP | code | 조건 | 화면 동작 |
| --- | --- | --- | --- |
| 400 | INVALID_REQUEST | 필수값 누락·길이 초과·잘못된 JSON·미정의 필드 | 해당 입력 확인 안내 |
| 401 | INVALID_CREDENTIALS | 아이디 없음·비밀번호 불일치·UTF-8 인코딩 불가·72바이트 초과 | A05 공통 로그인 실패 안내 |
| 500 | INTERNAL_ERROR | 예상하지 못한 서버 오류 | 처리 중 상태 해제 후 재시도 안내 |

```json
{
  "code": "INVALID_CREDENTIALS",
  "message": "아이디 또는 비밀번호가 올바르지 않아요."
}
```

아이디 존재 여부에 따라 오류 메시지를 다르게 표시하지 않음. 네트워크 오류는 HTTP 응답을 받지 못한 상태이므로 로그인 성공으로 처리하지 않음.

## 02. 로그인 회원 조회

**GET /api/members/me**

- 구현 상태는 기존 구현임.
- CUSTOMER·OWNER 인증 세션이 필요함.
- 앱 재진입 시 로그인 유지 여부와 역할을 확인하며 A06 세션 만료 안내와 연결함.

### 요청

- 본문·쿼리 없음.
- 로그인 후 발급받은 JSESSIONID 쿠키를 전송함.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

- role은 CUSTOMER 또는 OWNER임.
- CUSTOMER는 고객 화면, OWNER는 사장님 화면으로 이동함.
- 회원 이름·비밀번호 해시·세션 정보를 응답 본문에 추가하지 않음.

### 오류

| HTTP | code | 조건 | 화면 동작 |
| --- | --- | --- | --- |
| 401 | UNAUTHENTICATED | 세션 쿠키 없음·유효하지 않음·세션 만료 | A06 안내 후 A01 로그인 이동 |
| 500 | INTERNAL_ERROR | 예상하지 못한 서버 오류 | 재시도 안내 |

```json
{
  "code": "UNAUTHENTICATED",
  "message": "로그인이 필요해요."
}
```

OWNER 인증이 성공했으나 연결 음식점이 없는 경우는 09 API의 404 RESTAURANT_NOT_FOUND로 처리함. 회원 조회의 인증 실패와 구별함.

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
- paymentMethod 생략·null은 PAY_ON_DELIVERY, ONLINE 지정 시 WAITING_PAYMENT로 생성함. 결제 승인 후 PENDING으로 전환함. [결제 시스템](결제-시스템)을 참고함.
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
- 만나서 결제는 PENDING일 때 취소 가능함. 온라인 결제는 결제 대기 또는 PENDING에서 취소하며 CONFIRMING은 결과 확정이 필요함. 승인된 결제는 전액 취소하고 CANCELING 중에는 접수를 차단함. [결제 시스템](결제-시스템)을 참고함.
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

## 14. 회원가입

**POST /api/auth/signup**

- 구현 상태는 신규 구현 예정임. 아래 명세대로 구현한 뒤 검증해야 함.
- 공개 가입 대상은 고객이며 서버에서 CUSTOMER 역할을 지정함.
- A02 회원가입, A03 입력 오류, A04 가입 완료에 대응함.

### 요청

```json
{
  "name": "홍길동",
  "loginId": "customer02",
  "password": "example-password"
}
```

| 필드 | 타입 | 필수 | 검증 |
| --- | --- | --- | --- |
| name | String | 예 | 공백만 입력 불가, 1~100자 |
| loginId | String | 예 | 영문 소문자·숫자·밑줄 4~50자, `^[a-z0-9_]{4,50}$` |
| password | String | 예 | 공백만 입력 불가, 8자 이상, UTF-8 인코딩 기준 72바이트 이하 |

- name·loginId·password는 JSON 문자열이어야 함. 숫자·실수·불리언의 자동 문자열 변환은 400 INVALID_REQUEST로 처리함.
- name·loginId·password 세 필드만 받음. role·passwordConfirm 등 미정의 필드는 400 INVALID_REQUEST로 처리함.
- passwordConfirm은 화면에서 password와 일치하는지 확인하는 값임. 불일치하면 API 요청을 보내지 않음.
- 비밀번호는 trim하거나 자르지 않고 검증한 원문을 PasswordEncoder로 해시하여 password_hash에 저장함.
- 신규 비밀번호는 유효한 유니코드 문자열이어야 하며 UTF-8 인코딩이 불가능한 단독 surrogate 등은 400 INVALID_REQUEST로 처리함.
- 신규 비밀번호는 문자 수와 UTF-8 바이트 길이를 각각 검증함. 한글·이모지는 한 문자에 여러 바이트가 필요할 수 있음.
- 로그인 아이디 중복 여부를 확인하고 member.login_id UNIQUE 제약으로 동시 요청의 중복 생성을 최종 방어함.
- 동시 저장에서 동일 loginId의 유일성 충돌이 발생하면 409 LOGIN_ID_ALREADY_EXISTS로 변환함.
- 가입 성공 전 저장 트랜잭션이 커밋되어야 함. CUSTOMER 역할을 서버에서 지정하며 OWNER 가입 요청을 허용하지 않음.

### 응답

HTTP 201 Created

응답 본문은 없음. 가입으로 인증 세션을 발급하지 않으며 A04 완료 화면에서 로그인하러 가기를 선택해 A01로 이동함.

### 오류

| HTTP | code | 조건 | 화면 동작 |
| --- | --- | --- | --- |
| 400 | INVALID_REQUEST | 누락·공백·길이·아이디 형식·비밀번호 바이트 길이·JSON·미정의 필드 오류 | A03 입력란 아래 안내 |
| 409 | LOGIN_ID_ALREADY_EXISTS | 이미 사용 중인 아이디 또는 동시 가입의 유일성 충돌 | loginId 입력란에 중복 안내 |
| 500 | INTERNAL_ERROR | 예상하지 못한 서버 오류 | 처리 중 상태 해제 후 재시도 안내 |

입력 검증 오류 예시

```json
{
  "code": "INVALID_REQUEST",
  "message": "입력 내용을 확인해 주세요.",
  "fieldErrors": [
    {
      "field": "loginId",
      "message": "입력값을 확인해 주세요."
    }
  ]
}
```

아이디 중복 오류 예시

```json
{
  "code": "LOGIN_ID_ALREADY_EXISTS",
  "message": "이미 사용 중인 아이디예요."
}
```

- fieldErrors는 입력 검증 오류에 포함하고, 중복 아이디 오류는 code로 loginId 입력란에 연결함.
- 가입 응답 유실 시 서버 저장 성공 여부가 불명확함. 재시도에서 중복 오류가 나오면 로그인 화면으로 이동할 수 있도록 안내함.
- 전송 중 가입 버튼을 비활성화함. 같은 loginId 요청이 중복 제출되어도 DB 유일성 제약으로 한 회원만 저장함.

### 구현 후 검증

- [ ] 정상 가입 후 CUSTOMER 역할과 해시 저장 확인
- [ ] 입력 필수값·아이디 정규식·문자 수·UTF-8 바이트 길이 경계 검증
- [ ] 역할 주입과 미정의 필드 요청 거절
- [ ] 중복 아이디와 동시 가입에서 한 건만 생성되는지 검증
- [ ] 가입 성공 201에 본문·인증 세션이 생성되지 않는지 확인
- [ ] 새 계정 로그인과 GET /api/members/me까지 연결 검증

## 15. 온라인 결제 준비

POST `/api/orders/{orderId}/payments`

본인 CUSTOMER 주문에 대한 결제 준비. 서버가 계산한 amount·providerOrderId·orderName·clientKey를 200으로 반환한다. 반복 호출은 같은 식별자를 반환한다. 상세 요청·응답·오류는 [결제 시스템](결제-시스템)을 참고한다.

## 16. 온라인 결제 승인

POST `/api/orders/{orderId}/payments/confirm`

본문은 paymentKey·orderId(토스 주문번호)·amount이다. 본인 주문·저장 금액·결제사 응답 검증 후 PAID와 주문 PENDING을 함께 반영한다. 중복 요청은 같은 멱등키를 사용한다. 결과 불명확 시 같은 요청으로 재확인한다. 상세는 [결제 시스템](결제-시스템)을 참고한다.

## 17. 온라인 결제 조회

GET `/api/orders/{orderId}/payments`

본인 결제의 orderId·providerOrderId·amount·status를 200으로 반환한다. 조회는 DB 상태만 반환하며 결제사 결과 복구는 동일 승인·취소 요청의 재시도로 수행한다. 상세는 [결제 시스템](결제-시스템)을 참고한다.

## 환불 정책 확장 구현

feature/ohahoo/refund 브랜치의 추가 계약이다. 실제 토스 수신·승인·취소와 신규 MySQL 스키마 검증은 별도 확인이 필요하다.

* 주문 생성에는 Idempotency-Key 헤더(영문·숫자·밑줄·하이픈 8~64자)가 필수다. 같은 구매 시도의 재요청은 같은 키를 사용한다. 같은 키·다른 내용은 409 IDEMPOTENCY_CONFLICT다.
* CONFIRMING에서 취소 의사를 저장하고 자동 후속 취소한다. CANCELING에서는 주문 진행을 차단한다.
* 주문 조회에 onHold, 결제 조회에 cancellationRequested가 추가된다.
* 고객·가게 환불 요청: POST/GET /api/orders/{orderId}/refunds 및 /api/owner/orders/{orderId}/refunds
* 운영자 API: /api/admin/refunds 아래 조회·approve·reject·reconcile·confirm-cash-return
* 가게·운영자 알림: /api/owner/refund-alerts 및 /api/admin/refund-alerts
* 토스 웹훅: POST /api/payments/webhooks/toss, 서명·시각 검증과 DB 영속 수신 후 응답
* 상세 계약·응답·권한·설정·DB 변경은 [환불 구현 안내](환불-구현), 판단 기준은 [환불 정책](환불-정책)을 따른다.
