# 내 주문 목록 조회 API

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
