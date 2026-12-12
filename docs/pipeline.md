# 변환 파이프라인

원본(기획·과제·회의 기록·설계 문서·시안·코드·API 계약)을 **목적별 검증 산출물**로 바꾼다 — 요구 정의(`requirements`), 설계 검증(`design-review`), 화면 구현 작업계획(`fe-workplan`).
엔진은 모든 목적에 공통이고, 무엇을 만들지는 목적 프로파일이 정한다. 같은 입력이면 항상 같은 결과가 나온다.

## 원칙

| 원칙 | 적용 |
|---|---|
| 탐색은 코드, 판단은 LLM | 파싱·추출·대조·검증·렌더는 스크립트. LLM 은 범위·해석·매칭 예외만 판단한다 |
| 판단은 기록하고 재사용한다 | 판단은 입력 조각의 digest 에 묶어 `decisions/` 에 저장한다. 같은 digest 면 다시 판단하지 않는다 |
| 고정 스키마 | 단계 산출물은 JSON 이며 `schema/` 로 검증한다. 사람이 읽는 문서는 JSON 에서 렌더한다 |
| 생산자 ≠ 검증자 | LLM 단계의 산출물은 결정적 게이트(S5)가 검증한다. 생산 단계가 스스로 통과시키지 않는다 |
| 원본은 옮기지 않는다 | 입력은 경로·sha256·크기로 등록한다. 사례 폴더는 레포에 올리지 않는다 |

## 목적 프로파일

엔진(`scripts/`)은 등록·추출·카탈로그, 단계 루프(에이전트 → 원본 무수정 확인 → 게이트 → 위반 주입), 전체 루프, 질문 판정과 결정 전환, 지적 번호·이월, 증분 판정(triage)·history, 결정 기록, 계보, 실행 사본을 맡는다. 무엇을 분류하고 무엇을 만들고 어떻게 검사·렌더하는지는 목적 프로파일(`profiles/<id>/profile.mjs`)이 정한다.

- 사례는 `inputs.json` 의 `purpose` 로 프로파일을 고른다(없으면 `fe-workplan`). 계획서는 envelope 의 `kind` 로 프로파일을 찾는다.
- 프로파일 계약:
  - 정체: `id`·`kind`·`schemaVersion`
  - 분류 단위: `unit`(섹션·참조 필드·이름)
  - 항목: `sections`(엔진 공통 `questions`·`decisions`·`findings` 외의 항목 섹션), `inferable`(추론 항목을 둘 수 있는 섹션)
  - 역할: `role(name)`
  - 게이트: `gates.scope`·`gates.interpret`·`gates.critic`, `protectedQuestions`, `prune`, `criticFields`
  - 검증·렌더: `validate`·`render`, `derived`(파생 산출물)
  - 준비 단계: `prepare`(예: S2d), `upToDate`, `statusExtras`, `catalogExtras`, `roleWarnings`
  - 프롬프트: `prompt`·`levelBlock`
  - 명령: `cli`·`commands`
