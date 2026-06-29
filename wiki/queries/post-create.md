---
id: post-create
type: query
title: 글 생성 (INSERT)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-WRITE — 발행 동작: 제목·태그·본문 전송 → 저장"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[capabilities/devlog]]"
  - "[[entities/post]]"
  - "[[interfaces/post-create-action]]"
tags: [devlog, post, write]
last_verified: 2026-06-29
---

## 하는 일 (평문)

글 작성 폼에서 수신한 제목·태그·본문을 받아 DB에 글 1건을 INSERT한다. slug · author · date · excerpt · readingTime 등 파생 필드는 저장 시 시스템이 채운다(각 파생 규칙 상세는 회의 결정 ingest에서 기록 예정).

## 건드리는 테이블·엔티티

- [[entities/post]]

## 입출력

- 입력: `{ title: string, tag: string, content: string }` — 사용자 직접 입력 3필드
- 출력: 저장된 글의 slug (상세 페이지 리다이렉트용)

## 박힌 업무 규칙

- 필수 3필드(제목·태그·본문) 누락 시 저장 불가: 화면정의서 SCR-POST-WRITE 입력 테이블에서 명시.
- 파생 필드(slug · author · date · excerpt · readingTime)는 저장 시 시스템이 채운다: 화면정의서 SCR-POST-WRITE 주석에서 명시.

## 호출자

- [[interfaces/post-create-action]]

## 코드 위치

- `NextJSDevlog:lib/posts.ts` (addPost)
