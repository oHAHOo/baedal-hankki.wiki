# 내 주문 상세·현재 상태 조회 API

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
