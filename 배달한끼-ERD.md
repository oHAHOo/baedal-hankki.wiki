# 배달한끼 ERD

회원 로그인 기반 배달한끼 MVP의 데이터 구조 초안임. 음식점·메뉴·회원·주문·주문 항목의 **5개 엔티티**로 구성함.

- 기준: 회원 로그인 기반 ERD — 동시성 제어는 추후 구현함.
- [draw.io에서 ERD 화면 열기](https://app.diagrams.net/?nav=1#G1z-516Ifx56764tbBLPRSpg9zyqcgPgSI#%7B%22pageId%22%3A%22ECZ0l6v2ELJD4GHO5OXf%22%7D)
- [배달한끼 MVP 범위](배달한끼-MVP범위)
- [배달한끼 와이어프레임](배달한끼-와이어프레임)

DB 제품은 미정이며 아래 타입은 설계 기준임. 실제 DDL·JPA 엔티티는 구현 단계에서 확정함.

## 1. 설계 범위

| 항목 | MVP 기준 |
| --- | --- |
| 음식점 | 1곳 운영함. 메뉴와 주문에 음식점 FK를 유지함. |
| 메뉴 | 미리 등록한 3~5개 사용함. |
| 고객 | 회원 로그인 후 주문 생성·본인 주문 조회·취소 가능함. |
| 로그인 방식 | 아이디·비밀번호 방식으로 가정함. |
| 배달 주소 | 주문할 때 직접 입력하고 주문에 저장함. |
| 결제 | 만나서 결제만 지원함. |
| 배달 상태 | 사장님이 직접 변경함. |
| 저장 주소 | MVP 이후 추가함. 현재 member_address 엔티티는 만들지 않음. |
| 동시성 제어 | 낙관적 락 등 동시 요청 충돌 처리는 추후 구현함. |

## 2. 엔티티 관계

| 부모 엔티티 | 자식 엔티티 | 관계 | 외래키 |
| --- | --- | --- | --- |
| restaurant | menu | 음식점 1곳에 메뉴 0개 이상 연결함. | menu.restaurant_id |
| restaurant | orders | 음식점 1곳에 주문 0개 이상 연결함. | orders.restaurant_id |
| member | orders | 회원 1명에 주문 0개 이상 연결함. | orders.customer_id |
| orders | order_item | 주문 1건에 주문 항목 1개 이상 포함함. | order_item.order_id |
| menu | order_item | 메뉴 1개가 주문 항목 0개 이상에서 참조됨. | order_item.menu_id |

각 자식 행은 부모 행을 정확히 1개 참조함. 주문에 항목이 1개 이상 있어야 한다는 조건은 FK만으로 보장되지 않으므로 주문 생성 로직에서도 검증함.

## 3. 공통 규칙

- **PK**는 기본키, **FK**는 외래키, **UQ**는 유일성 제약을 의미함.
- 현재 초안의 모든 필드는 **NOT NULL**로 설계함.
- 금액은 원화 정수 단위로 저장함. 소수점 금액은 사용하지 않음.
- created_at은 생성 시각, updated_at은 마지막 수정 시각임.
- ID 생성 전략과 시각의 저장 기준은 구현 시 확정함.
- 참조 무결성을 유지함. 주문 이력이 참조하는 메뉴를 물리 삭제하지 않음.

## 4. 테이블 명세

### 4.1 member — 회원

로그인과 주문 소유자 식별에 사용하는 회원 정보임.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 회원 식별자임. |
| login_id | VARCHAR(50) | UQ | 로그인 아이디임. 중복 저장 금지함. |
| password_hash | VARCHAR(255) | — | 비밀번호 해시값임. 원문 저장 금지함. |
| name | VARCHAR(100) | — | 회원 이름임. |
| created_at | TIMESTAMP | — | 가입 시각임. |
| updated_at | TIMESTAMP | — | 회원 정보 수정 시각임. |

Spring Security의 PasswordEncoder를 이용해 비밀번호를 해시 처리함. 로그인 아이디 정규화·대소문자 구분 정책은 구현 전 확정함.

회원의 기본 주소는 저장하지 않음. 사장님 계정·역할·가게 관리 권한의 구체적 모델은 아직 미정임.

### 4.2 restaurant — 음식점

현재 운영하는 음식점과 고정 배달비를 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 음식점 식별자임. |
| name | VARCHAR(100) | — | 음식점 이름임. |
| delivery_fee | INT | — | 현재 적용할 고정 배달비임. 0 이상이어야 함. |
| created_at | TIMESTAMP | — | 생성 시각임. |
| updated_at | TIMESTAMP | — | 수정 시각임. |

MVP에서는 음식점 1곳만 운영함. 예시 배달비 3,000원은 운영 확정값이 아님.

### 4.3 menu — 메뉴

음식점에 미리 등록한 메뉴를 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 메뉴 식별자임. |
| restaurant_id | BIGINT | FK → restaurant.id | 메뉴가 속한 음식점임. |
| name | VARCHAR(100) | — | 현재 메뉴명임. |
| price | INT | — | 현재 단가임. 0 이상이어야 함. |
| is_active | BOOLEAN | — | 주문 가능한 메뉴인지 표시함. |
| created_at | TIMESTAMP | — | 생성 시각임. |
| updated_at | TIMESTAMP | — | 수정 시각임. |

주문 생성 시 활성 메뉴인지 확인함. 기존 주문에서 참조하는 메뉴는 삭제 대신 is_active로 관리함.

### 4.4 orders — 주문

주문 소유자, 배달 정보, 주문 당시 금액 및 현재 상태를 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 주문 식별자임. |
| restaurant_id | BIGINT | FK → restaurant.id | 주문받는 음식점임. |
| customer_id | BIGINT | FK → member.id | 주문한 회원임. |
| status | VARCHAR(20) | — | 현재 주문 상태임. 생성 시 PENDING임. |
| delivery_address | VARCHAR(255) | — | 주문 시 입력한 배달 주소임. |
| address_detail | VARCHAR(255) | — | 주문 시 입력한 상세 주소임. |
| contact_phone | VARCHAR(20) | — | 주문 시 입력한 연락처임. |
| items_amount | INT | — | 주문 항목 금액의 합계임. |
| delivery_fee | INT | — | 주문 당시 배달비임. |
| total_amount | INT | — | 메뉴 합계와 배달비를 더한 총액임. |
| payment_method | VARCHAR(20) | — | PAY_ON_DELIVERY로 고정함. |
| version | BIGINT | — | 현재 ERD에 남아 있는 추후 동시성 제어용 예약 필드임. 현재 단계에서는 사용하지 않음. |
| created_at | TIMESTAMP | — | 주문 생성 시각임. |
| updated_at | TIMESTAMP | — | 주문 수정 시각임. 상태 변경 시에도 갱신함. |

customer_id는 클라이언트가 임의로 선택하는 값이 아니라 **로그인한 회원 ID로 서버에서 지정함**. 조회·취소 시에도 주문 소유자와 로그인한 회원이 일치하는지 확인함.

비회원 조회용 access_token_hash는 회원 로그인 구조로 변경하면서 제거함. 현재 ERD에는 version 필드가 남아 있으나, 현 단계에서는 @Version 적용 및 낙관적 락 처리를 구현하지 않음. 해당 필드의 실제 도입은 동시성 제어 구현 시 결정함.

### 4.5 order_item — 주문 항목

주문에 포함된 메뉴와 주문 당시 단가·수량을 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 주문 항목 식별자임. |
| order_id | BIGINT | FK → orders.id | 소속 주문임. |
| menu_id | BIGINT | FK → menu.id | 원본 메뉴임. |
| menu_name | VARCHAR(100) | — | 주문 당시 메뉴명임. |
| unit_price | INT | — | 주문 당시 단가임. 0 이상이어야 함. |
| quantity | INT | — | 주문 수량임. 1 이상이어야 함. |

menu_name과 unit_price를 별도 저장하므로, 이후 메뉴명·가격이 바뀌어도 기존 주문 내역은 유지됨. 항목 금액은 unit_price × quantity로 계산하며 별도 필드는 두지 않음.

## 5. 금액 계산 및 주문 당시 값 보존

```text
항목 금액 = unit_price × quantity
items_amount = 모든 항목 금액의 합계
total_amount = items_amount + delivery_fee
```

- 메뉴 가격과 배달비는 서버에서 조회하여 계산함. 클라이언트가 전달한 금액을 그대로 신뢰하지 않음.
- 주문 생성 시 menu.name·menu.price를 order_item.menu_name·unit_price로 복사함.
- restaurant.delivery_fee를 orders.delivery_fee로 복사함.
- 입력한 주소·상세 주소·연락처는 orders에 저장함.
- 메뉴 가격이나 가게 배달비가 변경되어도 기존 주문 금액은 다시 계산하지 않음.
- 금액 합계가 중복 저장되므로 서버에서 일관성을 보장함. 수량·금액 범위와 합산 오버플로도 검증함.

예시 주문은 제육덮밥 9,000원 × 2 + 김치찌개 8,000원 × 1 + 배달비 3,000원으로 총 29,000원임.

## 6. 주문 상태

| 저장값 | 화면 표시 | 허용되는 다음 상태 |
| --- | --- | --- |
| PENDING | 접수 대기 | COOKING 또는 CANCELED |
| COOKING | 조리 중 | DELIVERING |
| DELIVERING | 배달 중 | COMPLETED |
| COMPLETED | 배달 완료 | 없음 |
| CANCELED | 주문 취소 | 없음 |

- 주문 생성 시 PENDING으로 시작함.
- 고객 취소는 본인 주문이면서 PENDING인 경우에만 허용함.
- 사장님은 접수·배달 시작·배달 완료 동작으로 상태를 순서대로 변경함.
- COMPLETED와 CANCELED는 최종 상태임. 되돌리기나 상태 건너뛰기는 지원하지 않음.
- JPA에서는 상태를 문자열 Enum으로 매핑하는 것을 권장함. 허용값은 서버에서 검증함.

## 7. 주문 생성 검증과 트랜잭션

주문 생성 시 다음 항목을 함께 검증하고, orders와 order_item을 **단일 트랜잭션**으로 저장함.

1. 로그인한 회원인지 확인함.
2. 주문 항목이 1개 이상인지, 수량이 1 이상인지 확인함.
3. 모든 메뉴가 활성 상태이며 주문 음식점에 속하는지 확인함.
4. 주소·상세 주소·연락처의 필수값과 형식을 검증함.
5. 서버에서 금액을 계산하고 주문 당시 값을 저장함.

주문 상태 변경 시 현재 상태와 요청 권한을 검증함. 주문 생성의 단일 트랜잭션 처리는 유지하되, 접수·취소의 동시 요청 충돌 제어는 추후 구현함. 일반 트랜잭션과 상태 확인만으로 동시 요청 중 한 건만 성공하는 것을 보장하지는 않음.

## 8. MVP 이후 추가할 기능

### 동시성 제어

접수·취소가 동시에 요청되는 경우의 충돌 처리는 추후 구현함. 낙관적 락 적용 여부, version 필드 사용 및 충돌 시 사용자 안내 방식은 해당 단계에서 결정함. 현재 단계에는 동시 요청 처리 보장을 포함하지 않음.

### 저장 주소

현재 MVP에서는 주문할 때 주소를 직접 입력함. **member에 주소 필드를 추가하지 않고, member_address도 생성하지 않음.**

추후 저장 주소 기능을 도입하면 별도 member_address 엔티티로 분리하여 집·회사·기본 주소 등을 관리할 예정임. 이때도 주문 생성 시 선택한 주소를 orders에 복사하여 기존 주문의 배달 주소를 보존함.

### 현재 초안에서 제외한 테이블

- 주문 상태 변경 이력
- 온라인 결제 및 환불
- 라이더 및 실시간 위치
- 쿠폰과 리뷰
- 서버 영속 장바구니 — 현재는 세션 관리 가정함.

## 9. 구현 전 확정할 사항

- 사장님 로그인·가게 관리 권한 모델 확정 필요함.
- DB 제품, PK 생성 전략, 시각 저장 기준 확정 필요함.
- 회원 가입·탈퇴 정책과 주문 이력 보존 정책 확정 필요함.
- 로그인 세션 방식과 아이디·비밀번호 검증 정책 확정 필요함.
- 조회 패턴에 따라 customer_id·restaurant_id·status 등의 인덱스 설계 필요함.

