# 하네스 백포트 + 확장 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 베이스 하네스 프레임워크가 Windows에서 실제로 돌게 백포트하고, 그 위에 phase 종료 후 2단계 리뷰(리뷰→수정, needs-review 게이트)와 이중 실행 모드(하네스/SDD) 라우터를 추가한다.

**Architecture:** Motion에서 실전 검증된 `execute.py`/`test_execute.py`를 먼저 그대로 백포트해 "돌아가는 기준선"을 확보한다(pytest로 증명). 그 다음 `execute.py`의 `_run_review`를 2단계(구조화 `review.json` 기반 severity 분기 + `needs-review` 게이트 + 리뷰어 모델 선택)로 확장하고, 각 확장을 TDD로 검증한다. 마지막으로 `harness.md`를 모드 추천 라우터로 개편한다(문서 작업, 신규 코드 없음).

**Tech Stack:** Python 3.13 (표준 라이브러리만: argparse/json/subprocess/pathlib/unittest.mock), pytest 9.1. 대상 OS는 Windows(win32). `claude` CLI 호출.

## Global Constraints

- 대상 repo 루트: `C:\shjang\project\harness_engineering`.
- 세 백포트 수정(UTF-8 reconfigure / 전지점 `encoding="utf-8"` / stdin 프롬프트)은 **OS 분기 없이 무조건 적용**한다(환경이 Windows 확정).
- 실제 `claude -p` 호출은 이번 구현·검증에서 하지 않는다. 모든 테스트는 `subprocess.run`을 mock한다.
- 신규 코드는 `scripts/execute.py`, `scripts/test_execute.py`에만 추가한다. SDD 모드는 신규 코드 없이 기존 Superpowers 스킬 체인으로 라우팅만 한다(YAGNI).
- 리뷰 결과는 프로그램 판단용 `phases/{phase}/review.json` + 사람용 `phases/{phase}/review.md` 둘 다 남긴다.
- severity 분기: `critical` 존재 → `needs-review`(수정 안 함). `major`/`minor`만 → 수정 에이전트가 반영 + AC 재검증. 재검증 실패 시에도 `needs-review`.
- 신규 phase 상태 `needs-review`, 신규 종료코드 3.
- 리뷰어 모델: 환경변수 `HARNESS_REVIEW_MODEL` 있으면 `claude -p --model <값>`, 없으면 기본 모델(분기 없이 동작).
- `HARNESS_NO_GIT=1`이면 리뷰 단계 전체 생략(diff 범위 없음).
- 커밋 메시지는 conventional commits 형식.

---

### Task 1: execute.py 백포트 (Motion 검증본으로 교체)

베이스 `scripts/execute.py`는 Windows에서 cp949/WinError 206으로 크래시한다. Motion의 검증된 `execute.py`(UTF-8 강제 + 전지점 encoding + stdin 프롬프트 + HARNESS_NO_GIT + advisory `_run_review`)로 교체한다. **이 시점의 `_run_review`는 Motion의 advisory 1단 버전 그대로** — 2단계 확장은 Task 4~6에서 한다.

**Files:**
- Modify(전체 교체): `scripts/execute.py`
- Reference(복사 원본): `C:\shjang\project\Motion\motion-w-front-next\scripts\execute.py`

**Interfaces:**
- Produces: `StepExecutor` 클래스와 다음 메서드/속성 — `MAX_RETRIES=3`, `TZ`(KST), `_no_git`(bool), `_stamp()→str`, `_read_json(Path)→dict`, `_write_json(Path,dict)`, `_run_git(*args)`, `_checkout_branch()`, `_commit_step(int,str)`, `_update_top_index(str)`, `_load_guardrails()→str`, `_build_step_context(dict)→str`, `_build_preamble(guardrails,step_context,prev_error=None)→str`, `_invoke_claude(step:dict,preamble:str)→dict`(프롬프트를 `input=`으로 전달), `_check_blockers()`, `_ensure_created_at()`, `_execute_single_step(step,guardrails)→bool`, `_execute_all_steps(guardrails)`, `_run_review()`, `_finalize()`, `run()`. 모듈 상수 `ROOT`, `NO_GIT`, 함수 `progress_indicator(label)`, `main()`.

