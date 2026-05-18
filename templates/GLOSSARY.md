# GLOSSARY.md — 용어집 (한국어 / 영어 매핑)

> **이 파일은 무엇인가**: 이 프로젝트에서 자주 쓰는 **도메인 용어** 를 한 자리에 정리한 사전.
>
> AI 가 한국어 ↔ 영어 ↔ 약어 ↔ 코드 식별자 사이를 정확히 매핑하게 도와줍니다. 잘못된 매핑은 곧 잘못된 코드.
>
> **왜 한국 입문자에게 특히 중요**: 한국어로 사용자가 말한 단어 ("주문") 가 코드에선 `order` / `requisition` / `purchase` 중 무엇인지 모호하면 AI 가 추측 → 잘못된 함수 호출 → 사고.

---

## 1. 도메인 핵심 용어

> 비즈니스 / 도메인 핵심 개념.

| 한국어 | 영어 | 코드 식별자 | 정의 |
|---|---|---|---|
| 상품 | Product | `product` | 판매 단위. SKU 와 1:N. |
| SKU | SKU (Stock Keeping Unit) | `sku` | 재고 관리 최소 단위. 옵션별 분리. |
| 주문 | Order | `order` | 사용자 구매 1건. 결제 + 배송 정보 포함. |
| 셀러 | Seller | `seller` | 우리 SaaS 가입자. |
| 큐 | Queue | `products_queue` | 발굴 → 대기 상태 상품 풀. |
| 라이브 | Live | `products_live` | 실제 등록 완료된 상품. |
| 마진율 | Markup Ratio | `markup_ratio` | 원가 대비 가격 배수 (예: 2.5x). |
| 박리다매 | Volume Selling | (no code) | 마진 작게 + 수량 많이. |

여러분 도메인 용어:
```
| | | | |
| | | | |
```

---

## 2. 시스템 / 인프라 용어

| 한국어 | 영어 | 코드 식별자 | 정의 |
|---|---|---|---|
| 워커 | Worker | `worker` | 백그라운드 처리 프로세스 |
| 큐 | Queue (jobs) | `job_queue` | 비동기 작업 대기열 |
| 토큰 | Token | `token` | API 인증 키 또는 JWT |
| 페이지네이션 | Pagination | `page` / `cursor` | 큰 리스트 조각내기 |
| 미들웨어 | Middleware | `middleware` | 요청 처리 전/후 후크 |

여러분 인프라 용어:
```
| | | | |
```

---

## 3. AI / 봇 관련 용어

> AI 에이전트 셋업과 관련된 용어 (학생이 자주 헷갈림).

| 용어 | 정의 | 비고 |
|---|---|---|
| LLM | Large Language Model | Claude / GPT / Gemini / Llama 등 |
| Function Calling | LLM 이 도구 함수를 호출하는 기능 | tool calling 과 동의어 |
| 시스템 프롬프트 | AI 의 역할·규칙 정의 첫 문장 | 사용자 입력보다 우선 |
| 컨텍스트 | AI 가 한 번에 읽는 텍스트 양 | 토큰 단위 측정 |
| 토큰 | LLM 단위 글자 (약 한국어 1.5자 ~ 영어 4자) | 비용 / 한도 단위 |
| 그라운딩 | Grounding (web search) | Gemini 등에서 웹 결과로 답변 보강 |
| 허루시네이션 | Hallucination | AI 가 사실 아닌 걸 자신 있게 답함 |
| RAG | Retrieval-Augmented Generation | 외부 자료 검색 후 답변 |
| 임베딩 | Embedding | 텍스트 → 벡터 변환 (검색용) |
| Path Traversal | 경로 탈출 공격 | `../../etc/passwd` 같은 입력 |

---

## 4. 사용자가 자주 쓰는 줄임말 / 신조어

> 한국 비즈니스 / 개발 현장에서 자주 쓰이는 단어. AI 가 못 알아듣는 일이 잦음.

