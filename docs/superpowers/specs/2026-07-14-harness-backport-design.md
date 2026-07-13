# 하네스 프레임워크 백포트 + 확장 — 설계 문서

- 날짜: 2026-07-14
- 상태: 승인됨 (사용자 승인 완료) / 확장 범위 추가 승인됨
- 대상 repo: `C:\shjang\project\harness_engineering` (베이스)
- 출처: `C:\shjang\project\Motion` (실전 검증된 fork)

이 문서는 두 부분으로 나뉜다:
- **파트 1 (백포트)** — Motion에서 실전 검증된 실행 가능 수정을 가져와 베이스가 실제로 돌게 만든다.
- **파트 2 (확장)** — 그 위에 (a) phase 종료 후 2단계 리뷰(리뷰→수정), (b) 이중 실행 모드(하네스/SDD) + 자동 모드 추천 라우터를 추가한다.

## 배경 / 문제

베이스 `execute.py`는 Windows에서 **첫 step도 끝내지 못하고 크래시**한다. 그래서 "제대로 테스트 못 해봤다"는 상태였다. Motion에서 같은 프레임워크를 3개 앱에 실제로 돌리며 원인을 진단하고 이미 고쳐놓았다. Motion `execute.py`의 docstring이 그 증거다.

### 진단 (베이스가 죽는 3가지 이유)

