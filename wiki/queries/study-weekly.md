---
id: study-weekly
type: query
title: 최근 7일 일자별 학습 시간 집계 (주간 차트용)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-DASHBOARD 주간 차트(Weekly Pattern), 화면→데이터 요약 — 주간 집계"
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D2 KST 집계"
code:
  - NextJSDevlog:lib/study-logs.ts
related:
  - "[[entities/study-log]]"
  - "[[capabilities/study-tracking]]"
  - "[[decisions/kst-date-aggregation]]"
tags: [devlog, study-log]
last_verified: 2026-06-30
---

## 하는 일 (평문)

최근 7일의 일자별 학습 시간을 분(minute) 단위로 집계해 반환한다. 주간 차트(Weekly Pattern) 막대그래프 렌더링에 사용된다. 요일 라벨(일~토)과 함께 표시된다.

## 건드리는 테이블·엔티티

- [[entities/study-log]]

## 입출력

- 입력: `userId`(현재 로그인 사용자), 기준 날짜(7일 범위)
- 출력: `{ date: string(YYYY-MM-DD), totalMinutes: number }[]` — 최근 7일, 일자별 학습 시간(분)

## 박힌 업무 규칙

- 날짜 집계 기준: [[decisions/kst-date-aggregation]] (KST 로컬 시각 기준 — UTC 아님)

## 왜 이렇게 짰는가

- 주간 차트는 분 단위 표현이 기획 요건이다(잔디밭은 초 단위, 차트는 분 단위로 구분).

## 코드 위치

- `NextJSDevlog:lib/study-logs.ts`

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
