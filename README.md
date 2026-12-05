> **새 버전 v2가 나왔습니다 →** [wildeconforce/agent-starter-kit-v2](https://github.com/wildeconforce/agent-starter-kit-v2)
> 클로드 구독(Pro/Max)만 있으면 exe 하나로 Claude Code + 텔레그램 봇 + 리모트 컨트롤 + 목적별 작업 팩까지. API 키가 필요 없습니다.
> 이 저장소(v1, Gemini 자체 봇)는 더 이상 업데이트하지 않습니다.

# telegram-ai-agent

폰에서 텔레그램으로 호출하는 나만의 AI 에이전트.
파일 읽기 / 쓰기 + 웹 검색 + 자료 조사 + 자동 시작.

> 🆕 **컴퓨터 처음 만지는 분은 [INSTALL.md](INSTALL.md) 로 가세요.**
> 마우스 + 키보드만 알면 따라할 수 있게 한 줄씩 적혀있습니다.

> Mac 사용자는 [INSTALL_MAC.md](INSTALL_MAC.md) 로 가세요.

---

## 1. 이 키트가 하는 일

- 작업 폴더의 파일 읽기 / 쓰기
- 인터넷 검색 (DuckDuckGo)
- 웹페이지 내용 가져오기
- 자료 조사 후 정리 · 글쓰기
- 컴퓨터 켜질 때 자동 시작
- 시작 시 텔레그램에 "준비 완료" 알림

ChatGPT 처럼 **단순 대화만 하는 게 아니라**, "AI 트렌드 검색해서 ai-trend.md 로 저장해줘" 같은 **실제 작업** 을 처리합니다.

---

## 2. 5 분 셋업 (Quick Start)

### 2-1. 준비물 4 가지

| 항목 | 발급처 | 시간 |
|------|--------|------|
| **Google AI Studio API 키** | https://aistudio.google.com/app/apikey | 1 분 |
| **텔레그램 봇 토큰** | 텔레그램 `@BotFather` → `/newbot` | 2 분 |
| **본인 텔레그램 user ID** | 텔레그램 `@userinfobot` → `/start` | 1 분 |
| **Python 3.10+** | https://python.org/downloads ("Add to PATH" 반드시 체크) | 5 분 |

> 더 간편: **AgentClient.exe 다운로드** (Windows 만, [Releases](https://github.com/wildeconforce/agent-starter-kit/releases) 페이지에서) → Python 설치 불필요, 더블클릭 → API 키 + 봇 토큰만 GUI 에 입력 → "시작" 버튼 클릭.

### 2-2. (Python 흐름) 패키지 설치

PowerShell:
```
py -m pip install -r requirements.txt
```

> `python` 대신 `py` 사용 권장 — Python Launcher 라서 "Add to PATH" 체크 안 했어도 무조건 작동.

### 2-3. (Python 흐름) bot.py 키 입력

`bot.py` 상단 3 개 변수 채우기:

```python
GOOGLE_API_KEY = "AIzaSy..."
TELEGRAM_BOT_TOKEN = "1234567890:..."
ALLOWED_USER_IDS = [123456789]  # 본인 텔레그램 user ID
```

### 2-4. 실행

Python 흐름:
```
python bot.py
```

AgentClient.exe 흐름: 더블클릭 → "시작" 버튼 클릭

콘솔 또는 GUI 로그에 "AI 에이전트 시작 중..." 떠야 정상.
동시에 텔레그램에 "AI 에이전트 준비 완료" 메시지가 와야 셋업 성공.

> ⚠️ **새로 만든 봇이 처음엔 묵묵부답** 입니다. BotFather 가 만들어준 봇 = 빈 껍데기. AgentClient.exe 또는 bot.py 가 실행돼야 봇이 깨어납니다. BotFather 가 SIM 카드 발급, 봇 코드가 핸드폰. 둘 다 있어야 전화 받습니다.

---

## 3. 사용 예시

텔레그램 봇에게:

- `"오늘 할 일 3가지를 todo.md 로 저장해줘"` → 파일 작성
- `"agent-workspace 폴더 뭐 있어?"` → 폴더 목록
- `"todo.md 읽어줘"` → 파일 읽기
- `"2026 년 AI 트렌드 검색해서 알려줘"` → 웹 검색
- `"ChatGPT 와 Gemini 비교해서 ai-compare.md 로 저장해줘"` → 검색 + 정리 + 저장

작업 결과는 `~/Desktop/agent-workspace/` 에 저장됩니다.

---

## 4. 컨텍스트 엔지니어링 템플릿 (`templates/`)

> **이게 이 키트의 진짜 가치입니다.**
>
> 봇을 단순 대화 챗봇으로 쓰는 사람과 **진짜 에이전트** 로 쓰는 사람의 차이 = 이 templates/ 폴더를 채우느냐 아니냐.

`templates/` 폴더에는 6 개의 표준 MD 파일이 들어있습니다. 필요한 것만 골라서 **`agent-workspace/` 에 복사** 하고 채워 사용하세요.

| 파일 | 1 줄 역할 | 필수도 |
|------|-----------|--------|
| [`CLAUDE.md`](templates/CLAUDE.md) | AI 에게 주는 프로젝트 지침 (톤 · 우선순위 · 금기) | ⭐⭐⭐ |
| [`AGENTS.md`](templates/AGENTS.md) | 여러 AI 도구 공통 컨벤션 (Claude / Cursor / Copilot / Aider 모두 자동 읽음, **2026 산업 표준**) | ⭐⭐⭐ |
| [`MEMORY.md`](templates/MEMORY.md) | 세션 간 영속 메모리 (현재 작업 / 결정 / 자주 묻는 사실) | ⭐⭐ |
| [`TESTING.md`](templates/TESTING.md) | 코드 변경 후 검증 절차 + 완료 조건 | ⭐⭐ |
| [`GLOSSARY.md`](templates/GLOSSARY.md) | 한국어 / 영어 / 코드 식별자 용어 매핑 | ⭐ |
| [`docs/adr/0001-template.md`](templates/docs/adr/0001-template.md) | 결정 1 개 = 파일 1 개 (MADR 산업 표준) | ⭐ |

### 4-1. 어떻게 시작하나

```
1. agent-starter-kit/templates/ 안의 파일을 보고 필요한 것 선택
2. ~/Desktop/agent-workspace/ 에 복사
3. 봇에게 시키기: "CLAUDE.md §1 채우는 거 도와줘. 우리 프로젝트는 [설명]"
4. 봇이 §1 채우고 나면 §2, §3 순서대로
5. 한 번에 다 채우려 하지 말 것 — §1 + §3 (금기) 부터
```

### 4-2. 시간 ROI

- 처음 작성: 1-2 시간 (모든 템플릿 한 번에 안 채워도 됨)
- 매 세션 절약: 10-25 분 (질문 / 정정 / 컨벤션 충돌 제거)
- **3-5 세션 만에 본전**, 이후는 순이익
- 6 개월 후: "왜 이렇게 결정했지?" 가 사라짐 (`docs/adr/` 에 박혀있음)

### 4-3. 안 채우면 어떻게 되나

- AI 가 매 세션 같은 질문 5 개 반복
- 톤 / 컨벤션이 매번 다름 → 코드베이스 일관성 깨짐
- 1 개월 후 옛 결정 근거 사라짐 → 같은 결정 다시 검토 (시간 낭비)
- 다른 AI 도구 (Cursor / Copilot) 쓸 때마다 다른 스타일 → 충돌

---

## 5. 모델 선택 가이드

> 이 키트는 기본적으로 **Google Gemini 3.5 Flash** 를 사용합니다 (2026-05-19 GA, function calling 더 안정 + 에이전트 작업 성능 향상). 무료 한도 내 동작.
> 다른 모델로 바꾸고 싶다면 아래 비교표 참고하세요.

> **2.5 → 3.5 마이그레이션 노트** (v1.1-beta, 2026-05-20):
> - 모델 ID 만 `gemini-2.5-flash` → `gemini-3.5-flash` 로 변경 (drop-in)
> - 기존 `google-generativeai` SDK 와 호환 (FutureWarning 떠도 정상)
> - 문제 발생 시 `bot.py` 의 `MODEL_NAME` 을 `"gemini-2.5-flash"` 로 복원
> - 3.5 Flash 는 `thinking_level` 디폴트 `medium` — 단순 작업은 응답이 약간 느려질 수 있음

### 5-1. 무료 모델 비교 (2026-05 기준)

| 모델 | 출처 | 호출 방식 | 한국어 | Function Calling | 무료 한도 | 추천 용도 |
|------|------|-----------|--------|------------------|-----------|-----------|
| **Gemini 3.5 Flash** | Google AI Studio API | 직접 API | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ 최고 안정 | Free tier 존재 (AI Studio 에서 확인) | **글쓰기 + 작업 자동화 전반 (기본, 2026-05-19 GA)** |
| **Gemini 2.5 Flash** | Google AI Studio API | 직접 API | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ 안정 | 10 RPM / 250 RPD / 250K TPM | 3.5 호환 이슈 시 fallback |
| **Gemini 2.5 Pro** | Google AI Studio API | 직접 API | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 5 RPM / 100 RPD | 어려운 추론 / 긴 문서 분석 |
| **DeepSeek V3.1** | DeepSeek API or OpenRouter | API | ⭐⭐⭐ | ⭐⭐⭐⭐ | $0.27/1M (저렴) | 비용 우선 / 대량 처리 |
| **Qwen 3 (235B)** | OpenRouter free | API | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | OpenRouter 일일 한도 | 한국어 양호 + 멀티턴 |
| **Llama 4 (Maverick / Scout)** | OpenRouter free | API | ⭐⭐⭐ | ⭐⭐⭐ | OpenRouter | 영어 작업 |
| **gpt-oss-120b** | OpenRouter free | API | ⭐⭐⭐ | ⭐⭐⭐⭐ | OpenRouter | OpenAI 호환 환경 |
| **Qwen 2.5 7B Instruct** | Ollama 로컬 | 로컬 | ⭐⭐⭐ | ⭐⭐⭐ 70% | 무제한 (전기세) | 오프라인 / 보안 민감 |
| **Llama 3.1 8B** | Ollama 로컬 | 로컬 | ⭐⭐ | ⭐⭐⭐ | 무제한 | 영어 단순 자동화 |
| **DeepSeek R1 Distill 8B** | Ollama 로컬 | 로컬 | ⭐⭐ | ⭐⭐ | 무제한 | 로컬 추론 / 코드 |

### 5-2. OpenRouter 통한 모델 vs Google API 통한 모델

| 항목 | Google AI Studio API (Gemini 직빵) | OpenRouter (다중 모델 라우팅) |
|------|-----------------------------------|-------------------------------|
| **셋업** | API 키 1 개 | API 키 1 개 + 모델 ID 선택 |
| **비용** | Free tier 충분 | 모델별 다름, 무료 모델 다수 |
| **속도** | 빠름 (직접) | OpenRouter 한 hop 추가 (~200ms) |
| **모델 선택** | Gemini 만 | Claude / Gemini / DeepSeek / Llama / Qwen / GPT-OSS 등 100+ |
| **Fallback** | 단일 | Provider 폭주 시 자동 다른 모델로 |
| **Function Calling** | 최고 안정 | 모델별 편차 (Gemini · Claude > 나머지) |
| **데이터 정책** | Google 정책 | 모델별 다름 (OpenRouter 가 메타) |
| **추천** | **에이전트 기본** | **모델 비교 실험 / 대량 처리 / 다중 fallback** |

### 5-3. 로컬 LLM vs 클라우드

| 항목 | 로컬 (Ollama + Qwen 2.5 7B) | 클라우드 (Gemini Flash) |
|------|-----------------------------|-------------------------|
| **품질 (한국어)** | 6/10 | 9/10 |
| **품질 (글쓰기)** | 5/10 | 9/10 |
| **품질 (분류 · 추출)** | 7/10 | 9/10 |
| **속도 (RTX 4060)** | 1-2초 | 2-3초 |
| **대량 처리 (1만+ 건)** | 무제한 | rate limit |
| **비용** | 무료 (전기세 일 ~₩200) | 무료 (한도 내) |
| **오프라인** | ✅ | ❌ |
| **보안 (외부 송신 X)** | ✅ | ❌ (Google 서버) |
| **Function calling 정확도** | 70% | 95% |

**판단 룰**:
- 글쓰기 · 자동화 메인 = **클라우드 (Gemini Flash 권장)**
- 1 만 건 + 단순 분류 = **로컬 (Qwen 2.5 7B)**
- 민감 데이터 (개인정보 / 사내 기밀) = **로컬 필수**
- 하이브리드 = 일반은 클라우드, 보안 / 대량은 로컬

---

## 6. 가장 효과적으로 사용하는 방법

### 6-1. 일일 / 주간 리츄얼 (권장)

**아침** (5 분):
```
1. 봇한테: "MEMORY.md 의 §2 (현재 작업) 읽고 오늘 우선순위 알려줘"
2. 새 작업 시작 전: "이 작업은 CLAUDE.md §3 (금기) 위반 없는지 확인"
3. 큰 결정 직전: "이거 ADR 작성할 가치 있는지 판단해줘"
```

**저녁** (5 분):
```
1. 봇한테: "오늘 한 일 한 줄로 MEMORY.md §6 (최근 활동) 에 추가"
2. 막힌 항목이 있으면 MEMORY.md §5 (결정 대기) 에 기록
3. 새 결정 했으면 docs/adr/ 에 추가
```

**주간** (15 분, 일요일 권장):
```
1. MEMORY.md §6 (최근 활동) 정리 — 10 건 넘으면 오래된 줄 삭제
2. AGENTS.md §10 (갱신 주기) 의 stale 항목 검토
3. 한 주 결정 중 ADR 누락된 거 있는지 봇과 함께 확인
```

### 6-2. Function Calling 스위트 스폿

이 봇이 가장 잘하는 작업 유형 (위에서 아래로):

1. **자료 조사 + 정리 + 저장** — "X 검색해서 X-summary.md 로 저장해줘"
2. **누적 메모리 갱신** — "오늘 결정 사항 MEMORY.md 에 한 줄 추가"
3. **여러 파일 통합 분석** — "agent-workspace 의 todo.md + decisions.md 읽고 우선순위 매겨줘"
4. **콘텐츠 변환** — "raw-meeting-notes.txt 읽고 회의록 양식으로 정리"
5. **반복 작업** — "data/orders.csv 의 각 행을 한 문장으로 요약"

**부적합한 작업** (다른 도구 권장):
- 실시간 데이터 모니터링 (cron + 별도 스크립트가 나음)
- 외부 시스템 통합 (Zapier / n8n / 직접 코드가 나음)
- 큰 파일 (>100KB) 분석 (별도 RAG 시스템 필요)
- 결제 / 송금 같은 미션 크리티컬 (절대 금지)

### 6-3. 봇 호출 패턴 (시간 절약 팁)

**효과 적음**:
> "AI 가 뭐야?" → 단순 대화 (ChatGPT 와 차이 없음)

**효과 큼**:
> "AI 트렌드 5 개 검색해서 ai-trend-2026-05-18.md 로 저장해줘. 각 트렌드는 한 줄 설명 + 출처 링크. 마지막에 한국 시장 영향 한 단락 추가."

차이: **명확한 출력 형식 + 저장 위치 + 추가 요구** 까지 다 적힘 → AI 가 한 번에 완성 → 왕복 X.

### 6-4. 봇이 막힐 때 (디버깅)

순서대로 시도:

1. 같은 질문 다시 (LLM 비결정성)
2. 더 구체적으로 (예시 + 출력 형식 + 길이 명시)
3. CLAUDE.md / AGENTS.md 의 관련 섹션 확인 — AI 가 잘못 해석하고 있을 수도
4. 로그 확인 (AgentClient GUI 또는 콘솔)
5. 작업 폴더 안에 비정상 파일 있는지 (path traversal 시도 차단됐을 가능성)
6. API 키 / 봇 토큰 만료 여부

---

## 7. 구조

```
.
├── bot.py              ← Python 흐름 에이전트 본체 (~240 줄)
├── requirements.txt    ← 패키지 5 개
├── start_bot.bat       ← Windows 자동 시작 (Python 흐름)
├── start_bot.command   ← Mac 자동 시작 (Python 흐름)
├── templates/          ← 컨텍스트 엔지니어링 6 종 (이 키트의 진짜 가치)
│   ├── CLAUDE.md
│   ├── AGENTS.md
│   ├── MEMORY.md
│   ├── TESTING.md
│   ├── GLOSSARY.md
│   └── docs/adr/0001-template.md
├── README.md           ← 이 파일
├── INSTALL.md          ← Windows 풀 가이드 (마우스 + 키보드만)
├── INSTALL_MAC.md      ← Mac 풀 가이드
└── LICENSE             ← MIT
```

**Windows 한 줄 다운로드 (.exe 흐름)**: [GitHub Releases](https://github.com/wildeconforce/agent-starter-kit/releases) → AgentClient.exe

---

## 8. 보안 모델

- **작업 폴더 격리**: 봇은 `~/Desktop/agent-workspace/` 안에서만 파일 접근. 그 밖은 차단 (path traversal 거부).
- **사용자 화이트리스트**: `ALLOWED_USER_IDS` 에 등록된 텔레그램 user ID 만 응답. **빈 리스트면 누구나 접근 가능** (반드시 본인 ID 박을 것).
- **외부 데이터 노출 X**: API 키 / 토큰은 본인 PC 에만 저장. 봇 응답이 외부 서버로 가지 않음 (Gemini API 호출은 Google 서버 통과).
- **민감 데이터**: 개인정보 / 사내 기밀은 로컬 LLM (Ollama) 으로 전환 권장 (§5-3 참조).

---


## Security

Audited with Claude Mythos 5.2 (early access) in December 2026.

## 9. 내장 도구 5 개 (Function Calling)

| 도구 | 역할 |
|------|------|
| `list_files(directory)` | 작업 폴더 목록 |
| `read_file(filename)` | 파일 읽기 |
| `write_file(filename, content)` | 파일 쓰기 |
| `web_search(query)` | 웹 검색 (DuckDuckGo) |
| `fetch_url(url)` | 웹페이지 내용 가져오기 |

도구를 더 추가하려면 `bot.py` 에 새 함수를 정의하고 `TOOLS` 리스트에 넣으면 됩니다.

다음 단계 (강의 2 편 / 3 편) 에서 추가될 도구:
- **2 편**: `run_command(cmd)` — 셸 명령 실행 (보안 안내 필수)
- **3 편**: 클라우드 24/7 운영 + DB persist + 멀티 봇 관리

---

## 10. 자주 막히는 지점 (Troubleshooting)

| 증상 | 원인 | 해결 |
|------|------|------|
| 새 봇한테 보내도 무응답 | bot.py / AgentClient.exe 가 안 켜져있음 | 먼저 봇 본체 실행 |
| `ModuleNotFoundError: google` | pip 설치 누락 | `py -m pip install -r requirements.txt` |
| `Windows SmartScreen 경고` | unsigned .exe | "추가 정보" → "실행" |
| 봇이 작업 폴더 밖 파일 못 읽음 | 보안 차단 (정상 동작) | agent-workspace 안으로 파일 이동 |
| 봇이 모르는 척 함 | Function calling 호출 실패 | 더 구체적인 명령 + CLAUDE.md 갱신 |
| `start_bot.bat` 한글 깨짐 | cmd.exe cp949 vs UTF-8 | v4 (ASCII 영문화) 사용 |

더 자세한 디버깅: [INSTALL.md](INSTALL.md) Troubleshooting 섹션.

---

## 11. 라이선스

MIT

---

## 12. 후속 시리즈

- 강의 1 편 (이 키트) — Function calling 기본 + 도구 5 개
- 강의 2 편 — `run_command` 셸 도구 추가 + 보안 안내
- 강의 3 편 — 클라우드 24/7 운영 + DB persist
- AgentClient v1.0-beta — 더블클릭 설치형 (Windows 만, [Releases](https://github.com/wildeconforce/agent-starter-kit/releases))

질문 / 버그 보고: [Issues](https://github.com/wildeconforce/agent-starter-kit/issues)
