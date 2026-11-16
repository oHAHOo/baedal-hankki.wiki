# 음식점 메뉴 목록 조회 API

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
