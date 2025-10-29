# 데이터베이스 테이블 명세서 (DDL)

- **최종 수정일:** 2025년 10월 20일
- **설명:** 프로젝트에서 사용할 모든 테이블의 최종 DDL(Data Definition Language)입니다. 이 문서를 기준으로 개발을 진행합니다.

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

## 1. 회원 관련 테이블

### Table: MEMBER
- **설명:** 회원의 기본 정보 및 자격 증명을 관리합니다.
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK** | 회원 아이디 |
| `member_pw` | `varchar(60)` | **NN** | 비밀번호 (암호화 저장) |
| `member_nickname` | `varchar(30)` | **NN, UQ** | 닉네임 |
| `member_email` | `varchar(30)` | **NN** | 이메일 |
| `member_gender` | `char(3)` | | 성별 |
| `member_birth` | `date` | | 생년월일 |
| `member_point` | `int` | **NN**, `Def: 0` | 보유 포인트 |
| `member_level` | `varchar(12)` | `Def: '일반회원'` | 회원 등급 (일반회원, 관리자) |
| `member_join` | `timestamp` | **NN**, `Def: systimestamp` | 가입일 |
| `member_authority`| `char(1)` | **NN**, `Def: 'n'` | 모임 개설 권한 (y/n) |

### Table: MEMBER_REGION
- **설명:** 회원의 관심 지역 (N:M 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK, NN, FK** | 회원 아이디 |
| `region_no` | `int` | **PK, NN, FK** | 지역 번호 |
| `region_type` | `varchar(18)` | | 지역 구분 (내 집, 내 직장 등) |

### Table: MEMBER_CATEGORY
- **설명:** 회원의 관심 카테고리 (N:M 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK, NN, FK** | 회원 아이디 |
| `category_no` | `int` | **PK, NN, FK** | 카테고리 번호 |

### Table: MEMBER_PROFILE
- **설명:** 회원의 프로필 이미지 (1:1 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK, NN, UQ, FK** | 회원 아이디 |
| `attachment_no` | `int` | **PK, NN, UQ, FK** | 첨부파일 번호 |

### Table: CERT
- **설명:** 이메일 인증번호 관리를 위한 임시 테이블
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `cert_email` | `varchar(60)` | **PK** | 이메일 |
| `cert_number` | `char(6)` | **NN** | 인증번호 |
| `cert_time` | `timestamp` | **NN**, `Def: systimestamp` | 인증 시도 시간 |

### Table: POINT_USE
- **설명:** 포인트 사용 내역 (모임 개설 등)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `use_no` | `int` | **PK** | 사용 내역 번호 (시퀀스) |
| `use_id` | `varchar(20)` | **NN, FK** | 사용자 ID |
| `use_type` | `varchar(30)` | **NN** | 사용 유형 (예: '모임개설') |
| `use_time` | `timestamp` | **NN**, `Def: systimestamp` | 사용 시간 |

---

## 2. 소모임 관련 테이블

### Table: CLUB
- **설명:** 소모임의 핵심 정보를 관리합니다.
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `club_no` | `int` | **PK** | 소모임 식별 번호 (시퀀스) |
| `club_leader` | `varchar(20)` | **NN, FK** | 모임장 ID (`member_id`) |
| `club_name` | `varchar(100)` | **NN** | 소모임 이름 |
| `club_introduce`| `text` | | 소모임 소개글 |
| `club_region` | `int` | **NN, FK** | 소모임 대표 지역 번호 |
| `club_category` | `int` | **NN, FK** | 소모임 카테고리 번호 |
| `club_open` | `char(1)` | **NN**, `Def: 'Y'` | 가입 정책 (Y: 공개, N: 승인제) |
| `club_join` | `timestamp` | `Def: systimestamp` | 소모임 개설일 |
| `club_profile`| `int` | **FK** | 소모임 대표 프로필 (첨부파일 번호) |
| `club_like` | `int` | `Def: 0` | 소모임 좋아요(찜) 수 (카운트) |

### Table: CLUB_MEMBER
- **설명:** 소모임에 가입한 회원 목록 (N:M 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `club_no` | `int` | **PK, NN, FK** | 소모임 번호 |
| `club_member` | `varchar(20)` | **PK, NN, FK** | 가입한 회원 ID |
| `club_member_role`| `varchar(30)` | **NN**, `Def: '일반회원'` | 회원 등급 (모임장, 운영진, 일반) |
| `club_member_join`| `timestamp` | `Def: systimestamp` | 소모임 가입일 |

### Table: CLUB_LIKE
- **설명:** 회원이 찜한 소모임 목록 (N:M 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK, NN, FK** | 회원 ID |
| `club_no` | `int` | **PK, NN, FK** | 소모임 번호 |

---

## 3. 컨텐츠 관련 테이블 (게시판)

### Table: BOARD
- **설명:** 소모임 내 게시글
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `board_no` | `int` | **PK** | 게시글 번호 (시퀀스) |
| `board_club` | `int` | **NN, FK** | 소속된 소모임 번호 |
| `board_writer` | `varchar(20)` | **FK** | 작성자 ID (`member_id`) |
| `board_notice` | `char(1)` | **NN**, `Def: 'N'` | 공지글 여부 (Y/N) |
| `board_title` | `varchar(300)`| **NN** | 게시글 제목 |
| `board_content` | `text` | **NN** | 게시글 내용 |
| `board_wtime` | `timestamp` | **NN**, `Def: systimestamp`| 작성 시간 |
| `board_etime` | `timestamp` | | 수정 시간 |
| `board_read` | `int` | **NN**, `Def: 0` | 조회수 |
| `board_like` | `int` | `Def: 0` | 좋아요 수 (카운트) |
| `board_comment` | `int` | `Def: 0` | 댓글 수 (카운트) |

### Table: BOARD_LIKE
- **설명:** 게시글 좋아요 (N:M 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK, NN, FK** | 회원 ID |
| `board_no` | `int` | **PK, NN, FK** | 게시글 번호 |

### Table: REPLY
- **설명:** 게시글 댓글
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `reply_no` | `int` | **PK** | 댓글 번호 (시퀀스) |
| `reply_writer` | `varchar(20)` | **FK** | 작성자 ID (`member_id`) |
| `reply_target` | `int` | **NN, FK** | 원본 게시글 번호 (`board_no`) |
| `reply_content` | `varchar(1500)`| **NN** | 댓글 내용 |
| `reply_wtime` | `timestamp` | **NN**, `Def: systimestamp`| 작성 시간 |
| `reply_etime` | `timestamp` | | 수정 시간 |

---

## 4. 컨텐츠 관련 테이블 (정모)

### Table: EVENT
- **설명:** 소모임 내 정모(이벤트)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `event_no` | `int` | **PK** | 정모 번호 (시퀀스) |
| `event_club` | `int` | **FK** | 소속된 소모임 번호 |
| `event_writer` | `varchar(20)` | **FK** | 작성자 ID (`member_id`) |
| `event_title` | `varchar(300)`| **NN** | 정모 제목 |
| `event_content` | `text` | **NN** | 정모 내용 |
| `event_region_x`| `number` | **NN** | 지도 X좌표 (경도) |
| `event_region_y`| `number` | **NN** | 지도 Y좌표 (위도) |
| `event_date` | `timestamp` | **NN** | 정모 날짜 및 시간 |
| `event_wtime` | `timestamp` | **NN**, `Def: systimestamp`| 작성 시간 |
| `event_etime` | `timestamp` | | 수정 시간 |
| `event_max_people`| `int` | **NN**, `Def: 0` | 최대 모집 인원 |
| `event_address` | `varchar(60)` | **NN**, `Def: '미정'`| 상세 주소 (텍스트) |
| `event_attend` | `int` | **NN**, `Def: 0` | 현재 참석 인원 (카운트) |

### Table: EVENT_ATTENDEE
- **설명:** 정모 참석자 목록 (N:M 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `member_id` | `varchar(20)` | **PK, NN, FK** | 회원 ID |
| `event_no` | `int` | **PK, NN, FK** | 정모 번호 |

### Table: EVENT_IMAGE
- **설명:** 정모 대표 이미지 (1:1 관계)
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `event_no` | `int` | **PK, NN, FK** | 정모 번호 |
| `attachment_no` | `int` | **PK, NN, FK** | 첨부파일 번호 |

---

## 5. 마스터 데이터 및 파일

### Table: ATTACHMENT
- **설명:** 사이트 전체의 첨부파일
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `attachment_no` | `int` | **PK** | 첨부파일 번호 (시퀀스) |
| `attachment_name` | `varchar(255)`| **NN** | 파일 원본명 |
| `attachment_size` | `int` | **NN** | 파일 크기 (bytes) |
| `attachment_type` | `varchar(100)`| **NN** | 파일 유형 (MIME-Type) |
| `attachment_time` | `timestamp` | **NN**, `Def: systimestamp`| 업로드 시간 |

### Table: REGION
- **설명:** 지역 마스터 테이블
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `region_no` | `int` | **PK** | 지역 번호 (시퀀스) |
| `region_name` | `varchar(100)`| **NN** | 전체 지역명 (예: 서울특별시 강남구) |
| `region_depth1` | `varchar(30)` | | 대분류 (예: 서울특별시) |
| `region_depth2` | `varchar(30)` | | 중분류 (예: 강남구) |

### Table: CATEGORY
- **설명:** 카테고리 마스터 테이블
| 컬럼명 | 데이터 타입 | 제약조건 | 비고 |
| :--- | :--- | :--- | :--- |
| `category_no` | `int` | **PK** | 카테고리 번호 (시퀀스) |
| `category_name` | `varchar(30)` | **NN, UQ** | 카테고리명 (예: 운동/스포츠) |

---

## 6. 관계 정의 (Relationships)

- **회원 관련**
  - `MEMBER_REGION.member_id` > `MEMBER.member_id` [delete: cascade]
  - `MEMBER_REGION.region_no` > `REGION.region_no` [delete: cascade]
  - `MEMBER_CATEGORY.member_id` > `MEMBER.member_id` [delete: cascade]
  - `MEMBER_CATEGORY.category_no` > `CATEGORY.category_no` [delete: cascade]
  - `MEMBER_PROFILE.member_id` > `MEMBER.member_id` [delete: cascade]
  - `MEMBER_PROFILE.attachment_no` > `ATTACHMENT.attachment_no` [delete: cascade]
  - `POINT_USE.use_id` > `MEMBER.member_id` [delete: cascade]

- **소모임 관련**
  - `CLUB.club_leader` > `MEMBER.member_id`
  - `CLUB.club_region` > `REGION.region_no`
  - `CLUB.club_category` > `CATEGORY.category_no`
  - `CLUB.club_profile` > `ATTACHMENT.attachment_no` [delete: set null]
  - `CLUB_MEMBER.club_no` > `CLUB.club_no` [delete: cascade]
  - `CLUB_MEMBER.club_member` > `MEMBER.member_id` [delete: cascade]
  - `CLUB_LIKE.member_id` > `MEMBER.member_id` [delete: cascade]
  - `CLUB_LIKE.club_no` > `CLUB.club_no` [delete: cascade]

- **게시판/댓글 관련**
  - `BOARD.board_club` > `CLUB.club_no` [delete: cascade]
  - `BOARD.board_writer` > `MEMBER.member_id` [delete: set null]
  - `BOARD_LIKE.member_id` > `MEMBER.member_id` [delete: cascade]
  - `BOARD_LIKE.board_no` > `BOARD.board_no` [delete: cascade]
  - `REPLY.reply_writer` > `MEMBER.member_id` [delete: set null]
  - `REPLY.reply_target` > `BOARD.board_no` [delete: cascade]

- **정모 관련**
  - `EVENT.event_club` > `CLUB.club_no` [delete: set null]
  - `EVENT.event_writer` > `MEMBER.member_id` [delete: set null]
  - `EVENT_ATTENDEE.member_id` > `MEMBER.member_id` [delete: cascade]
  - `EVENT_ATTENDEE.event_no` > `EVENT.event_no` [delete: cascade]
  - `EVENT_IMAGE.event_no` > `EVENT.event_no` [delete: cascade]
  - `EVENT_IMAGE.attachment_no` > `ATTACHMENT.attachment_no` [delete: cascade]