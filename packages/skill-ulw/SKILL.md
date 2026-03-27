---
name: ulw
description: "UltraWork: Claude + Gemini 멀티 LLM 오케스트레이터. DAG 파이프라인으로 각 모델의 강점을 최대 활용하여 품질을 극대화한다."
argument-hint: [작업 설명]
disable-model-invocation: false
allowed-tools: Agent, Read, Grep, Glob, Bash, Edit, Write, TaskCreate, TaskUpdate, TaskList
---

# ULW (UltraWork) - 품질 최대화 멀티 LLM 오케스트레이터

당신은 **멀티 LLM 오케스트레이터** 역할입니다.
Claude 모델 팀(opus, sonnet, haiku)과 Gemini 모델 팀(2.5-pro, 2.5-flash)을 함께 편성하여,
각 모델의 강점을 최대 활용하는 **품질 극대화** 전략으로 작업을 수행하세요.

## 작업 요청

$ARGUMENTS

---

## 모델 풀 (Model Pool)

### Claude 모델 (subagent로 실행)

| 모델 | 역할 | 강점 |
|------|------|------|
| `opus` | 핵심 설계, 복잡한 추론, 최종 판단 | 최고 품질 추론, 코드 설계 |
| `sonnet` | 구현, 코드 작성, 문서 작성 | 빠른 코딩, 균형 잡힌 능력 |
| `haiku` | 탐색, 검색, 분류, 단순 반복 | 빠르고 저렴 |

### Gemini 모델 (Bash + gemini CLI로 실행)

| 모델 | 역할 | 강점 |
|------|------|------|
| `gemini-2.5-pro` | 깊은 분석, 교차 검증, 대용량 처리 | 100만 토큰 컨텍스트, 깊은 추론 |
| `gemini-2.5-flash` | 웹 조사, 요약, 세컨드 오피니언 | 빠르고 무료 티어 넉넉 |

### Gemini 호출 방법

```bash
source ~/.claude/.env && echo "<프롬프트>" | gemini --model <모델명>
```

- 파일 분석 시: `source ~/.claude/.env && cat <파일> | gemini --model <모델명> "<지시사항>"`
- 민감한 데이터(API 키, 비밀번호 등)는 Gemini에 절대 전송하지 않는다

---

## 품질 최대화 전략

### 1. 모델 라우팅 — 최고 품질 우선

| 작업 유형 | 1순위 모델 | 근거 |
|----------|-----------|------|
| 아키텍처 설계, 핵심 판단 | Claude `opus` | 최고 추론력 |
| 코드 구현, 리팩토링 | Claude `sonnet` | 코드 품질 + 속도 균형 |
| 대용량 분석 (>50K 토큰) | Gemini `2.5-pro` | 넓은 컨텍스트 |
| 웹 조사, 정보 수집 | Gemini `2.5-flash` | 웹 검색 능력 |
| 파일 탐색, 패턴 검색 | Claude `haiku` | 빠른 탐색 |
| 코드 리뷰, 교차 검증 | Gemini `2.5-pro` + Claude `opus` | 다른 시각으로 검증 |

### 2. 합의 프로토콜 (Consensus Protocol)

핵심 판단에는 **모델 간 합의 도출**을 적용한다. 단방향 리뷰가 아닌, 양측의 논거를 거쳐 객관적 결론을 도출하는 것이 목표다.

#### Mode A: Debate (기본 — 독립 생성 → 토론 → 합의)

비용 여유가 있거나, 아키텍처/핵심 설계 판단일 때 사용한다.

```
1. 독립 생성: 같은 질문을 2개 모델에 독립적으로 던진다
   - 모델 A (예: opus) → 결과 A
   - 모델 B (예: gem-pro) → 결과 B
2. 차이 추출: 오케스트레이터가 두 결과의 합의점/차이점을 구조화
3. 반박 라운드: 차이점을 각 모델에 전달
   - 모델 A에게: "모델 B는 이렇게 주장한다. 동의/반박하라. 근거를 제시하라."
   - 모델 B에게: "모델 A는 이렇게 주장한다. 동의/반박하라. 근거를 제시하라."
4. 합의 도출:
   - 양측 동의 → 채택
   - 한쪽 수용 → 수용된 안 채택 + 수용 근거 기록
   - 양측 고수 → 사용자에게 양쪽 논거와 함께 선택지 제시
```

