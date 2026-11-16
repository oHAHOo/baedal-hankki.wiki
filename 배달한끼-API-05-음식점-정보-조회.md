# 음식점 정보 조회 API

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