- `scripts/validate.mjs`·`render.mjs`·`render-review.mjs`·`design-spec.mjs`·`verify.mjs`·`export-goal.mjs` 는 사례의 프로파일이 가진 같은 이름의 구현을 실행하는 CLI 다.
- `requirements`(`profiles/requirements/`)는 기획·과제(`plan`)와 회의 기록·배경(`context`)의 모든 문장을 조건으로 분류하고, 요구사항과 검증 가능한 수용기준(`when`→`then`), 미결과 기본값(예산 `profiles.requirements.openBudget`), 범위 밖 목록, 변경 내역을 낸다. 형식: `profiles/requirements/FORMAT.md`.
- **프로파일 연결:** `inputs.json` 의 `upstream: {case}` 로 앞 단계 사례(예: requirements → design-review → fe-workplan)를 잇는다. 등록 단계가 앞 단계 계획서의 digest 를 고정하고, 엔진은 앞 단계의 조건(C-xx)을 범위에 상속시키며(`inherited`), 결정과 미결은 프롬프트에 확정값·기존 미결로 넘긴다. 이 사례 원본의 새 조건만 겹치지 않는 번호로 열거한다. 앞 단계가 바뀌면 원본 digest 가 달라져 다시 돈다.
- `design-review`(`profiles/design-review/`)는 요구 원본(`plan`)과 검토 대상 설계 문서(`subject`)를 입력으로 받는다.
  - 조건마다 설계 위치의 커버리지(`covered`·`mention-only`·`missing`·`excluded`)를 판정한다.
  - 지정 불변식마다 반례 시나리오(응답 유실·동시 실행·재전송·지연 도착·부분 실패)를 문서 단계를 따라 추적한다.
  - 결함마다 보완안을 낸다.
  - 불변식이 지정되지 않으면 반례 추적은 미검사로 보인다. 문서 집합 내부 정합성 검사는 범위가 아니다.
  - 형식은 `profiles/design-review/FORMAT.md` 가 정한다.
- `fe-workplan` 은 화면(`surfaces`)을 분류 단위로, 화면 구현 작업계획(`workplan.json`·`WORKPLAN.md`·`review.html`)을 산출물로 한다. 아래 단계표의 S2d·S5·S8 과 화면 관련 게이트는 이 프로파일의 것이다.

## 단계

| 단계 | 주체 | 입력 → 출력 |
|---|---|---|
| S1 register | 스크립트 | 입력 경로 목록 → `sources.json` (id·kind·role·path·sha256·bytes) |
| S2 extract | 스크립트 | 원본 → `extract/<sourceId>.json` (화면 앵커·주석 마커·라우트 키·문서 절·operation 목록·코드 인벤토리). 기획·배경 문서는 조건 후보 문장 목록 `statements`(HTML·Markdown 은 줄 `L<n>`, docx 는 문단 `P<n>`)도 남긴다 |
| S2c catalog | 스크립트 | `sources.json` → `references.json` (자료별 접근 방법·위치·줄 수, 역할별 부재 경고). 모든 단계 프롬프트에 들어간다 |
| S2d design-spec | 스크립트 | 디자인 HTML → `design-spec/<sourceId>.json`·`component-baseline.json`·`existing-patterns.json`. 실행 순서는 extract → design-spec → catalog다 |
| S3 scope | 에이전트 `profiles/fe-workplan/roles/scope.md` | 앵커 → `scope.json` (이번 작업 화면 / 제외 화면과 근거, 조건 `conditions`·비조건 `nonConditions`, 제외의 남는 의무 `residual`). 게이트: 모든 plan·design 입력이 범위 판단에 쓰였다, 조건 원본의 모든 문장이 분류됐다 |
| S4 interpret | 에이전트 `profiles/fe-workplan/roles/interpret.md` | 범위·원본·계약·코드·결정 → 작업계획 초안. 스크립트가 envelope 를 채워 `workplan.json` 으로 조립한다 |
| S5 validate | 스크립트 | 후보 계획서 → 위반 목록 (아래 게이트). 위반은 S4 의 다음 시도에 주입된다 |
| S6 critic | 에이전트 `profiles/fe-workplan/roles/critic.md` (S4 와 다른 세션·모델) | 계획서·원본 → `findings` (심각도·근거·권고). 게이트: 근거 필수, 대상 id 실재. 지적 id 는 스크립트가 계획서의 기존 id·이전 지적과 겹치지 않게 매긴다 |
| S0 triage | 스크립트 + 에이전트 `roles/triage.md` | 입력이 바뀐 재실행에서 이전 스냅샷과 현재 입력 → `delta.json`·`triage.json` (skip·incremental·rewrite, 영향 id). 가드레일이 먼저 rewrite 를 강제한다 (실행 구조 참조) |
| S7 render | 스크립트 | `WORKPLAN.md` · `WORKPLAN.html`(전체 문서) · `review.html`(변경 유형·지적·결정 화면) |
| S8 verify | 스크립트 + 에이전트 `profiles/fe-workplan/roles/conformance.md` | 구현 URL·코드 → `conformance-facts.json` → LLM 판정 → `conformance.json`·`conformance-brief.md`·review.html의 시안 적합성 절 |

