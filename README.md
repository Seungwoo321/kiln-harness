<p align="center"><img src="assets/banner.svg" alt="kiln-harness" width="100%"></p>

# kiln-harness

**원본(기획·과제·회의 기록·설계 문서·시안·코드·API 계약)을 목적별 검증 산출물로 바꾸는 하네스.** 같은 입력이면 같은 형식의 결과가 나온다.
Turn source material into purpose-specific, verified outputs — requirements, design reviews or implementation work plans — run by Claude Code or Codex agents and checked by deterministic gates.

목적은 **목적 프로파일**이 정한다(`inputs.json` 의 `purpose`). 엔진(등록·추출·에이전트 단계 → 결정적 게이트 → 위반 주입 재시도·비평·결정·증분 판정)은 모든 프로파일이 같이 쓴다.

| 프로파일 | 입력 | 산출 |
|---|---|---|
| `requirements` | 기획·과제(`plan`), 회의 기록·배경(`context`) | 요구사항과 검증 가능한 수용기준, 미결과 기본값, 범위 밖 목록, 변경 내역 |
| `design-review` | 요구 원본(`plan`), 검토 대상 설계 문서(`subject`) | 요구 조건 → 설계 위치 커버리지, 불변식 반례 추적(응답 유실·동시 실행·재전송·지연 도착·부분 실패), 보완안 |
| `fe-workplan` (기본) | 기획·디자인 시안·API 계약·현재 코드 | 바로 구현에 들어갈 화면 작업계획(범위·상태·컴포넌트·API 연결·작업·확인 질문) |

프로파일은 `upstream` 으로 잇는다(`requirements` → `design-review` → `fe-workplan`): 뒤 사례가 앞 사례의 조건·결정·미결을 다시 만들지 않고 이어받는다.

모든 프로파일이 거치는 엔진 공통 계약:
- **조건 커버리지:**
  - 원본의 조건 후보 문장을 스크립트가 빠짐없이 나열하고, 모든 문장이 조건(`C-xx`) 또는 비조건으로 분류돼야 한다.
  - 모든 조건은 산출물의 항목으로 처리돼야 한다.
  - 범위에서 제외해도 그 조건이 이 시스템에 남기는 의무는 요구사항·질문으로 남는다.
- **결정 출처와 독립 재검토:**
  - 사용자 결정은 새로 정함·권장안 채택·수정·기각과 그때 본 선택지, 사용자의 이유로 남는다.
  - 권장안 채택은 선택적으로(`review.secondOpinion`) 그것을 만들지 않은 세션이 반례를 찾아 다시 본다.
- **검증 정직성:** 하지 않은 검증은 통과가 아니라 미검사로 사유와 함께 남는다(예: 불변식이 없으면 "반례 추적 미검사").

결과는 사람이 읽는 `review.html` 이다(fe-workplan 은 `WORKPLAN.md` 도 낸다). 원본과 산출물(`cases/`)만 비공개로 두고, 하네스 본체는 특정 제품·조직에 묶이지 않는다.

## 설치

Claude Code 와 Codex 둘 다 지원한다. 같은 `skills/` 를 공유한다.

```bash
# Claude Code
/plugin marketplace add Seungwoo321/kiln-harness
/plugin install kiln-harness@kiln-harness

# Codex
codex plugin marketplace add Seungwoo321/kiln-harness
codex plugin add kiln-harness@kiln-harness
```

스킬은 두 개다.
- **`start`** — 작업 주제나 참조 자료를 받아 목적 프로파일을 제안·확정하고, 사례 폴더와 `inputs.json` 을 만들고, 터미널에서 돌릴 명령을 안내한다.
- **`decide`** — 검토 화면의 항목 id 에 결정과 그 출처(새로 정함·권장안 채택·수정·기각)를 기록한다.

변환 파이프라인은 스킬 안에서 돌지 않고 **터미널의 `node scripts/run.mjs`** 가 단계마다 새 세션으로 `claude -p` 또는 `codex exec` 를 띄워 돌린다. Node 22 이상이 필요하다.

## 검토 수준 (`--level 0~10`, 기본 5)

근거 자료로 구현을 어디까지 **끼워 맞추고**, 어디서부터 **물을지**를 정한다. 5 로 돌려 보고, 질문이 많으면 0~4 로, 끼워 맞춤이 의심스러우면 6~10 으로 이진 탐색하듯 좁힌다. 수준이 바뀌면 범위(`scope.json`)만 이어받고 계획서는 처음부터 다시 해석한다.

