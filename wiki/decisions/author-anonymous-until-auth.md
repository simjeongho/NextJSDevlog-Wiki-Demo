---
id: author-anonymous-until-auth
type: decision
title: 작성자(author)를 인증 도입 전까지 "익명"으로 고정
status: deprecated
layer: application
superseded_by:
  - "[[decisions/author-from-session]]"
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D4"
related:
  - "[[entities/post]]"
  - "[[capabilities/devlog]]"
tags: [adr, devlog, auth, author]
---
## 맥락

인증(NextAuth) 도입은 이후 챕터이므로, 글 작성 슬라이스를 인증과 분리해 먼저 완성해야 한다.

## 결정

현재 `author` 필드는 `"익명"` 고정값으로 채운다.

## 대안 (기각 사유)

- 인증 구현 후 진행 — 기각: 슬라이스 독립 완성이 우선. 인증 없이도 글 CRUD 흐름 전체를 학습할 수 있어야 한다.

## 결과 (트레이드오프)

- 긍정: 인증 의존 없이 글 작성 슬라이스를 독립적으로 완성·학습할 수 있다.
- 부정: 실제 사용자 귀속이 없어 다중 사용자 시나리오는 불가.
- **인증 도입 시 이 결정은 후속 ADR로 대체(supersede) 예정이다.**

→ [[decisions/author-from-session]]로 대체됨(인증 도입)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