## 출처별 수용 정책

| 출처·분류 | 적용 |
|---|---|
| plan / adopt | 정책·규칙·데이터 의미만 원본 근거로 채택한다 |
| plan / existing-pattern | implementation 커밋의 같은 UI 사용례를 근거로 기존 패턴을 따른다 |
| plan / omission-suspect | 기존 패턴의 누락 의심을 기획 질문으로 남긴다 |
| plan / prototype-artifact | 임의 구현·미구현·데모 동작을 제외하고 이유를 기록한다 |
| design | 구조·동작·문구를 엄격히 따른다. px보다 컴포넌트 규칙이 우선한다 |

기획 UI의 분류는 에이전트가 판단한다. 스크립트는 근거 경로·증거 id·동작 충돌을 검사한다. 컴포넌트 적용 순서는 size/variant/prop → 기존 조합 → 반복 UI의 신규 컴포넌트 판단이다. 임의 px 덮어쓰기는 새 갭이다.

S2d는 로컬 Chrome과 Node 내장 WebSocket을 사용한다. 파일은 상대 자산 루트의 정적 서버로 렌더한다. Chrome 부재는 references.json과 run-status.json의 `design-spec:skipped`에 이유를 남긴다. 렌더 실패는 실패다. 데이터·캐시·프로토콜 계약은 [설계](design-conformance.md)를 따른다.

S8은 계획서 생성 후 독립적으로 실행한다. 스크립트는 `--code`의 JSX에서 임의 크기 클래스 존재와 CSS 토큰 선언 여부를 수집한다. 기존 className 토큰 사용례를 후보로 제공한다. 수치 차이와 오차 안팎은 사실이다. 의미 대응과 acceptable·gap 등 판정은 별도 LLM 세션이 맡는다. `run.mjs --conformance`는 수집된 사실에 대한 판정만 재실행한다. gap·ds-override·token-missing·behavior-mismatch 판정은 종료 코드 1이다. needs-component는 경고다. 판단을 완료하지 못하면 3이다.


## 조건 커버리지 (엔진 공통 계약)

범위를 화면 같은 분류 단위로만 나누면, 대상이 빠진 조건이 이 시스템에 남기는 의무(데이터 전달·확장 수용)까지 사라진다. 그래서 모든 목적 프로파일은 다음을 거친다(`scripts/lib/conditions.mjs`).

1. **문장 목록:** S2 가 프로파일의 `conditionRoles` 원본에서 조건 후보 문장을 결정적으로 나열한다. 에이전트에게 열거를 맡기지 않는다 — 처음부터 나열하지 않은 문장은 어떤 게이트도 잡지 못한다.
2. **범위 게이트:**
   - 모든 문장이 조건(`conditions[{id:"C-01", text, sourceRefs}]`) 또는 비조건(`nonConditions[{sourceId, locator 범위, reason}]`)으로 분류돼야 한다.
   - 제외 항목은 근거 조건(`conditions`)과 `residual`(남는 의무 `obligations[{statement}]` 또는 없다는 근거 `none`)을 가진다.
3. **해석·비평 게이트:**
   - 모든 조건이 처리 항목(요구사항·질문·결정 등 항목의 `conditions`) 또는 제외 항목에 이어져야 한다.
   - 남는 의무마다 `handledBy` 가 실재하는 항목을 가리켜야 한다.
   - 비평이 질문을 결정으로 내리면 결정이 그 연결을 이어받는다.
4. **검토 화면:** 조건 커버리지 표를 보인다.

