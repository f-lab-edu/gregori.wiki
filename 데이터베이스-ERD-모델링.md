# 1. member

## 1.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
||name|회원 이름|varchar(255)|||
||email|회원 이메일|varchar(255)|||
||password|회원 비밀번호|varchar(255)|||
||status|회원 상태|varchar(255)| |기본:'ACTIVATE', 기타:['DEACTIVATE']|
||authority|회원 권한|varchar(255)| |기본:'GENERAL_MEMBER', 기타:['SELLING_MEMBER']|
||created_at|회원 가입 날짜|timestamp||current_timestamp|
||updated_at|회원 수정 날짜|timestamp||current_timestamp|

* 스프링 시큐리티 관점에서 member와 authority의 분리가 필요할지는 고민 필요

## 1.2. 스키마

```sql
CREATE TABLE members (
     id         BIGINT AUTO_INCREMENT NOT NULL PRIMARY KEY                                           COMMENT '회원 인덱스',
     name       VARCHAR(255)          NOT NULL                                                       COMMENT '회원 이름',
     email      VARCHAR(255)          NOT NULL                                                       COMMENT '회원 이메일',
     password   VARCHAR(255)          NOT NULL                                                       COMMENT '회원 비밀번호',
     status     VARCHAR(255)          NOT NULL                                                       COMMENT '회원 상태',
     authority  VARCHAR(255)          NOT NULL                                                       COMMENT '회원 권한',
     created_at TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP                             COMMENT '회원 가입 날짜',
     updated_at TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '회원 수정 날짜'
);
```

# 2. Refresh Token 테이블

## 1.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
||refresh_token_key|토큰 키|varchar(255)|||
||refresh_token_value|토큰 값|varchar(255)|||
||created_at|토큰 생성 날짜|timestamp||current_timestamp|
||updated_at|토큰 수정 날짜|timestamp||current_timestamp|

## 2.2. 스키마

```sql
CREATE TABLE refresh_tokens (
    id                  BIGINT AUTO_INCREMENT NOT NULL PRIMARY KEY                                           COMMENT '토큰 인덱스',
    refresh_token_key   VARCHAR(255)          NOT NULL                                                       COMMENT '토큰 키',
    refresh_token_value VARCHAR(255)          NOT NULL                                                       COMMENT '토큰 값',
    created_at          TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP                             COMMENT '토큰 생성 날짜',
    updated_at          TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '토큰 수정 날짜'
);
```

# 3. Seller 테이블

## 3.1. 정의

|Key|이름|설명|타입|Null|기본값|
|--|--|--|--|--|--|
|PK|id|테이블 인덱스|bigint|||
||member_id|회원 인덱스|bigint|||
||business_number|사업자 등록번호|varchar(255)|||
||business_name|사업장 이름|varchar(255)|||
||status|셀러 상태|varchar(255)|||
||created_at|셀러 생성 날짜|timestamp||current_timestamp|
||updated_at|셀러 수정 날짜|timestamp||current_timestamp|

- 판매자를 seller로 명명한다.
  - 사업장 운영의 측면에서는 business_owner이나 물건을 판매하는 판매자의 역할에 집중했음
- seller:member는 N:1의 관계를 가진다.
  - 사업자 등록번호:사업장은 1:1 관계
  - 한 명의 회원은 여러 개의 사업자 등록번호를 가질 수 있음
  - 회원이 새로운 사업장 때문에 여러 개의 ID를 관리하는 건 비효율적

## 3.2. 스키마

```sql
CREATE TABLE seller (
     id              BIGINT AUTO_INCREMENT NOT NULL PRIMARY KEY                                           COMMENT '셀러 인덱스',
     member_id       BIGINT                NOT NULL                                                       COMMENT '회원 인덱스',
     business_number VARCHAR(255)          NOT NULL                                                       COMMENT '셀러 사업자 등록번호',
     business_name   VARCHAR(255)          NOT NULL                                                       COMMENT '셀러 상호 이름',
     status          VARCHAR(255)          NOT NULL                                                       COMMENT '셀러 상태',
     created_at      TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP                             COMMENT '셀러 가입 날짜',
     updated_at      TIMESTAMP             NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '셀러 수정 날짜',
     CONSTRAINT seller_member_id FOREIGN KEY (member_id) REFERENCES member(id)
);
```

# 4. Item 테이블

```sql
Table items {
  id bigint [pk, increment, not null] // 테이블 인덱스(PK)
  seller_id bigint [ref: > sellers.id, not null] // 셀러 인덱스
  category_id bigint [ref: > item_categories.id, not null] // 카테고리 인덱스
  name varchar(255) [not null] // 상품 이름
  price bigint [not null] // 상품 가격
  inventory bigint [not null] // 상품 재고
  status varchar(255) [note: 'pre_sale, on_sale, end_of_sale', default: 'pre_sale'] // 상품 상태
  created_at datetime [not null] // 상품 생성 날짜
  updated_at datetime [not null] // 상품 수정 날짜
}
```


# 5. Order 테이블

```sql
Table orders {
  id bigint [pk, increment, not null] // 테이블 인덱스(PK)
  member_id varchar(255) [ref: > members.id, not null] // 회원 인덱스
  order_no varchar(255) // 주문에 부여되는 주문 번호
  payment_method varchar(255) [not null] // 주문 지불 방법
  payment_amount bigint [not null] // 주문 지불 금액
  delivery_cost bigint [not null] // 주문 배송비
  status varchar(255) [note: 'order_completed, order_cancelled', default: 'order_completed'] // 주문 상태
  created_at datetime [not null] // 주문 생성 날짜
  updated_at datetime [not null] // 주문 수정 날짜
}
```

# 6. Order Item 테이블

```sql
Table order_items {
  id bigint [pk, increment, not null] // 테이블 인덱스(PK)
  order_id bigint [ref: > orders.id, not null] // 주문 인덱스
  order_count bigint [default: 1] // 상품 주문 개수
  item_id bigint [not null] // 상품 인덱스
  item_name varchar(255) [not null] // 상품 이름
  item_price bigint [not null] // 상품 가격
  delivery_status varchar(255) [note: 'payment_completed, shipment_preparation, shipped, delivered', default: 'payment_completed'] // 주문 상품 개별 상태
  created_at datetime [not null] // 주문 생성 날짜
  updated_at datetime [not null] // 주문 수정 날짜
}
```
