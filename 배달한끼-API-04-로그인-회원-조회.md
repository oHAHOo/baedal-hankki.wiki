# 로그인 회원 조회 API

**GET /api/members/me**

권한: CUSTOMER / OWNER

### 요청

본문·쿼리 없음.

화면 재진입 시 로그인 유지 여부와 역할 분기에 사용함. 역할 값은 CUSTOMER 또는 OWNER임.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

### 오류

공통 오류 규약 적용함.
