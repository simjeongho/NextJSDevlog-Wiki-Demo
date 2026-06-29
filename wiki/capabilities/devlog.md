---
id: devlog
type: capability
title: DevLog 글 관리 (작성·조회)
status: draft
owner: ""
layer: application
sources:
  - path: raw/requirements/devlog-product-requirements.md
    ref: "§2 R1~R5, §3"
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-LIST, SCR-POST-WRITE, SCR-POST-DETAIL"
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D1~D7 — 글 슬라이스 시스템 결정"
traces: []
tags: [devlog, post]
last_verified: 2026-06-29
---

## 목적

DevLog(개발자 학습기록+블로그)의 **글(post) 작성·조회** 업무 능력을 묶는 SPINE 허브.
학습자가 글을 작성·발행하고, 목록·상세·검색·태그로 글을 조회한다.

## 범위 (요구사항 R1~R5)

| # | 기능 | 화면 |
|---|------|------|
| R1 | 글 작성·발행 (Server Action으로 DB 저장) | 글 작성 |
| R2 | 글 목록 조회 (최신순 카드) | 글 목록 |
| R3 | 글 상세 조회 (`/posts/[slug]`) | 글 상세 |
| R4 | 글 검색 (클라이언트 사이드, 디바운스) | 글 목록 |
| R5 | 태그 분류·필터 (컬러 코딩) | 글 목록 |

## 구성요소

- 엔티티: [[entities/post]]
- 쿼리(목록): [[queries/post-list]]
- 쿼리(단건): [[queries/post-get-by-slug]]
- 쿼리(태그): [[queries/post-tags]]
- 쿼리(생성): [[queries/post-create]]
- 인터페이스: [[interfaces/post-create-action]]
- 정책(slug): [[policies/slug-derivation]]
- 정책(readingTime): [[policies/reading-time-calculation]]
- 정책(excerpt): [[policies/excerpt-auto-generation]]
- 결정(slug식별자): [[decisions/slug-as-identifier]]
- 결정(작성자=세션): [[decisions/author-from-session]] — 기존 [[decisions/author-anonymous-until-auth]](deprecated)를 대체
- 결정(태그비정규화): [[decisions/tag-single-denormalized]]
- 결정(읽기/쓰기패턴): [[decisions/read-server-component-write-server-action]]
- 결정(date문자열): [[decisions/date-string-storage]]
- 결정(좋아요 클라이언트 전용): [[decisions/likes-client-only]]

## 비기능 제약

- 스택: Next.js App Router(Standalone) + TypeScript + Drizzle ORM(PostgreSQL).
- 읽기는 Server Component 직접 조회, 쓰기는 Server Action(사내 표준 패턴). 결정: [[decisions/read-server-component-write-server-action]].
- 글 상세 라우팅은 숫자 id가 아닌 slug 기반. 결정: [[decisions/slug-as-identifier]].

## 인수 기준 (TDD 시드)

- [ ] 제목·태그·본문을 입력해 글을 발행하면 DB에 저장되고 상세로 이동한다.
- [ ] 발행된 글이 최신순 카드 목록에 표시된다(title·author·date·tag·excerpt).
- [ ] `/posts/[slug]`에서 글 상세(본문·읽기시간 포함)가 표시된다.
- [ ] 검색·태그 필터로 목록을 좁힐 수 있다.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-product-requirements](../../raw/requirements/devlog-product-requirements.md)
- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
