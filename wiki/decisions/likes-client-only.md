---
id: likes-client-only
type: decision
title: 좋아요(likes)는 클라이언트 상태로만 — DB 미영속
status: confirmed
layer: application
sources:
  - path: raw/meetings-contracts/post-likes-decision.md
    ref: "기획(컬럼 후보) vs 구현(useState)"
code:
  - NextJSDevlog:components/LikeButton.tsx
related:
  - "[[entities/post]]"
  - "[[capabilities/devlog]]"
tags: [adr, devlog, post, client-state]
---
## 맥락

초기 기획에서는 Post 엔티티에 `likes`를 컬럼 후보로 두고(9필드 스케치), "Step 5에서 useState로 좋아요 버튼 추가"로 계획했다. 그러나 좋아요 버튼의 교육 목적은 useState·불변성·`'use client'` 경계 학습이었다.

## 결정

좋아요는 **클라이언트 로컬 상태(useState) 데모로만** 두고 **DB에 영속하지 않는다.** 최종 posts 테이블에 `likes` 컬럼은 없다.

## 대안 (기각 사유)

- `posts.likes` 컬럼 + 영속 — 기각: 별도 좋아요 테이블·낙관적 업데이트·중복 방지 등 복잡도가 토이 교육 범위를 초과. 학습 목표(useState)에 불필요.

## 결과 (트레이드오프)

- 긍정: useState/불변성 학습에 집중, 스키마 단순.
- 부정: 새로고침 시 좋아요 수 초기화(영속 안 됨) — 데모 한계로 의도된 동작.
- **이 결정 때문에 [[entities/post]]에는 likes 필드가 없다** (기획↔구현 차이를 wiki가 코드 기준으로 반영한 사례).

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [post-likes-decision](../../raw/meetings-contracts/post-likes-decision.md)
