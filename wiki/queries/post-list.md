---
id: post-list
type: query
title: 글 목록 조회 (최신순)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-LIST — 정렬: 작성일 최신순"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[capabilities/devlog]]"
  - "[[entities/post]]"
tags: [devlog, post, list]
last_verified: 2026-06-29
---

## 하는 일 (평문)

발행된 글 전체를 작성일 기준 최신순으로 반환한다. 목록 화면(SCR-POST-LIST)의 카드 렌더링에 사용된다.

## 건드리는 테이블·엔티티

- [[entities/post]]

## 입출력

- 입력: 없음 (전체 조회)
- 출력: `Post[]` — slug · title · author · date · tag · excerpt · readingTime (목록 카드에 필요한 컬럼)
- 정렬: `date DESC` (작성일 최신순)

## 박힌 업무 규칙

작성일 최신순 정렬 규칙은 화면정의서(SCR-POST-LIST)에서 명시됨.

## 왜 이렇게 짰는가

화면정의서 SCR-POST-LIST의 요건 직접 반영. 클라이언트 사이드 검색·태그 필터를 위해 전체 목록을 반환한다.

## 코드 위치

- `NextJSDevlog:lib/posts.ts` (getAllPosts)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