- [ ] **Step 1: Motion 검증본을 베이스로 복사**

Motion `motion-w-front-next/scripts/execute.py`의 내용 전체를 `scripts/execute.py`에 그대로 덮어쓴다. (내용은 이미 세션에서 확인됨 — 521줄. UTF-8 reconfigure 블록, `NO_GIT` 상수, `encoding="utf-8"` 전지점, `_invoke_claude`의 `input=prompt` stdin 전달, `_checkout_branch`/`_commit_step`/`_run_review`/`_finalize`의 `_no_git` 가드, `_run_review`의 advisory 동작을 모두 포함해야 한다.)

- [ ] **Step 2: 테스트 파일도 함께 백포트 (Task 2에서 실행)**

이 Task는 코드 복사만. 검증은 Task 2에서 `test_execute.py`를 백포트해 pytest로 한다. 지금은 import만 깨지지 않는지 확인:

Run: `python -c "import sys; sys.path.insert(0,'scripts'); import execute; print('import ok', execute.StepExecutor.MAX_RETRIES)"`
Expected: `import ok 3`

- [ ] **Step 3: Commit**

```bash
git add scripts/execute.py
git commit -m "fix(harness): backport Motion execute.py — UTF-8/stdin/HARNESS_NO_GIT/review"
```

---

### Task 2: test_execute.py 백포트 + 통과 증명

Motion의 안전망 테스트를 백포트하고 실제로 통과시켜 "돌아간다"를 증명한다. 이 테스트가 Task 1의 백포트가 온전한지, 그리고 이후 확장의 회귀 방지선이 된다.

**Files:**
- Create: `scripts/test_execute.py`
- Reference(복사 원본): `C:\shjang\project\Motion\motion-admin-api\scripts\test_execute.py`

**Interfaces:**
- Consumes: Task 1의 `execute` 모듈 전체 인터페이스.
- Produces: pytest fixture `tmp_project`, `phase_dir`, `top_index`, `executor` (이후 Task 4~6의 신규 테스트가 재사용).

- [ ] **Step 1: Motion 테스트를 그대로 복사**

Motion `motion-admin-api/scripts/test_execute.py`의 내용 전체를 `scripts/test_execute.py`로 복사한다. (621줄. `TestStamp`/`TestJsonHelpers`/`TestLoadGuardrails`/`TestBuildStepContext`/`TestBuildPreamble`/`TestUpdateTopIndex`/`TestCheckoutBranch`/`TestNoGitGuard`/`TestCommitStep`/`TestInvokeClaude`(stdin `input=` 단언 포함)/`TestProgressIndicator`/`TestMainCli`/`TestCheckBlockers` 포함.)

- [ ] **Step 2: 테스트 실행 — 전부 통과 확인**

Run: `python -m pytest scripts/test_execute.py -v`
Expected: PASS (모든 테스트 통과, 실패 0). 특히 `TestInvokeClaude::test_invokes_claude_with_correct_args`(stdin 전달)와 `TestNoGitGuard::*`가 통과해야 백포트가 온전한 것.

- [ ] **Step 3: Commit**

```bash
git add scripts/test_execute.py
git commit -m "test(harness): backport execute.py safety-net tests"
```

---

### Task 3: needs-review 상태 + 종료코드 상수 도입

2단계 리뷰가 게이트로 쓸 신규 phase 상태 `needs-review`와 종료코드 3을 executor에 도입한다. 아직 리뷰 로직은 바꾸지 않고, 상태 전이 헬퍼만 추가한다(다음 Task들이 소비).

**Files:**
- Modify: `scripts/execute.py`
- Test: `scripts/test_execute.py`

**Interfaces:**
- Consumes: `_update_top_index(status)`(Task 1), `_stamp()`.
- Produces: 신규 메서드 `_mark_needs_review(reason:str)` — task index의 phase 레벨과 top index를 `needs-review`로 표시하고 `review_at` 타임스탬프를 기록한 뒤 `sys.exit(3)`. `_update_top_index`의 `ts_key` 매핑에 `"needs-review": "review_at"` 추가.

- [ ] **Step 1: 실패 테스트 작성**

