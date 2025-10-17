# 📋 데이터베이스 테이블 명세서 (최종)

이 프로젝트에서 사용하는 모든 테이블의 상세 명세를 정리한 문서입니다.

---

### ERD Diagram

### ➡️ [수정 가능한 원본 다이어그램 바로가기 (dbdiagram.io)](https://dbdiagram.io/d/68c3a6bc841b2935a62bf6cd)

---

# 📌 프로젝트 기획 (Miro Board)

프로젝트의 전체적인 기능 흐름과 아이디어를 정리한 보드입니다.

### Miro Board Flowchart

![Miro Board](이미지 주소를 여기에 붙여넣으세요)

> **💡 이미지가 작게 보이면 클릭해서 원본 크기로 볼 수 있습니다.**

### ➡️ [수정 가능한 원본 Miro 보드 바로가기](https://miro.com/welcomeonboard/eGRnZXZlYzNCdVQ1K1Z6VWE3b0gzaU1LMlEzTE05R0xkd0w4d2dINXNIOXBPSmN5MzBFeHN6NDJYMzR3WHR2WWJrUHJlMy9pOWN6azVPa1FmdkE3UEJKSTdxMWR3Z20vbWEzTFptaFMwSDdmdnExalNobDJOdTRLNDFXSTZkOUlyVmtkMG5hNDA3dVlncnBvRVB2ZXBnPT0hdjE=?share_link_id=479260246396)

---

## 📑 테이블 목록

