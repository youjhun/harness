# 오케스트레이터 스킬 템플릿

오케스트레이터는 팀 전체를 조율하는 상위 스킬이다. 실행 모드별로 3가지 템플릿을 제공한다:

- **템플릿 A: GA 서브 에이전트 모드 (기본 — 몸통)** — 모든 환경에서 동작하는 기본 골격
- **템플릿 B: 에이전트 팀 모드 (옵트인 — 플래그 필요)** — 실험 플래그가 감지된 세션에서만
- **템플릿 C: 하이브리드 모드** — A가 몸통, B가 Phase 단위 옵션 레이어

> 왜 A가 기본인가: `TeamCreate`/`SendMessage`/`TaskCreate`는 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 뒤의 실험 도구다. 플래그 없는 환경에서 팀 전제 오케스트레이터는 **아무 경고 없이 단일 에이전트 실행으로 폴백**하며, 이것이 "하네스가 안 도는" 증상의 대표 원인이다. GA `Agent` 도구는 플래그와 무관하게 어디서나 동작한다.

---

## 템플릿 A: GA 서브 에이전트 모드 (기본 — 몸통)

`Agent` 도구로 직접 호출하고 반환값 + `_workspace/` 파일로 결과를 수집한다. 병렬(팬아웃)은 단일 메시지 다중 호출 + `run_in_background: true`, 순차(파이프라인)는 호출 순서 + 파일 핸드오프로 구성한다.

```markdown
---
name: {domain}-orchestrator
description: "{도메인} 에이전트 팀을 조율하는 오케스트레이터. {초기 실행 키워드}. 후속 작업: {도메인} 결과 수정, 부분 재실행, 업데이트, 보완, 다시 실행, 이전 결과 개선 요청 시에도 반드시 이 스킬을 사용."
---

# {Domain} Orchestrator

{도메인}의 에이전트 팀을 조율하여 {최종 산출물}을 생성하는 통합 스킬.

## 실행 모드: GA 서브 에이전트

## 에이전트 구성

| 에이전트 | subagent_type | 역할 | 스킬 | 출력 |
|---------|--------------|------|------|------|
| {agent-1} | {빌트인 또는 커스텀} | {역할} | {skill} | {output-file} |
| {agent-2} | ... | ... | ... | ... |

## 워크플로우

### Phase 0: 컨텍스트 확인 (후속 작업 지원)

기존 산출물 존재 여부를 확인하여 실행 모드를 결정한다:

1. `_workspace/` 디렉토리 존재 여부 확인
2. 실행 모드 결정:
   - **`_workspace/` 미존재** → 초기 실행. Phase 1로 진행
   - **`_workspace/` 존재 + 사용자가 부분 수정 요청** → 부분 재실행. 해당 에이전트만 재호출하고, 기존 산출물 중 수정 대상만 덮어쓴다
   - **`_workspace/` 존재 + 새 입력 제공** → 새 실행. 기존 `_workspace/`를 `_workspace_{YYYYMMDD_HHMMSS}/`로 이동한 뒤 Phase 1 진행
3. 부분 재실행 시: 이전 산출물 경로를 에이전트 프롬프트에 포함하여, 에이전트가 기존 결과를 읽고 피드백을 반영하도록 지시

### Phase 1: 준비
1. 사용자 입력 분석 — {무엇을 파악하는지}
2. `_workspace/` 생성, 입력 데이터를 `_workspace/00_input/`에 저장

### Phase 2: {병렬 작업 — 예: 수집/생성}
단일 메시지에서 N개 Agent 도구를 동시 호출:

| 에이전트 | 입력 | 출력 | model | run_in_background |
|---------|------|------|-------|-------------------|
| {agent-1} | {소스} | `_workspace/02_{agent-1}_{artifact}.md` | opus | true |
| {agent-2} | {소스} | `_workspace/02_{agent-2}_{artifact}.md` | opus | true |

### Phase 3: {순차 작업 — 예: 통합/검증}
1. Phase 2 산출물을 Read로 수집
2. `Agent(subagent_type="{qa-agent}", model="opus")` — 입력: `_workspace/02_*`, 출력: `_workspace/03_{qa}_verdict.md`
3. 판정 결과에 따라 분기 (pass → Phase 4, fail → 해당 에이전트 재호출 1회)

### Phase 4: 정리
1. 최종 산출물 생성: `{output-path}/{filename}`
2. `_workspace/` 보존 (중간 산출물은 삭제하지 않음 — 사후 검증·감사 추적용)
3. 원장 `report` 라인 append
4. 사용자에게 결과 요약 보고

## 실행 원장

각 Phase 완료·게이트 판정·최종 보고 시 `_workspace/agent-runs/YYYY-MM.jsonl`에 한 줄 append 한다 (스키마·스니펫: 하네스 스킬의 `references/execution-ledger.md`). 훅이 남기는 `delegate` 라인과 별개로, 스킬은 `skill_phase`/`gate`/`report` 라인으로 맥락(phase·artifact·verdict)을 남긴다.

## 데이터 흐름

```
[오케스트레이터 (메인 세션)]
    ├── Agent(agent-1) ──→ 02_agent-1_*.md ─┐
    ├── Agent(agent-2) ──→ 02_agent-2_*.md ─┤
    │                                        ↓ Read
    ├── Agent(qa-agent) ←── 통합 입력 ──────┘
    │        ↓
    │   03_qa_verdict.md
    ↓
