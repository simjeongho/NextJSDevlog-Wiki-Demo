---
id: post
type: entity
title: 글 (Post)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/devlog-post-screens.md
    ref: "화면→데이터 요약, SCR-POST-LIST, SCR-POST-WRITE, SCR-POST-DETAIL"
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D1~D7 — 파생 필드 규칙 및 아키텍처 결정"
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D3 — author를 세션 사용자로 귀속"
code:
  - NextJSDevlog:lib/db/schema.ts
related:
  - "[[capabilities/devlog]]"
  - "[[policies/slug-derivation]]"
  - "[[policies/reading-time-calculation]]"
  - "[[policies/excerpt-auto-generation]]"
  - "[[decisions/slug-as-identifier]]"
  - "[[decisions/tag-single-denormalized]]"
  - "[[decisions/date-string-storage]]"
  - "[[decisions/author-anonymous-until-auth]]"
  - "[[entities/user]]"
  - "[[decisions/author-from-session]]"
tags: [devlog, post]
last_verified: 2026-06-29
---

## 업무적 의미

DevLog에서 학습자가 작성·발행하는 글 1건. 목록·상세·작성 세 화면에서 사용되는 중심 데이터 단위.

## 속성

| 속성 | 타입 | 필수 | 설명 |
|------|------|------|------|
| slug | string | ✅ | URL 식별자. 고유. 저장 시 시스템이 채운다(파생 필드). 규칙: [[policies/slug-derivation]]. |
| title | string | ✅ | 글 제목. 사용자가 직접 입력. |
| author | string | ✅ | 작성자. 현재 세션 사용자(name)로 귀속 — [[decisions/author-from-session]]. |
| date | string(YYYY-MM-DD) | ✅ | 작성일. 저장 시 시스템이 채운다(파생 필드). 결정: [[decisions/date-string-storage]]. |
| tag | string | ✅ | 분류 태그. 단일 선택(React / Next.js / TypeScript / CSS / DB / 기타). 결정: [[decisions/tag-single-denormalized]]. |
| excerpt | string | ✅ | 본문 요약. 저장 시 시스템이 자동 생성(파생 필드). 규칙: [[policies/excerpt-auto-generation]]. |
| content | string | ✅ | 본문 전문. 사용자가 직접 입력. |
| readingTime | number | - | 예상 읽기 시간(분). 저장 시 시스템이 계산(파생 필드). 규칙: [[policies/reading-time-calculation]]. |
| coverImage | string | - | 커버 이미지 URL. 선택 필드. 존재할 때만 렌더. |

## 파생 필드 규칙

`slug`, `author`, `date`, `excerpt`, `readingTime` 은 사용자가 직접 입력하지 않고 저장 시 시스템이 채우는 파생 필드다.

- slug 생성 알고리즘: [[policies/slug-derivation]]
- readingTime 계산식(ceil(글자수/500)): [[policies/reading-time-calculation]]
- excerpt 추출(본문 앞 100자): [[policies/excerpt-auto-generation]]
- author 귀속(현재 세션 사용자): [[decisions/author-from-session]]

## 불변 규칙

- `slug` 는 글 전체에서 고유해야 한다. → [[policies/slug-derivation]]
- 목록 화면에는 `coverImage` 없이도 표시 가능하다(선택 필드).
- 상세 화면에서 `coverImage` 는 존재할 때만 렌더된다.
- **좋아요(likes)는 이 엔티티의 필드가 아니다** — 클라이언트 상태(useState) 데모로만 두고 DB에 영속하지 않는다. → [[decisions/likes-client-only]]

## 관계

- 사용: [[capabilities/devlog]]
- 조회: [[queries/post-list]], [[queries/post-get-by-slug]], [[queries/post-tags]]
- 생성: [[queries/post-create]]
- 쓰기 진입점: [[interfaces/post-create-action]]

## 사용처

- [[capabilities/devlog]]

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-screens](../../raw/screen-definitions/devlog-post-screens.md)
- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