| 줄임말 | 풀어쓰기 | 의미 |
|---|---|---|
| 디비 | Database | "디비 조회해줘" = SELECT |
| 큐 | Queue | "큐에 박아" = enqueue |
| 디플로이 | Deploy | "디플로이 해" = 배포 |
| 푸시 | Push | "푸시 보내" = git push 또는 mobile push |
| 풀 | Pull | "풀 받아" = git pull |
| 로컬 | Local | "로컬 돌려봐" = 로컬 환경 실행 |
| 프로덕 | Production | "프로덕 죽었어" = 운영 환경 장애 |
| 머지 | Merge | "머지해" = git merge / PR merge |
| 리베이스 | Rebase | "리베이스 해" = git rebase |
| 핫픽스 | Hotfix | "핫픽스 박아" = 긴급 수정 |
| 토스 | Toss (Payments) | "토스 연결해" = Toss Payments SDK |

---

## 5. 의도적 영어 유지 단어 (번역 X)

> 번역하면 혼동되니 영어 그대로 쓰는 단어.

```
- API / SDK / CLI / GUI / REST / GraphQL
- React / Vue / Next.js / FastAPI / Django
- AWS / GCP / Vercel / Cloudflare
- Git / GitHub / GitLab
- Docker / Kubernetes / VPS
- Webhook / Polling / WebSocket
- Bearer Token / OAuth / JWT
- npm / pip / cargo / brew
```

---

## 6. 우리 프로젝트 내부 코드명 (외부 노출 X)

> 우리만 쓰는 명칭. 외부 문서 / 커밋 메시지에 노출 금지.

```
| 내부 코드명 | 실제 의미 |
| WILD_SNIPER | 자동 트레이딩 봇 (구체 이름 노출 X) |
| Project X | (예시 코드명) |
```

여러분 내부 명칭:
```
| | |
```

---

## 7. 이 파일을 채우면 vs 안 채우면

### 안 채운 경우의 전형

**상황**: 사용자가 "주문 큐에 박아줘" 라고 함
- AI 추측 1: `order_queue.enqueue()` → 잘못된 함수
- AI 추측 2: 새 함수 `add_order_to_queue()` 만듦 → 기존 컨벤션 위반
- AI: "어느 queue 인가요?" → 사용자가 설명 (3분)
- 결과: 5분 손실 + 컨벤션 어긋난 코드 잔존

### 잘 채워둔 경우

**같은 상황**:
- AI: GLOSSARY §1 ("큐 = `products_queue`") + §2 ("큐 = `job_queue`") 확인 → 컨텍스트로 §1 선택
- AI: "products_queue 에 박는 거 맞죠?" 1초 확인 → 정확한 함수 호출
- 결과: 10초로 마무리

### 시간 절약

- 처음 작성: 30분 (도메인 깊이에 따라 변동)
- 매 세션 절약: 5~15분 (용어 추측 / 정정)
- **3-5 세션 만에 본전**

---

## 8. 갱신 규칙

- 새 용어 도입 (코드명, 약어, 신조어) → 즉시 §1 / §4 / §6 추가
- 용어 변경 (rename) → 옛 용어 strikethrough + 새 용어 추가
- 분기별 (3개월) 전체 검토 — 안 쓰는 용어 정리

마지막 갱신: `YYYY-MM-DD`

---

## 9. 처음 채우는 사람을 위한 안내

1. **§1 (도메인 용어) 부터** — 비즈니스 핵심 5~10개만 우선 박기
2. **§4 (줄임말)** — 매번 헷갈리는 단어 3~5개
3. **§6 (내부 코드명)** — 우리만 쓰는 이름이 있다면 즉시 박기
4. **§2 (인프라), §3 (AI 용어), §5 (영어 유지)** — 점진적으로 채움

처음부터 다 채우려 하지 마세요. 한 달 작업 후 자연스럽게 누적됩니다.

봇한테 물어볼 만한 것:
> "GLOSSARY.md §1 채우는 거 도와줘. 우리는 한국 셀러 대상 SaaS 야."
