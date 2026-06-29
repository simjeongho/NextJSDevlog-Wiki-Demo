# Index — 콘텐츠 카탈로그 (단일 진입점)

> 이 파일은 LLM이 가장 먼저 읽는 진입점이다. ingest마다 갱신한다.
> concept 열거는 이 파일 한 곳에만 둔다 (인덱스 중복 금지 — D13).
> ~100페이지 초과 시 타입별 하위 인덱스(wiki/<type>/_index.md)로 분할한다.

## raw → wiki ingest 기록
| 날짜 | raw 출처 | 생성/갱신 concept |
|---|---|---|
| 2026-06-29 | raw/requirements/devlog-product-requirements.md | capabilities/devlog |
| 2026-06-29 | raw/screen-definitions/devlog-post-screens.md | entities/post · queries/post-list · queries/post-get-by-slug · queries/post-tags · queries/post-create · interfaces/post-create-action · (갱신)capabilities/devlog |

## capabilities
- [[capabilities/devlog]] — DevLog 글 관리(작성·조회) SPINE 허브 (R1~R5)

## processes

## entities
- [[entities/post]] — 글 1건의 데이터 모양 (slug·title·author·date·tag·excerpt·content·readingTime·coverImage)

## queries
- [[queries/post-list]] — 글 목록 조회 (작성일 최신순)
- [[queries/post-get-by-slug]] — slug 단건 조회 (없으면 404)
- [[queries/post-tags]] — 태그 목록 조회 (중복 제거)
- [[queries/post-create]] — 글 생성 INSERT (필수 3필드 + 파생 필드 자동)

## interfaces
- [[interfaces/post-create-action]] — 글 작성 Server Action (폼 제출 경계)

## policies

## decisions

## infrastructure

## runbooks

## references