### 회원 관련
- [MEMBER (회원)](#table-member)
- [MEMBER_REGION (회원-지역)](#table-member_region)
- [MEMBER_INTEREST (회원의 관심사)](#table-member_interest)

### 소모임 관련
- [CLUB (소모임)](#table-club)
- [CLUB_MEMBER (소모임 회원)](#table-club_member)
- [CLUB_LIKE (소모임 좋아요)](#table-club_like)

### 컨텐츠 관련
- [BOARD (게시글)](#table-board)
- [COMMENTS (댓글)](#table-comments)
- [BOARD_LIKE (게시글 좋아요)](#table-board_like)
- [PHOTO_ALBUM (사진첩)](#table-photo_album)

### 파일 및 마스터 데이터
- [ATTACHMENT (첨부파일)](#table-attachment)
- [REGION (지역)](#table-region)
- [CATEGORY (관심사)](#table-category)

---

## Table: `MEMBER`
> 회원의 기본 정보를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `PRIMARY KEY` | 회원 고유 번호 |
| `member_id` | VARCHAR2(20) | `NOT NULL`, `UNIQUE` | 회원 아이디 |
| `member_pw` | VARCHAR2(60) | `NOT NULL` | 회원 비밀번호 (암호화) |
| `member_nickname` | VARCHAR2(30) | `NOT NULL`, `UNIQUE` | 회원 닉네임 |
| `member_email` | VARCHAR2(60) | `NOT NULL` | 회원 이메일 |
| `gender` | CHAR(1) | | 성별 (M/F) |
| `birth` | DATE | | 생년월일 |
| `point` | NUMBER | `DEFAULT 0`, `NOT NULL` | 회원 포인트 |
| `member_level` | VARCHAR2(12) | `DEFAULT '기본등급'`, `NOT NULL` | 회원 등급 |
| `member_post` | VARCHAR2(30) | | 직책 또는 자기소개 |
| `member_join` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 가입일 |
| `profile_attach_no`| NUMBER | `FK` (ON DELETE SET NULL) | 프로필 사진 첨부파일 번호 |

---

## Table: `MEMBER_REGION`
> 회원과 지역의 관계(집, 직장 등)를 정의하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `region_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 지역 번호 |
| `region_type` | VARCHAR2(20) | `NOT NULL` | 지역 타입 (집 / 직장) |

---

## Table: `MEMBER_INTEREST`
> 회원의 관심사를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `category_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 카테고리 번호 |

---

## Table: `CLUB`
> 소모임의 정보를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `club_no` | NUMBER | `PRIMARY KEY` | 소모임 번호 |
| `founder_no` | NUMBER | `FK`, `NOT NULL` | 개설자 회원 번호 |
| `club_name` | VARCHAR2(100) | `NOT NULL` | 소모임 이름 |
| `club_desc` | CLOB | | 소모임 소개 |
| `region_no` | NUMBER | `FK`, `NOT NULL` | 소모임 지역 번호 |
| `category_no` | NUMBER | `FK`, `NOT NULL` | 소모임 카테고리 번호 |
| `club_policy` | VARCHAR2(20) | `NOT NULL` | 가입 정책 (open/approval) |
| `club_join` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 소모임 개설일 |
| `club_attach_no`| NUMBER | `FK` (ON DELETE SET NULL) | 소모임 대표 사진 첨부파일 번호 |

---

## Table: `CLUB_MEMBER`
> 소모임의 회원 목록과 등급을 관리하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `club_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 소모임 번호 |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `club_member_role` | VARCHAR2(20) | `NOT NULL` | 회원 등급 (개설자/운영진/일반) |
| `club_member_join` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 소모임 가입일 |

---

## Table: `CLUB_LIKE`
> 회원이 '좋아요'한 소모임을 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `club_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 소모임 번호 |

---

## Table: `BOARD`
> 게시글 정보를 저장하는 테이블 (소모임/전체 겸용)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `board_no` | NUMBER | `PRIMARY KEY` | 게시글 고유 번호 |
| `club_no` | NUMBER | `FK` (ON DELETE CASCADE) | 소모임 번호 (전체 게시판 글은 NULL) |
| `board_writer` | NUMBER | `FK` (ON DELETE SET NULL) | 작성자 회원 번호 |
| `board_category`| VARCHAR2(30) | `NOT NULL` | 게시판 종류 (공지사항, 자유글 등) |
| `board_title` | VARCHAR2(300) | `NOT NULL` | 게시글 제목 |
| `board_content` | CLOB | `NOT NULL` | 게시글 내용 |
| `board_wtime` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 작성 시간 |
| `board_etime` | TIMESTAMP | | 수정 시간 |
| `board_read` | NUMBER | `DEFAULT 0`, `NOT NULL` | 조회수 |

---

## Table: `COMMENTS`
> 댓글 정보를 저장하는 테이블 (COMMENT는 예약어일 수 있어 복수형 권장)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `comment_no`| NUMBER | `PRIMARY KEY` | 댓글 고유 번호 |
| `board_no` | NUMBER | `FK` (ON DELETE CASCADE) | 원본 게시글 번호 |
| `comment_writer`| NUMBER | `FK` (ON DELETE SET NULL) | 작성자 회원 번호 |
| `comment_content`| VARCHAR2(3000)| `NOT NULL` | 댓글 내용 |
| `parent_comment_no`| NUMBER | `FK` (ON DELETE CASCADE) | 대댓글일 경우 부모 댓글 번호 |
| `comment_wtime`| TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 작성 시간 |

---

## Table: `BOARD_LIKE`
> 회원이 '좋아요'한 게시글을 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `member_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 회원 번호 |
| `board_no` | NUMBER | `FK`, `PK`, `NOT NULL` | 게시글 번호 |

---

## Table: `PHOTO_ALBUM`
> 사진첩 게시글 정보를 저장하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `album_no` | NUMBER | `PRIMARY KEY` | 사진첩 게시글 고유 번호 |
| `club_no` | NUMBER | `FK` (ON DELETE CASCADE) | 이 사진첩이 속한 소모임 번호 |
| `album_writer` | NUMBER | `FK` (ON DELETE SET NULL) | 작성자 회원 번호 |
| `album_title` | VARCHAR2(300) | `NOT NULL` | 사진첩 제목 |
| `album_content` | VARCHAR2(4000) | | 사진첩 설명 |
| `album_wtime` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 작성 시간 |

---

## Table: `ATTACHMENT`
> 모든 첨부파일 정보를 통합 관리하는 마스터 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `attachment_no` | NUMBER | `PRIMARY KEY` | 첨부파일 고유 번호 |
| `board_no` | NUMBER | `FK` (ON DELETE CASCADE) | 일반 게시글 번호 (다른 곳 파일이면 NULL) |
| `album_no` | NUMBER | `FK` (ON DELETE CASCADE) | 사진첩 게시글 번호 (다른 곳 파일이면 NULL) |
| `attachment_url` | VARCHAR2(255) | `NOT NULL` | 웹 접근 가능 경로/URL |
| `attachment_name` | VARCHAR2(255) | `NOT NULL` | 사용자가 올린 원본 파일명 |
| `attachment_size` | NUMBER | `NOT NULL` | 파일 크기 (byte) |
| `attachment_type` | VARCHAR2(100)| `NOT NULL` | 파일 MIME 타입 |
| `attachment_time` | TIMESTAMP | `DEFAULT SYSTIMESTAMP` | 업로드 시간 |

---

## Table: `REGION`
> 지역 마스터 데이터를 관리하는 테이블

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `region_no` | NUMBER | `PRIMARY KEY` | 지역 번호 |
| `region_name` | VARCHAR2(100) | `NOT NULL` | 지역 이름 (e.g., 성남시 분당구) |

---

## Table: `CATEGORY`
> 관심사 카테고리를 관리하는 테이블 (계층 구조 가능)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `category_no` | NUMBER | `PRIMARY KEY` | 카테고리 번호 |
| `category_name` | VARCHAR2(50) | `NOT NULL` | 카테고리 이름 (운동, 게임 등) |
| `parent_no` | NUMBER | `FK` | 상위 카테고리 번호 |