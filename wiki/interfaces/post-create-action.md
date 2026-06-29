---
id: post-create-action
type: interface
title: 글 작성 Server Action
status: draft
layer: application
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-WRITE — 발행 동작: 제목·태그·본문 수신→저장→상세로 리다이렉트"
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D6 — 읽기=Server Component, 쓰기=Server Action 표준"
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D3 — author를 세션 사용자로 귀속"
code:
  - NextJSDevlog:lib/actions.ts
related:
  - "[[capabilities/devlog]]"
  - "[[queries/post-create]]"
  - "[[decisions/read-server-component-write-server-action]]"
  - "[[decisions/author-from-session]]"
tags: [devlog, post, server-action, write]
last_verified: 2026-06-29
---

## 프로토콜

Next.js Server Action (폼 제출 경계). 클라이언트 폼에서 직접 호출된다. 쓰기=Server Action 패턴 결정: [[decisions/read-server-component-write-server-action]].

## 요청·응답 스키마

- 요청(FormData): `title: string` · `tag: string` · `content: string`
- 응답: 없음(저장 성공 시 새 글 상세 `/posts/{slug}` 로 서버 사이드 리다이렉트)

## 시퀀스

1. 클라이언트 글 작성 폼(SCR-POST-WRITE)에서 제목·태그·본문 제출
2. Server Action 수신 → 세션 확인(2차 방어) → 유효성 검사
3. 현재 세션 사용자(name)를 `author`로 귀속([[decisions/author-from-session]])
4. [[queries/post-create]] 호출 → DB INSERT (파생 필드 자동 생성 포함)
5. 저장된 글의 slug로 `/posts/{slug}` 리다이렉트

## 에러 처리

- 필수 필드(제목·태그·본문) 누락 시 저장 불가.
- 제출 중 발행 버튼 비활성화 + '저장 중...' 표시(화면정의서 SCR-POST-WRITE 명시).

## 외부 시스템 / 소유자

- 시스템: Next.js App Router (내부 Server Action) / 소유자: DevLog 개발팀

## 코드 위치

- `NextJSDevlog:lib/actions.ts` (createPost)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
