---
id: study-stats-rules
type: policy
title: 통계 카드 3종 계산 기준 (누적·이번 주·연속일수)
status: confirmed
layer: business
sources:
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D3. 통계 카드 3종의 계산 기준"
code:
  - NextJSDevlog:lib/study-logs.ts
related:
  - "[[capabilities/study-tracking]]"
  - "[[queries/study-stats]]"
  - "[[entities/study-log]]"
tags: [devlog, study-log, statistics]
last_verified: 2026-06-30
---
## 규칙 (단정문)

| 통계 카드 | 계산 기준 |
|-----------|-----------|
| 누적 학습 시간 | 본인 전체 기록의 `durationSeconds` 합산 |
| 이번 주 학습 시간 | 이번 주 **월요일 00:00**부터 현재까지의 `durationSeconds` 합산 |
| 연속 학습 일수(streak) | 오늘부터 역순으로 날짜를 보며 학습량 > 0인 날을 세고, **학습량 0인 날을 만나면 종료** |

## 근거 (why)

통계 카드의 기준이 모호하면 표시 값이 흔들려 사용자 신뢰를 잃는다. 단일하고 예측 가능한 기준을 명문화한다. 주 시작은 한국 통념상 월요일로 정한다.

## 출처

- 명시: raw/meetings-contracts/study-tracking-decisions.md (D3)

## 영향 기능

- [[queries/study-stats]] — 이 기준으로 누적·주간·streak를 집계

## 예외

- 없음

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
