이 프로젝트는 Harness 프레임워크를 사용한다. **먼저 실행 모드를 정하고**, 그 다음 아래 워크플로우에 따라 작업을 진행하라.

---

## 0. 실행 모드 선택 (라우터)

두 실행 모드가 있다. 작업 성격을 보고 **하나를 추천**하되, 최종 선택은 사용자에게 맡긴다.

| | **하네스 모드** (이 문서 §A~E) | **SDD 모드** (Superpowers 체인) |
|---|---|---|
| 실행 | `execute.py` 헤드리스 `claude -p` 순차 | 현재 세션에서 서브에이전트 dispatch |
| 리뷰 | phase 종료 후 2단계 리뷰(리뷰→수정, §E) | **task마다** 2단계 리뷰(구현≠리뷰 에이전트) |
| 계획 | `phases/{task}/step{N}.md` + index.json | `docs/superpowers/plans/*.md` 체크박스 |
| 컨텍스트 | 완료 step summary 누적 | task마다 신선한 서브에이전트 |
| 진행 제어 | 무인 루프 (사람 개입 최소) | 사람이 task 사이 review gate |

**하네스 모드 추천 신호:** 무인·배치 실행을 원함 / 여러 유사 task 반복 / 명세가 이미 잘게 쪼개져 있음 / 사람이 매 단계 볼 필요 없음.

**SDD 모드 추천 신호:** 대화형·탐색적 작업 / 설계가 아직 유동적 / task마다 리뷰·검증이 중요 / 사람이 review gate에 개입하고 싶음.

- **하네스 선택** → 아래 §A~E 흐름으로 진행한다.
- **SDD 선택** → 이 문서를 벗어나 Superpowers 스킬 체인으로 넘긴다: `brainstorming → writing-plans → subagent-driven-development`. (하네스는 신규 코드를 만들지 않고 라우팅만 한다.)

라우터는 **이유와 함께 한 모드를 추천**하고, 사용자가 확정하면 해당 흐름으로 들어간다.

---

## 워크플로우

### A. 탐색

`/docs/` 하위 문서(PRD, ARCHITECTURE, ADR 등)를 읽고 프로젝트의 기획·아키텍처·설계 의도를 파악한다. 필요시 Explore 에이전트를 병렬로 사용한다.

### B. 논의

구현을 위해 구체화하거나 기술적으로 결정해야 할 사항이 있으면 사용자에게 제시하고 논의한다.

### C. Step 설계

사용자가 구현 계획 작성을 지시하면 여러 step으로 나뉜 초안을 작성해 피드백을 요청한다.

설계 원칙:

1. **Scope 최소화** — 하나의 step에서 하나의 레이어 또는 모듈만 다룬다. 여러 모듈을 동시에 수정해야 하면 step을 쪼갠다.
2. **자기완결성** — 각 step 파일은 독립된 Claude 세션에서 실행된다. "이전 대화에서 논의한 바와 같이" 같은 외부 참조는 금지한다. 필요한 정보는 전부 파일 안에 적는다.
3. **사전 준비 강제** — 관련 문서 경로와 이전 step에서 생성/수정된 파일 경로를 명시한다. 세션이 코드를 읽고 맥락을 파악한 뒤 작업하도록 유도한다.
4. **시그니처 수준 지시** — 함수/클래스의 인터페이스만 제시하고 내부 구현은 에이전트 재량에 맡긴다. 단, 설계 의도에서 벗어나면 안 되는 핵심 규칙(멱등성, 보안, 데이터 무결성 등)은 반드시 명시한다.
5. **AC는 실행 가능한 커맨드** — "~가 동작해야 한다" 같은 추상적 서술이 아닌 `npm run build && npm test` 같은 실제 실행 가능한 검증 커맨드를 포함한다.
6. **주의사항은 구체적으로** — "조심해라" 대신 "X를 하지 마라. 이유: Y" 형식으로 적는다.
7. **네이밍** — step name은 kebab-case slug로, 해당 step의 핵심 모듈/작업을 한두 단어로 표현한다 (예: `project-setup`, `api-layer`, `auth-flow`).

### D. 파일 생성

사용자가 승인하면 아래 파일들을 생성한다.

#### D-1. `phases/index.json` (전체 현황)

여러 task를 관리하는 top-level 인덱스. 이미 존재하면 `phases` 배열에 새 항목을 추가한다.

```json
{
  "phases": [
    {
      "dir": "0-mvp",
      "status": "pending"
    }
  ]
}
```

- `dir`: task 디렉토리명.
- `status`: `"pending"` | `"completed"` | `"error"` | `"blocked"` | `"needs-review"`. execute.py가 실행 중 자동으로 업데이트한다.
- 타임스탬프(`completed_at`, `failed_at`, `blocked_at`, `review_at`)는 execute.py가 상태 변경 시 자동 기록한다. 생성 시 넣지 않는다.
- `needs-review`: phase 종료 후 2단계 리뷰(§E)가 critical 문제를 발견했거나 수정 후 AC 재검증이 실패하면 설정된다. 사람이 `phases/{task}/review.json`을 보고 해결한 뒤 `pending`/`completed`로 되돌려 재개한다.

#### D-2. `phases/{task-name}/index.json` (task 상세)

