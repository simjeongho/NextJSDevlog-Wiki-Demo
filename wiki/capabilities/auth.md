---
id: auth
type: capability
title: 인증·세션·보호 라우트
status: draft
owner: ""
layer: application
sources:
  - path: raw/requirements/auth-requirements.md
    ref: "§2 R1~R4, §3"
  - path: raw/screen-definitions/auth-screens.md
    ref: "SCR-LOGIN, SCR-HEADER-AUTH, 보호 라우트, 화면→데이터 요약"
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D1 Credentials provider, D2 보호 라우트 이중 방어, D3 작성자 귀속"
traces: []
tags: [devlog, auth]
last_verified: 2026-06-30
---

## 목적

DevLog의 **인증·세션·보호 라우트** 업무 능력을 묶는 SPINE 허브.
로그인한 사용자를 식별해 세션을 발급하고, 보호 라우트(글쓰기·대시보드) 접근을 통제한다. 글 작성·학습기록 슬라이스가 이 기반에 의존한다.

## 범위 (요구사항 R1~R4)

| # | 기능 | 화면 |
|---|------|------|
| R1 | 로그인 / 로그아웃 | 로그인 |
| R2 | 세션 기반 사용자 식별(id·표시명) | 공통(헤더) |
| R3 | 보호 라우트(/write·/dashboard) 로그인 필수 | 미들웨어 |
| R4 | 비로그인 시 로그인으로 리다이렉트 | 미들웨어 |

## 구성요소

- **엔티티**: [[entities/user]] — 세션 사용자(id·name)
- **인터페이스**: [[interfaces/auth-nextauth]] — NextAuth 인증 경계(로그인/로그아웃·세션 발급)
- **정책**: [[policies/protected-routes]] — 보호 라우트 미들웨어 + 페이지 이중 방어 규칙
- **결정**: [[decisions/credentials-provider]] — Credentials provider 채택(SAML은 실운영 목표)
- **결정**: [[decisions/author-from-session]] — 작성자=세션 사용자(익명 결정 대체)

## 비기능 제약

- 스택: Next.js App Router + NextAuth v4.
- 인증 보호는 **미들웨어(1차) + 페이지/Action(2차)** 이중 방어.
- 세션 조회: 서버 `getServerSession`, 클라이언트 `useSession`(SessionProvider).

## 인수 기준 (TDD 시드)

- [ ] 로그인/로그아웃이 동작하고 세션에 사용자 id·표시명이 담긴다.
- [ ] 비로그인 사용자는 /write·/dashboard 접근 시 로그인으로 리다이렉트된다.
- [ ] 로그인 후 글 작성자·학습기록 소유자가 세션 사용자로 귀속된다.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [auth-requirements](../../raw/requirements/auth-requirements.md)
- [auth-screens](../../raw/screen-definitions/auth-screens.md)
- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