| 수준 | 동작 |
|---|---|
| 0~3 느슨 | 근거 자료에서 가장 가까운 해석으로 끼워 맞춰 구현한다. 끼워 맞춘 것은 `decisions`(`kind:"fitted"`, 검토한 다른 해석 `alternatives` 필수)로 남기고, 질문은 **구현이 불가능한 것**(`blocking:true` + `blockedReason` + 시도한 끼워 맞춤 `triedFits` 2개 이상, 0 은 3개 이상)만 남긴다 |
| 4~6 표준 | 5 = 원본이 답한 것은 결정, 원본끼리 다르거나 정의가 없으면 질문. 4 는 애매하면 원본을 따라 결정으로, 6 은 애매하면 질문으로 |
| 7~10 엄격 | 7 모든 요구사항·상태가 task 에 연결 · 8 비평이 화면마다 기획·디자인·계약을 모두 대조한 기록(`coverage`) 요구 · 9 요구사항마다 수용기준 2개 이상 · 10 가장 보수적인 판정 |

환경변수 `KH_LEVEL`, `kh.config.json` 의 `"level"` 로도 정한다(우선순위: `--level` > `KH_LEVEL` > 사례 폴더 설정 > 기본 5).

## 진행 상황 (실시간)

`run.mjs` 를 돌리는 터미널에 에이전트가 도는 동안 같은 자리에서 갱신되는 진행 블록이 뜬다: 검토 수준·전체 경과·단계 흐름(`scope✓ interpret▶ critic·`), 지금 단계의 시도·러너·경과 시간·도구 호출 수·출력 토큰, **지금 읽고 쓰는 파일·명령**(최근 3개), 누적 호출·토큰·비용. 단계 결과([단계] 통과/위반 …)는 블록을 지우고 그대로 남는다. 파이프로 넘기거나 TTY 가 아니면 블록 없이 1분마다 한 줄 신호만 낸다. 에이전트 원본 출력은 `stages/.agent-<단계>-<시도>.log` 에 남는다(Claude 는 stream-json).

### 에이전트 기록 보기 (`agent-log`)

원본 로그를 Claude Code·Codex 의 에이전트 화면처럼 읽는다. `run.mjs` 를 띄운 터미널과 별도로 다른 터미널에서 실행한다.

```bash
node scripts/agent-log.mjs cases/<case> --follow          # 실행 중 기록을 실시간으로 따라간다(1초 간격, 단계가 바뀌면 다음 로그로)
node scripts/agent-log.mjs cases/<case> --stage interpret  # 특정 단계의 가장 최근 시도만 한 번 보인다
node scripts/agent-log.mjs cases/<case> --follow --full    # 도구 결과를 줄이지 않고 전부 보인다
```

| 표시 | 뜻 |
|---|---|
| `━━ interpret-1 ━━` | 단계·시도 구분 |
| `⏺ 에이전트 말` | 에이전트가 쓴 텍스트 |
| `✻ 생각 (~1,200 토큰)` | 생각한 자리와 추정 분량. 비대화 실행(`claude -p`)은 생각 본문을 내보내지 않으므로 본문은 보이지 않는다 |
| `⏺ Read(sources/…)` | 도구 호출 — 이름과 핵심 인자(설명·명령·파일·패턴). 경로는 사례 폴더 기준 상대 경로 |
| `⎿ …` / `… +N줄` | 도구 결과 앞 3줄과 남은 줄 수(`--full` 이면 전부) |
| `⛔ 거부` · `⎿ ✗` | 권한 거부 · 도구 실패(빨강) |
| `✓ 끝 227초 · 토큰 … · $2.52` | 단계 시도 종료와 비용 |

Claude의 rate limit 줄과 Codex의 입력 프롬프트는 숨긴다. Codex 로그도 세션·명령·결과·실패·에이전트 메시지·종료 토큰으로 정리한다. 기본은 명령 요약과 결과 앞 3줄이며, `--full`은 여러 줄 명령과 결과 전체를 경로·긴 줄·공백을 생략하지 않고 표시한다. Codex가 종료 토큰 뒤에 반복하는 동일한 최종 상태는 한 번만 표시한다. 에이전트가 생각만 하는 동안은 로그가 늘지 않아 화면이 잠시 멈춰 보일 수 있다.