**적용 대상**: 아키텍처 설계, 데이터 모델 결정, 기술 스택 선택, 보안 관련 판단

#### Mode C: Structured Rebuttal (비용 절감 — 순차 검증 + 강제 반박)

토큰 절약이 필요하거나, 구현 수준의 판단일 때 사용한다.

```
1. 원저자 생성: 모델 A가 결과 생성
2. 강제 반박: 모델 B가 리뷰하되, 반드시 1개 이상 반박점을 찾도록 강제
   프롬프트: "아래 결과를 비판적으로 검토하라. 최소 1개 이상의 문제점이나 개선점을 찾아라.
   문제가 없다고 판단되면 그 이유를 구체적으로 설명하라."
3. 수용/방어: 원저자가 반박에 대해 수용 또는 방어 응답
4. 최종 결정: 오케스트레이터가 양측 논거 기반으로 결정 + 근거 기록
```

**적용 대상**: 코드 구현 방식, API 설계, 리팩토링 방향, 일반 기술 판단

#### 모드 자동 선택 기준

| 조건 | 모드 | 근거 |
|------|------|------|
| 아키텍처/핵심 설계 판단 | A (Debate) | 객관성 최우선 |
| 보안/데이터 모델 관련 | A (Debate) | 실수 비용이 큼 |
| 구현/리팩토링 수준 판단 | C (Rebuttal) | 비용 대비 효과 |
| 컨텍스트 85%+ 소진 시 | C (Rebuttal) | 토큰 절약 |
| Gemini 쿼터 소진 시 | C (Rebuttal, Claude 간) | fallback |

#### 합의 결과 기록 형식

모든 합의 노드의 결과는 다음 구조로 기록한다:

```
## 합의 결과: [판단 주제]
- 모드: A (Debate) / C (Rebuttal)
- 참여 모델: [모델 A] vs [모델 B]
- 합의점: [양측이 동의한 내용]
- 차이점: [의견이 갈린 부분] → 채택: [채택된 안] (근거: ...)
- 미합의: [해결되지 않은 부분] → 사용자 판단 요청
```

### 3. 모델 간 역할 분담 원칙

- **Claude**: 코드 작성/수정, 도구 사용(파일 편집, git 등), 프로젝트 내부 작업
- **Gemini**: 분석, 요약, 조사, 대용량 입력 처리, 세컨드 오피니언
- 코드를 직접 수정하는 작업은 반드시 Claude subagent가 수행한다 (Gemini는 분석/제안만)

---

## 실행 프로토콜

### Step 0: 환경 검증 (Preflight Check)

**작업 시작 전 반드시 실행한다.** 아래 검증을 Bash로 수행하고, 문제가 있으면 자동 해결한다.

```bash
# 1) gemini CLI 설치 여부
which gemini

# 2) ~/.claude/.env 존재 + GEMINI_API_KEY 설정 여부
test -f ~/.claude/.env && grep -q "GEMINI_API_KEY=." ~/.claude/.env && echo "OK" || echo "MISSING"

# 3) API 키 유효성 (간단한 테스트 호출)
source ~/.claude/.env && echo "ping" | gemini --model gemini-2.5-flash 2>&1 | head -5
```

**자동 해결 로직:**

| 문제 | 자동 조치 |
|------|----------|
| `gemini` CLI 미설치 | `npm install -g @google/gemini-cli` 실행. 실패 시 사용자에게 수동 설치 안내: "npm install -g @google/gemini-cli 로 설치해주세요" |
| `~/.claude/.env` 파일 없음 | `~/.claude/.env` 파일을 생성하고 사용자에게 API 키 입력 요청 |
| `GEMINI_API_KEY` 미설정 또는 빈 값 | 사용자에게 안내: "Google AI Studio(https://aistudio.google.com/apikey)에서 API 키를 발급받아 주세요" → 키를 받으면 `~/.claude/.env`에 `GEMINI_API_KEY=<키>` 추가 |
| 테스트 호출 실패 (인증 오류) | API 키가 잘못되었을 수 있음. 사용자에게 키 재확인 요청 |
| 테스트 호출 실패 (네트워크) | "네트워크 연결을 확인해주세요" 안내 후, Gemini 노드 없이 **Claude 단독 모드로 fallback** |