```json
{
  "project": "<프로젝트명>",
  "phase": "<task-name>",
  "steps": [
    { "step": 0, "name": "project-setup", "status": "pending" },
    { "step": 1, "name": "core-types", "status": "pending" },
    { "step": 2, "name": "api-layer", "status": "pending" }
  ]
}
```

필드 규칙:

- `project`: 프로젝트명 (CLAUDE.md 참조).
- `phase`: task 이름. 디렉토리명과 일치시킨다.
- `steps[].step`: 0부터 시작하는 순번.
- `steps[].name`: kebab-case slug.
- `steps[].status`: 초기값은 모두 `"pending"`.

상태 전이와 자동 기록 필드:

| 전이 | 기록되는 필드 | 기록 주체 |
|------|-------------|----------|
| → `completed` | `completed_at`, `summary` | Claude 세션 (summary), execute.py (timestamp) |
| → `error` | `failed_at`, `error_message` | Claude 세션 (message), execute.py (timestamp) |
| → `blocked` | `blocked_at`, `blocked_reason` | Claude 세션 (reason), execute.py (timestamp) |

`summary`는 step 완료 시 산출물을 한 줄로 요약한 것으로, execute.py가 다음 step 프롬프트에 컨텍스트로 누적 전달한다. 따라서 다음 step에 유용한 정보(생성된 파일, 핵심 결정 등)를 담아야 한다.

`created_at`은 execute.py가 최초 실행 시 task 레벨에 한 번만 기록한다. step 레벨의 `started_at`도 execute.py가 각 step 시작 시 자동 기록한다. 생성 시 넣지 않는다.

#### D-3. `phases/{task-name}/step{N}.md` (각 step마다 1개)

```markdown
# Step {N}: {이름}

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- {이전 step에서 생성/수정된 파일 경로}

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

{구체적인 구현 지시. 파일 경로, 클래스/함수 시그니처, 로직 설명을 포함.
코드 스니펫은 인터페이스/시그니처 수준만 제시하고, 구현체는 에이전트에게 맡겨라.
단, 설계 의도에서 벗어나면 안 되는 핵심 규칙은 명확히 박아넣어라.}

## Acceptance Criteria

```bash
npm run build   # 컴파일 에러 없음
npm test        # 테스트 통과
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가?
   - ADR 기술 스택을 벗어나지 않았는가?
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가?
3. 결과에 따라 `phases/{task-name}/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"`
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- {이 step에서 하지 말아야 할 것. "X를 하지 마라. 이유: Y" 형식}
- 기존 테스트를 깨뜨리지 마라
```

### E. 실행

```bash
python3 scripts/execute.py {task-name}        # 순차 실행
python3 scripts/execute.py {task-name} --push  # 실행 후 push
```

환경변수:

- `HARNESS_NO_GIT=1` — git repo가 아니거나 부모 repo에 포함된 경우. 브랜치/커밋/리뷰(diff 범위 없음)를 생략하고 step 오케스트레이션·자가교정·index 갱신은 그대로 동작한다.
- `HARNESS_REVIEW_MODEL=<model>` — phase 종료 후 리뷰를 **다른 모델**로 돌려 독립성을 높인다(예: `claude-sonnet-5`). 미설정 시 기본 모델로 그냥 진행한다.

execute.py가 자동으로 처리하는 것:

- `feat-{task-name}` 브랜치 생성/checkout
- 가드레일 주입 — CLAUDE.md + docs/*.md 내용을 매 step 프롬프트에 포함
- 컨텍스트 누적 — 완료된 step의 summary를 다음 step 프롬프트에 전달
- 자가 교정 — 실패 시 최대 3회 재시도하며, 이전 에러 메시지를 프롬프트에 피드백
- 2단계 커밋 — 코드 변경(`feat`)과 메타데이터(`chore`)를 분리 커밋
- 타임스탬프 — started_at, completed_at, failed_at, blocked_at, review_at 자동 기록
- **phase 종료 후 2단계 리뷰** — 모든 step 완료 후 아래 리뷰가 자동으로 돈다.

#### 2단계 리뷰 (리뷰 → 수정)

1. **리뷰** — 독립 리뷰 에이전트가 phase 전체 diff를 검토해 두 산출물을 남긴다: `phases/{task}/review.json`(구조화 — severity: critical/major/minor) + `phases/{task}/review.md`(사람용).
2. **분기** —
   - `critical` 발견 → 수정하지 않고 phase를 **`needs-review`** 로 막고 **종료코드 3**으로 멈춘다(사람 개입).
   - `major`/`minor`만 → 수정 에이전트가 반영하고 AC를 재검증한다. 통과하면 `fix(...)` 커밋 후 completed. 재검증 실패 시에도 `needs-review`.
   - `HARNESS_NO_GIT`이면 diff 범위가 없어 리뷰 전체를 생략한다.

에러 복구:

- **error 발생 시**: `phases/{task-name}/index.json`에서 해당 step의 `status`를 `"pending"`으로 바꾸고 `error_message`를 삭제한 뒤 재실행한다.
- **blocked 발생 시**: `blocked_reason`에 적힌 사유를 해결한 뒤, `status`를 `"pending"`으로 바꾸고 `blocked_reason`을 삭제한 뒤 재실행한다.
- **needs-review 발생 시**(종료코드 3): `phases/{task-name}/review.json`의 지적사항을 해결한 뒤, phase `status`를 `"pending"`/`"completed"`로 되돌려 재개한다.
