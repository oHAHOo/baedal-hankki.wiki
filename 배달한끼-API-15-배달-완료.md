# 배달 완료 API

**PATCH /api/owner/orders/{orderId}/complete**

권한: OWNER

### 요청

경로: orderId — 운영 음식점 주문 ID. 본문·쿼리 없음.

현재 상태가 DELIVERING인 주문만 COMPLETED로 변경함. 성공 후 응답 상태로 화면 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "COMPLETED"
}
```

### 오류

404 ORDER_NOT_FOUND — 운영 음식점의 주문이 아님 또는 주문 없음.

409 INVALID_ORDER_STATUS — 현재 상태에서 수행할 수 없는 동작임. “현재 주문 상태에서는 처리할 수 없어요” 안내 후 12 상세 재조회함.