`scripts/test_execute.py`에 아래 클래스를 추가한다:

```python
class TestNeedsReview:
    def test_update_top_index_needs_review(self, executor, top_index):
        executor._top_index_file = top_index
        executor._update_top_index("needs-review")
        data = json.loads(top_index.read_text(encoding="utf-8"))
        mvp = next(p for p in data["phases"] if p["dir"] == "0-mvp")
        assert mvp["status"] == "needs-review"
        assert "review_at" in mvp

    def test_mark_needs_review_exits_3(self, executor, top_index):
        executor._top_index_file = top_index
        with pytest.raises(SystemExit) as exc:
            executor._mark_needs_review("critical finding")
        assert exc.value.code == 3

    def test_mark_needs_review_sets_task_status(self, executor, top_index):
        executor._top_index_file = top_index
        with pytest.raises(SystemExit):
            executor._mark_needs_review("critical finding")
        idx = json.loads(executor._index_file.read_text(encoding="utf-8"))
        assert idx.get("status") == "needs-review"
        assert idx.get("review_reason") == "critical finding"
```

- [ ] **Step 2: 실패 확인**

Run: `python -m pytest scripts/test_execute.py::TestNeedsReview -v`
Expected: FAIL (`_mark_needs_review` 없음 → AttributeError; `_update_top_index("needs-review")`는 review_at 미기록).

- [ ] **Step 3: 최소 구현**

`_update_top_index`의 ts_key 매핑을 수정한다:

```python
ts_key = {"completed": "completed_at", "error": "failed_at",
          "blocked": "blocked_at", "needs-review": "review_at"}.get(status)
```

그리고 `_finalize` 위에 메서드를 추가한다:

```python
    def _mark_needs_review(self, reason: str):
        """리뷰가 critical을 발견했거나 수정 재검증이 실패한 경우.
        phase를 needs-review로 막고 사람 개입을 요구한 뒤 종료코드 3."""
        ts = self._stamp()
        index = self._read_json(self._index_file)
        index["status"] = "needs-review"
        index["review_reason"] = reason
        index["review_at"] = ts
        self._write_json(self._index_file, index)
        self._update_top_index("needs-review")
        print(f"\n  ⚠ Phase '{self._phase_name}' needs review — {reason}")
        print(f"    See phases/{self._phase_dir_name}/review.json")
        print(f"    Resolve, then reset status to 'pending'/'completed' to resume.")
        sys.exit(3)
```

- [ ] **Step 4: 통과 확인**

Run: `python -m pytest scripts/test_execute.py::TestNeedsReview -v`
Expected: PASS.

- [ ] **Step 5: 전체 회귀 확인 + Commit**

```bash
python -m pytest scripts/test_execute.py -v
git add scripts/execute.py scripts/test_execute.py
git commit -m "feat(harness): add needs-review status and exit code 3"
```

---

### Task 4: 리뷰 1단 — 구조화 review.json 생성 + 모델 선택

`_run_review`를 확장해 리뷰 에이전트가 `review.json`(구조화)을 생성하도록 프롬프트를 바꾸고, `HARNESS_REVIEW_MODEL` 환경변수가 있으면 `--model`을 붙인다. 이 Task는 **1단(리뷰 생성)만** 다룬다. severity 분기·수정은 Task 5.

**Files:**
- Modify: `scripts/execute.py` (`_run_review` + 신규 헬퍼 `_review_claude_argv`)
- Test: `scripts/test_execute.py`

**Interfaces:**
- Consumes: `_run_git`, `_load_guardrails`, `progress_indicator`, `_no_git`.
- Produces: 신규 메서드 `_review_claude_argv() → list[str]` — `["claude","-p","--dangerously-skip-permissions","--output-format","json"]` 뒤에 `HARNESS_REVIEW_MODEL`이 설정돼 있으면 `["--model", <값>]`을 붙여 반환. `_run_review`는 리뷰 프롬프트에서 `phases/{phase}/review.json`(스키마: `{"findings":[{"severity","file","summary","fix"}],"verdict":"clean|has_findings"}`) + `review.md` 두 산출물을 요구.

- [ ] **Step 1: 실패 테스트 작성**

