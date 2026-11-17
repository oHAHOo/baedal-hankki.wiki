# ERD

현재 코드에 반영된 회원 로그인 기반 배달한끼 MVP의 데이터 구조임. 음식점·메뉴·회원·주문·주문 항목의 **5개 엔티티**로 구성함.

- [draw.io에서 ERD 화면 열기](https://app.diagrams.net/?nav=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FoHAHOo%2Fbaedal-hankki%2Fassets%2Fbaedal-hankki-erd.drawio)


## 1. 엔티티 관계

| 부모 엔티티 | 자식 엔티티 | 관계 | 외래키 |
| --- | --- | --- | --- |
| member | restaurant | OWNER 회원 1명에 음식점 0~1곳 연결함. | restaurant.owner_id (논리 참조, UQ) |
| restaurant | menu | 음식점 1곳에 메뉴 0개 이상 연결함. | menu.restaurant_id |
| restaurant | orders | 음식점 1곳에 주문 0개 이상 연결함. | orders.restaurant_id |
| member | orders | 회원 1명에 주문 0개 이상 연결함. | orders.customer_id |
| orders | order_item | 주문 1건에 주문 항목 1개 이상 포함함. | order_item.order_id |
| menu | order_item | 메뉴 1개가 주문 항목 0개 이상에서 참조됨. | order_item.menu_id |

owner_id가 설정된 음식점은 OWNER 회원 1명을 논리적으로 참조함. 기존 음식점의 owner_id는 NULL일 수 있음. 그 외 각 자식 행은 부모 행을 정확히 1개 참조함. 주문에 항목이 1개 이상 있어야 한다는 조건은 FK만으로 보장되지 않으므로 주문 생성 로직에서도 검증함.

## 2. 공통 규칙

- **PK**는 기본키, **FK**는 외래키, **UQ**는 유일성 제약을 의미함.
- restaurant.owner_id는 기존 데이터 호환을 위해 NULL을 허용함. 나머지 필드는 NOT NULL임.
- restaurant.owner_id에는 UQ 제약이 적용됨. 현재 사장님 계정당 음식점은 최대 한 곳이며, 서로 다른 사장님이 운영하는 음식점은 여러 곳 등록 가능함.
- owner_id는 현재 Long 필드로 저장하며 DB FK와 JPA 연관관계는 선언하지 않음. 생성 시 저장된 회원 ID와 OWNER 역할을 애플리케이션에서 검증함.
- 금액은 원화 정수 단위로 저장함. 소수점 금액은 사용하지 않음.
- created_at은 생성 시각, updated_at은 마지막 수정 시각임.
- ID는 GenerationType.IDENTITY로 생성함. created_at·updated_at은 BaseEntity의 JPA 생명주기 콜백으로 UTC 기준 LocalDateTime을 저장함.
- 참조 무결성을 유지함. 주문 이력이 참조하는 메뉴를 물리 삭제하지 않음.

## 3. 테이블 명세

### 3.1 member — 회원

로그인과 주문 소유자 식별에 사용하는 회원 정보임.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 회원 식별자 |
| login_id | VARCHAR(50) | UQ | 로그인 아이디 (중복 불가) |
| password_hash | VARCHAR(255) | — | 비밀번호 해시값 (원문 저장 금지) |
| name | VARCHAR(100) | — | 회원 이름 |
| role | VARCHAR(20) | — | 회원 역할 (CUSTOMER / OWNER, 생성 시 명시) |
| created_at | TIMESTAMP | — | 계정 생성 시각 |
| updated_at | TIMESTAMP | — | 회원 정보 수정 시각 |

Spring Security의 PasswordEncoder를 이용해 비밀번호를 해시 처리함.

role은 문자열 Enum으로 저장함. 고객 계정은 CUSTOMER, 사장님 계정은 OWNER로 사전 등록함. 클라이언트의 역할 지정·변경은 허용하지 않음.

회원의 주소는 별도 저장하지 않으며 배달 주소는 orders에 저장함.

### 3.2 restaurant — 음식점

음식점, 운영 사장님 회원 ID와 고정 배달비를 저장함. 음식점 ID를 서버 설정에 고정하지 않음.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 음식점 식별자 |
| owner_id | BIGINT | UQ, NULL 허용, member.id 논리 참조 | 운영 사장님 회원 ID |
| name | VARCHAR(100) | — | 음식점 이름 |
| delivery_fee | INT | — | 현재 고정 배달비 (0 이상) |
| created_at | TIMESTAMP | — | 생성 시각 |
| updated_at | TIMESTAMP | — | 수정 시각 |

#### 기존 음식점 데이터 연결

- 신규 생성은 Restaurant.create(name, deliveryFee, owner)로 수행하며, 저장된 OWNER 회원을 전달해야 함.
- 기존 DB에 owner_id가 NULL인 음식점은 실제 사장님 회원을 확인한 후 해당 회원 ID를 연결해야 함.
- 사장님 회원에 이미 연결된 음식점이 있는지 UQ 제약을 확인함. NULL 값을 임의 계정에 자동 배정하지 않음.
- 연결된 음식점이 없으면 사장님 목록·상세·상태 변경 API는 404 RESTAURANT_NOT_FOUND를 반환함.
- 새 demo 데이터는 owner01 회원과 음식점을 연결함. 기존 음식점이 있는 DB는 데모 초기화가 소유자를 자동 지정하지 않음.

### 3.3 menu — 메뉴

음식점에 미리 등록한 메뉴를 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 메뉴 식별자 |
| restaurant_id | BIGINT | FK → restaurant.id | 소속 음식점 식별자 |
| name | VARCHAR(100) | — | 현재 메뉴명 |
| price | INT | — | 현재 단가 (0 이상) |
| is_active | BOOLEAN | — | 메뉴 주문 가능 여부 |
| created_at | TIMESTAMP | — | 생성 시각 |
| updated_at | TIMESTAMP | — | 수정 시각 |

주문 생성 시 활성 메뉴인지 확인함. 기존 주문에서 참조하는 메뉴는 삭제 대신 is_active로 관리함.

### 3.4 orders — 주문

주문 소유자, 배달 정보, 주문 당시 금액 및 현재 상태를 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 주문 식별자 |
| restaurant_id | BIGINT | FK → restaurant.id | 주문 대상 음식점 식별자 |
| customer_id | BIGINT | FK → member.id | 주문 회원 식별자 |
| status | VARCHAR(20) | — | 현재 주문 상태 (초기값: PENDING) |
| delivery_address | VARCHAR(255) | — | 주문 시 입력한 배달 주소 |
| address_detail | VARCHAR(255) | — | 주문 시 입력한 상세 주소 |
| contact_phone | VARCHAR(20) | — | 주문 시 입력한 연락처 |
| items_amount | INT | — | 주문 항목 금액의 합계 |
| delivery_fee | INT | — | 주문 당시 배달비 |
| total_amount | INT | — | 총 주문 금액 (메뉴 합계 + 배달비) |
| payment_method | VARCHAR(20) | — | 결제 방식 (고정값: PAY_ON_DELIVERY) |
| created_at | TIMESTAMP | — | 주문 생성 시각 |
| updated_at | TIMESTAMP | — | 주문 최종 수정 시각 (상태 변경 포함) |

customer_id는 **로그인한 회원 ID로 서버에서 지정함**.

### 3.5 order_item — 주문 항목

주문에 포함된 메뉴와 주문 당시 단가·수량을 저장함.

| 필드 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 주문 항목 식별자 |
| order_id | BIGINT | FK → orders.id | 소속 주문 식별자 |
| menu_id | BIGINT | FK → menu.id | 원본 메뉴 식별자 |
| menu_name | VARCHAR(100) | — | 주문 당시 메뉴명 |
| unit_price | INT | — | 주문 당시 단가 (0 이상) |
| quantity | INT | — | 주문 수량 (1 이상) |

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

orders.status는 아래 문자열 코드로 저장함.

| 저장값 | 의미 |
| --- | --- |
| PENDING | 접수 대기 |
| COOKING | 조리 중 |
| DELIVERING | 배달 중 |
| COMPLETED | 배달 완료 |
| CANCELED | 주문 취소 |

JPA에서는 EnumType.STRING으로 매핑함. payment_method도 PaymentMethod Enum을 문자열로 저장함.

## 6. 데이터 정합성

- orders와 order_item은 단일 트랜잭션으로 저장함. 일부 항목만 저장되거나 주문만 남지 않도록 처리함.
- order_item.menu_id가 참조하는 메뉴의 restaurant_id와 orders.restaurant_id가 일치해야 함.
- 주문 항목이 1개 이상인지 검증함. 수량·금액의 범위는 각 필드 명세를 따름.
- PK는 IDENTITY, 공통 시각은 UTC 생명주기 콜백으로 관리함. 조회 패턴에 따른 추가 인덱스는 별도 검토 대상임.