최종 산출물 + 원장 report 라인
```

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| 에이전트 1개 실패 | 1회 재시도. 재실패 시 누락 명시하고 진행 |
| 과반 실패 | 사용자에게 알리고 진행 여부 확인 |
| 타임아웃 | 현재까지 수집된 부분 결과 사용 |
| 데이터 충돌 | 출처 명시 후 병기, 삭제하지 않음 |
| 게이트 fail 반복 | 재시도 상한 2회 — 초과 시 fail 사유와 함께 사용자 판단 요청 |

## 테스트 시나리오

### 정상 흐름
1. 사용자가 {입력}을 제공 → Phase 1 분석
2. Phase 2에서 {N}개 에이전트 병렬 실행, 산출물 {N}개
3. Phase 3 게이트 pass → Phase 4 최종 산출물 + 원장 라인 {M}줄
4. 예상 결과: `{output-path}/{filename}` 생성, `_workspace/agent-runs/`에 delegate/gate/report 라인

### 에러 흐름
1. Phase 2에서 {agent-2} 실패 → 1회 재시도 → 재실패
2. 누락 명시하고 Phase 3 진행
3. 최종 보고서에 "{agent-2} 영역 미수집" 명시
```

---

## 템플릿 B: 에이전트 팀 모드 (옵트인 — 플래그 필요)

**반드시 모드 감지 블록 뒤에서만 진입한다.** 생성되는 오케스트레이터의 팀 섹션 선두에 다음을 넣는다:

```markdown
### Phase 0.5: 모드 감지

Bash로 `[ -n "$CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS" ]`를 확인하고, 도구 목록에 `TeamCreate`가 보이면 이 섹션(팀 레이어)으로 진행한다. 둘 중 하나라도 아니면 **아무 말 없이 템플릿 A 경로(GA 서브 에이전트)로 진행한다** — 폴백은 침묵 실패가 아니라 명시된 기본이다.
```

팀 모드 본문 (플래그 확인 후):

```markdown
## 실행 모드: 에이전트 팀 (플래그 감지됨)

### 팀 구성
TeamCreate(
  team_name: "{domain}-team",
  members: [
    { name: "{teammate-1}", agent_type: "{type}", model: "opus", prompt: "{역할 및 작업 지시}" },
    { name: "{teammate-2}", agent_type: "{type}", model: "opus", prompt: "{역할 및 작업 지시}" }
  ]
)

### 작업 등록
TaskCreate(tasks: [
  { title: "{작업1}", description: "{상세}", assignee: "{teammate-1}" },
  { title: "{작업2}", description: "{상세}", assignee: "{teammate-2}", depends_on: ["{작업1}"] }
])
> 팀원당 5~6개 작업이 적정. 의존성은 depends_on으로 명시.

### 자체 조율
- 팀원 간 통신: {teammate-1} ←SendMessage→ {teammate-2} ({어떤 정보})
- 산출물: `_workspace/{phase}_{teammate}_{artifact}.md` (파일이 진실 — 메시지는 조율용)
- 리더 모니터링: 유휴 알림 수신 → SendMessage 상태 확인 → 재시작/재할당, 진행률은 TaskGet

### 정리
1. 팀원 종료 요청 (SendMessage) → TeamDelete
2. `_workspace/` 보존, 원장 라인 append
```

**팀 모드 제약 (설계 시 반드시 반영):**
- 세션당 활성 팀 1개 — Phase 간 재구성은 TeamDelete 후 새 TeamCreate
- 팀 중첩 불가 — 팀원이 자기 팀을 만들 수 없다 (계층 위임은 1층 팀 + 2층 서브)
- 리더 고정, 토큰 비용 큼 — 실시간 상호 피드백이 실제로 품질을 올리는 Phase에만 쓴다

**에러 핸들링 (팀):** 팀원 1명 실패 → 리더 감지 → SendMessage 확인 → 재시작 또는 대체 생성 / 과반 실패 → 사용자 확인 / 데이터 충돌 → 출처 병기.

---

## 템플릿 C: 하이브리드 모드 (A가 몸통, B가 옵션 레이어)