`scripts/test_execute.py`에 추가:

```python
class TestReviewArgv:
    def test_argv_no_model_by_default(self, executor, monkeypatch):
        monkeypatch.delenv("HARNESS_REVIEW_MODEL", raising=False)
        argv = executor._review_claude_argv()
        assert argv[0] == "claude"
        assert "--model" not in argv

    def test_argv_includes_model_when_set(self, executor, monkeypatch):
        monkeypatch.setenv("HARNESS_REVIEW_MODEL", "claude-sonnet-5")
        argv = executor._review_claude_argv()
        assert "--model" in argv
        assert argv[argv.index("--model") + 1] == "claude-sonnet-5"

    def test_review_prompt_requests_json(self, executor, monkeypatch):
        executor._no_git = False
        monkeypatch.delenv("HARNESS_REVIEW_MODEL", raising=False)
        captured = {}
        def fake_run(cmd, **kw):
            captured["cmd"] = cmd
            captured["input"] = kw.get("input", "")
            return MagicMock(returncode=0, stdout="{}", stderr="")
        # main 브랜치 존재 가정 + review.json 이 생성된 척
        def fake_git(*args):
            return MagicMock(returncode=0, stdout="", stderr="")
        executor._run_git = fake_git
        (executor._phase_dir / "review.json").write_text(
            '{"findings": [], "verdict": "clean"}', encoding="utf-8")
        with patch("subprocess.run", side_effect=fake_run):
            executor._run_review()
        assert "review.json" in captured["input"]
        assert "severity" in captured["input"]
```

- [ ] **Step 2: 실패 확인**

Run: `python -m pytest scripts/test_execute.py::TestReviewArgv -v`
Expected: FAIL (`_review_claude_argv` 없음; 기존 `_run_review` 프롬프트에 review.json/severity 문구 없음).

- [ ] **Step 3: 구현**

`_run_review` 위에 헬퍼를 추가한다:

```python
    def _review_claude_argv(self) -> list:
        argv = ["claude", "-p", "--dangerously-skip-permissions", "--output-format", "json"]
        model = os.environ.get("HARNESS_REVIEW_MODEL", "").strip()
        if model:
            argv += ["--model", model]
        return argv
```

`_run_review`의 프롬프트 생성부를 아래로 교체한다(리뷰 산출물 요구를 review.json + review.md 로, 호출 argv를 `_review_claude_argv()`로):

```python
        out_json = f"phases/{self._phase_dir_name}/review.json"
        out_md = f"phases/{self._phase_dir_name}/review.md"
        prompt = (
            f"당신은 {self._project} 프로젝트의 코드 리뷰어입니다.\n"
            f"이 phase('{self._phase_name}')가 base 브랜치 대비 만든 변경 전체를 리뷰하세요.\n"
            f"변경 diff는 `git diff {diff_range}`로 확인할 수 있습니다.\n\n"
            f"{checklist}\n\n---\n\n"
            f"리뷰 결과를 두 파일로 저장하라:\n"
            f"1. `{out_json}` — 아래 JSON 스키마 그대로. severity 는 critical/major/minor 중 하나.\n"
            f'   {{"findings": [{{"severity": "...", "file": "...", "summary": "...", "fix": "..."}}], '
            f'"verdict": "clean|has_findings"}}\n'
            f"   문제가 없으면 findings=[] , verdict=\"clean\".\n"
            f"2. `{out_md}` — 사람이 읽을 마크다운 표.\n"
            f"(이 두 파일 작성 외에 코드를 수정하지 마라 — 수정은 별도 단계가 담당한다.)"
        )

        with progress_indicator(f"Review: {self._phase_name} ({diff_range})") as pi:
            result = subprocess.run(
                self._review_claude_argv(),
                input=prompt,
                cwd=self._root, capture_output=True, text=True,
                encoding="utf-8", timeout=900,
            )
            elapsed = int(pi.elapsed)

        review_json = self._phase_dir / "review.json"
        if result.returncode == 0 and review_json.exists():
            print(f"  ✓ Review 완료 → {out_json} [{elapsed}s]")
        else:
            print(f"  ⚠ Review 단계 실패/생략 (code {result.returncode}) [{elapsed}s] — phase 완료는 유지")
            if result.stderr:
                print(f"    stderr: {result.stderr[:300]}")
            return
```

