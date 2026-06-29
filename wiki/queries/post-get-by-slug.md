---
id: post-get-by-slug
type: query
title: slug로 글 단건 조회
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "SCR-POST-DETAIL — slug 단건 조회, 없으면 404"
code:
  - NextJSDevlog:lib/posts.ts
related:
  - "[[capabilities/devlog]]"
  - "[[entities/post]]"
tags: [devlog, post, detail]
last_verified: 2026-06-29
---

## 하는 일 (평문)

주어진 slug에 해당하는 글 1건을 조회해 전문을 반환한다. 글이 없으면 404를 반환한다. 상세 화면(SCR-POST-DETAIL `/posts/[slug]`)에서 사용된다.

## 건드리는 테이블·엔티티

- [[entities/post]]

## 입출력

- 입력: `slug: string`
- 출력: `Post | null` — 전체 컬럼(slug · title · author · date · tag · excerpt · content · readingTime · coverImage)
- 없는 slug → `null`(호출자가 404로 처리)

## 박힌 업무 규칙

- slug 불일치 시 404 처리: 화면정의서 SCR-POST-DETAIL에서 명시.

## 코드 위치

- `NextJSDevlog:lib/posts.ts` (getPostBySlug)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
