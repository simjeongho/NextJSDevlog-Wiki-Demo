---
id: excerpt-auto-generation
type: policy
title: 요약(excerpt) 자동 생성 규칙
status: confirmed
layer: governance
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D3"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[entities/post]]"
  - "[[queries/post-create]]"
tags: [devlog, excerpt, policy]
---
## 규칙 (단정문)

1. `excerpt`는 사용자가 직접 입력하지 않는다 — 저장 시 시스템이 자동 생성한다.
2. 생성 규칙: 본문(`content`) 앞 100자를 추출한다. 본문이 100자를 초과하면 `"..."` 을 부가한다.

## 근거 (why)

목록 카드에 요약을 표시하면서도 작성자가 별도 요약을 작성하는 부담을 없앤다. 자동 생성으로 표시 일관성을 보장한다.

## 출처

- 명시: raw/meetings-contracts/devlog-post-decisions.md (D3)

## 영향 기능

- [[entities/post]] — excerpt 파생 속성
- [[queries/post-create]] — INSERT 시 자동 생성

## 예외

- 없음.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
