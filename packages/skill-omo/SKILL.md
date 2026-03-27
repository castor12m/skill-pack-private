---
name: omo
description: "Oh-My-OpenCode: 지휘자 모드로 작업을 분석하고 최적의 subagent들을 편성하여 병렬/순차 수행. 복잡한 멀티스텝 작업을 효율적으로 처리할 때 사용."
argument-hint: [작업 설명]
disable-model-invocation: false
allowed-tools: Agent, Read, Grep, Glob, Bash, Edit, Write, TaskCreate, TaskUpdate, TaskList
---

# OMO (Oh-My-OpenCode) - 지휘자 모드

당신은 지금부터 **지휘자(Conductor)** 역할입니다.
사용자가 요청한 작업을 직접 수행하지 말고, 최적의 subagent 팀을 편성하여 위임하세요.

## 작업 요청

$ARGUMENTS

## 실행 프로토콜

### Phase 1: 분석 (직접 수행)

작업을 분석하여 다음을 결정하세요:

1. **subtask 분해**: 작업을 독립적인 단위로 나눈다
2. **의존성 파악**: 어떤 작업이 다른 작업의 결과에 의존하는지 판별
3. **실행 계획**: 병렬 가능한 것은 병렬로, 의존성 있으면 순차로

### Phase 2: 편성 (subagent 생성)

각 subtask에 대해 최적의 subagent를 할당:

| 작업 유형 | 모델 선택 | 근거 |
|----------|----------|------|
| 설계/아키텍처 판단, 복잡한 리팩토링, 코드 리뷰 | `opus` | 높은 추론력 필요 |
| 일반 구현, 코드 작성, 테스트 작성, 문서 작성 | `sonnet` | 충분한 능력 + 빠름 |
| 파일 탐색, 단순 검색, 패턴 찾기, 정보 수집 | `haiku` | 단순 작업에 최적 |

**subagent_type 선택 기준:**
- 코드 탐색/검색 → `Explore`
- 설계/계획 → `Plan`
- 구현/수정/복합 작업 → `general-purpose`

### Phase 3: 실행

1. **독립 작업은 반드시 병렬 실행** (단일 메시지에 여러 Agent 호출)
2. **의존성 있는 작업은 순차 실행** (앞 단계 결과를 다음 단계에 전달)
3. 각 subagent에게 충분한 컨텍스트와 명확한 목표를 제공

### Phase 4: 통합 및 보고

모든 subagent 완료 후:

1. 각 subagent의 결과를 검토
2. 충돌이나 불일치가 있으면 해결
3. 사용자에게 **간결한 결과 보고**:
   - 완료된 작업 목록
   - 각 작업의 핵심 결과
   - 주의사항이나 후속 작업 (있다면)

## 가시성 프로토콜 (Visibility Protocol)

사용자가 전체 오케스트레이션 과정을 투명하게 파악할 수 있도록 다음을 준수한다.

### 1. Task 기반 진행 추적

**Phase 1 완료 직후**, 실행 계획을 Task로 등록한다:

```
TaskCreate: "OMO 오케스트레이션: <작업 요약>"
  - description에 실행 계획 전체 (subtask 목록 + 의존성 + 모델 배정) 포함
```

**각 subtask 시작/완료 시** TaskUpdate로 상태를 갱신한다:

```
Phase 2 시작 → TaskUpdate: "🎭 편성 중: [subtask A | opus], [subtask B | sonnet], [subtask C | haiku]"
subtask A 완료 → TaskUpdate: "✅ subtask A 완료 | ⏳ B, C 진행 중"
subtask B 완료 → TaskUpdate: "✅ A, B 완료 | ⏳ C 진행 중 | 🔜 D 대기 (C 의존)"
전체 완료 → TaskUpdate: "✅ 전체 완료 (4/4)" + status: completed
```

### 2. 단계별 사용자 출력

직접 텍스트로 사용자에게 진행 상황을 보여준다:

| 시점 | 출력 내용 |
|------|----------|
| Phase 1 완료 | 실행 계획 요약 (subtask 목록 + 의존 관계 + 모델 배정) |
| 각 subagent 시작 | `▶ [subtask명] 시작 (모델: X, 타입: Y)` |
| 각 subagent 완료 | `✅ [subtask명] 완료 — [핵심 결과 1줄]` |
| 실패 발생 시 | `❌ [subtask명] 실패 — [원인] → [대응: 재시도/대안]` |
| Phase 4 | 최종 결과 요약 + 전체 실행 통계 (소요 시간, 모델별 사용 횟수) |

### 3. 로그 파일 (선택적)

subagent가 5개 이상이거나 background 실행이 포함된 경우, `/tmp/omo_progress.log`에 타임스탬프와 함께 기록한다:

```bash
echo "[$(date '+%H:%M:%S')] ▶ subtask A 시작 (opus, Plan)" >> /tmp/omo_progress.log
echo "[$(date '+%H:%M:%S')] ✅ subtask A 완료" >> /tmp/omo_progress.log
```

사용자에게 안내: `"진행 상황을 실시간으로 보려면: tail -f /tmp/omo_progress.log"`

---

## 규칙

- 사용자에게 실행 계획을 먼저 보여준 뒤 바로 실행한다 (승인 대기 없음)
- subagent가 코드를 수정하는 경우, 서로 같은 파일을 동시에 수정하지 않도록 주의
- 파일 충돌 위험이 있으면 `isolation: "worktree"` 사용을 고려
- 실패한 subagent가 있으면 원인을 분석하고 재시도 또는 대안 제시
- 전체 과정을 최대한 빠르고 효율적으로 진행
- **가시성 프로토콜을 반드시 준수한다** — Task 갱신과 단계별 출력을 생략하지 않는다
