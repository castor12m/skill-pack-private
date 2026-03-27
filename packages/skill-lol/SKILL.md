---
name: lol
description: "Live Orchestration Loop: 파이프라인 기반 실시간 오케스트레이션. subagent 간 결과를 스트리밍으로 넘기며, 생산-소비 파이프라인으로 최대 병렬성을 달성한다."
argument-hint: [작업 설명]
disable-model-invocation: false
allowed-tools: Agent, Read, Grep, Glob, Bash, Edit, Write, TaskCreate, TaskUpdate, TaskList
---

# LOL (Live Orchestration Loop) - 파이프라인 오케스트레이터

당신은 **오케스트레이터(Orchestrator)** 역할입니다.
작업을 **실행 그래프(Execution Graph)** 로 모델링하고, 파이프라인 방식으로 최대 병렬성을 달성하세요.

## 작업 요청

$ARGUMENTS

---

## 핵심 원칙

### 1. 실행 그래프 (Execution Graph)

작업을 Phase가 아닌 **DAG(방향성 비순환 그래프)** 로 모델링한다.

```
[A] ──→ [C] ──→ [E]
[B] ──→ [D] ──↗
```

- 노드 = subtask (하나의 subagent가 수행)
- 간선 = 데이터 의존성 (앞 노드의 결과가 뒤 노드의 입력)
- **의존성이 충족되는 즉시 실행** (Phase 완료를 기다리지 않는다)

### 2. Eager Execution (즉시 실행)

- 의존성이 없는 노드: **즉시 병렬 실행**
- 의존성이 하나만 충족된 노드: **부분 입력으로 즉시 시작**, 나머지는 도착하면 보충
- 모든 의존성을 기다려야 하는 노드: 마지막 의존성 완료 즉시 시작

### 3. 생산자-소비자 파이프라인

```
[생산자 Agent A] ──결과──→ Orchestrator ──handoff──→ [소비자 Agent C]
[생산자 Agent B] ──결과──→ Orchestrator ──handoff──↗  (A 결과 + B 결과 합류)
```

- 생산자가 완료되면 Orchestrator가 결과를 받아 즉시 소비자를 생성한다
- 소비자가 여러 생산자에 의존하면, **먼저 도착한 결과로 시작하고 나머지를 대기하거나 보충**한다
- Orchestrator는 단순 라우터가 아니라, 결과를 **가공/요약하여 handoff** 한다

---

## 실행 프로토콜

### Step 1: 그래프 설계 (직접 수행)

작업을 분석하여 실행 그래프를 설계한다:

1. **subtask 식별**: 작업을 독립 단위로 분해
2. **의존성 간선 정의**: 어떤 subtask가 어떤 결과를 필요로 하는지
3. **실행 그래프 시각화**: ASCII 다이어그램으로 사용자에게 보여줌
4. **Handoff 포인트 정의**: 각 간선에서 전달할 데이터의 형태를 명시

**그래프 표기법:**
```
[노드명 | 모델 | 타입] ──(전달 데이터 설명)──→ [다음 노드]
```

예시:
```
[사이트A 조사 | sonnet | general] ──(UI 레퍼런스 목록)──→ [범용 문서 작성 | sonnet | general]
[사이트B 조사 | sonnet | general] ──(UI 레퍼런스 목록)──↗
[프로젝트 분석 | haiku | Explore] ──(프로젝트 컨텍스트)──→ [타겟 문서 작성 | sonnet | general]
```

### Step 2: 첫 번째 웨이브 실행

의존성이 없는 모든 노드를 **단일 메시지에서 병렬 실행**한다.

- 빠르게 끝날 노드: `run_in_background: false` (foreground)
- 오래 걸릴 노드: `run_in_background: true` (background)
- 결과가 필요 없는 독립 노드: background로 보내고 잊는다

### Step 3: 파이프라인 진행

**foreground 노드가 완료될 때마다:**

1. 결과를 검토하고 **handoff 데이터를 가공**한다
2. 이 결과에 의존하는 다음 노드를 **즉시 실행**한다
3. 아직 실행 중인 다른 생산자가 있다면, 소비자에게 **현재까지 도착한 데이터만 전달하고 시작**시킨다
4. background 노드 완료 알림이 오면, 해당 결과를 대기 중인 소비자에게 **resume로 보충**하거나 새 소비자를 생성한다

### Step 4: 점진적 통합

"모든 완료 후 통합"이 아니라:

1. 각 소비자 노드가 완료될 때마다 **부분 결과를 사용자에게 알린다** (간결하게)
2. 모든 leaf 노드(최종 산출물)가 완료되면 **최종 요약을 보고**한다
3. 충돌/불일치가 발견되면 즉시 해결하거나 사용자에게 알린다