**색상:** TTY 에서는 단계 흐름(✓ 초록 · ▶ 청록 · ✗ 빨강 · ! 노랑), 경과 시간(5분 미만 초록 · 15분 미만 노랑 · 그 이상 빨강), 도구 종류(읽기 파랑 · 실행 노랑 · 쓰기 초록), 비용, `[단계]` 로그(실패·위반 빨강, 통과 초록, 보강 필요 노랑)에 색을 입힌다. `NO_COLOR=1` 이면 끄고, `FORCE_COLOR=1` 이면 TTY 가 아니어도 켠다.

## 사용

아래 명령의 산출물 설명은 기본 프로파일 `fe-workplan` 기준이다. `scripts/validate.mjs`·`render.mjs`·`render-review.mjs`·`design-spec.mjs`·`verify.mjs`·`export-goal.mjs` 는 사례의 프로파일이 가진 구현을 실행한다(프로파일에 없는 명령은 거부한다).

```bash
node scripts/run.mjs cases/<case>                  # 한 번에: 등록 → 추출 → 카탈로그 → 범위 → 해석 → 검증 → 비평 → 렌더
node scripts/run.mjs cases/<case> --attempts 3 --loops 1   # 단계당 재시도 3회, 전체 재시작 1회(처음 돌릴 때 비용 상한)
node scripts/run.mjs cases/<case> --level 3               # 검토 수준 0~10 (기본 5). 낮을수록 끼워 맞춰 구현하고 구현 불가만 묻는다, 높을수록 체계적으로 검증한다
node scripts/decide.mjs cases/<case> <id> <stance> "<결정>" --origin <출처> [--reason "<이유>"]  # 결정과 출처(새로 정함·권장안 채택/수정/기각)를 남긴다 → run.mjs 를 다시 돌리면 반영
node scripts/run.mjs cases/<case> --rewrite             # 입력이 바뀌어도 증분 판정 없이 항상 전면 재작성
node scripts/export-goal.mjs cases/<case> --out goal.json  # 승인된 분석을 실행용 목표(JSON)로 내보낸다
node scripts/decide.mjs cases/<case> --list        # 남긴 결정 목록 (출처·이유·독립 재검토, [stale] = 항목이 바뀌어 재확인 필요)
node scripts/agent-log.mjs cases/<case> --follow   # 에이전트 기록을 실시간으로 본다(위 「에이전트 기록 보기」)
node scripts/design-spec.mjs cases/<case>         # 렌더 증거만 수집 (sources.json 필요)
node scripts/verify.mjs cases/<case> --url http://127.0.0.1:3000/ --code ../app/src/feature --theme dark
node scripts/verify.mjs --root <사례 폴더> --url http://127.0.0.1:3000/ --code <기능 폴더> --source <시안 id>
```

