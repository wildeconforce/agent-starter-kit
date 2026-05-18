# 0001. 아키텍처 결정 기록 (ADR) 템플릿

> **이 파일은 무엇인가**: 프로젝트의 **중요한 결정** 하나를 기록하는 표준 양식.
>
> MADR (Markdown Architectural Decision Records) 형식 — 2026 년 산업 표준.
> "왜 A 대신 B 를 선택했지?" 라는 질문이 6 개월 후 사라지지 않게 해줍니다.
>
> **단일 파일 `DECISIONS.md` 보다 좋은 이유**:
> - 결정 1 개 = 파일 1 개 → git history 가 깨끗
> - 파일명에 결정 요지가 박힘 (`0023-use-supabase-over-firebase.md`)
> - 결정 변경 시 새 ADR 만들고 옛 ADR 의 status 만 deprecated 로
> - 검색이 압도적으로 빠름 (파일명 grep)
>
> 새 ADR 만들 때 이 파일을 복사 → 번호 + 제목 변경 → 채우기.

---

## 양식

### 파일명 규칙
`NNNN-짧은-제목-동사구.md`

예시:
- `0001-template.md` (이 파일 — 영구 보존)
- `0002-use-supabase-over-firebase.md`
- `0003-switch-from-rest-to-graphql.md`
- `0004-deprecate-v3-bot-on-2026-05-12.md`
- `0005-adopt-tailwind-over-css-modules.md`

번호는 4 자리. 제목은 영어 동사구 (한국어도 가능하지만 영어 권장 — 파일명 정렬·검색 편함).

---

# {NNNN}. {결정 한 줄 요약}

- **상태**: proposed / accepted / deprecated / superseded by [NNNN]
- **날짜**: YYYY-MM-DD
- **결정자**: [본인 이름 또는 팀]
- **태그**: [예: infra, frontend, security, ops]

## 컨텍스트

> 어떤 상황에서 이 결정이 필요했나? 2-4 문장.

```
[예시]
프로젝트 데이터 저장소를 결정해야 했다.
처음엔 빠른 프로토타입용으로 SQLite 를 쓰고 있었지만,
멀티테넌트 SaaS 로 확장하면서 동시 쓰기 한계가 드러났다.
2026-05-12 야간에 동시 가입자 12 명에서 lock 에러 발생.
```

## 결정

> 무엇을 결정했나? 1-3 문장.

```
[예시]
PostgreSQL 17 을 메인 DB 로 채택한다.
관리형 호스팅은 Supabase (KR 리전, $25/월 Pro 플랜) 를 사용한다.
이전 SQLite 데이터는 마이그레이션 스크립트로 5/15 까지 이관한다.
```

## 결정 근거

> 왜 이 결정이 다른 옵션보다 나은가?

```
[예시]
- 동시 쓰기 한계 = 우리 SaaS 의 핵심 요건 → SQLite 탈락
- 셀프 호스팅 PostgreSQL 은 운영 부담 (백업·장애 대응) 부담 → Supabase 선택
- Supabase Auth + RLS = 멀티테넌트 격리 자연스러움 (추가 코드 X)
- 한국 셀러 데이터 = KR 리전 필수 → Supabase 의 ap-northeast-2 활용
- $25/월 = 첫 100 셀러까지 충분, 그 이후도 $99/월 까지 여유
```

## 검토한 대안

> 결정 안 한 옵션들 + 왜 안 됐는지.

| 대안 | 장점 | 단점 | 채택? |
|---|---|---|---|
| 옵션 A: SQLite 유지 | 무료, 셋업 0 | 동시 쓰기 한계 | ❌ |
| 옵션 B: Firebase (Firestore) | 무료 시작, 글로벌 | 한국 latency, RLS 불편, vendor lock-in | ❌ |
| 옵션 C: Supabase | RLS 자연스러움, KR 리전, Postgres 표준 | 월 $25 발생 | ✅ |
| 옵션 D: AWS RDS | 안정성 | 셋업 복잡, 운영 부담 | ❌ |

## 결과 / 부작용

> 이 결정이 일으킨 변화 + 다른 곳에 미친 영향.

