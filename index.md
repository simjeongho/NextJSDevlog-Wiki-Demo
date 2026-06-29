# Index — 콘텐츠 카탈로그 (단일 진입점)

> 이 파일은 LLM이 가장 먼저 읽는 진입점이다. ingest마다 갱신한다.
> concept 열거는 이 파일 한 곳에만 둔다 (인덱스 중복 금지 — D13).
> ~100페이지 초과 시 타입별 하위 인덱스(wiki/<type>/_index.md)로 분할한다.

## raw → wiki ingest 기록
| 날짜 | raw 출처 | 생성/갱신 concept |
|---|---|---|
| 2026-06-29 | raw/requirements/devlog-product-requirements.md | capabilities/devlog |
| 2026-06-29 | raw/screen-definitions/devlog-post-screens.md | entities/post · queries/post-list · queries/post-get-by-slug · queries/post-tags · queries/post-create · interfaces/post-create-action · (갱신)capabilities/devlog |
| 2026-06-29 | raw/meetings-contracts/devlog-post-decisions.md | decisions/slug-as-identifier · decisions/author-anonymous-until-auth · decisions/tag-single-denormalized · decisions/read-server-component-write-server-action · decisions/date-string-storage · policies/slug-derivation · policies/reading-time-calculation · policies/excerpt-auto-generation · (갱신)entities/post,queries/post-create,interfaces/post-create-action,capabilities/devlog |
| 2026-06-30 | raw/requirements/study-tracking-requirements.md | capabilities/study-tracking |
| 2026-06-30 | raw/screen-definitions/study-tracking-screens.md | entities/study-log · queries/study-session-create · queries/study-daily-map · queries/study-weekly · queries/study-stats · interfaces/study-session-action · (갱신)capabilities/study-tracking |
| 2026-06-30 | raw/meetings-contracts/study-tracking-decisions.md | policies/min-session-duration · policies/user-data-isolation · policies/study-stats-rules · decisions/kst-date-aggregation · (갱신)entities/study-log,interfaces/study-session-action,queries/study-stats,queries/study-daily-map,queries/study-weekly,capabilities/study-tracking |
| 2026-06-30 | raw/requirements/auth-requirements.md | capabilities/auth |
| 2026-06-30 | raw/screen-definitions/auth-screens.md | entities/user · interfaces/auth-nextauth · (갱신)capabilities/auth |
| 2026-06-30 | raw/meetings-contracts/auth-decisions.md | decisions/credentials-provider · policies/protected-routes · decisions/author-from-session · (대체)decisions/author-anonymous-until-auth→deprecated · (갱신)entities/post,entities/study-log,interfaces/post-create-action,policies/user-data-isolation,capabilities/auth |
| 2026-06-30 | raw/meetings-contracts/post-likes-decision.md | decisions/likes-client-only · (갱신)entities/post,capabilities/devlog |

## capabilities
- [[capabilities/devlog]] — DevLog 글 관리(작성·조회) SPINE 허브 (R1~R5)
- [[capabilities/study-tracking]] — 학습 기록·시각화(타이머·잔디밭·차트) SPINE 허브 (R1~R5)
- [[capabilities/auth]] — 인증·세션·보호 라우트 SPINE 허브 (R1~R4) — 글·학습기록 슬라이스의 공통 기반

## processes

## entities
- [[entities/post]] — 글 1건의 데이터 모양 (slug·title·author·date·tag·excerpt·content·readingTime·coverImage)
- [[entities/study-log]] — 학습 기록 1건 (userId·startedAt·durationSeconds·createdAt)
- [[entities/user]] — 세션 사용자 신원 (id·name, DB 테이블 없음·세션 출처)

## queries
- [[queries/post-list]] — 글 목록 조회 (작성일 최신순)
- [[queries/post-get-by-slug]] — slug 단건 조회 (없으면 404)
- [[queries/post-tags]] — 태그 목록 조회 (중복 제거)
- [[queries/post-create]] — 글 생성 INSERT (필수 3필드 + 파생 필드 자동)
- [[queries/study-session-create]] — 학습 세션 저장 INSERT (타이머 정지 시)
- [[queries/study-daily-map]] — 일자별 학습량 집계 (잔디밭, 26주)
- [[queries/study-weekly]] — 최근 7일 학습 시간 집계 (주간 차트, 분)
- [[queries/study-stats]] — 학습 통계 집계 (누적·이번 주·연속일수)

## interfaces
- [[interfaces/post-create-action]] — 글 작성 Server Action (폼 제출 경계)
- [[interfaces/study-session-action]] — 학습 세션 저장 Server Action (타이머→저장)
- [[interfaces/auth-nextauth]] — NextAuth 인증 경계 (로그인/로그아웃·세션 발급)

## policies
- [[policies/slug-derivation]] — slug 파생·유니크 규칙 (제목→slug, UNIQUE)
- [[policies/reading-time-calculation]] — 읽기 시간 계산 (ceil(글자수/500))
- [[policies/excerpt-auto-generation]] — 요약 자동 생성 (본문 앞 100자)
- [[policies/min-session-duration]] — 최소 학습 세션 60초 미만 저장 거부 (D1)
- [[policies/user-data-isolation]] — 학습 데이터 본인 격리·비로그인 리다이렉트 (D4)
- [[policies/study-stats-rules]] — 통계 카드 3종 계산 기준 (누적·이번주 월요일·streak) (D3)
- [[policies/protected-routes]] — 보호 라우트 미들웨어+페이지 이중 방어 (/write·/dashboard) (D2)

## decisions
- [[decisions/slug-as-identifier]] — 글 식별자를 숫자 id 대신 slug로 (D1)
- [[decisions/author-anonymous-until-auth]] — author 임시 "익명" (D4) · **deprecated** → [[decisions/author-from-session]]로 대체
- [[decisions/tag-single-denormalized]] — 태그 단일·비정규화 문자열 컬럼 (D5)
- [[decisions/read-server-component-write-server-action]] — 읽기=SC / 쓰기=Server Action (D6)
- [[decisions/date-string-storage]] — date를 YYYY-MM-DD 문자열로 저장 (D7)
- [[decisions/kst-date-aggregation]] — 일자별 집계를 KST 로컬 기준으로 (UTC 아님) (D2)
- [[decisions/credentials-provider]] — 인증 provider를 Credentials로 (SAML은 실운영 목표) (D1)
- [[decisions/author-from-session]] — 작성자·소유자를 세션 사용자로 (author-anonymous 대체) (D3)
- [[decisions/likes-client-only]] — 좋아요는 클라이언트 상태로만, DB 미영속 (기획↔구현 차이)

## infrastructure

## runbooks

## references
