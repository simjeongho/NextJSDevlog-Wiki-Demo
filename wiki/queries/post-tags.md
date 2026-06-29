---
id: post-tags
type: query
title: 태그 목록 조회 (중복 제거)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-LIST — 태그 필터: 중복 제거된 태그 집합 필요"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[capabilities/devlog]]"
  - "[[entities/post]]"
tags: [devlog, post, tag]
last_verified: 2026-06-29
---

## 하는 일 (평문)

발행된 글에 사용된 태그를 중복 제거해 목록으로 반환한다. 목록 화면(SCR-POST-LIST)의 태그 필터 UI에서 선택 가능한 태그 집합을 구성하는 데 사용된다.

## 건드리는 테이블·엔티티

- [[entities/post]]

## 입출력

- 입력: 없음
- 출력: `string[]` — 중복 제거된 태그 목록

## 박힌 업무 규칙

태그 중복 제거 규칙: 화면정의서 SCR-POST-LIST에서 '중복 제거된 태그 집합'으로 명시.

## 코드 위치

- `NextJSDevlog:lib/posts.ts` (getAllTags)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