**모든 Phase는 먼저 템플릿 A로 완결되게 설계한다.** 그 위에, 실시간 상호 피드백이 품질을 올리는 Phase에만 팀 레이어를 얹고, 각 Phase 상단에 모드를 명시한다.

```markdown
---
name: {domain}-orchestrator
description: "{도메인} 오케스트레이터 (하이브리드). {키워드}. 후속 작업 키워드 포함."
---

## 실행 모드: 하이브리드 (기본 GA, 팀 레이어 옵트인)

| Phase | 기본 (항상 동작) | 팀 레이어 (플래그 감지 시) | 레이어를 얹는 이유 |
|-------|----------------|--------------------------|------------------|
| Phase 2 (병렬 수집) | GA 서브 병렬 | — | 독립 작업, 통신 불필요 |
| Phase 3 (합의 통합) | GA 서브 순차 + 메인 중재 | 통합 팀 (editor+fact-checker) | 상충 데이터 토론·합의 |
| Phase 4 (독립 검증) | GA 서브 1명 | — | 객관 검증은 격리가 목적 |

## 워크플로우

### Phase 2: 병렬 자료 수집
**실행 모드:** GA 서브 에이전트
단일 메시지 다중 Agent 호출 (`run_in_background: true`) → `_workspace/02_{agent}_raw.md`

### Phase 3: 합의 기반 통합
**실행 모드:** 팀 레이어(플래그 시), 기본 GA

Phase 0.5 모드 감지 수행 (템플릿 B 참조):
- **팀 레이어**: TeamCreate(editor+fact-checker+synthesizer) → SendMessage 토론 → `_workspace/03_integrated.md` → TeamDelete
- **기본 GA**: editor → fact-checker → synthesizer 순차 Agent 호출, 각자 이전 산출물 Read, 상충은 메인이 출처 병기로 중재 → 같은 `_workspace/03_integrated.md`

### Phase 4: 독립 검증
**실행 모드:** GA 서브 에이전트
QA 서브 에이전트 1명이 `_workspace/03_integrated.md` 검증
```

**전환 규칙:**
- 팀 → GA: 팀을 반드시 `TeamDelete`로 정리한 후 Agent 도구 호출
- GA → 팀: 서브 에이전트의 파일 산출물을 팀원들에게 Read 경로로 전달
- 팀 → 팀: 이전 팀 정리 후 새 `TeamCreate` (세션당 1팀)
- **어느 레이어로 실행됐는지 원장에 남긴다** (`note: "team-layer"` / `note: "ga-path"`)

---

## 작성 원칙

1. **GA 경로만으로 완결** — 팀 레이어를 걷어내도 오케스트레이터가 온전히 동작해야 한다. 팀 레이어가 없으면 실패하는 설계는 반려
2. **모드 감지 블록 필수** — 팀 레이어가 있는 오케스트레이터는 Phase 0.5 감지 블록 없이 TeamCreate를 호출하지 않는다
3. **GA 모드는 Agent 도구 파라미터를 완전히 명시** — subagent_type, prompt, run_in_background, model
4. **팀 레이어는 TeamCreate/SendMessage/TaskCreate 사용법을 구체적으로** — 팀 구성, 작업 등록, 통신 규칙
5. **파일 경로는 절대적으로** — `_workspace/` 기준 명확한 경로. 멀티레포면 `../<Repo>/_workspace/` 상대 규약 (`references/multi-repo-guide.md`)
6. **Phase 간 의존성 명시** — 하이브리드는 레이어 전환 지점을 특히 강조
7. **에러 핸들링은 현실적으로** — "모든 것이 성공한다"고 가정하지 않음
8. **테스트 시나리오 필수** — 정상 1 + 에러 1 이상
9. **원장 기재 지시 필수** — Phase 완료/게이트/보고 라인 (`references/execution-ledger.md`)

## description 작성 시 후속 작업 키워드

오케스트레이터 description은 초기 실행 키워드만으로는 부족하다. 다음 후속 작업 표현을 반드시 포함하라:

- 재실행/다시 실행/업데이트/수정/보완
- "{도메인}의 {부분}만 다시"
- "이전 결과 기반으로", "결과 개선"
- 도메인 관련 일상적 요청 (예: 런치 전략 하네스라면 "런치", "홍보", "트렌딩" 등)

후속 키워드가 없으면 첫 실행 후 하네스가 사실상 죽은 코드가 된다.

## 실제 오케스트레이터 참고

팬아웃/팬인 패턴의 GA 기본 구조:
준비 → Phase 0(컨텍스트 확인) → N개 Agent 병렬 호출 → Read + 통합 → 게이트 → 정리 + 원장.
`references/team-examples.md`의 리서치 팀 예시를 참조 (예시는 팀 레이어 버전 — GA 몸통으로 옮길 때 이 템플릿 A를 따른다).