1. **cp949 UnicodeEncodeError** — 진행 표시 유니코드 기호(`◐◓◑◒ ↻ ✓ ✗ ⏸ ⚠`)를 Windows 콘솔 기본 코덱(cp949)이 인코딩하지 못해 크래시.
2. **[WinError 206] 커맨드라인 길이 초과** — 프롬프트(가드레일 = CLAUDE.md + docs/*.md 자동 주입 + step 본문)를 `argv`로 넘겨서 Windows CreateProcess 커맨드라인 한계(32767자)를 초과 → 크래시. 컨텍스트가 큰 repo에서 확정적으로 발생.
3. **encoding 누락** — `read_text`/`open`/`subprocess.run`에 `encoding="utf-8"`이 없어 한글 docs/출력에서 mojibake·디코드 에러.

즉 "기능 부족"이 아니라 **실행 자체가 불가능한 상태**였다. 해법은 Motion에서 이미 검증된 수정을 백포트하는 것.

## 범위

### 가져온다 (실행을 실제로 가능하게 하는 핵심)

- **`scripts/execute.py`** — Motion 버전으로 교체. 적용 패치:
  - stdout/stderr `reconfigure(encoding="utf-8")` 강제 (cp949 회피).
  - 모든 `read_text` / `open` / `subprocess.run`에 `encoding="utf-8"`.
  - 프롬프트를 `argv`가 아니라 **stdin(`input=prompt`)** 으로 전달 → [WinError 206] 회피.
  - **`HARNESS_NO_GIT`** 환경변수 가드 — git 아닌/공유 repo에서도 step 오케스트레이션 동작 (checkout/commit/review 생략, 나머지 유지).
  - **`_run_review`** — 모든 step 완료 후 phase 전체 diff를 독립 리뷰. (파트 2에서 advisory 1단 → **2단계 리뷰→수정 + needs-review 게이트**로 확장한다. 아래 파트 2 참조.)
- **`scripts/test_execute.py`** — Motion 버전 그대로. 안전망 단위 테스트. **pytest로 실제 통과 확인** = "돌아간다"의 1차 검증.
- **`.claude/commands/harness.md`** — 신규 동작 문서 동기화: `HARNESS_NO_GIT` 실행 옵션, `review.md` 산출물, stdin 전달 관련 주의 등.

### 안 가져온다 (Motion 전용, 베이스에 부적합)

- **`loop.py` / `issues_to_phase.py`** — Motion 이슈 채널(`docs/issues/*`, `compare-screenshot.js`, `report-api-error.js`, `issues_to_phase.config.json`)에 강결합. 베이스엔 그 채널이 없어 껍데기만 와도 무의미. **제외.**
- **`settings.json` 훅 (Motion판)** — 베이스에 이미 더 자기완결적인 버전이 있다(외부 스크립트 의존 없는 lint/build/test Stop 훅 + 위험명령 PreToolUse 가드). Motion판은 `check-after-edit.js` / `stop-checks.sh` 외부 스크립트에 의존. **베이스 것 유지, 교체 안 함.**

---

# 파트 2 — 확장

## 2A. 2단계 리뷰 (리뷰 → 수정, needs-review 게이트)

하네스 모드에서 모든 step 완료 후 `_run_review`를 다음과 같이 강화한다. `HARNESS_NO_GIT`이면 diff 범위가 없어 전체 생략(기존과 동일).

### 흐름

1. **1단 — 리뷰 (독립 에이전트)**
   - phase diff(`{base}...HEAD`, base=main 없으면 HEAD~1)를 `.claude/commands/review.md`(없으면 내장) 체크리스트로 검토.
   - 결과를 **구조화 JSON**으로 `phases/{phase}/review.json`에 저장. 스키마:
     ```json
     {
       "findings": [
         {"severity": "critical|major|minor", "file": "...", "summary": "...", "fix": "..."}
       ],
       "verdict": "clean|has_findings"
     }
     ```
   - 사람이 읽을 `phases/{phase}/review.md`도 함께 남긴다(기존 산출물 유지).
2. **2단 — 수정 (수정 에이전트)**
   - `findings`가 비어 있으면 건너뛴다.
   - `critical`이 하나라도 있으면 → **수정하지 않고** phase를 `needs-review`로 표시(아래 게이트). 사람 개입 요구.
   - `critical`이 없고 `major`/`minor`만 있으면 → 수정 에이전트가 지적사항을 반영하고 **AC를 재검증**. 통과하면 그 수정을 커밋(`fix({phase}): apply review findings`). 재검증 실패 시에도 phase는 `needs-review`.

### needs-review 게이트

- phase index(`phases/index.json`)와 task index(`phases/{phase}/index.json`)에 신규 상태 **`needs-review`** 를 추가한다.
- 조건: 리뷰가 `critical`을 발견했거나, 수정 후 AC 재검증이 실패한 경우.
- 동작: `_finalize`에서 `completed` 대신 `needs-review`로 마킹, 타임스탬프 `review_at` 기록, `phases/{phase}/review.json` 경로 안내 후 종료코드 3으로 종료.
- 복구: 사람이 `review.json`을 보고 고친 뒤 상태를 `pending`/`completed`로 되돌려 재개.

### 리뷰어 모델 선택

- 리뷰 에이전트는 **가능하면 구현 에이전트와 다른 모델**을 쓴다(독립성↑). 환경변수 `HARNESS_REVIEW_MODEL`이 지정돼 있으면 `claude -p --model $HARNESS_REVIEW_MODEL`로 호출.
- 지정이 없으면(다른 모델 없음) 기본 모델로 그냥 진행 — 분기 없이 동작.
- 수정 에이전트는 구현과 동일 모델(기본)로 진행.

## 2B. 이중 실행 모드 + 모드 추천 라우터

베이스가 **두 실행 모드**를 지원하고, `harness.md`(라우터)가 작업 성격을 보고 자동 추천한다.

### 두 모드

| | 하네스 모드 (기존) | SDD 모드 (신규) |
|---|---|---|
| 실행 | `execute.py` 헤드리스 `claude -p` 순차 | 현재 세션에서 서브에이전트(Task/Agent) dispatch |
| 리뷰 | phase 종료 후 2단계 리뷰(위 2A) | **task마다** 2단계 리뷰 (구현≠리뷰 에이전트) |
| 계획 | `phases/{task}/step{N}.md` + index.json | `docs/superpowers/plans/*.md` 체크박스 |
| 컨텍스트 | summary 누적 | 신선한 서브에이전트 per task |
| 진행 제어 | 무인 루프 | 사람이 task 사이 review gate |
| 적합 | 무인·배치, 잘게 쪼갠 반복 작업 | 대화형·탐색적, task별 리뷰 중요 |

### 라우터 (harness.md 자동 추천)

`harness.md`를 라우터로 개편한다. 작업을 받으면 성격을 보고 모드를 **이유와 함께 추천**하고 사용자가 확정:

- **하네스 추천 신호:** 무인/배치 실행 원함, 여러 유사 task 반복, 명세가 이미 잘게 쪼개짐, 사람이 매 단계 볼 필요 없음.
- **SDD 추천 신호:** 대화형·탐색적, 설계가 아직 유동적, task마다 리뷰·검증이 중요, 사람이 review gate에 개입하고 싶음.
- 라우터는 추천만 하고 **최종 선택은 사용자**. SDD 선택 시 Superpowers의 brainstorming→writing-plans→subagent-driven-development 체인으로 넘긴다. 하네스 선택 시 기존 §C·D(step 설계) 흐름으로.

### 범위 경계 (SDD 모드)

- SDD 모드는 **새 코드/스크립트를 만들지 않는다.** 이미 존재하는 Superpowers 스킬 체인(brainstorming, writing-plans, subagent-driven-development)으로 라우팅할 뿐이다. 이번 작업의 신규 산출물은 **라우터 문서(harness.md)** 와 그 안내뿐. (YAGNI)

---

## 검증 (성공 기준 = 실행 가능한 커맨드)

1. `python -m pytest scripts/test_execute.py -v` → **전부 통과**. (executor 내부 로직 무결성 증명. 환경에 Python 3.13 + pytest 9.1 확인됨.)
2. **스모크(subprocess mock)** — 실제 `claude -p` 호출은 토큰/시간 비용이 크므로, `subprocess.run`을 mock한 상태에서 `execute.py`가 UTF-8/stdin 경로를 크래시 없이 통과하는지 확인. 진짜 claude 호출 실행은 사용자가 원할 때 별도로.
3. **파트 2A 리뷰 로직** — 신규 테스트로 검증(모두 `subprocess.run` mock):
   - `review.json`의 `verdict=has_findings` + `critical` 있음 → phase 상태 `needs-review`, 종료코드 3.
   - `critical` 없고 `major`만 → 수정 에이전트 호출됨 + AC 재검증 통과 시 `completed`.
   - `HARNESS_REVIEW_MODEL` 설정 시 리뷰 호출 argv에 `--model <값>` 포함, 미설정 시 미포함.
   - `HARNESS_NO_GIT` → 리뷰 전체 생략(기존 테스트 유지).
4. **파트 2B 라우터** — 코드가 아니라 문서(`harness.md`)이므로, 라우터 문안에 두 모드·추천 신호·최종 선택권이 모두 서술돼 있는지 육안 확인.

## 미적용 / 향후

- 실제 `claude -p` 무인 실행으로 end-to-end 확인은 사용자 판단에 맡긴다(비용).
- SDD 모드는 신규 코드 없이 기존 Superpowers 스킬 체인으로 라우팅만 한다(YAGNI).
- resume, 병렬 실행 등 나머지 신규 기능은 이번 범위 밖.
