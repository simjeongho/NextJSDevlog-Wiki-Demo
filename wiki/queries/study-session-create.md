---
id: study-session-create
type: query
title: 학습 세션 저장 (INSERT)
status: draft
layer: data
sources:
  - path: raw/screen-definitions/study-tracking-screens.md
    ref: "SCR-STUDY-TIMER 동작, 화면→데이터 요약 — 학습 세션 저장"
code:
  - NextJSDevlog:lib/study-logs.ts
related:
  - "[[entities/study-log]]"
  - "[[capabilities/study-tracking]]"
tags: [devlog, study-log]
last_verified: 2026-06-30
---

## 하는 일 (평문)

학습 타이머가 정지될 때 학습 세션 1건을 DB에 INSERT한다. 입력은 `startedAt`(학습 시작 시각)과 `durationSeconds`(지속 시간, 초)이며, `userId`는 현재 로그인 세션에서 귀속된다.

## 건드리는 테이블·엔티티

- [[entities/study-log]]

## 입출력

- 입력: `startedAt`(timestamp), `durationSeconds`(integer), `userId`(현재 세션)
- 출력: INSERT 결과(저장된 행)

## 왜 이렇게 짰는가

- 타이머 정지 시점에 단건 저장(비동기 최소화).
- 최소 학습 시간 미만 검증은 호출 측(Server Action)에서 담당(회의 결정 예정).

## 코드 위치

- `NextJSDevlog:lib/study-logs.ts`

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-screens](../../raw/screen-definitions/study-tracking-screens.md)
