# 배달한끼 ERD

회원 로그인 기반 배달한끼 MVP의 데이터 구조 초안임. 음식점·메뉴·회원·주문·주문 항목의 **5개 엔티티**로 구성함.

- [draw.io에서 ERD 화면 열기](https://app.diagrams.net/?nav=1#G1z-516Ifx56764tbBLPRSpg9zyqcgPgSI#%7B%22pageId%22%3A%22ECZ0l6v2ELJD4GHO5OXf%22%7D)
- [배달한끼 MVP 범위](배달한끼-MVP범위)
- [배달한끼 와이어프레임](배달한끼-와이어프레임)

DB 제품은 미정이며 아래 타입은 설계 기준임. 실제 DDL·JPA 엔티티는 구현 단계에서 확정함.

## 1. 엔티티 관계

| 부모 엔티티 | 자식 엔티티 | 관계 | 외래키 |
| --- | --- | --- | --- |
| restaurant | menu | 음식점 1곳에 메뉴 0개 이상 연결함. | menu.restaurant_id |
| restaurant | orders | 음식점 1곳에 주문 0개 이상 연결함. | orders.restaurant_id |
| member | orders | 회원 1명에 주문 0개 이상 연결함. | orders.customer_id |
| orders | order_item | 주문 1건에 주문 항목 1개 이상 포함함. | order_item.order_id |
| menu | order_item | 메뉴 1개가 주문 항목 0개 이상에서 참조됨. | order_item.menu_id |

각 자식 행은 부모 행을 정확히 1개 참조함. 주문에 항목이 1개 이상 있어야 한다는 조건은 FK만으로 보장되지 않으므로 주문 생성 로직에서도 검증함.

## 2. 공통 규칙

- **PK**는 기본키, **FK**는 외래키, **UQ**는 유일성 제약을 의미함.
- 현재 초안의 모든 필드는 **NOT NULL**로 설계함.
- 금액은 원화 정수 단위로 저장함. 소수점 금액은 사용하지 않음.
- created_at은 생성 시각, updated_at은 마지막 수정 시각임.
- ID 생성 전략과 시각의 저장 기준은 구현 시 확정함.
- 참조 무결성을 유지함. 주문 이력이 참조하는 메뉴를 물리 삭제하지 않음.

## 3. 테이블 명세

### 3.1 member — 회원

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

회원의 주소는 별도 저장하지 않으며 배달 주소는 orders에 저장함.

### 3.2 restaurant — 음식점

현재 운영하는 음식점과 고정 배달비를 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 음식점 식별자임. |
| name | VARCHAR(100) | — | 음식점 이름임. |
| delivery_fee | INT | — | 현재 적용할 고정 배달비임. 0 이상이어야 함. |
| created_at | TIMESTAMP | — | 생성 시각임. |
| updated_at | TIMESTAMP | — | 수정 시각임. |

### 3.3 menu — 메뉴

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

### 3.4 orders — 주문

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
| created_at | TIMESTAMP | — | 주문 생성 시각임. |
| updated_at | TIMESTAMP | — | 주문 수정 시각임. 상태 변경 시에도 갱신함. |

customer_id는 **로그인한 회원 ID로 서버에서 지정함**.

### 3.5 order_item — 주문 항목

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

## 4. 금액 저장 및 주문 당시 값 보존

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

## 5. 상태 코드 저장 방식

orders.status는 아래 문자열 코드로 저장함. 상태별 동작과 전환 규칙은 [MVP 범위의 주문 상태](배달한끼-MVP범위#주문-상태)를 참조함.

| 저장값 | 의미 |
| --- | --- |
| PENDING | 접수 대기 |
| COOKING | 조리 중 |
| DELIVERING | 배달 중 |
| COMPLETED | 배달 완료 |
| CANCELED | 주문 취소 |

JPA에서는 문자열 Enum으로 매핑하는 것을 권장함.

## 6. 데이터 정합성

- orders와 order_item은 단일 트랜잭션으로 저장함. 일부 항목만 저장되거나 주문만 남지 않도록 처리함.
- order_item.menu_id가 참조하는 메뉴의 restaurant_id와 orders.restaurant_id가 일치해야 함.
- 주문 항목이 1개 이상인지 검증함. 수량·금액의 범위는 각 필드 명세를 따름.
- ID 생성 전략, 시각 저장 기준, 조회 패턴에 따른 인덱스는 DB 구현 시 확정함.
