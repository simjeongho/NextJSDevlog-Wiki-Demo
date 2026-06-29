---
id: study-tracking
type: capability
title: 학습 기록·시각화 (타이머·잔디밭·차트)
status: draft
owner: ""
layer: application
sources:
  - path: raw/requirements/study-tracking-requirements.md
    ref: "§2 R1~R5, §3"
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-TIMER, SCR-STUDY-DASHBOARD, 화면→데이터 요약"
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D1~D4 시스템 결정사항"
traces: []
tags: [devlog, study-log]
last_verified: 2026-06-30
---

## 목적

DevLog의 **학습 시간 측정 → 저장 → 시각화** 업무 능력을 묶는 SPINE 허브.
사용자가 학습 타이머로 시간을 측정해 저장하고, 대시보드(통계 카드·잔디밭·주간 차트)로 추이를 본다.

## 범위 (요구사항 R1~R5)

| # | 기능 | 화면 |
|---|------|------|
| R1 | 학습 타이머로 시간 측정 → DB 저장 | 학습 타이머 |
| R2 | 잔디밭(contribution graph) 26주 시각화 | 대시보드 |
| R3 | 주간 학습 차트(최근 7일) | 대시보드 |
| R4 | 통계 카드(누적·이번 주·연속일수) | 대시보드 |
| R5 | 로그인한 본인 데이터만 | 공통 |

## 구성요소

- **엔티티**: [[entities/study-log]] — 학습 기록 1건(userId·startedAt·durationSeconds·createdAt).
- **쿼리 — 저장**: [[queries/study-session-create]] — 타이머 정지 시 세션 INSERT.
- **쿼리 — 잔디밭**: [[queries/study-daily-map]] — 26주 일자별 학습량 집계.
- **쿼리 — 주간 차트**: [[queries/study-weekly]] — 최근 7일 일자별 학습 시간(분) 집계.
- **쿼리 — 통계**: [[queries/study-stats]] — 누적·이번 주·연속일수 집계.
- **인터페이스**: [[interfaces/study-session-action]] — 타이머→저장 Server Action 경계.
- **정책 — 최소 세션**: [[policies/min-session-duration]] — 60초 미만 세션 저장 거부.
- **정책 — 데이터 격리**: [[policies/user-data-isolation]] — userId 한정·비로그인 리다이렉트.
- **정책 — 통계 기준**: [[policies/study-stats-rules]] — 누적합·이번 주 월요일·streak 정의.
- **결정 — KST 집계**: [[decisions/kst-date-aggregation]] — 일자 집계를 KST 로컬 기준으로.

## 비기능 제약

- 스택: Next.js App Router + TypeScript + Drizzle ORM(PostgreSQL).
- **타이머 = 클라이언트 컴포넌트**(useEffect·useRef·setInterval), **데이터 조회 = Server Component**.
- 저장(쓰기)은 Server Action. 로그인한 본인 데이터만 다룬다(인증 필요).

## 인수 기준 (TDD 시드)

- [ ] 타이머로 측정한 학습 세션이 본인 기록으로 DB에 저장된다.
- [ ] 60초 미만 세션은 저장되지 않는다.
- [ ] 대시보드에 누적·이번 주·연속일수 통계 카드가 표시된다.
- [ ] 26주 잔디밭과 최근 7일 주간 차트가 표시된다.
- [ ] 비로그인 사용자는 대시보드에 접근할 수 없다.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-requirements](../../raw/requirements/study-tracking-requirements.md)
- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
