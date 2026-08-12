# 실행 원장 (Execution Ledger) — 정본 스펙

하네스가 생성하는 모든 팀에는 **실행 원장**이 붙는다. 원장은 "에이전트가 실제로 호출되었는가"를 기계가 읽을 수 있는 파일로 남기는 장치다. 이 파일이 이 규약의 정본(single source of truth)이다 — 각 레포는 이 문서를 링크하고, 복사하지 않는다.

## 왜 원장인가

- **위임은 기록되지 않으면 존재하지 않는 것과 같다.** 세션 로그에 손으로 쓰는 위임 부기는 위임하지 않은 세션이 쓸 리 없다. 원장은 호출 시점에 기계가 쓴다.
- **대시보드·감사·진화(Phase 7)의 원료다.** "어떤 에이전트가 한 번도 안 불렸는가", "어떤 팀이 실제로 협업했는가"는 원장 없이는 답할 수 없다.
- **git 텍스트가 진실이다.** 원장은 커밋되는 텍스트 파일이며, 실시간 프로세스 감시가 아니다.

## 경로와 파일

```
<레포 루트>/_workspace/agent-runs/YYYY-MM.jsonl
```

- 월 단위 샤딩, **append-only**, 커밋 대상, **절대 삭제하지 않는다** (`_workspace/` 보존 규칙과 동일 — 감사 추적).
- 디렉토리가 없으면 기록 주체가 만든다 (`mkdir -p`).

## 라인 스키마 (JSONL)

한 줄 = 한 이벤트. 알 수 없는 필드는 허용(관용적 파싱 — 독자는 모르는 필드를 무시한다).

```json
{"ts":"2026-08-12T21:40:00+09:00","repo":"dukky","unit":"dukky","session":"a1b2c3d4",
 "event":"delegate","agent":"economist-reviewer","model":"opus","caller":"skill:economics-daily",
 "skill":"economics-daily","phase":"fact-check","mission":"M-20260812-example",
 "target_repo":"","mode":"","artifact":"_workspace/07_factcheck_2026-08-12.md",
 "verdict":"pass","note":""}
```

| 필드 | 필수 | 의미 |
|------|------|------|
| `ts` | ✅ | ISO 8601, KST 오프셋(`+09:00`) 포함 |
| `repo` | ✅ | 원장이 쓰인 레포의 unit 명 (소문자: `dukky`/`hudson`/`topdown`/`hunwiki`) |
| `unit` | ✅ | 집계 단위. 보통 `repo`와 같고, 1층 지휘 라인만 `hermes` |
| `event` | ✅ | `delegate`(서브에이전트 호출) · `dispatch`(1층→레포 팀 지시) · `skill_phase`(스킬 페이즈 완료) · `gate`(판정 게이트 결과) · `report`(최종 보고) |
| `session` | ✅ | 세션 id 앞 8자 — 같은 세션의 이벤트를 묶는 열쇠(협업 링크의 근거) |
| `agent` | delegate/gate | 호출된 에이전트 name |
| `target_repo` | dispatch | 지시 대상 unit |
| `mode` | dispatch | `direct` / `headless` / `workorder` |
| `caller` | — | `main` / `skill:<이름>` / `hermes` |
| `model`, `skill`, `phase`, `mission`, `artifact`, `verdict`, `note`, `desc` | — | 선택. `mission`은 Mission 파일 id 역참조, `artifact`는 산출물 상대 경로, `verdict`는 `pass`/`fail`/`na` |

## 기록 주체 3종 (belt and suspenders)

1. **PostToolUse 훅 (자동)** — 모든 서브에이전트 호출을 놓치지 않는 그물. `settings.json`:

```json
"hooks": {
  "PostToolUse": [
    { "matcher": "Task|Agent",
      "hooks": [ { "type": "command",
        "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/agent-ledger.py",
        "timeout": 10 } ] }
  ]
}
```

훅 스크립트 레퍼런스 구현(각 레포 `.claude/hooks/agent-ledger.py`로 복사, `LEDGER_UNIT`만 조정):

