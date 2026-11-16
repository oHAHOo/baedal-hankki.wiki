# 로그인 API

**POST /api/auth/login**

권한: 비로그인

### 요청

```json
{
  "loginId": "customer01",
  "password": "example-password"
}
```

성공 시 Set-Cookie로 세션 발급함. CUSTOMER는 메뉴 화면, OWNER는 사장님 주문 목록으로 이동함.

### 응답

HTTP 200

```json
{
  "role": "CUSTOMER"
}
```

### 오류

401 INVALID_CREDENTIALS — 아이디 또는 비밀번호가 올바르지 않음.