`conditions` 가 없는 이전 범위·계획서는 재사용·증분 대상이 아니며, 다음 실행에서 다시 만든다.

## 실행 구조

`node scripts/run.mjs <case>` 를 터미널에서 직접 돌린다. 에이전트는 단계마다 새 세션(`claude -p` 또는 `codex exec`)이고, 러너·모델·effort 는 `kh.config.json`(사례 폴더의 같은 이름 파일과 환경변수 `KH_<STAGE>_RUNNER|MODEL|EFFORT` 가 덮는다)에서 단계별로 고른다. 이름은 코드에 고정하지 않는다.

- **실행 사본:** `run.mjs` 는 시작할 때 `scripts/`·`roles/`·`profiles/`·`docs/`·`kh.config.json`·`package.json` 을 내용 해시 이름의 사본(`~/.cache/kiln-harness/runtime/<digest>/`, `KH_RUNTIME_DIR` 로 바꾼다)으로 복사하고 그 사본에서 돈다. 실행 중에 플러그인이 업데이트돼 설치 폴더가 지워져도 그 실행은 시작한 버전의 역할·문서·설정으로 끝까지 간다. 사본은 만든 뒤 바꾸지 않는다.
- **단계 루프:** 에이전트 실행 → 원본 무수정 확인 → 게이트 → 위반을 다음 시도 프롬프트에 주입. 단계당 최대 3회(`--attempts`).
- **전체 루프:** 한 단계라도 소진되면 파생 산출물(`stages/`·`scope.json`·`workplan.json`·렌더물)을 지우고 S3 부터 다시. 최대 3회(`--loops`). 지난 시도의 위반은 교훈으로 넘어간다. 실패 시도는 `failed/loop-N/` 에 남는다.
- **검토 수준:** `--level 0~10`(기본 5)이 해석·비평 프롬프트와 결정적 게이트의 엄격도를 정한다(README "검토 수준"). 수준이 바뀌면 범위만 이어받고 계획서는 새로 해석한다.
- **실시간 표시:** 에이전트는 자식 프로세스로 띄워 출력을 `stages/.agent-*.log` 에 쌓고(같은 프로세스 그룹 — Ctrl-C 가 함께 간다), 부모는 1초마다 깨어 로그를 이어 읽어 터미널 진행 블록을 다시 그린다(`lib/live.mjs`).
- **최종 실패:** 파생 산출물을 모두 삭제한다. 원본·`decisions.json` 은 보존하고 위반은 `run-status.json` 에 남는다.
- **건너뛰기·재개:** 원본과 결정이 그대로이고 현재 계획서가 검증을 통과하면 에이전트를 부르지 않는다. 결정만 바뀌면 `scope.json` 을 이어받고 기존 계획서 위에서 해당 항목만 다시 해석한다(`run-status.json` 의 `changedIds`).
- **증분 리뷰:** 입력이 바뀌어 다시 돌리면 이전 실행의 스냅샷(`history/<runId>/`)과 현재 입력을 비교해 `delta.json` 을 만들고, `triage` 역할이 `skip`(영향 없음)·`incremental`(영향 항목만 갱신)·`rewrite`(전면 재작성)를 판정한다. 판정·근거·적용된 가드레일은 `triage.json` 과 `run-status.json` 의 `triage` 에 남는다. 아래 규칙은 코드가 건다.
  - 다음이면 `triage` 를 부르지 않고 `rewrite` 다: 바뀐 입력 비율이 `triage.maxChangedRatio`(기본 0.5)를 넘음 · 삭제된 입력이 `triage.maxRemoved`(기본 1)건을 넘음 · `plan`·`design` 입력(범위 경계)이 추가·교체·삭제됨 · 입력 파일은 같고 등록 정보만 바뀜. 후속 사례(`previous`)와 검토 수준 변경도 대상이 아니다. 기준값은 `kh.config.json` 의 `triage` 로 덮는다.
  - `incremental` 인데 `impactIds` 가 비었거나 이전 계획서에 없는 id 이면, 바뀐 입력을 근거로 든 항목이 `impactIds` 에도 이유를 단 `kept` 에도 없으면 판정이 통과하지 못한다. 판정 단계가 끝내 통과하지 못하면 `rewrite` 로 돌아가고 사유를 남긴다. 결정(`decisions.json`)이 바뀐 실행은 `skip` 할 수 없다.
  - 증분 해석은 `scope.json` 과 기존 계획서를 이어받는다. 게이트는 `impactIds` 밖 항목이 정규형(digest) 단위로 그대로인지 확인한다. 영향 항목과 새 항목만 바뀔 수 있다.
  - 증분 비평은 영향·신규 항목만 다룬다(질문 판정·지적 대상·검토 수준 8 이상의 화면 대조). 범위 밖 항목에 대한 이전 지적은 `carriedFrom: <최초 run>` 을 달아 이월되고, 범위 안의 이전 지적은 다시 지적되지 않으면 해소로 기록된다(`triage.json` 의 `findings.carried·resolved·raised`). 이전 지적의 id 를 계획서의 다른 항목(사용자 결정을 이어받은 결정)이 가졌으면 해소로 기록한다. 새 지적의 id 는 이전 지적·계획서 항목이 쓴 F- id 뒤로 이어진다.
  - 증분 시도가 통과하지 못하면 전체 루프의 다음 시도가 전면 재작성이다. `--rewrite`(또는 `--force`)는 판정 없이 항상 전면 재작성 경로를 강제한다.
  - 스냅샷은 성공한 실행마다 하나(계획서가 같으면 만들지 않음)이며 최근 `triage.keepRuns`(기본 10)개만 둔다.
