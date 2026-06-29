---
id: slug-as-identifier
type: decision
title: 글 식별자를 숫자 id 대신 slug로 사용
status: confirmed
layer: application
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D1"
related:
  - "[[entities/post]]"
  - "[[capabilities/devlog]]"
  - "[[policies/slug-derivation]]"
tags: [adr, devlog, slug, routing]
---
## 맥락

글 상세 화면은 `/posts/[slug]` 동적 라우팅으로 진입한다. KPI 데모 목표로 "사람이 읽을 수 있는 URL"이 요구됐고, Next.js App Router 동적 라우팅 학습 목표와도 맞물렸다.

## 결정

URL 식별자로 `slug`를 사용한다. slug는 제목에서 파생한다(파생 규칙 상세: [[policies/slug-derivation]]).

## 대안 (기각 사유)

- 숫자 id (DB auto-increment) — 기각: URL이 비인간적이고 학습 목표(사람이 읽을 수 있는 URL)와 맞지 않는다.

## 결과 (트레이드오프)

- 긍정: 읽기 좋은 URL, 동적 라우팅 패턴 학습 효과.
- 부정: 동명 제목 충돌 회피 로직(번호 suffix 등)이 없어 같은 제목의 글은 저장 실패할 수 있다(미해결 — 토이 범위에서 허용).

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
