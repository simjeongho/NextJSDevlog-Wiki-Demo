---
id: study-stats
type: query
title: 학습 통계 집계 (누적·이번 주·연속일수)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-DASHBOARD 통계 카드 3개, 화면→데이터 요약 — 통계 집계"
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D2 KST 집계, D3 통계 기준"
code:
  - NextJSDevlog:lib/study-logs.ts
related:
  - "[[entities/study-log]]"
  - "[[capabilities/study-tracking]]"
  - "[[policies/study-stats-rules]]"
  - "[[decisions/kst-date-aggregation]]"
tags: [devlog, study-log]
last_verified: 2026-06-30
---

## 하는 일 (평문)

로그인한 사용자의 학습 통계 3종을 집계해 반환한다. 대시보드 상단의 통계 카드 3개(누적 학습 시간·이번 주 학습 시간·연속 학습 일수)에 표시된다.

## 건드리는 테이블·엔티티

- [[entities/study-log]]

## 입출력

- 입력: `userId`(현재 로그인 사용자), 기준 날짜(이번 주 범위·streak 계산 기준)
- 출력:
  - `totalSeconds`: 가입 이후 누적 학습 시간(초)
  - `weekSeconds`: 이번 주 학습 시간(초, 월요일 00:00 기준)
  - `streakDays`: 오늘부터 거꾸로 연속으로 학습한 일수 (학습량 0인 날에서 종료)

## 박힌 업무 규칙

- 계산 기준 전반: [[policies/study-stats-rules]] (누적합·월요일 기준 주간·streak 정의)
- 날짜 집계 기준: [[decisions/kst-date-aggregation]] (KST 로컬 시각 기준)

## 왜 이렇게 짰는가

- 대시보드 통계 카드는 서버 컴포넌트에서 서버 사이드 조회로 표시(기획 요건).

## 코드 위치

- `NextJSDevlog:lib/study-logs.ts`

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