```python
#!/usr/bin/env python3
"""서브에이전트 호출을 실행 원장(_workspace/agent-runs/)에 자동 기록하는 PostToolUse 훅.
실패해도 절대 작업을 막지 않는다 — 어떤 예외든 exit 0."""
import json, os, sys
from datetime import datetime, timedelta, timezone

LEDGER_UNIT = "REPLACE_ME"  # 레포별로 고정: dukky / hudson / topdown

def main():
    data = json.load(sys.stdin)
    if data.get("tool_name") not in ("Task", "Agent"):
        return
    tool_input = data.get("tool_input") or {}
    agent = tool_input.get("subagent_type")
    if not agent:
        return
    kst = timezone(timedelta(hours=9))
    now = datetime.now(kst)
    line = {
        "ts": now.isoformat(timespec="seconds"),
        "repo": LEDGER_UNIT, "unit": LEDGER_UNIT,
        "session": (data.get("session_id") or "")[:8],
        "event": "delegate", "agent": agent,
        "model": tool_input.get("model", ""),
        "caller": "main",
        "desc": (tool_input.get("description") or "")[:120],
    }
    root = os.environ.get("CLAUDE_PROJECT_DIR") or os.getcwd()
    runs = os.path.join(root, "_workspace", "agent-runs")
    os.makedirs(runs, exist_ok=True)
    with open(os.path.join(runs, now.strftime("%Y-%m") + ".jsonl"), "a", encoding="utf-8") as f:
        f.write(json.dumps(line, ensure_ascii=False) + "\n")

if __name__ == "__main__":
    try:
        main()
    except Exception:
        pass
    sys.exit(0)
```

2. **오케스트레이터 스킬 (수동, 풍부한 라인)** — 훅은 "누가 불렸다"만 안다. 스킬은 phase·gate·artifact·verdict를 안다. 각 Phase 완료/게이트 판정/최종 보고 시 한 줄을 append 한다. 스킬 본문에 넣는 표준 스니펫:

```bash
mkdir -p _workspace/agent-runs && printf '%s\n' '{"ts":"'"$(date +%Y-%m-%dT%H:%M:%S%z | sed 's/\(..\)$/:\1/')"'","repo":"dukky","unit":"dukky","session":"<세션8자>","event":"gate","agent":"economist-reviewer","caller":"skill:economics-daily","skill":"economics-daily","phase":"fact-check","verdict":"pass","artifact":"_workspace/07_factcheck.md"}' >> _workspace/agent-runs/$(date +%Y-%m).jsonl
```

3. **1층 지휘 스킬 (Hermes 류)** — 크로스레포 `dispatch`/`report` 라인. 기록 위치는 아래 미러 맵의 hermes 자리(형제 Hunwiki가 있으면 직접, 없으면 자기 레포 로컬 → 미러).

## Hunwiki 미러 맵 (레포별 분리 보관 — 섞지 않는다)

| unit | 소스 | Hunwiki 보관 자리 |
|------|------|------------------|
| `hermes` (1층 지휘) | Hudson 세션이 직접 기록 | `50-OS/agent-runs/hermes/` |
| `hudson` (Hudson 자체 팀) | `Hudson/_workspace/agent-runs/` | `50-OS/agent-runs/hudson/` |
| `dukky` | `Dukky/_workspace/agent-runs/` | `10-Product/Dukky/agent-runs/` |
| `topdown` | `Topdown/_workspace/agent-runs/` | `10-Product/Topdown/agent-runs/` |
| `hunwiki` (vault 자체 작업) | Hunwiki 직접 | `50-OS/agent-runs/hunwiki/` |

- 미러는 소스 파일명(`YYYY-MM.jsonl`)을 유지하고 유닛당 한 디렉토리, **병합 금지**.
- 미러 방식: 각 소스 레포 push CI → `repository_dispatch`(type `agent-runs-sync`) → Hunwiki CI가 통째 복사(소스가 append-only라 덮어쓰기 멱등) + 3시간 schedule 안전망.
- Mission 파일(사람이 읽는 서사·판단)과 원장(기계가 읽는 호출 사실)은 서로를 대체하지 않는다. 원장의 `mission:` 필드가 역참조를 잇는다.

## 검증 (Phase 6-7)

- 훅 단위: `echo '{"tool_name":"Task","session_id":"test1234","tool_input":{"subagent_type":"x","description":"d"}}' | .claude/hooks/agent-ledger.py` → 유효한 JSONL 1줄 append. 불량 stdin → 무음 exit 0.
- 드라이런: 위임이 일어나는 Phase마다 원장 라인이 최소 1줄 남는지 확인. 남지 않으면 훅 미배선이거나 스킬 스니펫 누락이다.
