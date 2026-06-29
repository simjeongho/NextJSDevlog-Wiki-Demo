---
id: author-from-session
type: decision
title: 글 author·학습기록 userId를 세션 사용자로 귀속 (익명 결정 대체)
status: confirmed
layer: application
supersedes:
  - "[[decisions/author-anonymous-until-auth]]"
sources:
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D3. 작성자(author)는 세션 사용자로 — 기존 익명 결정을 대체"
code:
  - NextJSDevlog:lib/actions.ts
related:
  - "[[entities/post]]"
  - "[[entities/user]]"
  - "[[capabilities/auth]]"
tags: [adr, auth, author, session]
---
## 맥락

인증 도입 전(글 슬라이스) 단계에서는 작성자를 임시로 `"익명"`으로 고정했다([[decisions/author-anonymous-until-auth]]). 인증(NextAuth)이 도입되면서 임시 결정을 풀 시점이 됐다. 임시 익명 결정을 대체하며, 과거 결정은 deprecated로 보존해 ADR 체인으로 남긴다.

## 결정

- 글 작성 시 `author`는 **현재 세션 사용자(name)**로 귀속한다.
- 학습기록의 `userId`도 **현재 세션 사용자(id)**로 귀속한다.
- **[[decisions/author-anonymous-until-auth]]를 대체(supersede)한다.** 과거 결정은 deprecated로 보존해 ADR 체인으로 남긴다.

## 대안 (기각 사유)

- 익명 고정 유지 — 기각: 인증이 도입돼 실제 작성자 귀속이 가능해짐. 다중 사용자·본인 데이터 관리 요구(R2)를 충족해야 함.

## 결과 (트레이드오프)

- 긍정: 실제 작성자 귀속으로 다중 사용자·본인 데이터 관리 요구(R2)가 충족된다.
- 부정: 비로그인 상태에서는 글 작성·학습 기록이 불가하다(보호 라우트 정책([[policies/protected-routes]])으로 사전 차단).

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