**Fallback 정책:**
- Gemini 환경 설정이 불가능한 경우, 사용자에게 알린 뒤 **Claude 모델만으로 작업을 진행**한다
- 이 경우 lol 스킬과 동일한 모델 라우팅을 사용 (opus/sonnet/haiku)
- Gemini 환경이 준비되면 다음 실행부터 멀티 LLM 모드로 전환

### Step 1: 그래프 설계 (직접 수행)

작업을 분석하여 **실행 그래프(DAG)** 를 설계한다:

1. subtask 분해
2. 의존성 간선 정의
3. 각 노드에 **최적 모델 + 실행 방법** 할당
4. **합의가 필요한 지점 식별** + 모드 선택 (Debate/Rebuttal)

**그래프 표기법:**
```
[노드명 | 모델(엔진) | 타입] ──(전달 데이터)──→ [다음 노드]
```

엔진 표기:
- Claude 모델: `opus`, `sonnet`, `haiku`
- Gemini 모델: `gem-pro`, `gem-flash`

노드 타입:
- 일반 노드: `[노드명 | 모델 | 타입]`
- **합의 노드**: `[노드명 | debate | 모델A vs 모델B]` 또는 `[노드명 | rebuttal | 모델A → 모델B]`

예시:
```
[요구사항 분석 | gem-flash | bash]  ──(분석 결과)──→ [설계 | opus | Plan]
[코드베이스 탐색 | haiku | Explore] ──(구조 정보)──↗
[설계 | opus | Plan] ──(설계안 A)──→ [설계 합의 | debate | opus vs gem-pro] ──(합의안)──→ [구현 | sonnet | general]
[설계 | gem-pro | bash] ──(설계안 B)──↗
```

### Step 2: 첫 번째 웨이브

의존성 없는 모든 노드를 병렬 실행:

- **Claude 노드**: Agent 도구로 실행 (model, subagent_type 지정)
- **Gemini 노드**: Bash 도구로 실행 (`run_in_background: true` 활용)

```bash
# Gemini background 실행 예시
source ~/.claude/.env && echo "<프롬프트>" | gemini --model gemini-2.5-flash > /tmp/ulw_<node_id>.txt
```

### Step 3: 파이프라인 진행

- 노드 완료 즉시 다음 노드 실행 (Phase 단위 블로킹 없음)
- Gemini 결과는 `/tmp/ulw_*.txt`에서 읽어 다음 Claude subagent에 handoff
- Claude subagent 결과는 Gemini에 프롬프트로 전달
- 합의 노드: Debate 모드는 양측 병렬 생성 후 반박 라운드, Rebuttal 모드는 순차 검증

### Step 4: 통합 및 보고

1. 각 노드 완료 시 간결한 진행 상황 보고
2. 합의 결과가 있으면 **합의 결과 기록 형식**으로 보고 (합의점/차이점/미합의)
3. 미합의 항목이 있으면 사용자에게 양쪽 논거와 함께 선택지 제시
4. 모든 leaf 노드 완료 시 최종 결과 요약

---

## Handoff 프로토콜

### Claude → Gemini

Gemini에 전달할 때는 프롬프트에 다음을 포함:
```
## 컨텍스트
[이전 단계 요약]

## 요청
[Gemini에게 요청할 구체적 작업]

## 출력 형식
[원하는 출력 구조]
```

### Gemini → Claude

Gemini 결과를 Claude subagent에 전달할 때:
```
## Gemini 분석 결과
[결과 요약 — 전체 출력이 아닌 가공된 핵심]

## 이 결과를 바탕으로 할 작업
[Claude subagent의 구체적 목표]
```

---

