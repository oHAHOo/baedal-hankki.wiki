# 회원가입 API

**POST /api/members**

권한: 비로그인

### 요청

```json
{
  "loginId": "customer01",
  "password": "example-password",
  "name": "홍길동"
}
```

loginId: 영문·숫자 4~50자, 대소문자 구분함. password: 8~72 UTF-8 바이트. name: 1~100자.

role은 서버에서 CUSTOMER로 지정함. 가입 후 로그인 필요함. 비밀번호 해시·회원 엔티티는 반환하지 않음.

### 응답

HTTP 201

본문 없음.

### 오류

409 LOGIN_ID_DUPLICATED — 이미 사용 중인 아이디임.
