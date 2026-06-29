---
id: min-session-duration
type: policy
title: 최소 학습 세션 시간 (60초 미만 저장 거부)
status: confirmed
layer: business
sources:
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D1. 최소 학습 시간 미만 세션은 저장하지 않는다"
code:
  - NextJSDevlog:lib/actions.ts
related:
  - "[[capabilities/study-tracking]]"
  - "[[entities/study-log]]"
  - "[[interfaces/study-session-action]]"
tags: [devlog, study-log, validation]
last_verified: 2026-06-30
---
## 규칙 (단정문)

지속 시간이 **60초(1분) 미만인 학습 세션은 저장하지 않는다**. 검증은 저장 Server Action([[interfaces/study-session-action]])에서 수행하며, 기준 미달 시 저장 거부 오류를 반환한다.

## 근거 (why)

타이머 실수 클릭이나 몇 초짜리 세션이 그대로 저장되면 잔디밭·통계가 노이즈로 오염된다. "의미 있는 학습 세션"만 저장해 학습 기록의 데이터 품질을 보호한다.

## 출처

- 명시: raw/meetings-contracts/study-tracking-decisions.md (D1)

## 영향 기능

- [[interfaces/study-session-action]] — 입력 검증 단계에서 이 규칙 적용
- [[entities/study-log]] — 이 규칙을 통과한 세션만 INSERT됨

## 예외

- 없음 (60초 미만이면 예외 없이 거부)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
