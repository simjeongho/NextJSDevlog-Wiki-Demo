---
id: post
type: entity
title: 글 (Post)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "화면→데이터 요약, SCR-POST-LIST, SCR-POST-WRITE, SCR-POST-DETAIL"
code:
  - NextJSDevlog:lib/db/schema.ts
related:
  - "[[capabilities/devlog]]"
tags: [devlog, post]
last_verified: 2026-06-29
---

## 업무적 의미

DevLog에서 학습자가 작성·발행하는 글 1건. 목록·상세·작성 세 화면에서 사용되는 중심 데이터 단위.

## 속성

| 속성 | 타입 | 필수 | 설명 |
|------|------|------|------|
| slug | string | ✅ | URL 식별자. 고유. 저장 시 시스템이 채운다(파생 필드). |
| title | string | ✅ | 글 제목. 사용자가 직접 입력. |
| author | string | ✅ | 작성자. 세션/기본값에서 채운다(파생 필드). |
| date | string(YYYY-MM-DD) | ✅ | 작성일. 저장 시 시스템이 채운다(파생 필드). |
| tag | string | ✅ | 분류 태그. 단일 선택(React / Next.js / TypeScript / CSS / DB / 기타). |
| excerpt | string | ✅ | 본문 요약. 저장 시 시스템이 자동 생성(파생 필드). |
| content | string | ✅ | 본문 전문. 사용자가 직접 입력. |
| readingTime | number | - | 예상 읽기 시간(분). 저장 시 시스템이 계산(파생 필드). |
| coverImage | string | - | 커버 이미지 URL. 선택 필드. 존재할 때만 렌더. |

## 파생 필드 메모

`slug`, `author`, `date`, `excerpt`, `readingTime` 은 사용자가 직접 입력하지 않고 저장 시 시스템이 채우는 파생 필드다. 각 파생 규칙의 상세(slug 생성 알고리즘, readingTime 계산식, excerpt 추출 범위)는 회의 결정 ingest에서 별도로 기록한다.

## 불변 규칙

- `slug` 는 글 전체에서 고유해야 한다.
- 목록 화면에는 `coverImage` 없이도 표시 가능하다(선택 필드).
- 상세 화면에서 `coverImage` 는 존재할 때만 렌더된다.

## 관계

- 사용: [[capabilities/devlog]]
- 조회: [[queries/post-list]], [[queries/post-get-by-slug]], [[queries/post-tags]]
- 생성: [[queries/post-create]]
- 쓰기 진입점: [[interfaces/post-create-action]]

## 사용처

- [[capabilities/devlog]]