- **권한:** 에이전트는 읽기와 `stages/` 아래 쓰기만 한다. 원본 해시가 바뀌면 그 시도는 실패다.
- **앰비언트 토큰:** Claude 는 전역 규칙·훅·스킬·MCP 를 끊어 새 세션 비용이 약 3천 토큰이다(끄지 않으면 약 2.8만). Codex 는 훅을 꺼도 기본 약 4.1만이다.

## 입력 구성 — 작업마다 근거가 다르다

근거로 쓸 자료는 작업마다 다르다: 사례 폴더 안의 산출물, 경로만 아는 코드 레포, 있을 수도 없을 수도 있는 API 스펙, 참조해야 하는 백엔드 레포. 그래서 **세션이 시작될 때 쓸 수 있는 자료가 `inputs.json` 에 모두 등록돼 있어야 한다.**

- 파일 원본(`plan-html`·`plan-doc`·`design-html`·`design-asset`·`context-doc`)은 경로로, 코드 레포(`code`)는 `repo`·`ref`·`paths` 로 등록한다(커밋으로 고정). 역할은 `plan`·`design`·`contract`·`implementation`·`design-system`·`context`. 백엔드 레포는 `code` + `implementation` 으로 하나 더 등록한다.
- API 계약(OpenAPI)은 레포 안에 있어도 `code` + `contract` 로 **따로** 등록한다(`paths` 는 계약 파일 하나 — 여럿이면 입력도 여럿). 구현 코드의 `paths` 에 묻어 들어가면 S1 이 거부한다. `contract` 가 있어야 S2 가 operation 앵커를 만들고 `apiBindings` 가 검사된다.
- 디자인 시스템 패키지는 시안 유무와 무관하게 `code` + `design-system` 으로 등록한다. S2 가 export·props(문자열 유니온 값 포함)·variants(cva·tv 의 축과 값, 기본값) 인덱스를 `extract/<id>.json` 에 만들고, 에이전트는 인덱스로 후보 부품을 고른 뒤 그 파일만 연다. 부품 자체를 고쳐야 하는 변경은 `ds-component-edit`·`ds-component-new` task 로 분리된다(별도 태스크).
- 없는 자료는 등록하지 않는다. `references.json` 이 역할별 부재를 알려 주고, 에이전트는 없는 자료(예: API 계약)에 대해 사실을 단정하지 않는다.
- 에이전트는 카탈로그에 있는 자료만 근거로 고른다(`sourceRefs` 의 `sourceId`). 판단에 꼭 필요한 자료가 없으면 지어내지 않고 `missingInputs` 로 알린다 — 파이프라인은 재시도하지 않고 `run-status.json` 에 `result:"needs-input"` 과 목록을 남기고 종료 코드 3 으로 끝난다. `inputs.json` 에 자료를 더하고 다시 실행한다.
- 등록한 입력은 모든 에이전트 단계(scope·interpret·critic)가 하나도 빼지 않고 연다. 열지 않은 자료를 근거로 `확인하지 못해` 라고 쓰지 않는다. 예외는 `design-system` 뿐이다 — 인덱스로 고른 부품 파일만 열고, scope 는 열지 않는다.
- 코드는 등록한 커밋 기준으로 `git show`·`git grep`·`git ls-tree` 로 읽는다(작업 트리가 아니다).

