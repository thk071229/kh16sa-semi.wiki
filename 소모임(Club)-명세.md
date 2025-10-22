# 기능 명세: 소모임 등록 (POST /club/add)

- **작성일:** 2025년 10월 22일
- **설명:** 사용자가 소모임 생성 폼을 제출했을 때 (`POST /club/add`)의 서버 측 동작 흐름을 정의합니다.

---

## 1. Controller (`ClubController`)

요청을 받아 파라미터를 처리하고 서비스 레이어로 전달합니다.

-   **요청 수신:** 사용자가 폼을 제출하면 `POST /club/add` 요청이 `ClubController`의 `add` 메소드로 전달됩니다.
-   **파라미터 바인딩:**
    -   `@ModelAttribute ClubDto clubDto`: 폼 데이터 (모임 이름, 소개 등)가 `ClubDto` 객체에 매핑됩니다.
    -   `HttpSession session`: 현재 사용자의 세션 객체가 주입됩니다.
    -   `@RequestParam String regionName`: 폼에서 전송된 `regionName` (지역명)을 별도로 받습니다.
-   **로그인 검증:**
    -   `session`에서 `loginId`를 조회합니다.
    -   `loginId`가 `null`이면, 로그인 페이지(`WEB-INF/views/member/login.jsp`)로 이동시킵니다.
    -   `loginId`가 존재하면, 다음 단계를 진행합니다.
-   **모임장 정보 설정:** `clubDto.setClubLeader(loginId)`를 호출하여 DTO에 현재 로그인한 사용자를 '모임장'으로 설정합니다.
-   **서비스 호출:** `clubService.createClub(clubDto, regionName)`를 호출하여 핵심 로직을 `ClubService`에 위임합니다.

---

## 2. Service (`ClubService` & `@Transactional`)

`@Transactional` 어노테이션으로 인해 모든 DB 작업이 하나의 트랜잭션으로 묶여 실행됩니다.

-   **지역 번호 처리:** `regionService.createRegion(regionName)`을 호출하여, `regionName`에 해당하는 `regionNo`를 가져오거나 새로 생성합니다.
-   **DTO 데이터 설정 (1):** `clubDto.setClubRegion(regionNo)`를 호출하여 DTO에 `regionNo`를 저장합니다.
-   **시퀀스 발급:** `clubDao.sequence()`를 호출하여 `club_seq`에서 새로운 모임 번호(`clubNo`)를 발급받습니다.
-   **DTO 데이터 설정 (2):** `clubDto.setClubNo(clubNo)`를 호출하여 DTO에 발급된 `clubNo`를 저장합니다.
-   **DB 작업 (1) - 모임 생성:**
    -   `clubDao.insert(clubDto)`가 호출됩니다.
    -   `club` 테이블에 `clubNo`, `clubLeader` (loginId), `clubName`, `clubRegion` 등 모임 기본 정보가 INSERT됩니다.
-   **DB 작업 (2) - 모임장 등록:**
    -   `ClubMemberDto` 객체가 생성됩니다.
    -   이 객체에 `clubNo`, `loginId` (모임원 ID), `'모임장'` (역할) 정보가 설정됩니다.
    -   `clubMemberDao.insert(clubMemberDto)`가 호출됩니다.
    -   `club_member` 테이블에 해당 모임의 모임장 정보가 INSERT됩니다.
-   **트랜잭션 종료:**
    -   위 5, 6번 DB 작업이 모두 성공하면, 트랜잭션이 **Commit**되어 변경 사항이 DB에 영구 저장됩니다.
    -   만약 INSERT 과정 중 하나라도 실패하면, 모든 작업이 **Rollback**되어 모임 생성 및 모임장 등록이 모두 취소됩니다.

---

## 3. Controller: 결과 반환

-   **서비스 완료:** `ClubService`가 예외 없이 성공적으로 완료되면, `ClubController`는 `redirect:addFinish` 문자열을 반환합니다.
-   **페이지 이동:** 사용자의 브라우저는 `GET /club/addFinish` 경로로 리다이렉트되어 '소모임 생성 완료' 페이지를 보게 됩니다.