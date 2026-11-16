# 가게 주문 목록 조회 API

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
