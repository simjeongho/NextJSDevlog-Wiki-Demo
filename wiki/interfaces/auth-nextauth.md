---
id: auth-nextauth
type: interface
title: NextAuth 인증 경계
status: confirmed
owner: ""
layer: application
code:
  - NextJSDevlog:app/api/auth/[...nextauth]/route.ts
sources:
  - path: raw/screen-definitions/auth-screens.md
    ref: "화면→데이터 요약, SCR-LOGIN, SCR-HEADER-AUTH, 보호 라우트"
related:
  - "[[capabilities/auth]]"
  - "[[entities/user]]"
tags: [devlog, auth, nextauth]
last_verified: 2026-06-30
---

## 프로토콜

NextAuth v4 — Next.js App Router 위에서 동작하는 서버사이드 세션 인증.

## 요청·응답 스키마

- **로그인 (SCR-LOGIN)**: Credentials provider에 아이디/비밀번호 제출 → 인증 성공 시 세션 발급, `callbackUrl`로 리다이렉트(없으면 홈).
- **로그아웃**: 세션 파기.
- **세션 노출**: 세션 객체에 사용자 `id`·`name` 포함 (콜백에서 주입).

## 시퀀스

1. 사용자 → SCR-LOGIN 폼 제출
2. NextAuth Credentials provider → 자격 증명 검증
3. 성공: 세션 발급 + `callbackUrl` 복귀 / 실패: 오류 표시
4. SCR-HEADER-AUTH: 세션에서 `name` 읽어 표시명 렌더링, 로그아웃 버튼 노출

## 에러 처리

- 자격 증명 불일치 → 로그인 화면에 오류 메시지 표시.
- 세션 없음(비로그인) → 보호 라우트(`/write`, `/dashboard`) 접근 시 `/login?callbackUrl=...` 리다이렉트 (미들웨어 1차 + 페이지/Server Action 2차 이중 방어).

## 외부 시스템 / 소유자

- 시스템: NextAuth (오픈소스 라이브러리, v4) / 소유자: 프로젝트 내부 설정

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [auth-screens](../../raw/screen-definitions/auth-screens.md)
