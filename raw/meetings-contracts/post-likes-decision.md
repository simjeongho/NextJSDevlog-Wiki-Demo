# 결정 메모 — 좋아요(likes)는 클라이언트 상태로만

> 출처: NextJSDevlog 채팅. **초기 기획(`NextJSDevlogContext_Plan.txt`)**과 **최종 구현(`NextJSDevlogContext_task.txt`)**의 차이에서 도출.
> 성격: raw — 불변. "왜 post에 likes 컬럼이 없는가"를 기록.

## 배경 — 기획 vs 구현 차이

- **초기 기획**: Post 엔티티 필드를 `id, title, excerpt, content, author, category, tags, likes, publishedAt (9개)`로 스케치(Plan.txt). "likes는 Step 5(useState 도입)에서 추가", "useState → PostCard에 좋아요 버튼 추가"로 계획됨 → **likes가 컬럼 후보였다.**
- **최종 구현**: `LikeButton`은 **`useState` 기반 클라이언트 컴포넌트**(task.txt: "useState … 좋아요 버튼, 카운터")로 구현됐고, **최종 DB 스키마(posts 테이블)에는 `likes` 컬럼이 없다.**

## 결정

좋아요는 **클라이언트 로컬 상태(useState) 데모로만** 둔다. **DB에 영속하지 않는다**(posts 테이블에 `likes` 컬럼 없음).

## 근거 (why)

- 좋아요 버튼의 교육 목적은 **useState·불변성·`'use client'` 경계 학습**이다. 이 목적엔 로컬 상태로 충분하다.
- 영속 좋아요는 별도 테이블·낙관적 업데이트·중복 방지 등 복잡도를 더해 토이 교육 범위를 벗어난다.
- 결과: 새로고침하면 좋아요 수가 초기화된다(데모 한계, 의도된 것).
