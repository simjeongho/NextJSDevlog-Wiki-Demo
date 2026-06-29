---
id: user
type: entity
title: 세션 사용자
status: confirmed
owner: ""
layer: data
code:
  - NextJSDevlog:lib/auth.ts
sources:
  - path: raw/screen-definitions/auth-screens.md
    ref: "화면→데이터 요약"
related:
  - "[[capabilities/auth]]"
  - "[[interfaces/auth-nextauth]]"
tags: [devlog, auth]
last_verified: 2026-06-30
---

## 업무적 의미

인증 세션이 노출하는 **현재 로그인 사용자 신원**. DevLog에는 별도 `users` 테이블이 없으며, NextAuth Credentials provider가 발급하는 세션 객체가 유일한 출처다. 글 작성자·학습기록 소유자의 귀속 식별자로 쓰인다.

> DB 테이블이 아니라 **인증 세션이 출처인 신원 데이터**임에 유의. 세션이 만료되면 접근 불가이며, 별도 사용자 레코드를 조회하는 쿼리가 존재하지 않는다.

## 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| id   | string | 본인 데이터 귀속 식별자 (글·학습기록의 소유자 키) |
| name | string | 표시명 — 헤더 UI에 노출(SCR-HEADER-AUTH) |

## 불변 규칙

- `id`는 세션 콜백에서 주입되며, NextAuth 설정 외부에서 변경 불가.
- `name`은 Credentials provider가 반환하는 값 그대로 사용; 별도 프로필 편집 화면 없음.

## 관계

- 글 작성 시 `author`로 귀속 → [[entities/post]]
- 학습기록 소유자 키 → [[entities/study-log]]

## 사용처

- [[capabilities/auth]]
- [[interfaces/auth-nextauth]]

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [auth-screens](../../raw/screen-definitions/auth-screens.md)
