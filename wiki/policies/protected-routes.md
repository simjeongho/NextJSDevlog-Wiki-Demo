---
id: protected-routes
type: policy
title: 보호 라우트 미들웨어 + 페이지 이중 방어 규칙
status: confirmed
layer: governance
sources:
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D2. 보호 라우트는 미들웨어 + 페이지 이중 방어"
code:
  - NextJSDevlog:middleware.ts
related:
  - "[[capabilities/auth]]"
  - "[[interfaces/auth-nextauth]]"
  - "[[interfaces/post-create-action]]"
  - "[[interfaces/study-session-action]]"
tags: [auth, security, middleware, protected-routes]
---
## 규칙 (단정문)

- `/write`·`/dashboard`는 로그인 사용자만 접근할 수 있다.
- **미들웨어(1차 방어)**: 비로그인 사용자는 `/login?callbackUrl=<원래경로>` 로 리다이렉트한다. 원래 경로는 `callbackUrl` 파라미터로 보존한다.
- **페이지/Server Action(2차 방어)**: 각 진입점에서 세션을 재확인해 미인증 접근을 차단한다.

## 근거 (why)

미들웨어만으로는 Server Action을 직접 호출하는 경로를 막지 못할 수 있다. 진입점마다 세션을 재확인해 방어를 이중화함으로써, 우회 경로를 통한 미인증 접근을 방지한다.

## 출처

- 명시: raw/meetings-contracts/auth-decisions.md (D2)

## 영향 기능

- [[interfaces/post-create-action]] — 글 작성 Server Action에서 세션 재확인
- [[interfaces/study-session-action]] — 학습 세션 저장 Server Action에서 세션 재확인
- [[interfaces/auth-nextauth]] — NextAuth 세션 발급·검증
- [[capabilities/auth]] — 보호 라우트 통제 전반

## 예외

- 없음 (공개 접근 허용 라우트는 미들웨어 matcher에서 제외)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
