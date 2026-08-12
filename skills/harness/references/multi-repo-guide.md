# 멀티레포 하네스 가이드

하네스 하나가 레포 하나에 갇힐 이유는 없다. 여러 레포가 형제로 클론된 환경(로컬 워크스페이스, 멀티루트 원격 세션)에서는 **2층 구조**가 표준이다: 1층 = 함대 오케스트레이터(지휘 레포), 2층 = 각 레포의 하네스 팀.

## 형제 레포 감지

오케스트레이터가 세션 시작 시(또는 크로스레포 작업 판단 시) 수행:

```bash
ls ../*/CLAUDE.md ../*/AGENTS.md 2>/dev/null      # 형제 레포 존재
ls ../<Repo>/.claude/agents/ 2>/dev/null           # 그 레포의 팀 로스터
```

발견 결과는 함대 레지스트리(지휘 레포의 `registry/harness-teams.yaml` 류)와 대조한다 — 레지스트리에 있는데 파일이 없으면 드리프트, 파일이 있는데 레지스트리에 없으면 미등록 팀이다.

## 함대 레지스트리 스키마

지휘 레포가 각 팀을 "아는" 방법. 팀당 한 엔트리:

```yaml
teams:
  - unit: dukky                    # 원장 unit 명과 일치
    repo: owner/Repo               # GitHub 좌표
    root_hint: ../Dukky            # 형제 클론 상대 경로
    entrypoints: [economics-daily, dukky-code-chain]   # 그 레포의 오케스트레이터 스킬
    agents_dir: .claude/agents
    roster: [agent-a, agent-b]     # 실파일과 CI로 드리프트 검증
    ledger: _workspace/agent-runs/
    hunwiki_mirror: 10-Product/Dukky/agent-runs/       # 보관소 자리 (execution-ledger.md 미러 맵)
    conventions: docs/agent-harness.md                  # 그 팀의 규약 문서
```

## 크로스레포 디스패치 3경로

1층 오케스트레이터가 대상 팀을 움직이는 방법. **감지 순서대로 시도하되, work-order가 항상 가능한 기본값이다.**

| 경로 | 조건 | 방법 | 한계 |
|------|------|------|------|
| **① direct** | 대상 레포가 이 세션에 등록됨 (`root_hint`의 에이전트 파일이 로드되어 호출 가능) | `Agent(subagent_type="<대상 팀 에이전트>")` 직접 호출, 산출물은 `../<Repo>/_workspace/` | 멀티루트 세션에서만. 호출 시도가 도구 오류를 내면 다음 경로로 |
| **② headless** | 로컬 머신 + `command -v claude` | `cd ../<Repo> && claude -p "<2층 오케스트레이터 트리거 문장>"` — 대상 레포 자신의 하네스가 자기 컨텍스트에서 돈다 | 로컬 전용, 권한 설정 민감. 문서화된 옵션이지 기본값이 아니다 |
| **③ work-order** | 항상 | 대상 프로젝트의 `missions_path`에 지시서 Mission(`M-YYYYMMDD-slug.md`: 목표 / 기대 산출물 / 원장 기재 의무 / 완료 판정) 작성 — 대상 레포의 다음 세션·루틴이 집행 | 비동기. 즉시성이 없다 |

모든 디스패치는 1층 원장에 `event:"dispatch", target_repo, mode` 라인을 남긴다 (`references/execution-ledger.md`).

## 크로스레포 아티팩트 주소

- 같은 워크스페이스: 상대 경로 `../<Repo>/_workspace/{phase}_{agent}_{artifact}.md`
- 비동기(work-order): 지시서에 산출물 경로를 절대 규약으로 명시 — "완료 시 `<repo>/_workspace/agent-runs/`에 report 라인 + 산출물 경로를 지시서 Mission에 회신 기재"

## 원칙

- **오케스트레이션은 일을 소유한 레포의 메인 세션에 산다.** 1층은 라우팅·회수·감사·보고만 하고, 레포 내부 분업은 그 레포의 2층 오케스트레이터가 지휘한다. 1층이 2층 팀원을 직접 마이크로매니징하지 않는다.
- **경계 = 레포.** 에이전트 서술문도 레포 경계를 존중한다 — 다른 레포의 화면/코드를 관할한다고 쓰지 않는다 (선택 비용의 주범).
- **기록은 소스에서 쓰고 보관소로 모은다.** 레포별 원장 → 보관소(Hunwiki 류) 유닛별 분리 미러. 섞지 않는다.
