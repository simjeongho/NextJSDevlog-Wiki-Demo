---
id: date-string-storage
type: decision
title: 작성일(date)을 날짜 타입 대신 YYYY-MM-DD 문자열로 저장
status: confirmed
layer: data
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D7"
related:
  - "[[entities/post]]"
  - "[[queries/post-list]]"
tags: [adr, devlog, date, schema]
---
## 맥락

글 목록은 최신순 정렬이 필요하다. 날짜 타입과 문자열 타입 중 구현 복잡도를 고려해야 한다.

## 결정

`date`는 날짜(Date/Timestamp) 타입이 아닌 `YYYY-MM-DD` 문자열로 저장한다. 최신순 정렬은 문자열 사전식 정렬에 의존한다.

## 대안 (기각 사유)

- 날짜 타입(DATE/TIMESTAMP) — 기각: 토이 범위에서 날짜 연산이 불필요하고, `YYYY-MM-DD` 포맷은 사전식 정렬 = 시간순 정렬이 일치하여 별도 타입 변환 없이 충분하다.

## 결과 (트레이드오프)

- 긍정: 스키마·쿼리 단순화, 포맷 일관성 보장.
- 부정: 날짜 연산(범위 검색, 시간대 변환)이 필요해지면 마이그레이션 필요.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
