---
id: study-session-action
type: interface
title: 학습 세션 저장 Server Action
status: draft
layer: application
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-TIMER 동작 — 정지 시 세션 저장, 화면→데이터 요약 — 학습 세션 저장"
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D1 최소 학습 시간, D4 본인 격리"
code:
  - NextJSDevlog:lib/actions.ts
related:
  - "[[capabilities/study-tracking]]"
  - "[[queries/study-session-create]]"
  - "[[entities/study-log]]"
  - "[[policies/min-session-duration]]"
  - "[[policies/user-data-isolation]]"
tags: [devlog, study-log, server-action]
last_verified: 2026-06-30
---

## 프로토콜

Next.js Server Action (POST). 타이머(클라이언트 컴포넌트)가 정지 시 호출한다.

## 요청·응답 스키마

- 요청: `{ startedAt: timestamp, durationSeconds: integer }`
- 응답: 저장 성공 | 오류(최소 시간 미만·미인증 등)

## 시퀀스

1. 타이머 정지 → 클라이언트가 `startedAt`, `durationSeconds` 전송.
2. Server Action 수신 → 입력 검증: `durationSeconds` < 60초이면 저장 거부([[policies/min-session-duration]]).
3. 현재 세션의 `userId`로 본인 귀속 확인([[policies/user-data-isolation]]).
4. [[queries/study-session-create]] 호출 → DB INSERT.
5. 결과 반환.

## 에러 처리

- 미인증(비로그인) 요청: 오류 반환 (→ [[policies/user-data-isolation]]).
- 최소 학습 시간 미만(60초 미만): 저장 거부 (→ [[policies/min-session-duration]]).

## 외부 시스템 / 소유자

- 시스템: NextJSDevlog App Router / 소유자: 미정

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
