---
id: study-log
type: entity
title: 학습 기록 (Study Log)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-TIMER 저장 입력, 화면→데이터 요약"
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D1 최소 학습 시간, D4 본인 귀속"
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D3 — userId를 세션 사용자로 귀속"
code:
  - NextJSDevlog:lib/db/schema.ts
related:
  - "[[capabilities/study-tracking]]"
  - "[[entities/user]]"
tags: [devlog, study-log]
last_verified: 2026-06-30
---

## 업무적 의미

DevLog에서 학습자가 타이머로 측정한 학습 세션 1건. 로그인한 본인의 데이터로만 귀속된다.

## 속성

| 속성 | 타입 | 필수 | 설명 |
|------|------|------|------|
| userId | string | ✅ | 기록 소유자(로그인 사용자). 현재 세션 사용자([[entities/user]])의 id로 귀속. 본인 귀속 식별자. |
| startedAt | timestamp | ✅ | 학습 시작 시각. 타이머 시작 시점. |
| durationSeconds | integer | ✅ | 학습 지속 시간(초). 타이머 경과 시간. |
| createdAt | timestamp | ✅ | 기록 생성 시각. 저장 시 시스템이 채운다(파생 필드). |

## 불변 규칙

- 로그인한 본인의 기록으로만 귀속된다(`userId` = 현재 세션 사용자). → [[policies/user-data-isolation]]
- 최소 학습 시간(60초) 미만인 세션은 저장되지 않는다. → [[policies/min-session-duration]]

## 관계

- 저장: [[queries/study-session-create]]
- 집계(잔디밭): [[queries/study-daily-map]]
- 집계(주간): [[queries/study-weekly]]
- 집계(통계): [[queries/study-stats]]
- 쓰기 진입점: [[interfaces/study-session-action]]

## 사용처

- [[capabilities/study-tracking]]

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
