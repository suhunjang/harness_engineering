# 하네스 프레임워크 백포트 — 설계 문서

- 날짜: 2026-07-14
- 상태: 승인됨 (사용자 승인 완료)
- 대상 repo: `C:\shjang\project\harness_engineering` (베이스)
- 출처: `C:\shjang\project\Motion` (실전 검증된 fork)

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
  - **advisory `_run_review`** — 모든 step 완료 후 phase 전체 diff를 독립 리뷰해 `phases/{phase}/review.md`로 남김. 비차단. `HARNESS_NO_GIT`이면 diff 범위 없어 생략.
- **`scripts/test_execute.py`** — Motion 버전 그대로. 안전망 단위 테스트. **pytest로 실제 통과 확인** = "돌아간다"의 1차 검증.
- **`.claude/commands/harness.md`** — 신규 동작 문서 동기화: `HARNESS_NO_GIT` 실행 옵션, `review.md` 산출물, stdin 전달 관련 주의 등.

### 안 가져온다 (Motion 전용, 베이스에 부적합)

- **`loop.py` / `issues_to_phase.py`** — Motion 이슈 채널(`docs/issues/*`, `compare-screenshot.js`, `report-api-error.js`, `issues_to_phase.config.json`)에 강결합. 베이스엔 그 채널이 없어 껍데기만 와도 무의미. **제외.**
- **`settings.json` 훅 (Motion판)** — 베이스에 이미 더 자기완결적인 버전이 있다(외부 스크립트 의존 없는 lint/build/test Stop 훅 + 위험명령 PreToolUse 가드). Motion판은 `check-after-edit.js` / `stop-checks.sh` 외부 스크립트에 의존. **베이스 것 유지, 교체 안 함.**

## 검증 (성공 기준 = 실행 가능한 커맨드)

1. `python -m pytest scripts/test_execute.py -v` → **전부 통과**. (executor 내부 로직 무결성 증명. 환경에 Python 3.13 + pytest 9.1 확인됨.)
2. **스모크(subprocess mock)** — 실제 `claude -p` 호출은 토큰/시간 비용이 크므로, `subprocess.run`을 mock한 상태에서 `execute.py`가 UTF-8/stdin 경로를 크래시 없이 통과하는지 확인. 진짜 claude 호출 실행은 사용자가 원할 때 별도로.

## 미적용 / 향후

- 실제 `claude -p` 무인 실행으로 end-to-end 확인은 사용자 판단에 맡긴다(비용).
- 신규 기능(resume, 병렬 등)은 이번 범위 밖. "실제로 돌게 만드는 것"이 우선.