기존 `_run_review`의 마크다운 전용 프롬프트/호출 블록(리뷰 결과를 review.md 만 요구하던 부분)은 위 블록으로 완전히 대체한다. `_no_git` early-return과 `diff_range`/`checklist` 계산부는 그대로 둔다.

- [ ] **Step 4: 통과 확인**

Run: `python -m pytest scripts/test_execute.py::TestReviewArgv -v`
Expected: PASS.

- [ ] **Step 5: 회귀 확인 + Commit**

```bash
python -m pytest scripts/test_execute.py -v
git add scripts/execute.py scripts/test_execute.py
git commit -m "feat(harness): review stage emits structured review.json + model select"
```

---

### Task 5: 리뷰 2단 — severity 분기 + 수정 에이전트 + 게이트

`_run_review`가 `review.json`을 읽어 severity로 분기한다: `critical` 있으면 `_mark_needs_review`로 막고, `major`/`minor`만 있으면 수정 에이전트를 호출해 반영 후 AC 재검증, 재검증 실패 시 역시 `needs-review`.

**Files:**
- Modify: `scripts/execute.py` (`_run_review` 뒤에 분기 로직 + 신규 `_apply_review_fixes`)
- Test: `scripts/test_execute.py`

**Interfaces:**
- Consumes: `_read_json`, `_mark_needs_review`(Task 3), `_review_claude_argv`(Task 4), `_invoke_*` 패턴, `_commit_step` 스타일.
- Produces: 신규 메서드 `_read_review_findings() → dict`(review.json 파싱; 없거나 깨지면 `{"findings": [], "verdict": "clean"}`), `_apply_review_fixes(findings:list) → bool`(수정 에이전트 호출; AC 재검증 성공 True). `_run_review`는 리뷰 생성 뒤 이 분기를 수행.

- [ ] **Step 1: 실패 테스트 작성**

```python
class TestReviewGate:
    def _seed_review(self, executor, obj):
        (executor._phase_dir / "review.json").write_text(
            json.dumps(obj, ensure_ascii=False), encoding="utf-8")

    def test_critical_marks_needs_review(self, executor, top_index, monkeypatch):
        executor._no_git = False
        executor._top_index_file = top_index
        executor._run_git = lambda *a: MagicMock(returncode=0, stdout="", stderr="")
        monkeypatch.delenv("HARNESS_REVIEW_MODEL", raising=False)
        # 리뷰 생성 단계(subprocess)는 review.json 을 남긴 것으로 가정
        self._seed_review(executor, {"findings": [
            {"severity": "critical", "file": "a.py", "summary": "x", "fix": "y"}], "verdict": "has_findings"})
        with patch("subprocess.run", return_value=MagicMock(returncode=0, stdout="{}", stderr="")):
            with pytest.raises(SystemExit) as exc:
                executor._run_review()
        assert exc.value.code == 3

    def test_minor_only_calls_fixer(self, executor, monkeypatch):
        executor._no_git = False
        executor._run_git = lambda *a: MagicMock(returncode=0, stdout="", stderr="")
        monkeypatch.delenv("HARNESS_REVIEW_MODEL", raising=False)
        self._seed_review(executor, {"findings": [
            {"severity": "minor", "file": "a.py", "summary": "x", "fix": "y"}], "verdict": "has_findings"})
        called = {"fix": False}
        def fake_fix(findings):
            called["fix"] = True
            return True
        executor._apply_review_fixes = fake_fix
        with patch("subprocess.run", return_value=MagicMock(returncode=0, stdout="{}", stderr="")):
            executor._run_review()
        assert called["fix"] is True

    def test_clean_skips_fixer(self, executor, monkeypatch):
        executor._no_git = False
        executor._run_git = lambda *a: MagicMock(returncode=0, stdout="", stderr="")
        monkeypatch.delenv("HARNESS_REVIEW_MODEL", raising=False)
        self._seed_review(executor, {"findings": [], "verdict": "clean"})
        called = {"fix": False}
        executor._apply_review_fixes = lambda f: called.__setitem__("fix", True) or True
        with patch("subprocess.run", return_value=MagicMock(returncode=0, stdout="{}", stderr="")):
            executor._run_review()
        assert called["fix"] is False

    def test_fixer_revalidation_fail_marks_needs_review(self, executor, top_index, monkeypatch):
        executor._no_git = False
        executor._top_index_file = top_index
        executor._run_git = lambda *a: MagicMock(returncode=0, stdout="", stderr="")
        monkeypatch.delenv("HARNESS_REVIEW_MODEL", raising=False)
        self._seed_review(executor, {"findings": [
            {"severity": "major", "file": "a.py", "summary": "x", "fix": "y"}], "verdict": "has_findings"})
        executor._apply_review_fixes = lambda f: False  # 재검증 실패
        with patch("subprocess.run", return_value=MagicMock(returncode=0, stdout="{}", stderr="")):
            with pytest.raises(SystemExit) as exc:
                executor._run_review()
        assert exc.value.code == 3
```

