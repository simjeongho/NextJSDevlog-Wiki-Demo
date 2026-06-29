---
id: reading-time-calculation
type: policy
title: 읽기 시간(readingTime) 계산 규칙
status: confirmed
layer: governance
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D2"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[entities/post]]"
  - "[[queries/post-create]]"
tags: [devlog, readingTime, policy]
---
## 규칙 (단정문)

1. `readingTime`은 사용자가 직접 입력하지 않는다 — 저장 시 시스템이 자동 계산한다.
2. 계산식: `ceil(본문 글자수 / 500)` (단위: 분).

## 근거 (why)

글 목록의 "읽기 시간 짧은 순/긴 순" 정렬 옵션과 상세 화면의 "N분 읽기" 표시에 일관된 지표를 제공하면서, 작성자 입력 부담을 없앤다.

## 출처

- 명시: raw/meetings-contracts/devlog-post-decisions.md (D2)

## 영향 기능

- [[entities/post]] — readingTime 파생 속성
- [[queries/post-create]] — INSERT 시 자동 계산

## 예외

- 없음.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
