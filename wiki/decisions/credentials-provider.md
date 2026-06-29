---
id: credentials-provider
type: decision
title: 인증 provider를 Credentials로 채택 (SAML 2.0/삼성 SSO는 실운영 목표)
status: confirmed
layer: application
sources:
  - path: raw/meetings-contracts/auth-decisions.md
    ref: "D1. 토이는 Credentials provider, SAML 2.0/삼성 SSO는 실운영 목표"
code:
  - NextJSDevlog:lib/auth.ts
related:
  - "[[capabilities/auth]]"
  - "[[interfaces/auth-nextauth]]"
tags: [adr, auth, nextauth]
---
## 맥락

사내 4개 운영 시스템의 실제 인증은 NextAuth v4 + SAML 2.0(삼성 SSO)다. 그러나 12시간 교육 범위에서 SAML까지 다루기는 무리고, 사내망에서 OAuth 데모도 어렵다(폐쇄망 제약). 교육 목표는 인증의 핵심 흐름(세션·보호 라우트)을 학습하는 것이다.

## 결정

토이 프로젝트에서는 **NextAuth Credentials provider**로 인증을 데모한다. SAML 2.0/삼성 SSO는 "회사 내부에서 이렇게 확장된다"는 설명으로 마무리하고, 토이 구현 범위 밖으로 둔다.

## 대안 (기각 사유)

- **SAML 2.0 즉시 도입** — 기각: 12시간 교육 범위 초과, 폐쇄망에서 OAuth/SAML 데모 불가. 학습 목표 달성에 불필요.
- **OAuth(GitHub·Google 등) 사용** — 기각: 폐쇄망 환경에서 외부 OAuth provider 연동이 불가능.

## 결과 (트레이드오프)

- 긍정: 교육 시간·폐쇄망 제약 내에서 인증의 핵심 흐름(세션·보호 라우트)을 충분히 학습할 수 있다.
- 부정: 실운영 전환 시 provider 교체(Credentials → SAML) 필요. 단, 세션·보호 라우트 구조는 그대로 재사용 가능.

<!-- raw-backlinks -->

## 출처 (raw 백링크)

> Obsidian 그래프용 raw→wiki 연결. 정식 출처는 frontmatter `sources`.

- [auth-decisions](../../raw/meetings-contracts/auth-decisions.md)
