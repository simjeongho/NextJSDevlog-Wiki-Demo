---
id: study-daily-map
type: query
title: 일자별 학습량 집계 (잔디밭용, 26주)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-DASHBOARD 잔디밭(Activity Graph), 화면→데이터 요약 — 일자별 학습량 집계"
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

지난 26주(약 182일)의 일자별 학습 시간 합계를 반환한다. 잔디밭(Activity Graph) 셀 렌더링에 사용된다. 반환 형태는 일자 키(YYYY-MM-DD)별 `durationSeconds` 합산 맵이다.

## 건드리는 테이블·엔티티

- [[entities/study-log]]

## 입출력

- 입력: `userId`(현재 로그인 사용자), 기준 날짜(26주 범위)
- 출력: `{ date: string(YYYY-MM-DD), totalSeconds: number }[]` — 일자 키별 지속 시간 합

## 박힌 업무 규칙

- 날짜 집계 기준: [[decisions/kst-date-aggregation]] (KST 로컬 시각 기준 — UTC 아님)

## 왜 이렇게 짰는가

- 잔디밭은 26주(GitHub contribution graph 스타일) 학습량 다크 미니멀 시각화가 기획 요건이다.

## 코드 위치

- `NextJSDevlog:lib/study-logs.ts`

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