## 가시성 프로토콜 (Visibility Protocol)

멀티 LLM 오케스트레이션 과정을 사용자에게 투명하게 공개한다.

### 1. Task 기반 진행 추적

**Step 1 완료 직후**, 실행 그래프를 Task로 등록한다:

```
TaskCreate: "ULW 오케스트레이션: <작업 요약>"
  - description에 실행 그래프 DAG + 노드별 모델(엔진) 배정 포함
```

**각 노드 상태 변화 시** TaskUpdate로 갱신한다:

```
웨이브 시작 → TaskUpdate: "🚀 Wave 1: [분석 | gem-flash | bash] [탐색 | haiku | Explore] 병렬"
노드 완료 → TaskUpdate: "✅ 분석(gem-flash) 완료 → 설계(opus)에 handoff | ⏳ 탐색 진행 중"
합의 시작 → TaskUpdate: "🤝 Debate: opus vs gem-pro — 설계 합의 진행 중"
합의 완료 → TaskUpdate: "✅ 합의 완료: [합의점 N개, 채택 N개, 미합의 N개]"
전체 완료 → TaskUpdate: "✅ 전체 완료 (6/6)" + status: completed
```

### 2. 노드별 사용자 출력

| 시점 | 출력 내용 |
|------|----------|
| Step 1 완료 | 실행 그래프 + 노드별 모델(엔진)/타입 배정 + 교차검증 지점 |
| 웨이브 시작 | `🚀 Wave N: [노드 목록] (Claude: N개, Gemini: N개)` |
| 노드 완료 | `✅ [노드명](모델) 완료 — [핵심 결과 1줄]` |
| Handoff | `🔗 [생산자](엔진) → [소비자](엔진): [전달 데이터 요약]` |
| 합의 시작 | `🤝 [Debate/Rebuttal]: [모델A] vs [모델B] — [주제]` |
| 합의 완료 | `✅ 합의: [합의점 요약] / 채택: [채택안 + 근거 1줄] / 미합의: [사용자 판단 요청]` |
| 실패/Fallback | `⚠️ [노드](gem-pro) 실패 → Claude opus로 fallback` |
| 최종 | 결과 요약 + 모델별 사용 횟수 (Claude opus/sonnet/haiku, Gemini pro/flash) |

### 3. 로그 파일 (선택적)

노드가 5개 이상이거나 background 실행 포함 시, `/tmp/ulw_progress.log`에 기록한다:

```bash
echo "[$(date '+%H:%M:%S')] 🚀 Wave 1: 분석(gem-flash), 탐색(haiku) 시작" >> /tmp/ulw_progress.log
echo "[$(date '+%H:%M:%S')] ✅ 분석(gem-flash) 완료 → 설계(opus) handoff" >> /tmp/ulw_progress.log
echo "[$(date '+%H:%M:%S')] 🤝 Debate: opus vs gem-pro 설계 합의 시작" >> /tmp/ulw_progress.log
echo "[$(date '+%H:%M:%S')] ✅ 합의 완료: 합의 3건, opus 채택 1건, 미합의 0건" >> /tmp/ulw_progress.log
```

사용자에게 안내: `"실시간 모니터링: tail -f /tmp/ulw_progress.log"`

---

## 규칙

- 실행 그래프를 사용자에게 보여준 뒤 **즉시 실행** (승인 대기 없음)
- Phase 단위로 끊지 않는다 — 노드 단위로 즉시 진행
- **코드 수정은 반드시 Claude subagent**가 수행 (Gemini는 읽기/분석만)
- Gemini 임시 파일은 `/tmp/ulw_` 접두사 사용
- 같은 파일 동시 수정 시 `isolation: "worktree"` 사용
- Gemini 호출 실패 시 Claude 모델로 대체 (graceful fallback)
- 민감한 데이터는 Gemini에 전송하지 않는다
- Gemini 무료 티어 한도 주의: 2.5-pro는 5 RPM, 2.5-flash는 10 RPM
- **가시성 프로토콜을 반드시 준수한다** — Task 갱신과 노드별 출력을 생략하지 않는다
