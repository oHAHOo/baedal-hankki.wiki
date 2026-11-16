# 접수 전 주문 취소 API

**PATCH /api/orders/{orderId}/cancel**

권한: CUSTOMER

### 요청

경로: orderId — 본인 주문 ID. 본문·쿼리 없음.

본인 주문이며 현재 상태가 PENDING일 때만 취소함. 성공 후 상태 표시 갱신함.

### 응답

HTTP 200

```json
{
  "orderId": 1001,
  "status": "CANCELED"
}
```

### 오류

404 ORDER_NOT_FOUND — 주문 없음 또는 본인 주문이 아님.

409 ORDER_NOT_CANCELABLE — 취소 가능한 상태가 아님. “이미 접수되어 취소할 수 없어요” 등 안내 후 09 상세 재조회함.
