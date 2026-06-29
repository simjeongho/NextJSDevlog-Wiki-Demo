---
id: post-create
type: query
title: 글 생성 (INSERT)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-WRITE — 발행 동작: 제목·태그·본문 전송 → 저장"
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D1~D3 — slug·readingTime·excerpt 파생 규칙"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[capabilities/devlog]]"
  - "[[entities/post]]"
  - "[[interfaces/post-create-action]]"
  - "[[policies/slug-derivation]]"
  - "[[policies/reading-time-calculation]]"
  - "[[policies/excerpt-auto-generation]]"
tags: [devlog, post, write]
last_verified: 2026-06-29
---

## 하는 일 (평문)

글 작성 폼에서 수신한 제목·태그·본문을 받아 DB에 글 1건을 INSERT한다. slug · author · date · excerpt · readingTime 등 파생 필드는 저장 시 시스템이 채운다.

## 건드리는 테이블·엔티티

- [[entities/post]]

## 입출력

- 입력: `{ title: string, tag: string, content: string }` — 사용자 직접 입력 3필드
- 출력: 저장된 글의 slug (상세 페이지 리다이렉트용)

## 박힌 업무 규칙

- 필수 3필드(제목·태그·본문) 누락 시 저장 불가: 화면정의서 SCR-POST-WRITE 입력 테이블에서 명시.
- slug 파생·유니크: [[policies/slug-derivation]]
- readingTime 자동 계산(ceil(글자수/500)): [[policies/reading-time-calculation]]
- excerpt 자동 생성(본문 앞 100자): [[policies/excerpt-auto-generation]]
- author 임시 "익명" 고정: [[decisions/author-anonymous-until-auth]]
- date 문자열 생성(YYYY-MM-DD): [[decisions/date-string-storage]]

## 호출자

- [[interfaces/post-create-action]]

## 코드 위치

- `NextJSDevlog:lib/posts.ts` (addPost)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