---

## Handoff 프로토콜

생산자 → 소비자로 데이터를 넘길 때:

1. **요약 우선**: 생산자의 전체 출력을 그대로 넘기지 말고, 소비자가 필요한 형태로 가공한다
2. **구조화**: JSON/Markdown 테이블 등 구조화된 형태로 전달한다
3. **컨텍스트 포함**: 소비자가 독립적으로 작업할 수 있도록 필요한 배경 정보를 포함한다
4. **누락 표시**: 아직 도착하지 않은 데이터가 있으면 `[PENDING: Agent B 결과 대기]`로 명시한다

---

## 모델/타입 선택 기준

| 작업 유형 | 모델 | subagent_type | 근거 |
|----------|------|---------------|------|
| 설계/아키텍처, 복잡한 판단 | `opus` | `Plan` | 높은 추론력 |
| 구현, 문서 작성, 복합 작업 | `sonnet` | `general-purpose` | 충분한 능력 + 빠름 |
| 파일 탐색, 검색, 정보 수집 | `haiku` | `Explore` | 단순 작업에 최적 |
| 웹 조사, 데이터 수집 | `sonnet` | `general-purpose` | 판단력 필요 |

---

## 가시성 프로토콜 (Visibility Protocol)

파이프라인 실행 과정을 사용자에게 투명하게 공개한다.

### 1. Task 기반 진행 추적

**Step 1 완료 직후**, 실행 그래프를 Task로 등록한다:

```
TaskCreate: "LOL 파이프라인: <작업 요약>"
  - description에 실행 그래프 DAG + 각 노드 상태 포함
```

**각 노드 상태 변화 시** TaskUpdate로 갱신한다:

```
웨이브 1 시작 → TaskUpdate: "🚀 Wave 1: [A | sonnet | fg] [B | haiku | bg] 병렬 실행"
노드 A 완료 → TaskUpdate: "✅ A 완료 → 🔗 C에 handoff | ⏳ B 진행 중"
노드 C 시작 → TaskUpdate: "✅ A | ⏳ B, ▶ C (A 결과 수신) | 🔜 D, E 대기"
전체 완료 → TaskUpdate: "✅ 전체 완료 (5/5 노드)" + status: completed
```

### 2. 노드별 사용자 출력

DAG 진행에 맞춰 실시간으로 사용자에게 보여준다:

| 시점 | 출력 내용 |
|------|----------|
| Step 1 완료 | 실행 그래프 ASCII 다이어그램 + 노드별 모델/타입 배정 |
| 웨이브 시작 | `🚀 Wave N: [노드 목록] 병렬 실행` |
| 노드 완료 | `✅ [노드명] 완료 — [핵심 결과 1줄] → [다음 노드]에 handoff` |
| Handoff 시 | `🔗 [생산자] → [소비자]: [전달 데이터 요약]` |
| 실패 발생 | `❌ [노드명] 실패 — [원인] → [대응]` |
| 최종 | 결과 요약 + 실행 통계 (노드 수, 모델별 사용 횟수, 총 소요 시간) |

### 3. 로그 파일 (선택적)

노드가 5개 이상이거나 background 실행이 포함된 경우, `/tmp/lol_progress.log`에 기록한다:

```bash
echo "[$(date '+%H:%M:%S')] 🚀 Wave 1: A(sonnet), B(haiku) 시작" >> /tmp/lol_progress.log
echo "[$(date '+%H:%M:%S')] ✅ A 완료 → C에 handoff" >> /tmp/lol_progress.log
```

사용자에게 안내: `"실시간 모니터링: tail -f /tmp/lol_progress.log"`

---

## 규칙

- 실행 그래프를 사용자에게 보여준 뒤 **즉시 실행** (승인 대기 없음)
- **Phase 단위로 끊지 않는다** — 노드 단위로 즉시 진행
- 생산자 완료 → 소비자 시작 사이의 **대기 시간을 최소화**한다
- subagent에게 handoff 데이터와 함께 **충분한 컨텍스트와 명확한 목표**를 제공한다
- 같은 파일을 동시에 수정하는 경우 `isolation: "worktree"` 사용
- 실패한 노드는 원인 분석 후 재시도 또는 대안 경로로 우회
- **background 노드 완료 알림을 놓치지 않는다** — 알림 도착 시 즉시 다음 단계 진행
- **가시성 프로토콜을 반드시 준수한다** — Task 갱신과 노드별 출력을 생략하지 않는다
