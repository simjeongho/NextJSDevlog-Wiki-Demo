---
id: kst-date-aggregation
type: decision
title: 일자별 집계 기준을 KST 로컬 시각으로 (UTC 아님)
status: confirmed
layer: data
sources:
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D2. 일자별 집계는 로컬(KST) 시각 기준으로 한다"
code:
  - NextJSDevlog:lib/study-logs.ts
related:
  - "[[capabilities/study-tracking]]"
  - "[[queries/study-daily-map]]"
  - "[[queries/study-weekly]]"
  - "[[queries/study-stats]]"
tags: [devlog, study-log, adr, timezone]
---
## 맥락

잔디밭·streak의 "하루"는 사용자가 체감하는 한국 시간(KST) 자정~자정이어야 자연스럽다. 날짜 키(YYYY-MM-DD)를 UTC 기준(`toISOString`)으로 생성하면, KST 자정 직후(예: 00:30 KST = 전날 15:30 UTC)의 학습이 **전날로 집계**돼 잔디밭과 연속일수가 하루씩 어긋난다.

## 결정

날짜 키(YYYY-MM-DD)는 UTC 변환(`toISOString`)이 아니라 **로컬 시각(연/월/일) 기준**으로 생성한다. 집계 쿼리([[queries/study-daily-map]]·[[queries/study-weekly]]·[[queries/study-stats]]) 전반에 공통 적용한다.

## 대안 (기각 사유)

- UTC 기준 — 기각: 사용자가 체감하는 날짜와 시각화가 어긋남. KST에서 자정 경계를 넘는 세션이 전날로 집계돼 잔디밭·streak 오류 발생.

## 결과 (트레이드오프)

- 긍정: 사용자가 체감하는 날짜와 시각화가 정확히 일치.
- 부정: 서버 배포 환경의 로컬 타임존이 KST가 아니면 집계 오류 위험 → 서버 환경을 KST로 설정하거나 명시적 오프셋 변환 코드가 필요.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
