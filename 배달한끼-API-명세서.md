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
| 01 | [회원가입](배달한끼-API-01-회원가입) | POST | `/api/members` |
| 02 | [로그인](배달한끼-API-02-로그인) | POST | `/api/auth/login` |
| 03 | [로그아웃](배달한끼-API-03-로그아웃) | POST | `/api/auth/logout` |
| 04 | [로그인 회원 조회](배달한끼-API-04-로그인-회원-조회) | GET | `/api/members/me` |
| 05 | [음식점 정보 조회](배달한끼-API-05-음식점-정보-조회) | GET | `/api/restaurants/{restaurantId}` |
| 06 | [음식점 메뉴 목록 조회](배달한끼-API-06-음식점-메뉴-목록-조회) | GET | `/api/restaurants/{restaurantId}/menus` |
| 07 | [주문 생성](배달한끼-API-07-주문-생성) | POST | `/api/orders` |
| 08 | [내 주문 목록 조회](배달한끼-API-08-내-주문-목록-조회) | GET | `/api/orders` |
| 09 | [내 주문 상세·현재 상태 조회](배달한끼-API-09-내-주문-상세-현재-상태-조회) | GET | `/api/orders/{orderId}` |
| 10 | [접수 전 주문 취소](배달한끼-API-10-접수-전-주문-취소) | PATCH | `/api/orders/{orderId}/cancel` |
| 11 | [가게 주문 목록 조회](배달한끼-API-11-가게-주문-목록-조회) | GET | `/api/owner/orders` |
| 12 | [가게 주문 상세 조회](배달한끼-API-12-가게-주문-상세-조회) | GET | `/api/owner/orders/{orderId}` |
| 13 | [주문 접수](배달한끼-API-13-주문-접수) | PATCH | `/api/owner/orders/{orderId}/accept` |
| 14 | [배달 시작](배달한끼-API-14-배달-시작) | PATCH | `/api/owner/orders/{orderId}/dispatch` |
| 15 | [배달 완료](배달한끼-API-15-배달-완료) | PATCH | `/api/owner/orders/{orderId}/complete` |