## 사용자 결정

검토 화면(`review.html`)은 읽기 전용이고 모든 항목에 id 가 있다. 결정은 터미널에서 `node scripts/decide.mjs <case> <id> <stance> "<결정>"` 로 남기고, `node scripts/run.mjs <case>` 를 다시 돌리면 반영된다.

## S5 게이트

- 스키마 적합
- 모든 요구사항·상태·배치에 출처 앵커(`sourceRefs`)가 있다. 추론으로 채운 항목은 `inferred` 와 결정 id 를 가진다
- 모든 `operationId` 가 등록된 API 계약에 있다
- 모든 대상 파일이 현재 코드에 있거나 `newFiles` 에 이유와 함께 있다. `fileStatus:new` 컴포넌트의 파일도 `newFiles` 에 있고, `newFiles` 의 파일은 어느 task 의 `files` 에 나타난다
- 해석 초안의 본문이 가리키는 id 는 초안 안에 실재한다. `F-`(비평이 채우는 지적) 를 미리 가리키면 위반이다 — 확인이 필요한 일은 `questions` 로 올린다
- 범위 안 화면마다 상태 표(로딩·빈·오류·권한·비활성 등)가 채워져 있거나 `n/a` 근거가 있다
- 열린 결정은 `questions` 에 모이고, 본문에서 확정값처럼 쓰이지 않는다

## 사례 폴더

```
cases/<case>/
  inputs.json        # S1 입력 목록(경로·역할)
  sources/           # 받은 원본(plan·design·context·jira) — 업무 자료, 레포에 올리지 않는다
  sources.json       # S1 출력
  extract/           # S2
  kh.config.json     # (선택) 이 사례의 단계별 러너·모델
  decisions.json     # 사용자 결정 (decide.mjs)
  scope.json         # S3
  stages/            # 에이전트 작업물 (scope.json · workplan.draft.json · critic.json)
  design-spec/       # S2d 요소·동작·클래스·토큰 증거
  component-baseline.json · existing-patterns.json · design-spec-status.json
  workplan.json      # S4~S6 (schemaVersion 3)
  WORKPLAN.md · WORKPLAN.html · review.html   # S7
  run-status.json    # 단계별 시도·토큰·결과·위반
  conformance-facts.json · conformance.json · conformance-brief.md   # S8
  history/<runId>/   # 성공한 실행의 스냅샷(meta.json 입력 digest · scope · workplan · critic)
  delta.json · triage.json   # 증분 리뷰: 입력 변화와 판정(영향 id·가드레일·이월 지적)
  failed/            # 실패한 전체 시도의 스냅샷
```

## 문서와 명세 작성

범위·해석·비평 역할은 [작성 지침](writing.md)을 공통 입력으로 받는다. 스크립트는 문장 품질을 자동 판정하지 않는다.