- 결과: `review.html`(변경 유형·지적·질문·결정 화면), `WORKPLAN.html`·`WORKPLAN.md`(전체 문서), `run-status.json`(단계별 시도·토큰·시간·위반).
- 종료 코드: `0` 통과 · `1` 실패(파생 산출물 삭제, 마지막 시도는 `failed/`) · `3` 입력 보강 필요(`run-status.json` 의 `missingInputs` — `inputs.json` 에 자료를 더하고 다시 실행).
- **같은 입력이면 건너뛴다.** 원본·결정이 그대로이고 현재 계획서가 검증을 통과하면 에이전트를 부르지 않는다. 강제로 처음부터는 `--force`.
- **입력이 일부만 바뀌면 증분으로 돌 수 있다.** 이전 실행과 비교해 영향 항목만 다시 쓰고 나머지 항목·이전 지적은 보존한다. 범위가 바뀌는 변화는 가드레일이 전면 재작성으로 돌린다(`docs/pipeline.md` 실행 구조). 항상 전면 재작성은 `--rewrite`.
- 단계별 러너·모델은 `kh.config.json`(기본) → `cases/<case>/kh.config.json` → 환경변수 `KH_<SCOPE|INTERPRET|CRITIC>_<RUNNER|MODEL|EFFORT|SESSION>` 순으로 덮는다. `claude`·`codex` 와 각 CLI 가 지원하는 모델이면 무엇이든 된다.
- 사례는 `cases/<case>/inputs.json` 에 원본 경로와 역할을 적어 시작한다(입력 구성은 `docs/pipeline.md`). 사례 폴더는 업무 자료라 레포에 올리지 않는다.
- 이미 만든 `workplan.json` 이 있는 사례를 다시 돌리면 **최종 실패 시 그 산출물이 삭제된다.** 먼저 사례 폴더를 복사해 둔다.
- **디자인 시안 HTML 은 원본 위치를 참조(`mode: "reference"`)로 넣는다.** 시안이 같은 레포의 CSS·JS·이미지를 상대 경로로 불러오면, 파일만 복사(`copy`)했을 때 S2d 렌더가 자산 404 로 실패한다. 디자인 시스템 레포를 원하는 커밋으로 꺼내(예: `git worktree add --detach`) 그 안의 페이지 경로를 넣는다. S2d 는 페이지에서 위로 올라가며 `components/` 나 `.git` 이 있는 폴더를 자산 루트로 삼는다.
- 에이전트 프롬프트는 `stages/.prompt.txt` 에 쓰고 표준 입력으로 넘긴다(명령줄 인자 한도와 무관하다). 같은 프롬프트로 재현할 때 이 파일을 쓴다. 렌더 증거는 프롬프트에 요약하지 않고 파일 위치만 넘겨 에이전트가 필요한 부분만 읽는다.
- S2d는 시안의 상대 좌표·스타일·클래스·토큰·클릭 동작과 DS 기준을 수집한다. Chrome은 `KH_CHROME`, 기본 설치 경로, PATH 순으로 찾는다. Chrome 부재는 `design-spec:skipped`로 기록한다.
- S8은 `conformance-facts.json`에 사실을 수집한다. 별도 LLM 세션이 의미 대응과 수용 여부를 판단한다. 결과는 `conformance.json`, 검토 화면의 **시안 적합성**, `conformance-brief.md`다. gap·ds-override·token-missing·behavior-mismatch 판정이 있으면 종료 코드 1이다. needs-component는 경고다. 판단 미완료는 3이다. 여러 시안은 `--source`로 화면에 대응시킨다.
- plan UI는 기존 코드 패턴을 우선한다. design의 구조·동작·문구는 엄격히 따른다. px보다 컴포넌트 규칙이 우선한다. 정책·분류표는 [파이프라인](docs/pipeline.md#출처별-수용-정책)을 따른다.

## 동작 방식

```
inputs.json → register → extract(조건 후보 문장) → [프로파일 준비 단계] → catalog → [독립 재검토] → scope(조건 분류) → interpret → (게이트) → critic → render
                (upstream: 앞 단계 조건·결정·미결)          (fe-workplan: 렌더 증거 S2d, 구현 후 verify S8)
```

- 결정적 처리(등록·추출·카탈로그·형식 검증·렌더)는 스크립트가 맡는다. 의미 판단(범위·해석·비평)은 에이전트(역할 파일)가 맡는다. 무엇을 분류·해석·검증·렌더하는지는 목적 프로파일(`profiles/<id>/`)이 정하고, 엔진(`scripts/`)은 프로파일 계약만 호출한다.
- 단계마다 게이트가 결과를 검사하고, 위반은 다음 시도에 주입된다(단계당 최대 3회, 전체 최대 3회). 최종 실패하면 파생 산출물을 지우고 처음부터 다시 한다.
- 같은 주제 안에서는 세션 id 로 대화를 이어간다(비평은 생산자와 분리하려고 새 세션).
- 질문은 담당자만 정할 수 있는 미결정만 남고, 원본이 이미 답한 것은 근거와 함께 `decisions` 로 기록된다.
- 후속 작업은 이전 사례를 링크해 바뀐 부분만 범위로 잡고 이전 결정을 이어받는다.

## 문서

- [작성 지침](docs/writing.md) — 범위·해석·비평 단계에서 문장의 의미와 명확성을 검토하는 기준
- [`docs/pipeline.md`](docs/pipeline.md) — 엔진, 목적 프로파일, 조건 커버리지, 단계·게이트·실행 구조, 입력 구성
- [`profiles/requirements/FORMAT.md`](profiles/requirements/FORMAT.md) · [`profiles/design-review/FORMAT.md`](profiles/design-review/FORMAT.md) — requirements·design-review 산출물 형식
- [`docs/workplan-format.md`](docs/workplan-format.md) — fe-workplan 산출물 형식과 판정 규칙, 결정 기록
- [`docs/goal-export.md`](docs/goal-export.md) — 승인된 분석을 실행 목표로 내보내는 JSON 형식
- [`docs/design-conformance.md`](docs/design-conformance.md) — 렌더 증거·컴포넌트·토큰·적합성 판정

## 개발

```bash
node --test 'scripts/*.test.mjs' 'profiles/*/*.test.mjs'   # 시험
claude --plugin-dir .                       # Claude Code 에서 로컬 플러그인 로드
codex plugin marketplace add .              # Codex 에서 로컬 마켓플레이스 추가
```

## 라이선스

[MIT](LICENSE)
