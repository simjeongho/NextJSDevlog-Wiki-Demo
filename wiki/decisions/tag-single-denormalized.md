---
id: tag-single-denormalized
type: decision
title: 태그를 단일 선택·비정규화 문자열 컬럼으로 저장
status: confirmed
layer: data
sources:
  - path: raw/meetings-contracts/devlog-post-decisions.md
    ref: "D5"
related:
  - "[[entities/post]]"
  - "[[queries/post-tags]]"
  - "[[capabilities/devlog]]"
tags: [adr, devlog, tag, schema]
---
## 맥락

글 분류·태그 필터가 필요하나, 토이 범위에서 태그 관리 화면(태그 CRUD)까지 구현할 필요는 없다.

## 결정

태그는 글 1건당 1개만 선택(단일 선택). 별도 tag 테이블 없이 `posts.tag` 문자열 컬럼으로 두고, 태그 목록은 `distinct` 쿼리([[queries/post-tags]])로 추출한다. 허용 옵션: `React / Next.js / TypeScript / CSS / DB / 기타`.

## 대안 (기각 사유)

- 정규화된 태그 다대다 모델 — 기각: 토이 범위 초과. 태그 관리 화면·중간 테이블 구현이 추가되어 학습 범위 과다.

## 결과 (트레이드오프)

- 긍정: 스키마·쿼리 단순, 토이 범위에서 충분.
- 부정: 글 1건에 여러 태그 부여 불가, 태그 이름 변경 시 전체 rows 갱신 필요.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [devlog-post-decisions](../../raw/meetings-contracts/devlog-post-decisions.md)