- [ ] **Step 2: 실패 확인**

Run: `python -m pytest scripts/test_execute.py::TestReviewGate -v`
Expected: FAIL (`_read_review_findings`/`_apply_review_fixes` 없음, `_run_review`에 분기 없음).

- [ ] **Step 3: 구현**

`_run_review`의 성공 출력(`print(f"  ✓ Review 완료 ...")`) 직후에 분기 로직을 추가하고, 두 헬퍼를 정의한다:

```python
        # --- 2단: severity 분기 ---
        review = self._read_review_findings()
        findings = review.get("findings", [])
        if not findings:
            return
        severities = {f.get("severity") for f in findings}
        if "critical" in severities:
            self._mark_needs_review(
                f"리뷰가 critical {sum(1 for f in findings if f.get('severity')=='critical')}건 발견")
        # major/minor 만 → 수정 에이전트
        ok = self._apply_review_fixes(findings)
        if not ok:
            self._mark_needs_review("리뷰 수정 후 AC 재검증 실패")
        print(f"  ✓ Review 지적사항 {len(findings)}건 반영 완료")
```

`_run_review` 아래에 헬퍼를 추가한다:

```python
    def _read_review_findings(self) -> dict:
        p = self._phase_dir / "review.json"
        if not p.exists():
            return {"findings": [], "verdict": "clean"}
        try:
            return self._read_json(p)
        except (ValueError, OSError):
            return {"findings": [], "verdict": "clean"}

    def _apply_review_fixes(self, findings: list) -> bool:
        """수정 에이전트가 지적을 반영하고 AC 를 재검증한다. 통과 시 True.
        수정 에이전트는 구현과 동일 모델(기본). review.json 을 근거로 준다."""
        summary = "\n".join(
            f"- [{f.get('severity')}] {f.get('file')}: {f.get('summary')} → {f.get('fix')}"
            for f in findings
        )
        prompt = (
            f"당신은 {self._project} 프로젝트의 개발자입니다.\n"
            f"직전 리뷰가 아래 지적사항을 남겼습니다. 이를 반영해 코드를 수정하고, "
            f"이 phase 의 AC(각 step.md 의 Acceptance Criteria)를 다시 실행해 통과시키세요.\n\n"
            f"{summary}\n\n---\n\n"
            f"수정 후 AC 가 통과하면 변경을 커밋하라: fix({self._phase_name}): apply review findings\n"
            f"AC 를 통과시킬 수 없으면 그대로 두고 작업을 마쳐라(별도 단계가 needs-review 로 처리한다)."
        )
        with progress_indicator(f"Fix: {self._phase_name} ({len(findings)} findings)") as pi:
            result = subprocess.run(
                ["claude", "-p", "--dangerously-skip-permissions", "--output-format", "json"],
                input=prompt, cwd=self._root, capture_output=True, text=True,
                encoding="utf-8", timeout=1800,
            )
            _ = int(pi.elapsed)
        return result.returncode == 0
```

