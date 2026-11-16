# 주문 생성 API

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
