---
id: study-stats
type: query
title: 학습 통계 집계 (누적·이번 주·연속일수)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-DASHBOARD 통계 카드 3개, 화면→데이터 요약 — 통계 집계"
code:
  - NextJSDevlog:lib/study-logs.ts
related:
  - "[[entities/study-log]]"
  - "[[capabilities/study-tracking]]"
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
  - `weekSeconds`: 이번 주 학습 시간(초, 주 시작 기준)
  - `streakDays`: 오늘부터 거꾸로 연속으로 학습한 일수

## 박힌 업무 규칙

- streak 정의(연속 학습 일수 계산 기준)와 주 시작 기준(월요일 vs 일요일)은 회의 결정 예정.

## 왜 이렇게 짰는가

- 대시보드 통계 카드는 서버 컴포넌트에서 서버 사이드 조회로 표시(기획 요건).

## 코드 위치

- `NextJSDevlog:lib/study-logs.ts`
