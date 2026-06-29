---
id: read-server-component-write-server-action
type: decision
title: 읽기는 Server Component 직접 조회, 쓰기는 Server Action
status: confirmed
layer: application
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D6"
related:
  - "[[capabilities/devlog]]"
  - "[[interfaces/post-create-action]]"
  - "[[queries/post-list]]"
  - "[[queries/post-get-by-slug]]"
tags: [adr, devlog, server-component, server-action, app-router]
---
## 맥락

사내 4개 운영 시스템이 동일한 패턴(App Router + Drizzle)을 사용한다. "우리 표준 패턴"을 반복 학습시키는 것이 목표이다.

## 결정

- 글 조회: Server Component에서 DB 직접 조회(별도 API 레이어 없음).
- 글 작성: Server Action(폼 `action` 속성에 직접 전달).

## 대안 (기각 사유)

- 클라이언트 fetch + API Routes — 기각: 사내 표준 패턴이 아니고, App Router의 Server Component/Server Action 학습 목표와 맞지 않는다.

## 결과 (트레이드오프)

- 긍정: 사내 표준 패턴 학습·체득, 불필요한 API 레이어 제거로 코드 단순화.
- 부정: 서버 컴포넌트/서버 액션 개념에 익숙하지 않은 경우 학습 곡선 존재.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
