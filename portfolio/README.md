# 정윤서 | 백엔드 · 보안 운영 포트폴리오

서비스를 만들며 **인증·권한·중복 방지·접속 상태**를 직접 다뤘습니다.
이 문서는 Git 커밋으로 확인되는 본인 작업을 중심으로 정리했습니다.

| 프로젝트 | 기간 | 역할 | 저장소 |
| --- | --- | --- | --- |
| 하루한개(Haru) - 일일 목표 관리 앱 | 2026.06 ~ 2026.09 (교육 수료 후에도 지속) | 담당 도메인 ERD·API 설계, 백엔드 구현 | [haru-backend](https://github.com/team5-haru-todo/haru-backend) |
| Egg-flow - 협업형 Web IDE | 2026.05 ~ 2026.06 | 팀장, 프로젝트·권한 도메인 | [web-ide-backend](https://github.com/exerciseprojectkiki/web-ide-backend) |

---

## 1. 하루한개(Haru)

`Java 17` `Spring Boot` `Spring Security` `PostgreSQL` `Flyway` `Firebase Admin SDK/FCM`

사용자 인터뷰(45명 이상)를 바탕으로 담당 도메인의 ERD와 API를 설계하고 백엔드를 구현했으며, 교육 과정 수료(2026.07) 후에도 개발을 이어갔습니다.

### 1-1. 위젯 전용 토큰: 회전과 재사용 탐지

홈 화면 위젯에 로그인 토큰과 분리된 전용 토큰을 두기 위해, 발급·회전 API를 만들었습니다.

```mermaid
flowchart TD
    A[회전 요청] --> B{토큰 해시 조회}
    B -- 없음 --> X[거부]
    B -- 있음 --> C{만료?}
    C -- 예 --> X
    C -- 아니오 --> D{상태가 ACTIVE?}
    D -- 아니오: 재사용 --> E[같은 family 전체 폐기] --> X
    D -- 예 --> F[기존 토큰 ROTATED, 새 토큰 발급]
```

- `SecureRandom`으로 생성하고, DB에는 원문 대신 **SHA-256 해시**만 저장
- 이미 사용한 토큰이 다시 들어오면 탈취 가능성으로 보고 **같은 계열(family) 전체를 폐기**
- 폐기는 `REQUIRES_NEW` 트랜잭션으로 분리해, 요청이 예외로 롤백돼도 폐기 결과는 유지

코드: [WidgetTokenService](https://github.com/team5-haru-todo/haru-backend/blob/develop/src/main/java/com/haru/backend/auth/token/WidgetTokenService.java) · [ReuseHandler](https://github.com/team5-haru-todo/haru-backend/blob/develop/src/main/java/com/haru/backend/auth/token/WidgetTokenReuseHandler.java) · [PR #48](https://github.com/team5-haru-todo/haru-backend/pull/48)

### 1-2. 푸시 알림과 중복 발송 방지

- FCM 디바이스 토큰 저장 API, 오전 9시·오후 9시 예약 알림 구현
- `(토큰, 알림 종류, 발송일)` 발송 이력과 UNIQUE 제약으로 **같은 날 재발송 차단**
- 발송 이력 저장소 테스트 작성

코드: [FcmService](https://github.com/team5-haru-todo/haru-backend/blob/develop/src/main/java/com/haru/backend/fcm/FcmService.java) · [Scheduler](https://github.com/team5-haru-todo/haru-backend/blob/develop/src/main/java/com/haru/backend/devicetoken/service/DeviceTokenReminderScheduler.java) · [PR #37](https://github.com/team5-haru-todo/haru-backend/pull/37)

### 1-3. 캘린더 조회 API

완료 기록을 조회 전용으로 분리한 캘린더 API를 구현했습니다.

---

## 2. Egg-flow (팀장)

`Java` `Spring Boot` `Spring Security` `JPA` `WebSocket/STOMP`

### 담당 기능
- **프로젝트·멤버 관리**: OWNER / EDITOR / VIEWER 역할과 소유자 검증
- **이메일 초대**: 만료 시간이 있는 초대 토큰, 초대받은 이메일과 수락 계정의 일치 확인
- **관리자 대시보드 API**: ADMIN 역할 확인 후 사용자·프로젝트·접속 현황 조회
- **접속 상태(Presence)**: WebSocket 연결이 끊기면 상태 정리, 여러 탭을 쓰는 경우 마지막 연결이 끊길 때만 해제하도록 처리(테스트 작성)
- **댓글 API**, Google OAuth 콜백 오류 처리

코드: [초대 서비스](https://github.com/exerciseprojectkiki/web-ide-backend/blob/HEAD/src/main/java/com/team5/web_ide/domain/invite/service/ProjectInviteService.java) · [접속 연결 관리](https://github.com/exerciseprojectkiki/web-ide-backend/blob/HEAD/src/main/java/com/team5/web_ide/domain/presence/service/PresenceConnectionRegistry.java) · [관리자 서비스](https://github.com/exerciseprojectkiki/web-ide-backend/blob/HEAD/src/main/java/com/team5/web_ide/domain/admin/service/AdminService.java)

---

## 3. 돌아보며: 보안 관점의 개선 과제

| 현재 한계 | 개선 방향 |
| --- | --- |
| Egg-flow 일부 API가 요청자 ID를 요청 값으로 받음 | 인증 토큰에서 사용자 식별, 기본 접근 정책을 차단으로 전환 |
| 위젯 토큰 동시 회전에 대한 잠금이 없음 | 조건부 UPDATE 또는 비관적 잠금 |
| 알림 중복 확인과 발송이 원자적이지 않음 | 발송 전에 이력을 먼저 선점 |

## 직무와의 연결

| 담당업무 | 관련 경험 |
| --- | --- |
| 접근제어·계정관리 | 역할 기반 권한, 관리자 API, 토큰 회전·폐기 |
| 이슈 및 변경 관리 | 팀장으로 일정·이슈 조율, PR 기반 협업, Flyway로 DB 변경 이력 관리 |
| 취약점 진단 | 위 개선 과제처럼 본인 프로젝트의 인증 약점을 점검 |