```
긍정:
- 동시 가입자 lock 에러 해결
- Supabase Auth 로 OAuth 4 종 무료 추가 (Google / GitHub / Kakao / Naver)
- 멀티테넌트 RLS 검증 1 일 만에 완성

부정:
- 월 $25 고정 비용 발생
- Supabase SDK 가 Python 3.14 에서 빌드 실패 → REST API 직접 호출 우회
- vendor lock-in 일부 발생 (RLS 정책이 Postgres-specific)

후속 작업:
- 2026-06-01 까지 모든 SQLite 코드 제거
- Supabase 비용 monitor 알람 설정 (월 $30 초과 시 알림)
```

## 참고 자료

- [Supabase 공식 비교 페이지](https://supabase.com/alternatives)
- [PostgreSQL 17 동시성 가이드](https://www.postgresql.org/docs/17/mvcc.html)
- 내부 prototype 결과: `docs/prototypes/2026-05-10-db-load-test.md`

---

## 이 양식을 사용하면 vs 안 쓰면

### 안 쓰는 경우의 전형

**상황**: 6 개월 후 신규 합류자가 코드 봄
- 신규: "왜 SQLite 안 쓰고 Supabase 썼지?"
- 사용자: "음... 그때 동시 가입자가 많아서?"
- 신규: "그럼 지금 사용량 줄었으니 다시 SQLite 로 가야 하나?"
- 사용자: 결정 근거 다시 떠올리는 데 30 분, 정확하지 않음
- 결과: 같은 결정을 또 검토 + 같은 결론 도달 (시간 낭비) 또는 잘못된 회귀 결정

### 잘 쓰는 경우

**같은 상황**:
- 신규: `docs/adr/` 폴더 grep `supabase` → `0002-use-supabase-over-firebase.md` 발견
- 컨텍스트 + 결정 + 근거 + 대안 + 결과 5 분 안에 다 파악
- 결과: 회귀 결정이 필요한 진짜 케이스만 새 ADR 작성

### 시간 절약

- ADR 1 개 작성: 15-30 분
- 6 개월 후 재참조 시 절약: 30-60 분 / 결정
- **2 번째 참조에서 본전**

---

## 작성 팁

1. **결정 즉시 작성** — 1 주 지나면 컨텍스트 1/3 사라짐, 1 개월 지나면 거의 다 사라짐
2. **장점·단점 솔직히** — 단점 숨기면 6 개월 후 자기 자신을 속이게 됨
3. **검토한 대안 최소 2 개** — "다른 거 검토 안 함" = 검토 누락 위험
4. **status 유지** — 결정 무효화 시 deprecated 로 표시, 새 ADR 에서 superseded 링크
5. **번호 충돌** — 4 자리 번호로 충분. 9999 까지 가도 안 부족

---

## 자주 묻는 질문

**Q. 모든 결정에 ADR 작성?**

A. 아니. **되돌리기 비싼 결정** 만. 예: DB 선택, 인증 방식, 결제 SDK, 핵심 라이브러리 (예: React vs Vue). 사소한 변수명 / 폴더 구조는 ADR 필요 X.

**Q. 결정을 바꾸면?**

A. 새 ADR 작성 + 옛 ADR 의 status 를 `superseded by NNNN` 로 변경. 옛 ADR 삭제 X (history 보존).

**Q. 영어로? 한국어로?**

A. 본문은 한국어 OK. 파일명만 영어 동사구 권장 (정렬·검색 편의). 팀 합의에 따라 100% 한국어도 가능.

**Q. 작성자는?**

A. 결정한 사람. 1 인 운영이면 본인 이름. 여러 명이면 PR 리뷰어 + 작성자 둘 다 명시.

---

## 첫 ADR 작성 가이드

1. 이 파일 (`0001-template.md`) 을 복사 → `0002-{your-decision}.md`
2. 위쪽 양식 부분 삭제 (이 ADR 만 양식 보존 — 다른 ADR 은 결정만 적음)
3. `# {NNNN}. {제목}` 부터 채우기
4. 1 번부터 7 번 섹션 순서대로 작성
5. 결정자·날짜·태그 빈 칸 없이 채우기
6. 커밋: `docs(adr): add 0002 — switch from sqlite to supabase`

봇에게 물어볼 만한 것:
> "ADR 0002 작성 도와줘. SQLite 에서 Supabase 로 옮긴 이유 정리."
