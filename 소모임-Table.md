# 📋 데이터베이스 테이블 명세서

이 프로젝트에서 사용하는 모든 테이블의 상세 명세를 정리한 문서입니다.

---

## 📑 테이블 목록

- [Member (회원)](#table-member)
- [region (지역)](#table-region)
- [member_region (회원-지역)](#table-member_region)
- [category (관심사)](#table-category)
- [member_interest (회원의 관심사)](#table-member_interest)
- [club (소모임)](#table-club)
- [club_member (소모임 회원)](#table-club_member)
- [club_like (소모임 좋아요)](#table-club_like)

---

## Table: `Member`
> 회원의 기본 정보를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `PRIMARY KEY` | 회원 고유 번호 |
| `member_id` | VARCHAR2(20) | `NOT NULL`, `UNIQUE` | 회원 아이디 |
| `member_pw` | VARCHAR2(60) | `NOT NULL` | 회원 비밀번호 (암호화) |
| `member_nickname` | VARCHAR2(30) | `NOT NULL`, `UNIQUE` | 회원 닉네임 |
| `member_email` | VARCHAR2(60) | `NOT NULL` | 회원 이메일 |
| `member_gender` | CHAR(1) | | 성별 |
| `member_birth` | DATE | | 생년월일 |
| `member_point` | NUMBER | `DEFAULT 0`, `NOT NULL` | 회원 포인트 |
| `member_level` | VARCHAR2(12) | `DEFAULT '기본등급'`, `NOT NULL` | 회원 등급 |
| `member_post` | VARCHAR2(30) | | 직책 또는 자기소개 |
| `member_join` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 가입일 |

---

## Table: `region`
> 지역 마스터 데이터를 관리하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `region_no` | NUMBER | `PRIMARY KEY` | 지역 번호 |
| `region_name` | VARCHAR2(100) | `NOT NULL` | 지역 이름 (e.g., 성남시 분당구) |

---

## Table: `member_region`
> 회원과 지역의 관계(집, 직장 등)를 정의하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `region_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 지역 번호 |
| `region_type` | VARCHAR2(20) | `NOT NULL` | 지역 타입 (집 / 직장) |

---

## Table: `category`
> 관심사 카테고리를 관리하는 테이블 (계층 구조 가능)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `category_no` | NUMBER | `PRIMARY KEY` | 카테고리 번호 |
| `category_name` | VARCHAR2(50) | `NOT NULL` | 카테고리 이름 (운동, 게임 등) |
| `parent_no` | NUMBER | `FK` | 상위 카테고리 번호 |

---

## Table: `member_interest`
> 회원의 관심사를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `category_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 카테고리 번호 |

---

## Table: `club`
> 소모임의 정보를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `club_no` | NUMBER | `PRIMARY KEY` | 소모임 번호 |
| `founder_no` | NUMBER | `FK`, `NOT NULL` | 개설자 회원 번호 |
| `club_name` | VARCHAR2(100) | `NOT NULL` | 소모임 이름 |
| `club_desc` | VARCHAR2(3000) | | 소모임 소개 |
| `club_image_url` | VARCHAR2(255) | | 소모임 대표 이미지 주소 |
| `region_no` | NUMBER | `FK`, `NOT NULL` | 소모임 지역 번호 |
| `category_no` | NUMBER | `FK`, `NOT NULL` | 소모임 카테고리 번호 |
| `club_policy` | VARCHAR2(20) | `NOT NULL` | 가입 정책 (open/approval) |
| `club_join` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 소모임 개설일 |

---

## Table: `club_member`
> 소모임의 회원 목록과 등급을 관리하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `club_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 소모임 번호 |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `club_member_role` | VARCHAR2(20) | `NOT NULL` | 회원 등급 (개설자/운영진/일반) |
| `club_member_join` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 소모임 가입일 |

---

## Table: `club_like`
> 회원이 '좋아요'한 소모임을 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `club_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 소모임 번호 |