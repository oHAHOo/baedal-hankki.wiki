# 가게 주문 상세 조회 API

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
