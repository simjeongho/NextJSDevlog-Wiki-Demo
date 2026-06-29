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

후속 화면정의서 ingest(`raw/screen-definitions/devlog-post-screens.md`)에서 아래가 증류되어 이 허브에 연결될 예정이다. (아직 생성 전이라 링크는 텍스트로만 표기)

- **엔티티**: post (글 1건의 데이터 모양) — 화면정의서 ingest 예정.
- **쿼리**: 목록 조회(최신순) · slug 단건 조회 · 태그 목록 · 글 생성 — 화면정의서 ingest 예정.
- **인터페이스**: 글 작성 Server Action — 화면정의서 ingest 예정.
- **정책/결정**: slug 파생·읽기시간·요약 자동생성·익명 author 등 — 회의 결정 ingest 예정.

## 비기능 제약

- 스택: Next.js App Router(Standalone) + TypeScript + Drizzle ORM(PostgreSQL).
- 읽기는 Server Component 직접 조회, 쓰기는 Server Action(사내 표준 패턴).
- 글 상세 라우팅은 숫자 id가 아닌 slug 기반.

## 인수 기준 (TDD 시드)

- [ ] 제목·태그·본문을 입력해 글을 발행하면 DB에 저장되고 상세로 이동한다.
- [ ] 발행된 글이 최신순 카드 목록에 표시된다(title·author·date·tag·excerpt).
- [ ] `/posts/[slug]`에서 글 상세(본문·읽기시간 포함)가 표시된다.
- [ ] 검색·태그 필터로 목록을 좁힐 수 있다.
