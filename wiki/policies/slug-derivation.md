---
id: slug-derivation
type: policy
title: slug 파생·유니크 규칙
status: confirmed
layer: governance
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D1"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[entities/post]]"
  - "[[queries/post-create]]"
  - "[[decisions/slug-as-identifier]]"
tags: [devlog, slug, policy]
---
## 규칙 (단정문)

1. `slug`는 글 제목에서 자동 파생한다: 소문자화 → 공백을 `-`로 치환 → `[a-z0-9가-힣-]` 외 문자 제거(한글 제목 허용).
2. `slug`는 posts 테이블 전체에서 UNIQUE해야 한다.
3. `slug`는 사용자가 직접 입력하지 않는다 — 저장 시 시스템이 자동 생성한다.

## 근거 (why)

읽기 좋은 URL과 동적 라우팅(`/posts/[slug]`) 학습 목적. 결정 근거: [[decisions/slug-as-identifier]].

## 출처

- 명시: raw/meetings-contracts/devlog-post-decisions.md (D1)

## 영향 기능

- [[entities/post]] — slug 속성 유니크 제약
- [[queries/post-create]] — INSERT 시 파생 필드 자동 생성

## 예외

- 동명 제목 충돌 회피 로직(번호 suffix 등)은 현재 미구현. 동일 제목 글 저장 시 실패할 수 있다(토이 범위에서 허용된 미해결 이슈).

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
