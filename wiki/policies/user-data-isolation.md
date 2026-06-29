---
id: user-data-isolation
type: policy
title: 학습 데이터 본인 격리 (userId 한정·비로그인 리다이렉트)
status: confirmed
layer: governance
sources:
  - path: raw/meetings-contracts/study-tracking-decisions.md
    ref: "D4. 학습 데이터는 로그인한 본인 것만 다룬다"
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D2 보호 라우트 이중 방어, D3 세션 사용자 귀속"
code:
  - NextJSDevlog:lib/actions.ts
related:
  - "[[capabilities/study-tracking]]"
  - "[[entities/study-log]]"
  - "[[interfaces/study-session-action]]"
  - "[[entities/user]]"
  - "[[capabilities/auth]]"
  - "[[policies/protected-routes]]"
tags: [devlog, study-log, security, auth]
last_verified: 2026-06-30
---
## 규칙 (단정문)

- 모든 학습 데이터 저장·조회는 **현재 세션의 `userId`로만 한정**한다. 타인의 기록에 접근하거나 섞이는 것은 금지된다.
- 대시보드는 **비로그인 시 로그인 페이지로 리다이렉트**한다(미들웨어 1차 방어 + 페이지 레벨 2차 방어).

## 근거 (why)

학습 기록은 개인 데이터다. 타인의 기록이 섞이면 통계·잔디밭 모두 의미를 잃고 개인 정보 침해가 발생한다. 이중 방어로 미인증 접근 경로를 차단한다. 세션 출처([[entities/user]])와 보호 라우트 정책([[policies/protected-routes]])이 함께 이 규칙을 뒷받침한다.

## 출처

- 명시: raw/meetings-contracts/study-tracking-decisions.md (D4)

## 영향 기능

- [[interfaces/study-session-action]] — Server Action에서 현재 세션 userId로 귀속 확인
- [[entities/study-log]] — userId 필드가 본인 귀속의 식별자

## 예외

- 없음 (공개 열람 기능 미존재)

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [study-tracking-decisions](../../raw/meetings-contracts/study-tracking-decisions.md)
- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