> 주의: `_apply_review_fixes`의 "AC 재검증 성공" 판정은 수정 에이전트 서브프로세스의 exitCode 로 근사한다. 에이전트가 AC 실패를 자체 인지하고 비정상 종료하지 않을 수 있으나, 이번 범위에서는 exitCode 근사로 충분하다(무인 게이트의 1차 방어선; critical 은 이미 사람에게 넘어간다). 더 엄밀한 AC 재실행 파싱은 향후 과제.

- [ ] **Step 4: 통과 확인**

Run: `python -m pytest scripts/test_execute.py::TestReviewGate -v`
Expected: PASS.

- [ ] **Step 5: 회귀 확인 + Commit**

```bash
python -m pytest scripts/test_execute.py -v
git add scripts/execute.py scripts/test_execute.py
git commit -m "feat(harness): two-stage review — severity gate + fixer agent"
```

---

### Task 6: harness.md 라우터 개편 (이중 모드 추천) + 문서 동기화

`harness.md`를 모드 추천 라우터로 개편하고, 신규 동작(HARNESS_NO_GIT, HARNESS_REVIEW_MODEL, 2단계 리뷰, needs-review 상태·종료코드 3)을 문서에 동기화한다. 코드 없음 — 문서만.

**Files:**
- Modify: `.claude/commands/harness.md`

**Interfaces:** 없음(문서).

- [ ] **Step 1: 라우터 섹션 추가**

`harness.md` 최상단(워크플로우 앞)에 모드 선택 섹션을 추가한다. 반드시 포함할 내용:
- 두 모드 표(하네스 vs SDD): 실행 방식/리뷰/계획/컨텍스트/진행제어/적합.
- **자동 추천 규칙**: 하네스 추천 신호(무인·배치, 유사 task 반복, 명세가 이미 잘게 쪼개짐) / SDD 추천 신호(대화형·탐색적, 설계 유동적, task별 리뷰 중요, review gate 개입).
- 라우터는 **이유와 함께 추천하되 최종 선택은 사용자**임을 명시.
- SDD 선택 시 → Superpowers `brainstorming → writing-plans → subagent-driven-development` 체인으로 넘긴다고 안내. 하네스 선택 시 → 아래 기존 §A~E 흐름.

- [ ] **Step 2: 실행/상태 문서 동기화**

기존 §D(상태 값)와 §E(실행)에 다음을 반영한다:
- 상태 값에 `needs-review` 추가(리뷰 게이트가 설정; 사람이 해결 후 pending/completed 로 되돌림).
- 실행 옵션에 `HARNESS_NO_GIT=1`(git 없는 repo)와 `HARNESS_REVIEW_MODEL=<model>`(리뷰어 다른 모델) 환경변수 설명 추가.
- phase 종료 후 2단계 리뷰(리뷰→수정) 동작과 산출물 `review.json`/`review.md`, 종료코드 3(needs-review) 설명 추가.

- [ ] **Step 3: 육안 검증**

Run: `python -c "t=open('.claude/commands/harness.md',encoding='utf-8').read(); import sys; sys.exit(0 if all(k in t for k in ['SDD','하네스','needs-review','HARNESS_REVIEW_MODEL','HARNESS_NO_GIT','review.json']) else 1)"`
Expected: 종료코드 0 (핵심 키워드 모두 포함).

- [ ] **Step 4: Commit**

```bash
git add .claude/commands/harness.md
git commit -m "docs(harness): dual-mode router + sync review/no-git/needs-review"
```

---

## 자체 리뷰 결과

- **스펙 커버리지:** 파트1 백포트(Task 1,2), 파트2A 2단계 리뷰(Task 3 게이트 상태 / Task 4 리뷰 생성·모델 / Task 5 분기·수정), 파트2B 라우터(Task 6). review.json+review.md 둘 다(Task 4). HARNESS_REVIEW_MODEL 있으면/없으면(Task 4). HARNESS_NO_GIT 생략(기존 테스트 유지). 모두 대응됨.
- **Placeholder:** 없음(모든 코드 스텝에 실제 코드/명령/기대출력 포함).
- **타입 일관성:** `_mark_needs_review`(T3)→T5 사용, `_review_claude_argv`(T4)→T5 사용, `_read_review_findings`/`_apply_review_fixes`(T5) 시그니처 일치. `review.json` 스키마 T4↔T5 동일.
