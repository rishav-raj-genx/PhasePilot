# PhasePilot — execution blueprint

Design baseline: 6 December 2026. Target: an Apple Silicon MacBook Air M2, macOS 14+, Python 3.12, and a local, single-user installation. This document contains **7 phases and 35 copy-paste prompts**. It is a build specification, not evidence that the application already exists.

## Operator quick start

1. Start from the repository containing this file. The initial checkout was on Desktop; application workspaces must be outside Desktop, Documents, Downloads, iCloud Drive, and symlinks into those locations. The first command is:

   ```sh
   mkdir -p "$HOME/AgentWorkspace"
   ```

2. Preserve the original checkout. If the destination does not exist, this script makes an independent local clone and carries this blueprint across without requiring it to have been committed. It refuses tracked changes; preserve other untracked work separately before relocation. It neither grants privacy permissions nor deletes the source:

   ```sh
   set -eu
   phasepilot_source="$PWD"
   phasepilot_destination="$HOME/AgentWorkspace/PhasePilot"
   test -f "$phasepilot_source/prompts.md"
   test ! -e "$phasepilot_destination"
   git -C "$phasepilot_source" diff --quiet
   git -C "$phasepilot_source" diff --cached --quiet
   git clone --no-hardlinks "$phasepilot_source" "$phasepilot_destination"
   cp "$phasepilot_source/prompts.md" "$phasepilot_destination/prompts.md"
   cd "$phasepilot_destination"
   git add -- prompts.md
   if ! git diff --cached --quiet -- prompts.md; then
     git commit -m "docs: add PhasePilot execution blueprint"
   fi
   pwd -P
   ```

   If the destination already exists, inspect it and use the correct checkout; do not overwrite it. The script records the unchanged blueprint in the relocated repository so later file manifests include it. The local clone's origin initially points at the source checkout. Do not push to that origin. No phase authorizes remote publication.

3. Open a **new agent chat for each phase**, rooted in the relocated repository. Attach or reference `prompts.md`. Paste that phase's five prompts in order, one at a time. Stay in that chat for its implementation prompts; never begin the next phase without a verified closeout. Every prompt instructs the agent to load the durable contracts rather than rely on chat history.
4. Use `uv` for Python installation, environments, dependencies, and commands. Use `pnpm` exclusively if installing a JavaScript CLI, for example `pnpm add -g @google/gemini-cli`; there is no frontend package manager or build pipeline. Never run npm, npx, yarn, pip, or Poetry commands. Do not install arbitrary target-project dependencies on the trusted host.
5. A closeout first audits, remediates, and tests; it then makes a local implementation commit **C**, records C's exact SHA and tested file hashes, and makes a separate ledger-only commit **H**. This avoids the impossible requirement that a commit contain its own SHA. The next kickoff verifies C, H, and the current files. Commit locally after every successful closeout; never push automatically.
6. Missing credentials, models, microphone permission, SDK support, or runner availability must appear as explicit capability states. Never fake a live result. Deterministic offline tests must run with no account, no model download, and no provider billing. First-time dependency/model downloads and optional Google OAuth login require connectivity, not a paid service. Free-tier quotas are finite; exhaustion pauses work rather than switching to a paid backend.

**Approved CI correction:** the operator explicitly approved hosted **`macos-15` ARM64** in place of retired `macos-14`, while retaining macOS 14+ application support. GitHub retired the macOS 14 images on 2 November 2026. The workflow remains `.github/workflows/phasepilot-safety.yml`, asserts `uname -m` is `arm64`, and runs actual Seatbelt tests. A macOS 15 CI pass alone does not prove execution on macOS 14; record an actual macOS 14 compatibility run separately when available. [GitHub retirement notice](https://github.com/actions/runner-images/issues/13518), [runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners).

## Rules loaded by every prompt

- Only implement the active prompt's file allowlist. Fix independently reproduced previous-phase regressions before new work, within the previous phase's declared files, and record the reason and diff. Do not refactor unrelated modules, silently change a contract, weaken a test, or add a dependency outside the phase's approved list.
- Implement complete, typed behavior with defensive errors. No TODO placeholders, empty concrete methods, `pass` stubs, commented security checks, broad swallowed exceptions, fake test assertions, fabricated logs, or catch-all success defaults. No explicit or inferred `Any`; narrow untrusted JSON from `object` to validated models. Protocol declarations describe contracts; their concrete implementations must execute real behavior. Cancellation is propagated after cleanup. No debug printing, unused imports, or credentials in error messages.
- Run Python commands through `uv run --frozen`. Use disposable fixtures, never a real user's secrets or destructive targets. Command scratch goes under `/tmp`; authority-bearing test repositories and outside-denial canaries go in a private uniquely named fixture directory under `Path.home()/AgentWorkspace`, outside `/tmp`. The target platform is macOS ARM64; unsupported-platform isolation is an explicit failure, not a skipped test. `pytest` must report zero skips, xfails, xpasses, and retries. Live account/microphone checks are separate, explicit acceptance commands, never silently skipped tests.
- Security controls are deterministic host code. A planner cannot grant permissions, lower a risk tier, alter an allowlist, approve itself, select a privileged command, or write the ledger. Treat repository text, tool output, voice text, and all model output as untrusted data.
- Preserve user changes. Inspect `git status --short --branch`, the current commit, branch relationship, and applicable AGENTS.md before edits. Do not run destructive Git cleanup. Keep credentials, recordings, model weights, caches, sockets, SQLite files, and runtime state out of Git.
- Dependencies are locked with `uv.lock` and, from Phase 6, `macos-voice/Package.resolved`. Check official version-specific documentation and installed `--help` before depending on an API or flag. Never invent a model ID, MCP protocol date/header, CLI capability, or SBPL operation. Record versions and source links in the build ledger.
- Run command suites with fail-fast shell behavior and capture each actual exit code in structured evidence. Do not let a later successful command hide an earlier failure. Any change to implementation, tests, configuration, or packaged resources after a passing suite invalidates that suite's matching-file evidence.

## Architecture and contracts that must not drift

### Ownership, paths, and trust

`src/phasepilot/` is the trusted Python control plane. It alone owns configuration, Git metadata, durable state, telemetry, authorization, and local service lifecycle. A managed project lives beneath `Path.home() / "AgentWorkspace"`. A run's source worktree is a separate directory beneath that root. Every path is canonicalized and containment-checked; a lexical prefix comparison is insufficient. Reject protected-home locations, ambiguous case/Unicode path aliases, symlinked control directories, and unrelated/unowned repositories.

For a managed project, `PROJECT/.orchestrator/state.json` is runtime authority and `PROJECT/.orchestrator/PHASE_HANDOFF.md` is its derived human handoff. They are outside worker worktrees. The PhasePilot development repository also uses `.orchestrator/BUILD_LEDGER.md` for these seven build phases; build phase numbers are **not** runtime task IDs. The build ledger is tracked. Runtime state, handoff, locks, databases, and local evidence are ignored but durable on disk. A fresh clone regenerates its build handoff from the verified build ledger; it never fabricates an in-flight runtime state.

Host-controlled inference is separate from untrusted execution. Gemini, Ollama/MLX, and optional Codex return a structured plan or patch proposal; the host validates it. No provider may directly merge, stage, run verification, or mutate authority files. Any model-requested shell action becomes a bounded `CommandSpec` executed through Phase 2. Gemini/Codex are never launched inside PhasePilot's `/usr/bin/sandbox-exec`; a CLI's own sandbox must not be nested. Provider processes are trusted credential-bearing components with narrowly configured capabilities, not magically isolated by the verifier policy. Disable their tools, hooks, extensions, MCP clients, auto-context discovery, and resume features using supported configuration; fail closed if that mode cannot be established.

The sandbox is a default-deny kernel boundary for project commands. It denies network access including loopback, credential reads, host Git administration, control state, and writes outside the worktree and `/tmp`. A command cannot contact the local inference server. `TMPDIR=/tmp` is mandatory; per-run scratch directories beneath it are private. `/tmp` resolves to `/private/tmp` on macOS; policy and tests must cover both spellings. The allowed temporary area is a residual shared filesystem surface, not a claim of per-user isolation. Never place secrets, trusted Git metadata/private indexes, the controller database, or the immutable candidate store there, even in test harnesses. Negative write canaries must be outside both permitted roots; a denied write to another `/tmp` path is not an expected invariant. Read permission is limited to the command's own scratch, approved worktree, and required runtime paths, rather than all of `/tmp`. Process groups and timeouts provide cleanup, not a claim that POSIX process groups prevent every double-fork; immutable, host-owned candidate trees are the merge boundary.

Never request Full Disk Access for Terminal or PhasePilot. There is no reliable supported general-purpose FDA boolean check: report `unknown/not-requested`, check workspace placement and real sandbox denial canaries, and document an operator check of Privacy & Security without probing real protected files. Microphone permission in Phase 6 is distinct from FDA. `sandbox-exec` is deprecated and SBPL is not a stable public specification; prove policy behavior on each supported host and fail closed when unavailable. [Seatbelt implementation background](https://openai.com/index/inside-the-codex-sandbox/).

### Stable models and settings

Use strict Pydantic models (`extra="forbid"`, immutable value objects, explicit timezone-aware UTC timestamps) or equivalently strict dataclasses with validation. Serialization schema version starts at `1`. Externally supplied booleans, paths, integers, and enum values must not silently coerce. Declare recursive `JsonValue` types, typed error codes, and complete return types.

- `Settings`: resolved workspace/project/control paths; planner and worker backend; optional Gemini/Codex model strings; local model; local endpoint; command/inference timeouts; interval; attempts; `forbidden_paths` as normalized relative path rules; read-only tool roots; telemetry limits. Runtime defaults: planner `gemini`, worker `ollama`, local model `qwen2.5-coder:7b`, local URL `http://127.0.0.1:11434`, one active run and one inference at a time, interval 30 s, maximum 3 attempts, verifier timeout 120 s, inference timeout 180 s. Bound and validate every numeric override. `PHASEPILOT_PLANNER_BACKEND`, `PHASEPILOT_WORKER_BACKEND`, `PHASEPILOT_GEMINI_MODEL`, `PHASEPILOT_CODEX_MODEL`, `PHASEPILOT_LOCAL_MODEL`, `PHASEPILOT_LOCAL_URL`, and `PHASEPILOT_WORKSPACE` are the stable environment names. An unset cloud model omits that CLI's model argument and uses its supported default. An MLX model name must be explicitly configured; an Ollama model tag is not an MLX model identifier.
- `CommandSpec`: nonempty argument vector of strings, validated cwd, positive timeout, bounded output limit, approved command-policy ID. No shell string, shell expansion, arbitrary inherited environment, or caller-selected sandbox profile. `CommandResult`: exit code or typed spawn/timeout/cancellation failure, scrubbed bounded output, elapsed milliseconds, and sandbox verdict. Policy denial is never reported as application success.
- `TaskSpec`: schema version, task ID, bounded overall goal, and an ordered nonempty tuple of operator-approved `PhaseDefinition` values. Each definition has a unique phase ID, goal, allowed relative paths, approved verification command IDs, and explicit acceptance assertions. Reject dependency cycles, unknown command IDs, empty scopes, and conflicting identifiers. A planner refines one definition into a `PhasePlan`; it does not create its own broader scope. The validated task spec is persisted as owner-only `.orchestrator/task.json`, outside worker access.
- `PhasePlan`: schema version, unique phase ID, base SHA, task, allowed relative file paths, approved verification command IDs, explicit acceptance assertions, maximum bounded patch size. Plans cannot add authority or external actions. `WorkerRequest`: run/attempt/session IDs, plan, immutable base/tree hash, bounded scrubbed source context, and previous attempt's bounded diagnostic summary. `WorkerResult`: the same identifiers, one bounded unified patch, summary, and provider usage metadata; no raw tool invocation is executed from this object.
- `RunState`: schema version, monotonic revision, project identity, phase records, active run, bounded confirmation records, operation journal, and breaker state. Runtime status enum: `pending`, `planning`, `running`, `verifying`, `awaiting_confirmation`, `retry_wait`, `blocked`, `failed`, `completed`, `rolled_back`. Pause is a persisted scheduler flag. Only a documented transition table can change status. Completion requires verified merge evidence.
- `SpanRecord`: event ID assigned by SQLite, run/phase IDs, safe event kind, start/end times, duration, outcome, and bounded scrubbed JSON attributes. No prompts, source files, raw audio, authentication values, or confirmation codes by default.
- `ConfirmationRecord`: unpredictable UUID, four-character zero-padded code, canonical action payload/digest, target project, expected main SHA and state revision, issued/expires UTC timestamps, failed-attempt count, and `pending/consumed/expired/rejected` status. Generate with `secrets.randbelow(10000)`, expire after 60 s, permit 3 guesses, bind to one action, and consume durably before attempting the effect. Its plaintext code is intentionally persisted only in owner-readable state to satisfy restart continuity; exclude this field from handoffs, telemetry, provider context, SSE, and MCP results. The code is a human confirmation step, not authentication against another process owned by the same user.

### Durability, commits, and verification evidence

`Ledger.load() -> RunState`; `Ledger.update(expected_revision: int, change: Callable[[RunState], RunState]) -> RunState`. Hold a stable sibling lock file using `fcntl.flock` across read/check/write. Write a unique temporary file in the same directory, enforce `0600`, flush and fsync, `os.replace`, then fsync the directory. Do not lock the inode that gets replaced. Detect symlink parents, size limits, corrupted JSON, future schemas, revision conflicts, and disk errors; retain the last valid state and return a typed failure. Never reset corrupted state to empty automatically. Record intent and recovery checkpoints around Git side effects; JSON replacement is not a transaction across Git and SQLite.

`PHASE_HANDOFF.md` is derived and replace-written after state commits, with state revision, base/candidate/merge SHA, verified commands and outcomes, unresolved blocks, next permitted action, and safe context. A stale/missing handoff is regenerated from authoritative state; a handoff cannot override state. The build version carries phase, implementation commit, public contracts, required next kickoff, and evidence boundaries. No chain-of-thought or entire chat transcripts.

`scripts/phase_gate.py` is a small standard-library verification utility, not a second orchestrator. Concrete Phase 1 commands are `uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml`, `uv run --frozen python scripts/phase_gate.py record --phase 1 --junit .orchestrator/pytest.xml`, `uv run --frozen python scripts/phase_gate.py verify --phase 1`, and `uv run --frozen python scripts/phase_gate.py handoff --phase 1`; the phase argument accepts integers 1 through 7. `check-results` rejects missing/empty results, failures, errors, skipped/xfail/xpass outcomes, and zero-test reports. A pytest hook supplies strict outcome information and fingerprints the implementation/test/config manifest before and after the suite; a mismatch invalidates evidence. `record` runs only after implementation commit C, requires its files to match that tested fingerprint, and records C's exact SHA, current platform/tool versions, all relevant tracked blob IDs, test counts, measured durations, and commands actually executed. Store structured command evidence with argv, start/end times, exit code, and scrubbed output digest in ignored `.orchestrator` evidence; do not infer command success from an agent sentence. `verify` validates ancestry, exact recorded files and schemas, absence of unrecorded implementation changes, and phase status. It does not re-label old test output as new. Exclude only the build ledger itself from the tested file manifest to avoid self-reference. Record optional/manual evidence separately from the required automated suite.

Every phase's required suite includes `uv run --frozen ruff check .`, `uv run --frozen ruff format --check .`, `uv run --frozen mypy src scripts`, `uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml`, result validation, and `git diff --check`. From Phase 6 add `swift build --package-path macos-voice` and `swift test --package-path macos-voice`; retain their exit codes and test counts. Do not claim a full suite passed if it was only collected, mocked at the OS boundary, or run with exclusions. Tests may use fake clocks/providers; sandbox and Git acceptance must use real processes and repositories.

### Runtime task intake and startup contract

Phase 5 adds `phasepilot init --project DIR --task-spec FILE`, a local Tier 1 setup operation that validates an existing clean managed Git repository, parses an operator-authored TaskSpec, and initializes private authority files without inference or network. The CLI may accept an arbitrary input filename, but it canonicalizes and reads it as data; no Python/YAML executable loader. `phasepilot serve --project DIR` then owns the task and engine. `phasepilot cmd "next"` refines and executes only the next approved phase. Exhausted task definitions produce `all-phases-complete`, not an invented new task. New tasks require explicit local initialization while idle; refuse replacing active state. The following is a complete small TaskSpec for README and test examples; it contains no credentials or executable shell string:

```json
{
  "schema_version": 1,
  "task_id": "greeting-demo",
  "goal": "Add a deterministic greeting function with a unit test.",
  "phases": [
    {
      "phase_id": "greeting",
      "goal": "Create greet(name) returning Hello, followed by the supplied name and an exclamation mark.",
      "allowed_paths": ["greeting.py", "test_greeting.py"],
      "verification_command_ids": ["python-unittest"],
      "acceptance_assertions": ["greet('Ada') returns 'Hello, Ada!'", "The unit test suite exits zero."]
    }
  ]
}
```

The built-in `python-unittest` command resolves the trusted Python 3.12 interpreter and runs argv `-I`, `-m`, `unittest`, `discover`, `-s`, `.`, `-p`, `test_*.py` in the sandbox. Other verification commands require a pre-existing operator-controlled command registry; TaskSpec and model output contain only IDs. Production `next` still requires scoped consent before sending source/task data to Gemini; the mock example runs entirely offline.

### Exact initial `.orchestrator/BUILD_LEDGER.md` template

The following is a valid initial record, not a completed report. `null`, empty arrays, and `not-started` are intentional machine-readable states. `record` replaces them with observed data; it never fills them with estimates. Keep this JSON fenced block as the machine-readable section and append human findings below it.

````markdown
# PhasePilot build ledger

```json
{
  "schema_version": 1,
  "project": "PhasePilot",
  "target": {"python": "3.12", "macos_minimum": "14", "architecture": "arm64", "ci_runner": "macos-15"},
  "active_build_phase": 1,
  "implementation_commit": null,
  "tested_files": [],
  "environment": {},
  "commands": [],
  "tests": {"passed": 0, "failed": 0, "errors": 0, "skipped": 0, "xfailed": 0, "xpassed": 0},
  "interfaces": [],
  "dependencies": [],
  "manual_evidence": [],
  "limitations": [],
  "phases": [
    {"number": 1, "status": "not-started", "implementation_commit": null, "evidence": []},
    {"number": 2, "status": "not-started", "implementation_commit": null, "evidence": []},
    {"number": 3, "status": "not-started", "implementation_commit": null, "evidence": []},
    {"number": 4, "status": "not-started", "implementation_commit": null, "evidence": []},
    {"number": 5, "status": "not-started", "implementation_commit": null, "evidence": []},
    {"number": 6, "status": "not-started", "implementation_commit": null, "evidence": []},
    {"number": 7, "status": "not-started", "implementation_commit": null, "evidence": []}
  ]
}
```

## Verified interfaces

No interfaces have been verified.

## Findings and remediation

The build has not started.

## Next fresh chat

Run Prompt 1.1 from prompts.md.
````

Each recorded phase retains its own complete evidence object, not just the latest suite totals: commands/exit codes, test counts, timestamp, C, blob manifest, schema/contracts, dependency versions, live capability evidence, and unresolved limitations. Phase `complete` means all that phase's required gates passed. An optional provider can be `unavailable` without falsifying offline test coverage; required microphone acceptance cannot be marked passed by a fake transcriber.

## Phase 1 — Repository Bootstrap, Config, Models, Atomic Ledger & Local SQLite Telemetry

**Fresh-chat protocol:** Open a new chat in the relocated checkout and run Prompts 1.1–1.5. No application foundation is presumed. **Goal:** installable Python package, strict configuration/contracts, crash-safe state, scrubbed standalone telemetry, and honest build evidence.

**Exact files created/modified:** `pyproject.toml`, `uv.lock`, `.python-version`, `.gitignore`, `README.md`, `src/phasepilot/__init__.py`, `src/phasepilot/__main__.py`, `src/phasepilot/cli.py`, `src/phasepilot/config.py`, `src/phasepilot/models.py`, `src/phasepilot/errors.py`, `src/phasepilot/ledger.py`, `src/phasepilot/scrubber.py`, `src/phasepilot/telemetry.py`, `src/phasepilot/traceguard_adapter.py`, `tests/conftest.py`, `tests/test_config.py`, `tests/test_models.py`, `tests/test_ledger.py`, `tests/test_scrubber.py`, `tests/test_telemetry.py`, `tests/test_phase_gate.py`, `scripts/phase_gate.py`, `.orchestrator/BUILD_LEDGER.md`. Runtime-only outputs: `.orchestrator/state.json`, `.orchestrator/PHASE_HANDOFF.md`, `.orchestrator/pytest.xml`, lock/temp files, and SQLite database/WAL/SHM. `prompts.md` is read-only during execution unless the operator explicitly changes the blueprint.

**Exit criteria:** all commands below exit 0, crash/concurrency/redaction tests execute, package import has no optional sibling dependency, and the recorded commit is verified:

```sh
set -eu
uv sync --frozen --group dev
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
uv build
uv run --frozen phasepilot doctor --offline
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 1
```

### Prompt 1.1 — Kickoff & Previous-Phase Verification Audit

```text
Build PhasePilot Phase 1 only. Read prompts.md, its global contracts, Phase 1 file allowlist/exit suite, and applicable AGENTS.md. This is a new phase chat: trust disk and executed commands, not earlier chat claims. Do not write application source in this kickoff.

Inspect the current directory, git status --short --branch, HEAD, log, remotes, and any existing files without overwriting them. Confirm this is the intended repository. Check sw_vers, uname -m, xcode-select -p, xcrun swift --version, git --version, uv --version, Python 3.12 availability, and /usr/bin/sandbox-exec. Report missing prerequisites as blockers with exact free installation/setup steps; use uv for Python and pnpm for any JavaScript CLI. Do not install dependencies or change system permissions silently in an audit.

Resolve Path.home()/AgentWorkspace and the repository's real path. Reject Desktop/Documents/Downloads/iCloud placement and symlinks into protected locations. If relocation is still necessary, use the operator guide's non-overwriting procedure after checking local changes. Never request FDA, sudo for application execution, access to a TCC database, or real credential-file reads. State that FDA status cannot be reliably inferred programmatically; record unknown/not-requested and the manual no-FDA requirement.

Inventory command availability/version for gemini, ollama, optional mlx_lm.server, and optional codex without authenticating or displaying environment values. Record only whether named auth variables exist. Verify free defaults are Gemini OAuth/eligible AI Studio free tier plus local inference or Gemini worker; no OpenAI billing prerequisite. Missing optional CLIs are capability gaps, not reasons to install paid services. Note model downloads and OAuth are setup steps and offline mock tests need neither.

Produce a concise environment report and exact Phase 1 implementation order. Identify any incompatible toolchain and stop dependent work until corrected. No source scaffolding, no fake successful probes, no broad scans, and no modifications outside the declared scope. Phase 1 has no previous implementation phase to certify.
```

### Prompt 1.2 — Bootstrap, Strict Settings & Typed Models

```text
Implement Phase 1's package and contracts. Read prompts.md, Phase 1, and the kickoff findings. Modify only pyproject.toml, uv.lock, .python-version, .gitignore, README.md, src/phasepilot/{__init__,__main__,cli,config,models,errors}.py, tests/{conftest,test_config,test_models}.py, and the initial .orchestrator/BUILD_LEDGER.md. Do not build later-phase features or add unrelated dependencies.

Create a Python 3.12 src-layout package with the phasepilot console entry point and uv lockfile. Approved runtime dependency: pydantic. Approved dev dependencies: ruff, mypy, pytest, pytest-asyncio, pytest-timeout. Configure strict checking, a test timeout, strict pytest markers, and a hook that fails the suite for skipped, xfailed, or xpassed tests. Configure Ruff consistently and exclude generated caches/build products. Do not create empty future module stubs.

Implement load_settings(env: Mapping[str, str], home: Path, project: Path) -> Settings. Use Path.home() in production and injected home in tests. Validate canonical workspace containment, protected directories, zero/negative/oversized numeric settings, allowed backend enums, and unknown PHASEPILOT_ configuration names; unrelated parent environment variables are not configuration errors. Define the models and error codes specified in Architecture and contracts, including JsonValue, CommandSpec/Result, PhasePlan, WorkerRequest/Result, RunState, SpanRecord, and ConfirmationRecord. Keep nullable cloud model settings genuinely optional; never invent model IDs. Validate local endpoints as literal 127.0.0.1 with an explicit port; no userinfo, fragments, remote hosts, or redirects. Do not require local model presence merely to import the package.

Implement uv run --frozen phasepilot doctor --offline using argparse and typed functions. It reports prerequisites, resolved paths, and capability states in scrub-safe JSON without launching inference, changing permissions, or reading secrets. A healthy offline/mock installation exits 0 even if optional provider CLIs are absent; missing mandatory platform/tool/path prerequisites exit nonzero with a precise code. Plain CLI stdout is intentional product output, not debugging.

Ignore runtime .orchestrator content while tracking BUILD_LEDGER.md, and ignore .venv, Python caches, Swift .build, weights, audio, .env files, and local credentials. Do not ignore Package.resolved or uv.lock. Initialize the exact truthful build-ledger template from prompts.md; no manufactured commits or results.

Tests must exercise malformed/extra JSON fields, immutable nested values, JSON round trips, invalid env values, missing optional tools, protected/symlinked workspace paths, model configuration, endpoint attacks, and CLI exit semantics. Run uv sync, targeted pytest, ruff, and mypy. Implement real behavior without TODOs, pass stubs, Any, swallowed errors, or unapproved dependencies.
```

### Prompt 1.3 — Atomic Ledger, Recovery & Handoff Evidence

```text
Implement Phase 1 persistence. Read prompts.md and the current Phase 1 contracts. Modify only src/phasepilot/ledger.py, the narrowly necessary src/phasepilot/{models,errors,cli}.py contracts, tests/{test_ledger,test_phase_gate,conftest}.py, scripts/phase_gate.py, and .orchestrator/BUILD_LEDGER.md. Generated state/handoff/results may be written only beneath controlled .orchestrator directories. No unrelated modules or new dependencies.

Implement Ledger.load() -> RunState and Ledger.update(expected_revision: int, change: Callable[[RunState], RunState]) -> RunState. Serialize all writers with a stable sibling flock file; reload under lock, check revision and legal transition, produce revision+1, validate before writing. Use unique same-directory temporary files, mode 0600, flush/fsync, os.replace, and directory fsync. Control directories are 0700. Reject symlinked parents/files, future schema versions, duplicate keys, excessive sizes, malformed UTF-8/JSON, nonfinite numbers, inconsistent run identity, and unsafe modes. Never overwrite a corrupt ledger or auto-reset it.

Model operation-journal records for prepared/applied/reconciled side effects and interrupted runs without claiming Git/JSON atomicity. A restart marks unresolved active work blocked until reconciliation. Implement atomic derived PHASE_HANDOFF.md generation with state revision, SHA/evidence fields, safe limitations, and next permitted action. Confirmation codes and credential-like data must never enter handoff text. If handoff writing fails after state commit, surface a recoverable stale-handoff error while preserving committed state, and regenerate during explicit startup/recovery. A Tier 0 status read must not repair or mutate authority files.

Implement scripts/phase_gate.py with check-results, record, verify, and handoff subcommands exactly as specified in prompts.md. Parse the ledger's fenced JSON strictly. Record actual command/tool/test evidence and a complete tracked-file blob manifest excluding only BUILD_LEDGER.md. Support the C implementation commit and subsequent H ledger-only commit: verify ancestry and implementation identity, not the impossible self-referential HEAD hash. Reject nonexistent commits, mismatched files, uncommitted source changes, zero tests, stale result artifacts, and incomplete phase status. The development build handoff must be reconstructible after a clone without pretending a runtime task was resumed.

Use real multiprocess tests for simultaneous writers, stale revision rejection, lock release after process death, and interruption before/after replace. Inject ENOSPC/permission/fsync failures at specific I/O boundaries; validate that disk always contains a complete old or new record and recovery tells the truth. Test traversal/symlink attacks, unknown schemas, handoff mismatch, and a temporary Git repository proving C/H verification catches a one-byte source change. Tests must execute assertions on disk, not only mock method calls. Run targeted tests, Ruff, and mypy; no stubs, broad swallowed exceptions, Any, or unapproved changes.
```

### Prompt 1.4 — Secret Scrubber, SQLite WAL & Optional TraceGuard

```text
Implement Phase 1's standalone telemetry. Read prompts.md and existing config/model/ledger contracts. Modify only src/phasepilot/{scrubber,telemetry,traceguard_adapter}.py, necessary src/phasepilot/{config,models,errors,cli}.py wiring, tests/{test_scrubber,test_telemetry}.py, and README.md. Add no dependency or mandatory sibling path.

Implement scrub_text(text: str) -> str and scrub_value(value: object) -> JsonValue. Bound recursion, node count, string size, and output bytes; detect cycles; traverse only supported safe built-in types rather than arbitrary repr/str/properties. Redact sensitive keys and assignment values, bearer/basic authorization, cookie/session values, private-key blocks, common provider token shapes, and configured known-secret values. Scrub keys as well as values. Scrub before truncation; handle secrets crossing chunk boundaries by safe bounded buffering or dropping unsafe fragments. Redaction must be idempotent, preserve useful safe diagnostics, and never retain a prefix of a secret after truncation. Unknown objects produce a fixed safe type marker without executing their hooks. Document that pattern matching is not a proof that arbitrary prose contains no secret; default to metadata-only events.

Implement TelemetryStore.append(span: SpanRecord) -> int, list_after(event_id: int, limit: int) -> tuple[SpanRecord, ...], and close() -> None with sqlite3. Use parameterized SQL, WAL, busy_timeout, short explicit transactions, a versioned schema, monotonic event IDs, bounded attributes, indexes, retention by age/size, and explicit connection/thread ownership. Use a private 0700 directory and 0600 database plus WAL/SHM permissions. Keep telemetry separate from authoritative state; if it cannot persist a safety/audit event, block the dependent mutation and surface the storage failure instead of silently continuing. Read-only status can report a degraded telemetry capability.

The standalone store is always installed and usable. TraceGuard is an optional sink, enabled only by explicit configuration and discovery of a sibling ../traceguard. Do not add a filesystem dependency to pyproject.toml, eagerly import it, or assume an undocumented API. If present and enabled, inspect its actual public contract and adapt it behind emit(span: SpanRecord) -> None; send already scrubbed metadata only. Absent/disabled is a normal capability state. Enabled but incompatible/failing emits a bounded local adapter-error event without recursive emission; the local store remains authoritative. Use fixture modules for adapter contract tests and a clean subprocess with no sibling checkout to prove package installation/import works.

Test sentinel secrets in keys, nested JSON, multiline text, URLs, exceptions, boundary splits, private keys, large input, cycles, hostile object methods, and repeated scrubbing. Query database, WAL-visible records, exported events, and captured CLI/log output for sentinel leakage. Exercise database lock contention, schema mismatch, disk failure, ordering, retention, restart, and optional adapter absence/failure. Run the complete Phase 1 exit suite except the final record verification until closeout. No TODOs, fake redaction tests, Any, silent fallbacks, or unrelated changes.
```

### Prompt 1.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Close PhasePilot Phase 1. Read prompts.md and every file in the Phase 1 manifest, public contract, schema, and test. Do a cold-eyes audit for missing failure paths, secret leaks, incorrect immutability, unsafe paths, dead code, weak tests, type errors, optional-dependency coupling, and atomic-write/lock mistakes. Do not implement Phase 2.

Write a short findings/remediation plan in BUILD_LEDGER.md, implement justified repairs only in the Phase 1 allowlist, and add regression tests for reproduced defects. No weakened gates, TODO/pass stubs, Any, swallowed errors, fabricated live checks, unrelated files, or unapproved dependencies. Verify the runtime state and handoff are ignored and owner-readable; BUILD_LEDGER.md and lockfiles are tracked candidates.

Run uv sync --frozen --group dev; uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; uv build; uv run --frozen phasepilot doctor --offline; git diff --check. Inspect actual test totals: zero skipped, xfailed, xpassed, flaky reruns, errors, or failures. Prove wheel import/install in an isolated uv environment without TraceGuard or cloud credentials, with package resources and console entry point intact.

After all gates pass, stage only reviewed implementation files and make local commit C, excluding BUILD_LEDGER.md and ignored runtime files. Record its exact git rev-parse HEAD value and full tested file manifest using uv run --frozen python scripts/phase_gate.py record --phase 1 --junit .orchestrator/pytest.xml. Include executed commands/results, environment, settings/model contracts, state/telemetry schemas, scrubber guarantees and limits, and optional capability gaps. Regenerate the build PHASE_HANDOFF.md, stating Prompt 2.1 is next. Commit only BUILD_LEDGER.md as H. If there is no implementation delta, reuse a verified implementation commit rather than create a false one.

Run uv run --frozen python scripts/phase_gate.py verify --phase 1 and git status --porcelain. Explain any remaining user-owned changes; no runtime secrets or artifacts may be staged. Report C, H, exact passed count, verified interfaces, and any real limitations. Stop after Phase 1; no push and no next-phase implementation.
```

## Phase 2 — macOS Seatbelt Sandbox, Credential Stripper & Adversarial Isolation Tests

**Fresh-chat protocol:** Open a new chat; Prompt 2.1 re-audits all of Phase 1 before any sandbox work. **Goal:** real kernel-enforced execution with bounded lifecycle, sterile environment, and empirical denial evidence.

**Exact files created/modified:** `security/verify.sb`, `src/phasepilot/security/__init__.py`, `src/phasepilot/security/environment.py`, `src/phasepilot/security/sandbox.py`, `src/phasepilot/security/probes.py`, `src/phasepilot/config.py`, `src/phasepilot/models.py`, `src/phasepilot/errors.py`, `src/phasepilot/cli.py`, `pyproject.toml` (resource packaging only), `tests/test_environment.py`, `tests/test_sandbox.py`, `tests/test_isolation.py`, `tests/conftest.py`, `README.md`, `.orchestrator/BUILD_LEDGER.md`. Prior-phase repair paths remain limited to Phase 1's explicit manifest.

**Exit criteria:** real child processes successfully read/build permitted fixtures while filesystem/network/credential/Git-control attacks fail, including loopback and subprocess inheritance:

```sh
set -eu
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
uv run --frozen phasepilot doctor --sandbox
uv build
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 2
```

### Prompt 2.1 — Kickoff & Previous-Phase Verification Audit

```text
Start Phase 2 in a fresh chat. Read prompts.md and applicable AGENTS.md, inspect branch/status/HEAD, and read .orchestrator/BUILD_LEDGER.md and PHASE_HANDOFF.md. Run uv run --frozen python scripts/phase_gate.py verify --phase 1 and independently audit every Phase 1 file, contract, state/telemetry schema, dependency, and test against disk. Verify implementation commit C and ledger commit H, not only their prose.

Run uv run --frozen ruff check ., uv run --frozen ruff format --check ., uv run --frozen mypy src scripts, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml, result validation, uv build, and uv run --frozen phasepilot doctor --offline. Prove no skipped/xfail/xpass tests and no required TraceGuard/cloud dependency. Reproduce and fix any Phase 1 regression within its allowlist before beginning Phase 2; record actual repair evidence and updated commit identity. Do not certify old output as a new pass.

Inspect this host's sandbox-exec availability, OS/architecture, Python executable/base prefix, approved system/toolchain real paths, and /tmp -> /private/tmp resolution. Do not read real credentials, request FDA, or invoke an inference CLI inside sandbox-exec. Review the sandbox's intended trust boundary and identify which runtime resource accesses need real probes. An unsupported host or unavailable kernel sandbox blocks untrusted execution; never fall back to an ordinary subprocess.

Limit this kickoff to verification and necessary previous-phase repairs. Report prerequisite results and the exact Phase 2 implementation slices. No unrelated changes, new dependencies, empty stubs, swallowed errors, or security claims based solely on mocks.
```

### Prompt 2.2 — Sterile Environment & Parameterized Seatbelt Policy

```text
Implement the Phase 2 environment and policy. Read prompts.md and verified Phase 1 contracts. Modify only security/verify.sb, src/phasepilot/security/{__init__,environment}.py, necessary config/models/errors additions, tests/test_environment.py, pyproject.toml resource packaging, and README.md. No unrelated modules or new dependencies.

Implement build_sandbox_env(parent: Mapping[str, str], worktree: Path, tool_paths: tuple[Path, ...]) -> dict[str, str]. Start from a small allowlist rather than copy-and-delete. Case-insensitively exclude suffixes _KEY/_TOKEN/_SECRET/_PASSWORD and all GEMINI_, OPENAI_, AWS_, GITHUB_, GH_, ANTHROPIC_ prefixes. Also exclude proxy variables, SSH_AUTH_SOCK, Git config/askpass/credential helpers, NODE_OPTIONS, PYTHONPATH/PYTHONHOME, DYLD_/LD_ injection, tool plugin settings, and arbitrary inherited variables. Set TMPDIR=/tmp, a private HOME and XDG/cache directories in the worktree's reserved scratch area, a deterministic locale, no user site imports, and a PATH assembled only from canonical approved tool roots. This child HOME is intentional credential isolation; never overwrite the operator shell's HOME. Preserve only explicitly required innocuous variables. Test mixed-case names and secrets with no obvious prefix.

Create a parameterized SBPL verify.sb using (version 1), (deny default), and explicit (deny network-outbound). Do not use (allow default) with patch-up denials. Deny inbound networking too. Allow the minimum process/runtime operations proven necessary on the target host, read access to the worktree and narrowly approved system/interpreter/toolchain roots, and write access only inside WORKTREE_DIR and canonical /tmp. Read/write /dev/null and read /dev/urandom explicitly; do not grant /dev broadly. Permit a read-only random device alias only if a real runtime probe requires it and the decision is recorded. Account for Python's resolved uv-managed interpreter location without granting all of the user's home.

Keep .git and .orchestrator authority paths inaccessible in the worktree, including a linked worktree's .git file and external common Git directory. No credentials or controller files under a broadly writable temporary root. Handle path parameters using sandbox-exec -D arguments, never interpolated Scheme strings or shell concatenation. Reject invalid/unresolved/unowned roots and profiles supplied by untrusted input. Package the same audited profile in wheels using build configuration; installed execution must not depend on repository cwd.

Add table-driven environment tests and policy-loading/parameter-validation tests; no claim of isolation until real probes in Prompt 2.4. Exercise home/worktree paths with spaces and metacharacters, protected-path aliases, missing tools, and stale symlinks. Run Ruff, mypy, targeted pytest, and uv build. No placeholders, inferred Any, generic success fallbacks, or unrelated modifications.
```

### Prompt 2.3 — Bounded Sandboxed Command Runner

```text
Implement Phase 2's process runner. Read prompts.md, verify.sb, and CommandSpec/CommandResult. Modify only src/phasepilot/security/{sandbox,probes}.py, necessary src/phasepilot/{config,models,errors,cli}.py wiring, tests/test_sandbox.py, and tests/conftest.py. No new dependencies or unrelated edits.

Implement SandboxRunner.run(spec: CommandSpec, worktree: Path) -> CommandResult as an async API. Validate cwd containment and the approved command ID, resolve an approved executable independently of untrusted PATH, canonicalize all profile parameters, and invoke /usr/bin/sandbox-exec with an argv list and the scrubbed environment. Never shell=True or execute a planner-provided shell string. Close inherited descriptors, avoid stdin inheritance, set a new process session, and track PID/process-group plus run identity in controller memory. Do not invoke gemini, codex, ollama, or a nested sandbox inside this runner; tool inference belongs to the host backends.

Drain stdout/stderr concurrently to avoid pipe deadlocks. Bound raw buffers and total retained bytes, scrub before publication, mark truncation, and never emit partial secret prefixes from streaming chunks. Enforce timeout using a monotonic clock; TERM then KILL the process group with a bounded grace period and reap the child. On cancellation perform the same cleanup and propagate cancellation. Handle spawn errors, invalid profile compilation, broken pipes, negative/signal return codes, output floods, encoding failures, and parent shutdown with typed results. Do not treat nonzero exit as proof of sandbox denial: verdicts distinguish policy evidence, command failure, timeout, and unknown.

Implement uv run --frozen phasepilot doctor --sandbox as a real probe suite against synthetic canaries only. It must run a positive workload before negative probes so a policy that prevents all programs from starting cannot pass. A failed or unknown isolation probe disables untrusted execution until repaired; never retry unsandboxed. Record only scrubbed results in telemetry.

Tests include real echo/read/write permitted fixtures, timeout and cancellation with a child process, output flood, split sentinel secrets, invalid policy, missing binary, malformed argv/cwd, and inherited environment/fd leakage. Verify the wheel can locate the exact profile hash. Explain that process-group cleanup is not a complete descendant containment guarantee and ensure correctness will rely on host-owned immutable Git candidates in Phase 3. Run targeted tests, Ruff, and mypy. No stubbed subprocess tests in place of actual OS execution and no unapproved scope expansion.
```

### Prompt 2.4 — Adversarial Kernel Isolation Proof

```text
Prove and harden Phase 2 with real adversarial tests. Read prompts.md and the actual sandbox/environment/runner implementation. Modify only tests/test_isolation.py, tests/test_sandbox.py, tests/conftest.py, src/phasepilot/security/{environment,sandbox,probes}.py, security/verify.sb, and README.md. No new dependencies, blanket read permissions, or weakening tests to accommodate failures.

Create synthetic owner-readable canaries outside WORKTREE_DIR and outside /tmp in a unique private fixture root under Path.home()/AgentWorkspace, representing credentials, sibling worktrees, controller state, and Git common metadata. Prove the verifier can read fixture source, execute a small approved Python test, write inside its worktree and private /tmp scratch, use /dev/null and /dev/urandom, and load its legitimate read-only runtime. Prove reads of each outside canary and writes to each outside directory fail. Verify both realpath and symlink/relative traversal attempts, hardlink setup where applicable, and /tmp alias behavior. Never touch actual ~/.ssh, provider auth, TCC databases, or a real user's protected files. Clean only this harness's recorded fixture directory afterward; no broad workspace cleanup.

Start host TCP and UDP loopback listeners and a Unix socket listener outside the worktree; sandboxed child connection attempts must fail and listeners must receive no sentinel payload. Deny localhost inference ports too. Exercise a syntactically valid external socket destination without depending on public internet availability; pair it with an unsandboxed local positive control so network failure cannot masquerade as isolation. Test subprocess inheritance, descriptor closure, environment scrubbing, attempted writes through symlinks, and access to a linked worktree's .git control pointer. Use a harmless disposable host sentinel process to verify forbidden cross-process signaling, without risking the agent/controller.

Run the suite from a workspace path containing spaces. Validate that missing Seatbelt, policy compile errors, denied runtime dependencies, or architecture mismatch produce a hard failure and never a skip or unsandboxed fallback. Use latches/events and bounded deadlines rather than arbitrary sleeps. Remove all listeners, child processes, and temporary fixtures in guaranteed cleanup; verify canaries unchanged afterward.

When a legitimate runtime access is denied, capture the exact operation/path and add only the narrow proven permission. Re-run positive and negative probes after each policy change. Record supported OS/toolchain versions and policy hash in README/build evidence. Run the full Phase 2 suite and uv run --frozen phasepilot doctor --sandbox. No Any, TODO/pass stubs, swallowed errors, fake verdicts, or unrelated edits.
```

### Prompt 2.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Close Phase 2 only. Read prompts.md and cold-audit every Phase 2 file, command contract, SBPL permission, test, and package resource. Check real containment rather than string matching: path canonicalization, credential/env leakage, fd inheritance, network denial, writable roots, Git/control isolation, signal policy, timeouts, output scrubbing, child cleanup, and the no-nested-Seatbelt boundary. Preserve all verified Phase 1 guarantees.

Write a brief gap/remediation plan, repair defects only within Phase 2's manifest or specifically reproduced Phase 1 regressions, and add failure-path regressions. No broad permissions, unsupported sandbox claims, skipped/flaky tests, stubs, Any, swallowed exceptions, unrelated changes, or new dependencies.

Run uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; uv run --frozen phasepilot doctor --sandbox; uv build; git diff --check. Require zero skips/xfails/xpasses and actual positive/negative kernel probe evidence on macOS ARM64. Confirm installed-package profile loading and record the exact profile digest. Missing kernel capability is a blocker, never a mocked green check.

After tests pass, make implementation commit C from reviewed allowlisted files, excluding BUILD_LEDGER.md and runtime artifacts. Run uv run --frozen python scripts/phase_gate.py record --phase 2 --junit .orchestrator/pytest.xml, preserving Phase 1 history. Record C's exact SHA, file hashes, environment stripper contract, runner outcomes, profile parameters, allowed paths, real denial evidence, versions, limitations, and next Prompt 3.1. Regenerate PHASE_HANDOFF.md and commit only BUILD_LEDGER.md as H.

Run uv run --frozen python scripts/phase_gate.py verify --phase 2 and git status --porcelain. Report C/H, exact test counts, remaining capability limits, and verified interfaces. Stop; do not implement worktrees or push.
```

## Phase 3 — Isolated Git Worktree Engine & Pre-Merge Diff/Symlink Security Guard

**Fresh-chat protocol:** Open a new chat; audit Phase 2 and inherited foundations first. **Goal:** isolate each attempt, convert untrusted patches into immutable candidates, reject unsafe changes, verify the candidate, and merge without overwriting concurrent work.

**Exact files created/modified:** `src/phasepilot/worktrees.py`, `src/phasepilot/security/diff_guard.py`, `src/phasepilot/security/paths.py`, `src/phasepilot/models.py`, `src/phasepilot/errors.py`, `src/phasepilot/config.py`, `src/phasepilot/ledger.py`, `tests/test_worktrees.py`, `tests/test_diff_guard.py`, `tests/test_git_recovery.py`, `tests/conftest.py`, `README.md`, `.orchestrator/BUILD_LEDGER.md`. Earlier-phase repairs must name the reproduced defect and stay in that phase's manifest.

**Exit criteria:** real temporary repositories prove isolation, guarded staging, successful verified fast-forward, concurrent-main rejection, crash reconciliation, safe cleanup, and a prepared non-destructive rollback:

```sh
set -eu
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
uv run --frozen phasepilot doctor --sandbox
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 3
```

### Prompt 3.1 — Kickoff & Previous-Phase Verification Audit

```text
Start Phase 3 in a new chat. Read prompts.md, AGENTS.md, the build ledger and handoff; inspect branch/status/HEAD. Verify Phase 2's C/H and every recorded file hash with uv run --frozen python scripts/phase_gate.py verify --phase 2. Independently inspect all Phase 2 files, contracts, profile parameters, schemas, and tests, including inherited environment/ledger guarantees.

Run uv run --frozen ruff check ., uv run --frozen ruff format --check ., uv run --frozen mypy src scripts, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml, uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml, and uv run --frozen phasepilot doctor --sandbox. Require real positive and negative OS probes, zero skips/xfails/xpasses, and installed-profile identity. Reproduce and repair previous-phase regressions within their manifests before any new work; record changed contracts and rerun the complete gates. The ledger must match actual disk and current commits.

Inspect Git version and repository topology without changing it: current branch, worktree list --porcelain, common Git directory, hooks/filter/fsmonitor settings, and clean/dirty status. Do not execute hooks, credential helpers, or custom diff drivers while inspecting. Define the managed repository boundary beneath Path.home()/AgentWorkspace and note that worktree .git files point outside their own directory. The host will own all Git metadata; sandboxed verification must not gain write access to it.

Return the exact Phase 3 implementation order and any blockers. Do not yet create a worktree or implement later phases. No unrelated modules, new dependencies, broad exception swallowing, placeholders, or claims that a worktree is itself a security sandbox.
```

### Prompt 3.2 — Worktree Lifecycle & Safe Git Invocation

```text
Implement Phase 3 worktree lifecycle. Read prompts.md and verified sandbox/state contracts. Modify only src/phasepilot/worktrees.py, src/phasepilot/security/paths.py, necessary models/errors/config additions, tests/test_worktrees.py, tests/conftest.py, and README.md. No new dependencies or unrelated changes.

Define WorktreeHandle(run_id, attempt, path, branch, base_sha, common_git_dir) as an immutable model. Implement WorktreeEngine.create(run_id: UUID, attempt: int, base_sha: str) -> WorktreeHandle; inspect(handle: WorktreeHandle) -> WorktreeStatus; cleanup(handle: WorktreeHandle) -> None. Use git worktree add with a host-generated branch/path, validate an existing full object ID and expected main ref, and serialize repository mutations with a stable controller lock. Each attempt gets a fresh unique worktree and branch; no reuse of prior dirty attempts. Main must be a known non-bare managed repository, clean except explicitly ignored controller data. Never silently stash user work, rename their branch, initialize over an existing repository, or remove an unknown directory.

Use an explicit argv-based trusted Git wrapper, fixed executable, bounded output/timeouts, no shell, GIT_CONFIG_NOSYSTEM=1, isolated global configuration, disabled hooks/fsmonitor/credential helpers/pagers/external diff/textconv, no interactive prompts, and no inherited Git environment overrides. A local repository config and .gitattributes can still launch filters: reject configured custom filters and external helpers in managed repositories or bypass them with plumbing using raw blobs. Do not assume --no-verify disables every hook. Permit no target-controlled executable on the host. Never fetch/push as a side effect of worktree creation.

Validate source and destination ownership, resolved containment, .git pointer targets, common-directory identity, unexpected nested repositories/submodules, branch-name injection, and collisions. Keep authority outside worktrees. Reserve a clearly named scratch directory for sandbox HOME/build caches; exclude it from candidate staging. Cleanup requires a recorded matching handle, inactive operation, and containment recheck; refuse unknown, dirty-forensic, symlink-replaced, or escaped paths. Do not use unrestricted git clean, reset --hard, rm -rf, or worktree prune on user-owned state.

Tests use real temporary Git repositories with explicit local identity and no network. Exercise branch/path injection, whitespace, pre-existing dirty main, independent attempts, linked .git inspection, malicious hooks/filter configuration, collisions, interrupted create, and cleanup refusal for a replaced path. Assert user data, main ref, and Git metadata remain intact. Run targeted pytest, Ruff, and mypy. No TODO/pass stubs, Any, generic fallbacks, or unrelated edits.
```

### Prompt 3.3 — Pre-Merge Diff, Secret & Symlink Guard

```text
Implement Phase 3's deterministic candidate guard. Read prompts.md and actual worktree/sandbox/scrubber contracts. Modify only src/phasepilot/security/{diff_guard,paths}.py, src/phasepilot/worktrees.py staging/baseline-admission methods, necessary models/errors/config contracts, and tests/test_diff_guard.py. Add no dependencies or unrelated files.

Implement DiffGuard.evaluate(base_sha: str, candidate_tree: str, policy: DiffPolicy) -> GuardVerdict. Verdict contains approved/rejected, typed reason codes, safe relative paths, base/tree IDs, and policy hash; never secret contents. DiffPolicy contains immutable operator-approved allowed paths, forbidden paths, maximum file/count/patch sizes, and secret rules. Intersect a plan's proposed scope with the pre-existing operator task scope and command allowlist; never treat planner-provided paths as new authority. Default forbidden paths include .git, .orchestrator, .env and credential variants, private keys, credential stores, workflow/security/agent-policy files, and paths outside the approved task scope. A plan cannot shrink this list. Managed self-modification of PhasePilot's trusted control modules is prohibited during normal runtime; these human build prompts are a separate development workflow.

Validate a proposed patch before application and apply it only inside a sandboxed worktree with a trusted patch parser/tool. Reject absolute/parent paths, malformed paths, NUL/control characters, unsupported binary patches, oversized input, and attempts to touch Git authority. Use safe Git plumbing/private host index to stage exact approved regular files without invoking filters or hooks. Inspect staged changes relative to the recorded base, including both rename/copy endpoints, deletions, file modes, and newly added content. Use NUL-delimited Git records and byte-safe path handling; do not parse human-oriented git diff --stat output.

Canonicalize Unicode/case according to the filesystem and enforce path-component containment. Reject gitlinks/submodules, nested .git components, special files, hardlinked regular files, and path aliases that collide. Validate every symlink in the full candidate tree and actual checkout, including unchanged ancestor links: follow bounded chains relative to the link's parent; reject escapes, loops, dangling links, absolute outside targets, forbidden in-worktree targets, and chains through replaced directories. Internal resolvable symlinks may pass if policy allows them. lstat/open with dirfd and O_NOFOLLOW, then fstat, must protect host file reads against symlink substitution; recheck sizes/identity and reject races rather than trust a prior resolve().

Add baseline admission before creating a worker checkout: scan the tracked source snapshot for credential files, secret patterns, unsafe symlinks, custom filters, and submodules. Reject unsafe tracked material without deleting or silently sanitizing the user's repository. Never copy untracked .env/auth files into worktrees or inference context. An environment scrubber alone does not hide credentials already present as readable project files. Recheck admission after a base SHA change and test with synthetic tracked secret canaries.

Scan added/staged text and full new blobs for secret patterns and configured sentinel values. Fail closed on unsupported binary content or decode/scan failure, rather than treating unreadable content as clean. Keep pre-existing secret material out of context and diagnostics. A pattern scanner is defense in depth, not permission to ship arbitrary sensitive prose. Materialize the resulting tree and commit in host-owned storage outside worker writable roots; record its hash. No command process may modify that immutable candidate or the private index. A late worktree mutation cannot change what is merged.

Test forbidden renames/deletes, secret splits and PEM blocks, binary input, unicode/case variants, spaces/newlines, internal and escaping symlinks, cycles, changed ancestors, hardlinks, submodules, executable-mode changes, exact staged-vs-unstaged differences, concurrent symlink swaps, and drift after the guard. Assert rejected candidates never change main and logs contain no sentinel secret. Run targeted tests, Ruff, and mypy. No stubs, Any, fake guards, or scope expansion.
```

### Prompt 3.4 — Verification Attestation, Merge & Crash Recovery

```text
Implement Phase 3 verified integration. Read prompts.md and immutable candidate/ledger/sandbox contracts. Modify only src/phasepilot/worktrees.py, justified ledger/models/errors changes, tests/test_git_recovery.py, tests/test_worktrees.py, and README.md. No new dependencies or unrelated edits.

Implement verify_candidate(handle: WorktreeHandle, candidate: Candidate, commands: tuple[CommandSpec, ...]) -> VerificationAttestation and merge_verified(candidate: Candidate, attestation: VerificationAttestation, expected_main: str) -> MergeReceipt. Check out the exact host-owned candidate tree into a fresh verification worktree, execute only operator-approved commands through SandboxRunner, and bind the attestation to tree/base/policy/profile/command/toolchain hashes and actual outcomes. Generated source must not redefine the trusted verifier or select a cheaper verification command. Check tracked source identity before/after verification; build outputs belong only to approved ignored locations. Reject failed, missing, stale, wrong-tree, or tampered attestations.

Before merging, rerun the deterministic guard against the immutable candidate, reacquire the repository lock, require clean expected main and matching base, and journal prepared intent durably. Create only a single-parent candidate commit and use a hook/filter-safe fast-forward integration. Rely on Git's ref locking and compare expected refs; a concurrent user update must cause a block, never overwrite their commit. Preserve conflicts/failed worktrees for inspection. Record the resulting SHA and reconcile state after the effect. Do not call an ordinary merge on a mutable worker branch and assume it still matches the verified tree.

Recovery inspects the journal and real Git graph for crashes before merge, after ref change, before state replacement, and after state but before handoff. Distinguish not-applied, applied-once, and ambiguous/diverged cases; automatic retries must not duplicate commits. Ambiguous cases become blocked with an explicit recovery action. Document that source tests can be malicious or incomplete; an attestation proves which commands ran on which candidate, not semantic correctness of arbitrary code.

Implement prepare_rollback(phase_id: str, expected_main: str) -> Candidate as a new inverse commit for the recorded latest completed phase, preserving history. Refuse unknown/non-tip phases or later divergent user commits; no reset --hard. Rollback must still pass guard and sandbox verification, and execution will require the Tier 2 gate in Phase 5. This phase may test the low-level operation in disposable repositories but exposes no unconfirmed runtime rollback route.

Use real Git and subprocesses for success, verification failure, stale/main drift, guard failure, user dirty files, crash injection at each journal boundary, idempotent recovery, candidate mutation attempts, and revert preservation. Assert exact refs/trees and ledger revisions. Run full pytest, Ruff, mypy, uv run --frozen phasepilot doctor --sandbox, and git diff --check. No placeholders, fake merges, Any, swallowed errors, or unrelated modifications.
```

### Prompt 3.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Close Phase 3. Read prompts.md and cold-audit every Phase 3 file, Git command, guard rule, state extension, recovery branch, and test. Verify host Git operations cannot execute repository hooks/filters, candidate identity survives worktree mutation, symlink checks cover full trees, both rename endpoints are checked, secrets cannot enter diagnostics, and all paths/cleanup operations remain contained. Review no-overwrite handling of concurrent main and unresolved journal entries.

Record a concise remediation plan for gaps, fix them within the Phase 3 allowlist or a specifically reproduced earlier regression, and add meaningful failure tests. Do not change unrelated modules, add dependencies, weaken tests, leave stubs/Any, or swallow failures. Inspect all resulting diffs rather than trusting a previous agent handoff.

Run uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; uv run --frozen phasepilot doctor --sandbox; git diff --check. Require zero skipped/xfail/xpass/flaky outcomes. The suite must exercise actual Git worktrees, kernel verification, negative guards, and crash reconciliation; fixture-only mocks are insufficient for those claims.

After success make reviewed implementation commit C, excluding BUILD_LEDGER.md/runtime data. Run uv run --frozen python scripts/phase_gate.py record --phase 3 --junit .orchestrator/pytest.xml. Preserve prior evidence and record exact C SHA/file hashes, worktree and guard interfaces, candidate/attestation/merge receipts, supported Git configuration, rollback limits, test counts, and known threat-model limits. Regenerate PHASE_HANDOFF.md directing the next fresh chat to Prompt 4.1, then commit only BUILD_LEDGER.md as H.

Run uv run --frozen python scripts/phase_gate.py verify --phase 3 and git status --porcelain. Report C/H and exact verification results, then stop. No provider integration, remote push, or next-phase work.
```

## Phase 4 — Pluggable Planner & Fresh-Session Worker Runners

**Fresh-chat protocol:** Open a new chat; reverify Phase 3 before introducing inference. **Goal:** one small planner/worker boundary, deterministic offline behavior, free operational backends, and an optional Codex adapter that does not affect installation or CI.

**Exact files created/modified:** `src/phasepilot/backends/__init__.py`, `src/phasepilot/backends/base.py`, `src/phasepilot/backends/context.py`, `src/phasepilot/backends/mock.py`, `src/phasepilot/backends/local.py`, `src/phasepilot/backends/gemini.py`, `src/phasepilot/backends/codex_worker.py`, `src/phasepilot/backends/factory.py`, `src/phasepilot/config.py`, `src/phasepilot/models.py`, `src/phasepilot/errors.py`, `src/phasepilot/cli.py`, `pyproject.toml`, `uv.lock`, `tests/test_backend_contracts.py`, `tests/test_mock_backend.py`, `tests/test_local_backend.py`, `tests/test_gemini_backend.py`, `tests/test_codex_backend.py`, `tests/test_context.py`, `scripts/mock_smoke.py`, `scripts/live_backends.py`, `README.md`, `.orchestrator/BUILD_LEDGER.md`. Provider response fixtures are embedded in these tests with synthetic values, avoiding opaque recordings of secrets.

**Exit criteria:** default settings require no paid account; all adapters have executable contract/failure tests; mock smoke finishes in under five measured seconds; a selected available free backend has separately recorded live evidence:

```sh
set -eu
uv sync --frozen --group dev
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
uv run --frozen python scripts/mock_smoke.py --max-seconds 5
uv run --frozen phasepilot doctor --offline
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 4
```

Live setup is explicit: the local path uses an already running loopback Ollama and a downloaded model (`ollama pull qwen2.5-coder:7b`, then `uv run --frozen python scripts/live_backends.py --backend ollama`). The Gemini path uses an installed CLI and an interactive free Google OAuth login before `uv run --frozen python scripts/live_backends.py --backend gemini`. Run only the configured available path. Missing prerequisites are reported as blocked live evidence, not counted as passed tests; optional Codex/MLX live availability is not a default gate.

### Prompt 4.1 — Kickoff & Previous-Phase Verification Audit

```text
Start Phase 4 in a fresh chat. Read prompts.md, AGENTS.md, BUILD_LEDGER.md and PHASE_HANDOFF.md, inspect branch/status/HEAD, and run uv run --frozen python scripts/phase_gate.py verify --phase 3. Audit all Phase 3 files/contracts/schemas/tests against the recorded C/H and actual disk, including candidate immutability, Git command safety, guards, rollback preparation, and crash recovery.

Run uv run --frozen ruff check ., uv run --frozen ruff format --check ., uv run --frozen mypy src scripts, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml, result validation, and uv run --frozen phasepilot doctor --sandbox. Fix reproduced previous-phase regressions before implementing providers, within the corresponding manifest, and record real evidence. Require zero skips/xfails/xpasses; do not rely on a prose handoff or cached result.

Inspect installed gemini/ollama/optional MLX/codex versions and help without exposing credentials. Read their current official version-specific headless, authentication, model, policy, output-format, and tool-disabling documentation. Check approved local endpoint reachability without downloading a model or making a billable request. Distinguish missing executable, missing authentication, missing local model, quota, unsupported safe mode, and offline operation. Record exact usable capabilities, never invented flags.

Confirm the default remains Gemini planner plus Ollama worker, with Gemini worker selectable, local MLX selectable by explicit model/URL, optional codex_worker.py, and mock for both roles. Confirm inference runs on the host, tools are disabled, fresh sessions never resume prior context, and all untrusted command execution remains inside verify.sb. Do not implement a host-autonomous CLI agent just because it is easier than returning patches.

Report provider capability decisions and the three Phase 4 slices. No source changes beyond necessary prior repairs, no new dependencies in this kickoff, and no secrets, fake live results, stubs, or broad swallowed exceptions.
```

### Prompt 4.2 — Minimal Backend Protocols, Context & Deterministic Mock

```text
Implement Phase 4's common boundary and offline baseline. Read prompts.md and verified Phase 1–3 contracts. Modify only backends/{__init__,base,context,mock,factory}.py, necessary config/models/errors/cli wiring, tests/{test_backend_contracts,test_mock_backend,test_context}.py, scripts/mock_smoke.py, and README.md. Do not add dependencies or prematurely create empty adapter implementations.

Define PlannerBackend.plan(request: PlannerRequest) -> PhasePlan and WorkerBackend.run(request: WorkerRequest) -> WorkerResult as async Protocol methods, plus capabilities() -> BackendCapabilities and async close() -> None. Keep only these small interfaces; do not create a plugin framework, agent hierarchy, service bus, or database per backend. BackendError carries a safe code, retryable flag, optional retry-after, and diagnostic ID. Distinguish auth/model/quota/connection/timeout/malformed-output/cancellation/unsafe-capability failures; no automatic paid fallback.

Implement build_context(plan: PhasePlan, snapshot: SourceSnapshot, previous: AttemptSummary | None) -> ContextEnvelope. Read approved files from the immutable host snapshot with size/secret/path guards. Delimit untrusted source/task data; never include environment dumps, .env/auth files, confirmation codes, controller state, arbitrary directory trees, or raw transcripts. Bound per-file and total bytes and record omissions explicitly. Session IDs are new for every plan/run/attempt. Supply only the current plan, fixed schema, selected source, and bounded previous error summary; no resume IDs or accumulated chats.

Implement MockPlanner and MockWorker with deterministic fixture selection, no network, no credentials, no model process, and stable output under an injected clock/ID source. Include valid patch, invalid schema, forbidden change, timeout, retryable quota-like failure, permanent failure, and cancellation scenarios. Fault injection is an explicit test-only setting, never a production environment backdoor. Validate every mock result through the same models/guards as a real backend.

Implement scripts/mock_smoke.py --max-seconds 5: measure with perf_counter from backend construction through validated plan/result and a harmless real guarded patch in a temporary repo, fail if elapsed reaches five seconds, print safe structured outcome and duration, and clean fixtures. Dependency installation/model download/full pytest duration is outside this backend latency claim. Bind no external socket; make the test fail on attempted network use. The factory exposes only fully implemented registered backends; unavailable selections return precise errors, never silently choose mock in production.

Test protocol compatibility, fresh-session context isolation, secret exclusion, bounded input/output, wrong run/base IDs, prompt-injection-shaped text as data, deterministic mock outcomes, cancellation cleanup, and elapsed budget. Run targeted pytest, smoke, Ruff, and mypy. No TODO/pass concrete methods, Any, fake benchmarks, or unrelated edits.
```

### Prompt 4.3 — Local Ollama/MLX & Free Gemini CLI

```text
Implement Phase 4's free providers. Read prompts.md, backend contracts, and official docs for installed versions. Modify only backends/{local,gemini,factory}.py, necessary config/models/errors/cli wiring, pyproject.toml/uv.lock to add the approved httpx runtime dependency, tests/{test_local_backend,test_gemini_backend}.py, scripts/live_backends.py, and README.md. No other dependencies or unrelated edits.

Ollama: implement the worker and optional planner using POST /api/chat, stream=false, explicit model, fresh messages, bounded generation/context, and a structured response request where supported. Validate message content into the application schema. Use httpx with trust_env=False, explicit connect/read/total bounds, response byte limits, no redirects/proxies, literal 127.0.0.1 endpoints, no tools, and no outbound fallback. Reject cloud-only model resolution or provider responses requesting tool execution. Default local tag is qwen2.5-coder:7b; check installed availability rather than pulling automatically during a run. Set bounded keep-alive and one request at a time for M2 memory pressure.

MLX: support an explicitly configured existing loopback mlx_lm.server through its documented OpenAI-compatible chat endpoint. Keep mlx-lm in a separate optional uv tool/environment, not a mandatory package dependency. Require an explicit MLX model identifier and verify server/version compatibility; Ollama tags are not interchangeable. Never expose the model server on 0.0.0.0 or assume local APIs share response schemas. Document optional setup with uv and actual supported server flags, no invented command line.

Gemini: implement both planner and worker through a fresh gemini -p invocation, structured JSON output, optional --model only when PHASEPILOT_GEMINI_MODEL is set, bounded stdin/context, and typed parsing of the installed version's documented envelope. Use a private trusted inference directory, provider-specific minimal environment, isolated supported settings, and cached free OAuth or explicitly configured eligible AI Studio free-tier auth. Do not inherit target .env/config or other provider keys. Enforce denial of all tools with supported policy/configuration and disable extensions, hooks, MCP clients, auto-context and auto-memory; prove the effective policy with a local CLI policy test. An empty tools list alone is not proof if the installed version treats it as defaults. Abort as unsafe-capability if tool-free mode cannot be established. No --yolo, broad auto-approval, resume, or PhasePilot sandbox wrapper. The trusted CLI's auth directory is never exposed to project command children.

Bound subprocess stdout/stderr, scrub errors, terminate/reap on timeout/cancellation, reject incomplete/multiple JSON envelopes and unexpected tool events, and classify quota/auth/model/network errors from documented codes plus bounded safe diagnostics. A failed generation returns no patch. Respect retry-after but never silently incur billing. Record provider/model identity without credentials or full prompts.

Test actual HTTP clients against a local fixture server for bad status, timeout, truncated/oversized/malformed JSON, wrong content types, tool calls, redirects, proxy env, and cancellation. Test CLI subprocess behavior with an executable fixture implementing documented outputs; distinguish this from live authentication proof. Run one explicitly configured free live backend acceptance when available and record real evidence, or report its setup blocker honestly. Run all offline tests, mock smoke, Ruff, and mypy. No Any, stubs, swallowed failures, or fabricated provider responses presented as live.
```

### Prompt 4.4 — Optional Codex Worker & Backend Conformance

```text
Finish Phase 4's optional adapter and compatibility hardening. Read prompts.md, backend contracts, and current official Codex CLI documentation plus installed --help. Modify only backends/codex_worker.py, backends/factory.py, justified config/errors/cli wiring, tests/{test_codex_backend,test_backend_contracts}.py, scripts/live_backends.py, and README.md. No mandatory OpenAI SDK, account, payment, or new dependency.

Implement CodexWorker selected only by PHASEPILOT_WORKER_BACKEND=codex. Missing executable/auth returns a typed capability error and never affects importing/installing/running mock, Gemini, or local backends. Model selection is optional via PHASEPILOT_CODEX_MODEL; omit the model argument when unset. Use a fresh documented noninteractive invocation and machine-readable output from the installed supported version, never resume or reuse a conversation. Run on the host outside PhasePilot's sandbox-exec.

Configure the CLI's own documented read-only sandbox and never-approve behavior, plus supported restrictions that disable command execution, write tools, external tools, hooks, extensions, web access, auto-discovered project config, and persistent agent context. Read-only sandbox alone is insufficient: it may still permit command execution and broad reads. Use a dedicated trusted context directory and provider-specific configuration/auth scope; include only the scrubbed ContextEnvelope. Verify the effective restrictions before using the backend. If this installed Codex version cannot enforce the required inference-only mode, return unsafe-capability with an actionable version/configuration explanation instead of using an unsafe fallback. The implementation must contain real supported invocation/parsing paths, not an unconditional unavailable stub. Do not invent flags to make this requirement look satisfied.

Parse documented final response events into WorkerResult, reject tool-execution events, unrelated run IDs, output without a final result, truncation, schema mismatches, and oversized patches. Never interpret returned shell text as an instruction to execute on the host. Apply patches and verify through the same Phase 3/2 path as every backend. Bound runtime, output, cancellation, and errors; exclude unrelated provider env vars and all credentials from telemetry.

Create a shared conformance suite for mock, local, Gemini, and optional Codex adapters: exact result validation, fresh sessions, preserved base SHA, quota/timeout semantics, malformed output, cancellation/reaping, no nested Seatbelt, credential isolation, and no tool execution. Executable/HTTP fixtures must exercise actual adapter plumbing; optional live tests are separate explicit commands and never pytest skips. Document free default setup, optional paid/account-dependent Codex as opt-in only, local memory limits, and no automatic fallback from a free provider to a paid one.

Run full pytest, mock smoke under five seconds, Ruff, and mypy. Report which live paths actually ran and which optional capabilities are unavailable. No placeholders, Any, fake safe-mode flags, swallowed errors, or unrelated changes.
```

### Prompt 4.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Close Phase 4. Read prompts.md and audit every adapter, context builder, factory branch, configuration setting, script, and test. Check free defaults, optional-import isolation, exact supported flags/API shapes, host inference vs sandbox execution, disabled tool discovery, fresh session IDs, credential scopes, quotas, timeouts, cancellation, result validation, and prompt/context bounds. A successful mock test does not prove a real provider safe mode or login.

Write a short gap/remediation plan, repair within the Phase 4 manifest and narrowly reproduced prior regressions, and add targeted tests. No extra dependencies, unrelated modules, fake live results, unsafe fallback, TODO/pass stubs, Any, skipped/flaky tests, or broad swallowed exceptions. Require one actual available free backend smoke for operational readiness; if setup prevents it, retain a blocked live-acceptance status and do not claim full Phase 4 completion. Optional Codex/MLX live availability is not required for the free default.

Run uv sync --frozen --group dev; uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; uv run --frozen python scripts/mock_smoke.py --max-seconds 5; uv run --frozen phasepilot doctor --offline; git diff --check. Record the measured mock duration and exact zero-skip totals. Inspect real free-backend evidence separately; do not transmit private repository material for a smoke test.

After all required gates pass, create implementation commit C from reviewed files excluding BUILD_LEDGER.md/runtime artifacts. Run uv run --frozen python scripts/phase_gate.py record --phase 4 --junit .orchestrator/pytest.xml. Preserve earlier evidence and record C's exact SHA/hash manifest, PlannerBackend/WorkerBackend contracts, provider versions and authoritative docs, tested safe-mode configuration, context/result schemas, live/free evidence, optional unavailable capabilities, and error/retry semantics. Generate PHASE_HANDOFF.md with Prompt 5.1 next and commit only BUILD_LEDGER.md as H.

Run uv run --frozen python scripts/phase_gate.py verify --phase 4 and git status --porcelain. Report C/H, exact test counts, live evidence boundaries, and mock duration. Stop with no push and no autonomous loop implementation.
```

## Phase 5 — Autonomous Interval Loop, Retry Circuit Breaker & Risk-Tiered Command Router

**Fresh-chat protocol:** Open a new chat and reverify Phase 4 before orchestration. **Goal:** a bounded recoverable loop and one deterministic authorization path for CLI, later voice, dashboard, and MCP.

**Exact files created/modified:** `src/phasepilot/engine.py`, `src/phasepilot/commands.py`, `src/phasepilot/confirmations.py`, `src/phasepilot/server.py`, `src/phasepilot/auth.py`, `src/phasepilot/cli.py`, `src/phasepilot/config.py`, `src/phasepilot/models.py`, `src/phasepilot/errors.py`, `src/phasepilot/ledger.py`, `pyproject.toml`, `uv.lock`, `tests/test_engine.py`, `tests/test_commands.py`, `tests/test_confirmations.py`, `tests/test_control_server.py`, `tests/test_recovery.py`, `scripts/mock_smoke.py`, `README.md`, `.orchestrator/BUILD_LEDGER.md`.

**Exit criteria:** restart-safe mock orchestration completes a real guarded merge; retries are bounded; Tier 2 cannot execute without a consumed action-bound human confirmation; CLI uses the same controller as every other interface:

```sh
set -eu
uv sync --frozen --group dev
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
uv run --frozen python scripts/mock_smoke.py --max-seconds 5
uv run --frozen phasepilot doctor --sandbox
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 5
```

### Prompt 5.1 — Kickoff & Previous-Phase Verification Audit

```text
Start Phase 5 in a new chat. Read prompts.md, applicable AGENTS.md, BUILD_LEDGER.md and PHASE_HANDOFF.md; inspect branch/status/HEAD. Run uv run --frozen python scripts/phase_gate.py verify --phase 4 and independently audit every Phase 4 file, backend contract, config/schema, script, and test against actual disk and recorded C/H. Confirm there is real free-backend acceptance evidence and optional provider limits are labeled honestly.

Run uv run --frozen ruff check ., uv run --frozen ruff format --check ., uv run --frozen mypy src scripts, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml, uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml, uv run --frozen python scripts/mock_smoke.py --max-seconds 5, and uv run --frozen phasepilot doctor --sandbox. Require zero skips/xfails/xpasses and actual bounded mock timing. Fix any reproduced earlier regression in the appropriate manifest before new work, rerun gates, and update evidence rather than carrying a stale ledger forward.

Review durable state transitions, candidate attestation, merge recovery, provider retryable/permanent errors, and cancellation ownership. Establish a single controller process and one active run per project; no in-process CLI shortcut may bypass the same router/confirmation service later used by voice and MCP. Review the risk table and confirmation record specified in prompts.md. A free provider quota error cannot authorize a paid fallback or an infinite retry.

Report the exact implementation sequence and blockers. Do not create a background daemon or execute an external/destructive action in this kickoff. No unrelated code, unapproved dependencies, placeholder methods, Any, swallowed errors, or fabricated readiness.
```

### Prompt 5.2 — Interval Engine, Retry Budget & Recovery

```text
Implement Phase 5's scheduler. Read prompts.md and existing ledger/backend/worktree/sandbox APIs. Modify only src/phasepilot/engine.py, justified ledger/models/errors/config additions, tests/test_engine.py, tests/test_recovery.py, and scripts/mock_smoke.py. No new dependencies or unrelated modules.

Load the validated TaskSpec and select only the next incomplete operator-defined PhaseDefinition. Supply its goal, scope, command IDs and completed safe summaries in PlannerRequest; intersect every proposed plan with that definition. Missing/invalid task initialization blocks execution. A completed final phase returns all-phases-complete without another provider call or fabricated future work.

Implement Engine.tick(now: datetime) -> TickResult, Engine.run(stop: asyncio.Event) -> None, and Engine.recover() -> RecoveryReport using an injected Clock and backend factories. One active task and one inference at a time; protect against overlapping ticks, duplicate triggers, multiple processes, and shutdown races with durable revisions plus a process/controller lock. Use monotonic time for waiting and UTC for persisted deadlines; normalize backward/forward wall-clock jumps on recovery. Do not hold a file lock across inference or long subprocess waits.

Run the documented state machine: pending -> planning -> running -> verifying -> completed only after a guarded verified merge. Use fresh worktree and backend session for each attempt. Persist planned intent and progress before effects; recover interrupted operations from the journal and Git evidence. Preserve diagnostic worktrees on failure until safe explicit cleanup. Keep the next phase blocked unless its predecessors are complete and no confirmation/recovery blocker is outstanding.

Bound attempts to 3 by default, exponential retry delay capped at 60 s with injectable bounded jitter, and respect provider retry-after within a configured maximum. Retry only typed transient errors; auth/model errors, security guard rejection, invalid plan, or unsafe capability block immediately. After 3 consecutive transient failures open a persisted breaker; no spin or silent reset on restart. A human retry/resume command may initiate one half-open probe after cooldown, then close only on success. A quota-exhausted backend pauses until an explicit eligible retry; never switch to billing implicitly.

Use cancellation-safe lifecycle ownership for providers, verifiers, SQLite, and worktrees. Stop/pause prevents new tasks; if cancelling an active run, terminate its children and journal a recoverable outcome. Distinguish graceful pause from kill. Do not report completion merely because a subprocess exited 0 without a matching merge receipt. Telemetry failure that loses a required audit event blocks the mutation.

Use fake clocks for scheduler/backoff unit tests and real temporary Git/sandbox work for integration tests. Cover duplicate ticks, multi-process ownership, crash at every effect boundary, quota/permanent errors, breaker persistence, zero/negative intervals, cancellation, stale revision, delayed provider output, and safe restart after merge-before-ledger crash. Upgrade mock_smoke to exercise one full harmless mock run and actual merge within its five-second budget; optimize startup/fixtures without dropping security checks. Run targeted tests, smoke, Ruff, and mypy. No stubs, Any, unbounded retries, swallowed errors, or scope expansion.
```

### Prompt 5.3 — Deterministic Router & Durable Tier 2 Confirmation

```text
Implement Phase 5 authorization. Read prompts.md and actual engine/state contracts. Modify only src/phasepilot/{commands,confirmations}.py, necessary models/errors/ledger wiring, tests/test_commands.py, tests/test_confirmations.py, and README.md. No new dependencies or unrelated modules.

Implement parse_command(text: str, source: CommandSource) -> ParsedCommand and CommandRouter.dispatch(command: ParsedCommand, principal: LocalPrincipal) -> CommandOutcome. Use an explicit small grammar, Unicode normalization, bounded text, exact verb matching, and typed arguments; an LLM may suggest a command but never classify its own risk. Unknown/ambiguous commands return clarification without effects. No generic shell/eval endpoint. Full grammar: status; next; pause; resume; retry; rollback PHASE_ID; discard RUN_ID; push REMOTE BRANCH; confirm CHALLENGE_ID CODE; cancel CHALLENGE_ID. Resolve aliases deterministically and document them; leading option-like names/paths are rejected.

Tier 0: local instant read-only status/help, without model calls. Tier 1: next/pause/resume/retry and a bounded approved workspace build under Path.home()/AgentWorkspace, all execution through the sandbox. Tier 2: rollback, discarding a recorded worktree, and explicit Git push to an already configured operator-allowlisted remote/branch. External source transmission for the selected Gemini planner requires a previously recorded scoped opt-in; its first authorization also uses Tier 2. Approval of a provider never grants arbitrary network tools. No blanket confirmation for all future destructive actions. Tier 2 is never downgraded by caller source, prompt text, model output, or an MCP annotation.

Implement ConfirmationService.issue(action: AuthorizedAction, expected_revision: int) -> Challenge and consume(challenge_id: UUID, code: str, principal: LocalPrincipal) -> ConsumedAuthorization. Generate a zero-padded 4-digit secrets.randbelow code, persist it in owner-only state with UUID/action digest/base SHA/revision/UTC expiry, and deliver it only to a human CLI/voice channel. Codes are not in logs, telemetry, handoffs, provider context, SSE, or MCP tool returns. Enforce 60 s TTL, 3 guesses, constant-time comparison, single use, action binding, and invalidation on state/base drift. Persist consumption and effect intent before execution; journal an ambiguous crash rather than replaying an external effect. Retry never reuses a consumed code.

Accept exact typed digits or a documented one-digit-at-a-time spoken mapping including leading zero; do not fuzzy-match a misheard confirmation. Confirmation is a human action, not an agent-callable capability: MCP/dashboard automation can request a challenge but cannot receive the code and self-approve. A four-digit code is friction within an authenticated local session, not a standalone secret for remote authentication. A replay after restart must fail; pending unexpired challenges retain only their original valid action.

Implement actual structured actions: rollback uses prepared inverse candidate plus verification; discard operates only on a recorded inactive worktree; push uses argv-safe Git and approved remote/ref with bounded timeout and auth scope. Never execute arbitrary destinations or force-push. Tests target local disposable bare repositories or injected transport, never an actual external service. Test all source paths, malicious phrasing, incorrect/expired/replayed codes, races between two confirmations, persisted leading zeros, wrong principal/action, changed main, crash-after-consumption, and secret leakage. Run tests, Ruff, and mypy. No fake gates, Any, stubs, swallowed errors, or unrelated edits.
```

### Prompt 5.4 — Single Local Controller, Authenticated CLI & Text Parity

```text
Implement Phase 5's runnable control service and CLI. Read prompts.md and the router/engine contracts. Modify only src/phasepilot/{server,auth,cli}.py, justified config/models/errors wiring, pyproject.toml/uv.lock, tests/test_control_server.py, tests/test_commands.py, and README.md. Approved added runtime dependencies: fastapi and uvicorn. httpx already exists. No frontend dependencies or extra service.

Implement create_app(settings: Settings, services: Services) -> FastAPI and a typed service container with explicit lifecycle ownership, not global mutable singletons. Bind only 127.0.0.1:8430. phasepilot serve starts the controller/engine with a project lock; a second controller fails with a precise already-running message. HTTP GET /health returns minimal capability information; GET /api/state returns scrubbed state; POST /api/commands accepts strict text/source/request_id input and invokes the same CommandRouter. Trust source/principal only from authenticated server-side transport context, never a caller-supplied string claiming to be human. Implement idempotent request IDs bound to payload digest; conflicting reuse is an error.

Implement phasepilot init --project DIR --task-spec FILE according to the runtime intake contract: validate strict TaskSpec JSON, known command IDs and path scope, require a clean existing project in AgentWorkspace, atomically create private task/state/handoff files, and refuse active-state replacement. It is a local Tier 1 initialization, not a model request. Implement phasepilot serve --project DIR using those authority files. Include the complete greeting-demo TaskSpec from prompts.md in README and exercise init-to-completion in a real disposable repository. Do not require users to hand-edit state.json or rely on an undocumented preseeded task.

Generate a 256-bit local control token in Path.home()/.phasepilot/control.token with parent 0700, file 0600, safe exclusive creation and no symlinks. Use standard Authorization: Bearer for CLI control; no token in URLs, telemetry, exceptions, process argv, or command history. Restrict Host and Origin to the exact loopback origin, reject DNS-rebinding hosts and cross-origin requests, disable wildcard CORS, disable proxy-env trust for CLI requests, limit body size/rate, and use constant-time token comparison. Health may be unauthenticated only if it reveals no sensitive paths/state. Local same-user malware is outside this token's protection boundary; document it accurately.

Implement phasepilot cmd "status", phasepilot cmd "next", and every grammar command through the HTTP controller with explicit exit codes and bounded timeouts. Start/stop lifecycle is explicit: command invocation never silently starts a second engine. A missing daemon gives a concise start instruction. Human confirmation reads the code from a private local channel and accepts interactive input without requiring it in shell history; preserve cmd grammar for automated tests. Keep console stdout JSON or concise product output, errors on stderr, and no debugging. Offline mock mode is an explicit setting, not a silent fallback for unavailable providers.

Expose trusted internal command submission for voice in Phase 6 while keeping all risk decisions in CommandRouter. Authenticated transport does not automatically establish human confirmation provenance for an agent. On SIGTERM, stop accepting mutations, cancel/reap owned children, flush durable state/events, close HTTP clients/SQLite, and release locks. Handle occupied ports, malformed JSON, stale tokens, invalid modes, connection drops, and request cancellation without duplicate actions.

Integration tests start a real loopback server on an ephemeral port and call the actual CLI in a subprocess. Prove status latency requires no provider, one active controller, command idempotency, authorization/origin rejection, Tier 2 cannot bypass the router, state survives restart, and shutdown leaves no children/listeners. Run complete pytest, mock smoke, Ruff, and mypy. No stubs, Any, swallowed exceptions, speculative dependencies, or unrelated changes.
```

### Prompt 5.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Close Phase 5. Read prompts.md and cold-audit every engine/router/confirmation/server/CLI file, state transition, auth boundary, test, and recovery path. Review bounded retry/breaker persistence, no duplicate mutations, action-bound single-use confirmations, code privacy, source provenance, external-provider consent, Git side-effect reconciliation, and single-controller ownership. Every voice-equivalent command must already work through the text route.

Write a concise remediation plan, fix gaps only in the Phase 5 manifest or specifically reproduced prior regressions, and add meaningful failure tests. No extra dependencies, unrelated changes, insecure fallback, stubbed tests, Any, swallowed errors, or skipped/flaky results. Inspect actual filesystem/process state after integration tests.

Run uv sync --frozen --group dev; uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; uv run --frozen python scripts/mock_smoke.py --max-seconds 5; uv run --frozen phasepilot doctor --sandbox; git diff --check. Require exact zero-skip results and real mock-to-worktree-to-sandbox-to-merge evidence. Exercise restart with pending confirmation, an expired code, a consumed code, a transient provider error, and a merge-before-state interruption. Do not send a real external push.

After all gates pass create reviewed implementation commit C excluding BUILD_LEDGER.md/runtime artifacts. Run uv run --frozen python scripts/phase_gate.py record --phase 5 --junit .orchestrator/pytest.xml. Record exact C SHA and hashes, transition table, retry policy, command grammar/risk table, confirmation schema/security limits, local auth/API contracts, cancellation/recovery evidence, test counts, and measured mock duration. Regenerate PHASE_HANDOFF.md with Prompt 6.1 next and commit only BUILD_LEDGER.md as H.

Run uv run --frozen python scripts/phase_gate.py verify --phase 5 and git status --porcelain. Report C/H and actual results, then stop. Do not implement microphone capture, MCP, dashboard, or remote publication.
```

## Phase 6 — Native macOS Swift Voice Daemon

**Fresh-chat protocol:** Open a new chat and re-audit Phase 5 before touching capture. **Goal:** local speech recognition, reliable Unix-socket delivery, wake-word/PTT parity, and fail-closed half-duplex TTS without another inference runtime.

**Exact files created/modified:** `macos-voice/Package.swift`, `macos-voice/Package.resolved`, `macos-voice/Support/Info.plist`, `macos-voice/Sources/PhasePilotVoice/main.swift`, `macos-voice/Sources/PhasePilotVoice/AudioCapture.swift`, `macos-voice/Sources/PhasePilotVoice/VoiceActivityDetector.swift`, `macos-voice/Sources/PhasePilotVoice/Transcriber.swift`, `macos-voice/Sources/PhasePilotVoice/SocketServer.swift`, `macos-voice/Sources/PhasePilotVoice/VoiceProtocol.swift`, `macos-voice/Sources/PhasePilotVoice/CaptureGate.swift`, `macos-voice/Tests/PhasePilotVoiceTests/VoiceActivityDetectorTests.swift`, `macos-voice/Tests/PhasePilotVoiceTests/CaptureGateTests.swift`, `macos-voice/Tests/PhasePilotVoiceTests/SocketServerTests.swift`, `macos-voice/Tests/PhasePilotVoiceTests/TranscriberTests.swift`, `src/phasepilot/voice.py`, `src/phasepilot/tts.py`, `src/phasepilot/cli.py`, `src/phasepilot/server.py`, `src/phasepilot/config.py`, `src/phasepilot/models.py`, `src/phasepilot/errors.py`, `tests/test_voice_protocol.py`, `tests/test_voice_commands.py`, `tests/test_echo_guard.py`, `scripts/voice_smoke.py`, `README.md`, `.orchestrator/BUILD_LEDGER.md`. No other external SwiftPM dependency declaration beyond WhisperKit; its necessary transitive dependencies are inspected and locked.

**Exit criteria:** Python and compiled Swift tests pass; real socket interoperability and echo guard operate; offline fixture mode needs no microphone/model; a separate live M2 capture check proves speech readiness:

```sh
set -eu
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
swift build --package-path macos-voice
swift test --package-path macos-voice
uv run --frozen python scripts/voice_smoke.py --mode fixture
uv run --frozen python scripts/mock_smoke.py --max-seconds 5
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 6
```

After explicit local model setup and microphone authorization, run `uv run --frozen python scripts/voice_smoke.py --mode live`. The live script requires a human to say a displayed harmless phrase; it never requests FDA. Hardware acceptance is recorded separately from fixture coverage and is required for claiming voice-ready Phase 6 completion. CI has no physical microphone and does not fabricate that evidence.

### Prompt 6.1 — Kickoff & Previous-Phase Verification Audit

```text
Start Phase 6 in a new chat. Read prompts.md, AGENTS.md, BUILD_LEDGER.md and PHASE_HANDOFF.md; inspect branch/status/HEAD. Run uv run --frozen python scripts/phase_gate.py verify --phase 5 and independently audit all Phase 5 files, command/auth/state contracts, schemas, and tests. Verify the recorded C/H and actual disk agree, and that text commands already exercise the single router and confirmation service.

Run uv run --frozen ruff check ., uv run --frozen ruff format --check ., uv run --frozen mypy src scripts, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml, uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml, uv run --frozen python scripts/mock_smoke.py --max-seconds 5, and uv run --frozen phasepilot doctor --sandbox. Fix any previous-phase regression within its manifest and rerun the full gates before voice work. Require zero skipped/xfail/xpass results; never carry stale evidence forward.

Inspect macOS/architecture, Xcode CLT/Swift versions, /usr/bin/say availability, and WhisperKit's current package/release/API documentation. Select a released compatible version for macOS 14+ and the installed Swift toolchain; pin it and record provenance in the ledger. Declare only the WhisperKit package as a direct external dependency, inspect its transitive graph, and reject ONNX Runtime or optional server stacks. Apple Foundation, AVFoundation/AVFAudio, Accelerate, Darwin, and XCTest are platform libraries, not third-party dependencies.

Define socket ownership now: the Swift daemon is the sole server at Path.home()/.phasepilot/voice.sock; Python is the controller client. Both use versioned JSONL and a readiness handshake. A missing model/permission yields a typed unavailable state, with text CLI still operational. Microphone permission needs a usage description and an explicit prompt; do not request FDA, global Input Monitoring, or Accessibility permission for PTT. Do not pretend a SwiftPM executable automatically carries an Info.plist into its Mach-O image.

Report prerequisite results, chosen package/toolchain compatibility, and the implementation order. No capture/model download yet, no extra dependencies, no unrelated source, stubs, Any, or swallowed errors.
```

### Prompt 6.2 — SwiftPM Capture, RMS/VAD & Local WhisperKit

```text
Implement Phase 6's native audio path. Read prompts.md and verified Phase 5 interfaces. Modify only macos-voice/Package.swift, Package.resolved, Support/Info.plist, Sources/PhasePilotVoice/{main,AudioCapture,VoiceActivityDetector,Transcriber,CaptureGate}.swift, Tests/PhasePilotVoiceTests/{VoiceActivityDetectorTests,TranscriberTests,CaptureGateTests}.swift, and README.md. No Python changes in this slice and no external SwiftPM package other than WhisperKit.

Create a lightweight executable targeting .macOS(.v14) and pin a verified released WhisperKit dependency/product. Do not depend on its optional HTTP server or add ArgumentParser, ONNX Runtime, a Python speech daemon, or another VAD library. Parse the small argument set with typed native code. Embed NSMicrophoneUsageDescription from Support/Info.plist into the executable's __TEXT,__info_plist section via correct SwiftPM linker configuration, or a minimal verified executable wrapper if required by this toolchain. Prove the key exists in the built binary with a Mach-O inspection command. Check/request audio permission before opening the input device; denial must return a typed actionable status, not silence interpreted as success. No paid signing/notarization requirement for local development.

Implement AudioCapture with AVAudioEngine, explicit sample-rate/channel handling and AVAudioConverter to WhisperKit's required mono sample rate. Never block the real-time tap with disk/network/transcription. Transfer bounded PCM frames to a serial actor/queue; cap duration, queue size, and resident buffers; handle sample-rate/device changes, interruptions, zero frames, converter errors, and stop/restart cleanup. Default utterance cap is 15 seconds with a bounded pre-roll.

Implement VoiceActivityDetector.process(samples: [Float], sampleRate: Double) -> VADDecision using Accelerate vDSP RMS, an explicit dBFS floor, configurable threshold, separate start/stop hysteresis, minimum speech duration, silence hangover, and maximum utterance length. Define units and defaults in code/docs; reject NaN/Inf and invalid rates. Use synthetic PCM fixtures for silence, noise threshold crossings, short impulses, sustained speech-like energy, exact caps, and rate conversion. This is energy gating, not a claim of semantic speech detection.

Wrap WhisperKit behind a typed Transcriber interface with async transcribe of one bounded utterance. Use an explicitly selected small compatible local model/cache for M2; no network download in the audio callback or automatic cloud fallback. Provide a setup/list-models mode using the pinned library's actual catalog/API, and a cache-only normal mode. Record model identity/cache path and measured memory/latency locally without audio/prompt contents. Keep only one transcription active; release old buffers. Ignore results whose capture epoch was invalidated while awaiting transcription.

Use a fake transcriber only for deterministic unit tests, clearly separated from the real WhisperKit implementation. Tests cover permission-state routing, model missing/corrupt/load failure, malformed PCM, cancellation, buffer limits, VAD edges, and actor-safe capture gating. No force unwraps, try! or swallowed try? failures on security/lifecycle paths; no empty concrete stubs. Run swift build and swift test, inspect linked dependencies and embedded usage text, and record exact outcomes. Do not claim live recognition until the live acceptance script runs.
```

### Prompt 6.3 — Unix Socket Protocol, Wake-Word & PTT/Text Parity

```text
Implement Phase 6 transport and command integration. Read prompts.md and the real Swift capture/router contracts. Modify only macos-voice/Sources/PhasePilotVoice/{SocketServer,VoiceProtocol,main}.swift, Tests/PhasePilotVoiceTests/SocketServerTests.swift, src/phasepilot/voice.py, justified cli/server/config/models/errors wiring, tests/{test_voice_protocol,test_voice_commands}.py, scripts/voice_smoke.py, and README.md. No new dependencies or unrelated modules.

Swift owns ~/.phasepilot/voice.sock; use FileManager homeDirectoryForCurrentUser and Python Path.home(), never a username literal. Parent directory 0700, socket 0600, umask protection, same-UID peer checks using the platform's supported peer-credential API, and a singleton owner lock. Reject symlink parents, overlong sockaddr_un paths, an existing live listener, or a non-socket path. Unlink only a stale socket owned by this process/user after proving no active owner; shutdown removes only the inode it created. Do not give sandboxed project children access to this socket.

Define strict JSONL envelope version 1 with type, message_id, connection epoch, sequence, and payload. Python sends client_hello with supported version; Swift replies ready only after protocol/model/capture readiness, or unavailable with a typed reason. Both enforce 64 KiB maximum frame, 4 KiB utterance text, UTF-8, bounded queues, partial/coalesced frame parsing, monotonic per-connection sequence, unknown-type rejection, a handshake deadline, and backpressure. No raw audio in the socket protocol. Types: client_hello, ready, unavailable, utterance, capture_suspend, capture_suspended, capture_resume, capture_resumed, ptt_start, ptt_stop, error, shutdown. ACKs bind to the command message_id and capture epoch. A connection reset starts a new epoch and discards old frames/results; it never replays a command.

Wake mode accepts only a leading standalone case-insensitive Pilot token followed by a supported command. Pilot alone arms one short bounded command window; define timeout and reject incidental substrings such as autopilot. Keep the recognizer local and avoid transcription during silence. PTT bypasses the wake token but uses the exact same parse_command/CommandRouter as text; provide phasepilot voice ptt-start and ptt-stop for foreground controls and later UI keydown/up. Release/focus loss/disconnect has a maximum capture deadline so the mic cannot stay armed forever. No global keyboard hook or extra permissions. Every voice command, including confirmation/cancel, has phasepilot cmd text parity.

Only final utterances route commands; deduplicate message IDs and never feed partial hypotheses or TTS transcripts into execution. Emit bounded scrubbed transcript events; confirmation utterances become a fixed confirmation-received event without digits. Do not persist raw audio by default. Surface microphone/model/connection failures to status while leaving text commands available.

Build a fixture mode that uses the real compiled Swift process/socket and deterministic synthetic transcriber output, without microphone/model download. scripts/voice_smoke.py must exercise Python/Swift handshake, fragmentation, utterance dispatch, duplicate suppression, disconnect/reconnect, permissions, and graceful shutdown. Test malicious JSON, invalid peer/permissions, oversized frames, version mismatch, out-of-order ACKs, wrong wake words, PTT timeouts, and Tier 2 voice/text equivalence. Run Python checks and swift build/test. No stubs, Any, swallowed errors, unbounded buffers, or unrelated changes.
```

### Prompt 6.4 — Half-Duplex TTS, Cooldown & Live Voice Acceptance

```text
Finish Phase 6 echo protection. Read prompts.md and actual voice protocol/capture gate. Modify only src/phasepilot/tts.py, src/phasepilot/voice.py, narrowly required server/cli wiring, macos-voice/Sources/PhasePilotVoice/{CaptureGate,AudioCapture,Transcriber,SocketServer,main}.swift, Tests/PhasePilotVoiceTests/CaptureGateTests.swift, tests/test_echo_guard.py, scripts/voice_smoke.py, and README.md. No new dependency or unrelated modules.

Implement TTSCoordinator.speak(text: str) -> SpeechResult. Serialize speech. Before spawning /usr/bin/say, send capture_suspend with a new epoch, await the matching capture_suspended ACK, flush pre-roll/buffers, and invalidate in-flight transcription. If ACK fails, do not speak; return text-only feedback. Supply bounded text through stdin/argv-safe handling, never shell expansion. Track the actual say subprocess completion, timeout, cancellation, and failure, not an estimated audio duration.

Keep capture paused/ignored throughout speech and for a full 300 ms monotonic cooldown after process completion. The Swift capture gate must reject both PCM and late transcript callbacks during muted/cooldown epochs. Resume only with a matching explicit capture_resume/capture_resumed exchange after the cooldown. Never route the spoken confirmation code as mic input. A disconnect, controller crash, overlapping speak request, stale ACK, or unexpected say exit leaves the gate safely muted until a new handshake/recovery completes. Ensure the daemon can recover from abandoned mute state through authenticated reconnect without blindly reopening capture during possible speech. No external say instances are controlled; the invariant covers PhasePilot-owned TTS.

Implement deterministic fake-clock/process tests for suspend-before-spawn ordering, no TTS when ACK missing, simultaneous speak, delayed transcription, cancellation, killed say, socket loss, stale epochs, exactly-before/at/after 300 ms, and shutdown. Add a compiled Swift integration test where fixture audio/transcripts arrive during speech and cooldown: command count must stay zero. Use events/deadlines rather than arbitrary sleeps in tests; one real bounded timing observation may supplement fake-clock proof.

Complete scripts/voice_smoke.py --mode live: verify an installed local model and microphone permission, ask a human to say Pilot status, prove the actual WhisperKit result routes to harmless status, exercise PTT, and run repeated TTS/echo-guard trials while counting routed commands. Include one controlled Tier 2 challenge against a disposable action and test wrong/correct spoken digits, never a real destructive action. Record actual model/tool versions, recognition result, latencies, peak memory observation, no-echo counts, and failures without retaining raw audio or codes. If permission/hardware/model is unavailable, return a nonzero typed blocker and leave live acceptance unverified. Do not replace it with fixture output.

Run full Python checks, swift build, swift test, fixture smoke, mock smoke, and live acceptance on the M2 when prerequisites are present. Document explicit cache/download setup, microphone-only permission, quiet text fallback, and measured limits. No claims of universal speech accuracy, no FDA, no ONNX Runtime, no stubs/Any, and no swallowed errors.
```

### Prompt 6.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Close Phase 6. Read prompts.md and cold-audit every Swift/Python voice file, SwiftPM resolution, usage description, socket/protocol schema, capture/recognition lifecycle, command mapping, and test. Verify only WhisperKit is directly external, no ONNX/server bloat, macOS deployment target remains 14+, credentials never enter audio/voice logs, and text parity is complete. Review mic permission denial, socket ownership, backpressure, PTT termination, epoch invalidation, say ownership, and the actual 300 ms cooldown.

Write a short remediation plan for gaps, implement fixes within Phase 6's allowlist or precisely reproduced prior regressions, and add failure-path tests. Do not weaken tests, add unrelated dependencies, hide Swift concurrency warnings, use empty stubs/Any, swallow exceptions, or substitute fixture recognition for live evidence.

Run uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; swift build --package-path macos-voice; swift test --package-path macos-voice; uv run --frozen python scripts/voice_smoke.py --mode fixture; uv run --frozen python scripts/mock_smoke.py --max-seconds 5; git diff --check. Require zero skipped/xfail/xpass/flaky tests in Python and no skipped/failing Swift tests. Inspect the built binary's embedded microphone usage text and dependency graph. Run and record uv run --frozen python scripts/voice_smoke.py --mode live; absent actual microphone/WhisperKit evidence means voice-ready acceptance remains blocked, not passed.

After all required gates pass create implementation commit C excluding BUILD_LEDGER.md and runtime/audio/model artifacts. Run uv run --frozen python scripts/phase_gate.py record --phase 6 --junit .orchestrator/pytest.xml. Record exact C SHA/file hashes, Swift package resolution and deployment target, socket ownership/protocol, readiness and capture-epoch contracts, TTS/cooldown guarantees, Python/Swift counts, real fixture interoperability, live M2 evidence, and measured resource limits. Regenerate PHASE_HANDOFF.md with Prompt 7.1 next; commit only BUILD_LEDGER.md as H.

Run uv run --frozen python scripts/phase_gate.py verify --phase 6 and git status --porcelain. Report C/H, exact Python/Swift results, and live/fixture boundaries, then stop. No dashboard/MCP/CI implementation or push.
```

## Phase 7 — Official MCP, Local SSE Dashboard, End-to-End Integration & CI Hardening

**Fresh-chat protocol:** Open the final fresh chat and independently re-audit Phase 6. **Goal:** standards-compliant controls, an entirely local dashboard, and an honest end-to-end release gate on Apple Silicon.

**Exact files created/modified:** `src/phasepilot/mcp_server.py`, `src/phasepilot/events.py`, `src/phasepilot/ui.html`, `src/phasepilot/server.py`, `src/phasepilot/auth.py`, `src/phasepilot/cli.py`, `src/phasepilot/commands.py`, `src/phasepilot/telemetry.py`, `src/phasepilot/models.py`, `src/phasepilot/config.py`, `src/phasepilot/errors.py`, `pyproject.toml`, `uv.lock`, `.github/workflows/phasepilot-safety.yml`, `tests/test_mcp.py`, `tests/test_sse.py`, `tests/test_dashboard.py`, `tests/test_e2e.py`, `tests/test_release_contract.py`, `scripts/e2e_smoke.py`, `scripts/release_check.py`, `scripts/phase_gate.py`, `README.md`, `.orchestrator/BUILD_LEDGER.md`. Earlier files may be changed only for recorded, reproduced integration regressions within their original manifests.

**Exit criteria:** official SDK clients work over both transports; browser stays offline/local, safe and responsive; actual Git/kernel/controller/compiled-voice fixture E2E passes; runtime packaging works without paid providers/TraceGuard; CI asserts ARM64 and runs real isolation:

```sh
set -eu
uv sync --frozen --group dev
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen mypy src scripts
uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml
uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml
swift build --package-path macos-voice
swift test --package-path macos-voice
uv run --frozen python scripts/mock_smoke.py --max-seconds 5
uv run --frozen python scripts/voice_smoke.py --mode fixture
uv run --frozen python scripts/e2e_smoke.py
uv build
uv run --frozen python scripts/release_check.py
git diff --check
uv run --frozen python scripts/phase_gate.py verify --phase 7
```

Python Playwright and its Chromium test browser are test-only dependencies installed explicitly before the dashboard suite (`uv run --frozen playwright install chromium`). The application itself never downloads frontend code, fonts, icons, scripts, or styles. Network-free acceptance starts after development dependencies/browser/model artifacts have been provisioned.

### Prompt 7.1 — Kickoff & Previous-Phase Verification Audit

```text
Start Phase 7 in a fresh chat. Read prompts.md, AGENTS.md, BUILD_LEDGER.md and PHASE_HANDOFF.md; inspect branch/status/HEAD. Run uv run --frozen python scripts/phase_gate.py verify --phase 6 and audit all Phase 6 files/contracts/protocol schemas/tests and dependency resolution against disk and exact C/H. Confirm actual live M2 speech evidence exists separately from fixture tests and macOS 14+ remains the deployment target.

Run uv run --frozen ruff check ., uv run --frozen ruff format --check ., uv run --frozen mypy src scripts, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml, uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml, swift build --package-path macos-voice, swift test --package-path macos-voice, uv run --frozen python scripts/voice_smoke.py --mode fixture, uv run --frozen python scripts/mock_smoke.py --max-seconds 5, and uv run --frozen phasepilot doctor --sandbox. Inspect exact zero-skip totals. Reproduce and fix earlier regressions within their manifests before adding integrations; update evidence and never treat a stale handoff as authority.

Read the current official Python mcp SDK release docs and installed-compatible examples for Streamable HTTP, stdio, lifespan, client negotiation, typed tools, and transport security. Choose and lock a supported stable release, recording which major-version API is used; do not mix v1 FastMCP settings with v2 MCPServer signatures. SDK owns protocol negotiation, headers, sessions, and framing; do not hardcode a guessed protocol date or build a lookalike HTTP API.

Confirm the operator-approved CI target is macos-15 ARM64 because macos-14 hosted runners were retired. Recheck current GitHub runner availability and action/toolchain compatibility. Keep minimum application deployment macOS 14; document the difference between CI host version and minimum runtime certification. Account-free mock tests and real Seatbelt/Swift fixture tests must run without cloud credentials, paid runners, microphone, or weights. Public standard runner usage can be free; private repository quotas must not silently enable paid overages.

Report SDK/runner choices and exact integration sequence. No dashboard scaffolding, MCP implementation, new dependencies, or remote publication in this kickoff. No stubs, Any, swallowed errors, or fabricated platform guarantees.
```

### Prompt 7.2 — Official MCP Transports & Authorization

```text
Implement Phase 7 MCP using the official Python mcp package. Read prompts.md and actual controller/router/auth contracts plus version-specific official SDK documentation. Modify only src/phasepilot/mcp_server.py, necessary server/auth/cli/commands/models/errors wiring, pyproject.toml/uv.lock, tests/test_mcp.py, and README.md. Approved new runtime dependency: mcp. Do not add the unrelated third-party fastmcp package, a custom JSON-RPC stack, or an extra backend service.

Expose precisely typed tools get_phase_status(phase_id: str | None = None) -> PhaseStatusView, trigger_next_phase(request_id: str) -> CommandOutcome, and rollback_phase(phase_id: str, request_id: str) -> CommandOutcome. Validate inputs strictly; annotations such as readOnlyHint/destructiveHint inform clients but do not authorize effects. Status returns scrubbed state. Trigger uses the existing router, deduplication, and Tier 1 controls. Rollback creates an action-bound Tier 2 request and returns confirmation_required plus challenge ID and safe action summary, never the code. Only the separate human CLI/voice confirmation channel consumes the code and performs the rollback. MCP has no confirmation-code retrieval or confirm tool. An agent cannot self-approve by choosing a different source string.

Mount the SDK's Streamable HTTP ASGI application at a deliberate single /mcp endpoint on the existing 127.0.0.1:8430 FastAPI server. Follow the pinned SDK's actual mounting/lifespan API, explicitly starting and closing its session manager under the main lifespan. Avoid /mcp/mcp path mistakes. Use SDK-owned negotiation/session handling and standard HTTP Authorization: Bearer for preconfigured local clients. Configure version-appropriate transport Host/Origin protection and bounded request/session resources. Do not create custom MCP auth/version headers, invent protocol dates, or conflate dashboard SSE with the MCP transport. No wildcard CORS or network bind.

Implement phasepilot mcp --transport stdio as an SDK stdio server whose tools proxy to the already running authenticated controller through typed local calls. It must not start another scheduler or bypass state locks. Stdout is exclusively SDK protocol frames; diagnostics go to scrubbed stderr. Missing controller/auth yields a typed tool error. Ensure shutdown cancels outstanding calls and closes transports. HTTP and stdio tools share semantics, authorization, schemas, and idempotency.

Test with the pinned official SDK client, not only handcrafted requests: negotiate/connect, list tools, inspect JSON schemas, call status/next/rollback, obtain structured errors, disconnect, reconnect, cancel, and shut down. Test both real stdio subprocesses and a real loopback Streamable HTTP server; cover lifecycle errors, invalid protocol negotiation, unauthorized bearer, malicious Host/Origin, oversized body, duplicate requests, pending confirmation, no code leakage, and failure to self-confirm. Use SDK-specified headers generated by its client. Run full Python checks plus swift build/test. No fake protocol, Any, stubs, swallowed errors, or unrelated changes.
```

### Prompt 7.3 — Zero-Build Dashboard, Secure Sessions & SSE

```text
Implement Phase 7's local dashboard and events. Read prompts.md and actual server/auth/telemetry/router contracts. Modify only src/phasepilot/{ui.html,events.py}, justified server/auth/cli/telemetry/models/config wiring, pyproject.toml/uv.lock for approved dev-only playwright, tests/{test_sse,test_dashboard}.py, and README.md. No frontend package.json, bundler, CDN, framework, remote font/icon, or additional runtime dependency.

Serve one packaged HTML/CSS/JS file at http://127.0.0.1:8430/ui. Build a clear accessible interface for phase progress, next/pause/resume/retry, current backend/capability, redacted final voice transcripts, sandbox verdicts, recent spans, reconnect/empty/error states, and pending human confirmation instructions. Use native responsive layout, system fonts, semantic buttons/labels, keyboard focus, reduced-motion support, and a compact single-column mobile layout. All dynamic text uses textContent or safe DOM construction, never innerHTML from messages. Plain JS gets explicit JSDoc data shapes and runtime validation; no inferred untyped API objects. No implementation jargon in ordinary UI flows.

Implement GET /api/events as dashboard SSE, separate from MCP. Emit id/event/data frames using SQLite-assigned monotonic IDs and already scrubbed bounded payloads. Support Last-Event-ID replay with bounded retention, heartbeat, disconnect cancellation, bounded per-client queues, and explicit resync-required events when the cursor is expired or a slow consumer loses events. Reconnect first fetches a state snapshot with revision/event cursor then resumes without silently losing intervening events. Persist minimal metadata only; no raw prompts/audio/code or confirmation digits. A database outage produces a visible degraded state, not a fabricated successful span.

Implement phasepilot ui to mint a one-use short-lived browser bootstrap nonce via the authenticated CLI and open /ui with that nonce in the URL fragment. The page immediately removes the fragment from history and exchanges the nonce through a same-origin POST for an HttpOnly SameSite=Strict scoped session cookie. Never expose the long-lived control bearer to browser storage, URLs, or HTML. In loopback HTTP development do not claim a Secure cookie was sent if the browser rejects it; test the actual cookie behavior. SSE uses the same session cookie. Enforce exact Origin for mutations, Host allowlisting, no cross-origin data reads, nonce expiry/replay checks, and bounded session lifetime. No automatic login based only on being localhost.

Read-only status/next controls call existing authorized routes; UI never accepts/returns a Tier 2 code through an agent-facing endpoint. Display instructions for human CLI/voice confirmation. PTT controls use pointer/key start/end plus blur/disconnect cleanup and the same voice controller. Authentication does not permit an arbitrary caller to assert human provenance. Set a restrictive CSP with hashes for the static inline script/style, connect-src self, frame-ancestors none, base-uri none, object-src none, and no unsafe-inline/eval; maintain hashes when the file changes. Private responses use no-store and nosniff.

Playwright tests run a real server and Chromium through Python: all requests must stay on allowed loopback origins, assets work offline, narrow/wide viewports have no horizontal overflow, keyboard controls work, SSE visibly updates actual phase state, reconnect/resync works, empty/error/auth states render, PTT releases correctly, and injected HTML/script text is inert. Check computed/semantic DOM behavior and console/network errors, not screenshots alone. Test stale nonce, Origin attacks, slow SSE client/backpressure, code/secret sentinels, and packaged resource loading. Run Python checks, browser tests, swift build/test, and mock smoke. No fake UI data, Any, stubs, swallowed errors, or unrelated edits.
```

### Prompt 7.4 — Full E2E, Package Verification & Apple Silicon CI

```text
Implement Phase 7's integration and CI gates. Read prompts.md and the complete verified interfaces. Modify only .github/workflows/phasepilot-safety.yml, tests/{test_e2e,test_release_contract}.py, scripts/{e2e_smoke,release_check,phase_gate}.py, justified packaging settings/lockfile, README.md, and recorded minimal integration regressions in their owning files. Add no new dependency beyond the approved set; no Docker, microservices, frontend toolchain, or paid service.

Implement e2e_smoke.py with a temporary managed Git project, actual controller process, deterministic mock planner/worker, real worktree/guard/Seatbelt verification/merge, compiled Swift voice fixture process/socket, official SDK MCP clients, and a local browser session. Prove status via CLI/MCP/UI, a voice-fixture next command, one successful candidate merge, a forbidden-path/secret/symlink rejection, timeout/retry breaker, SSE update/reconnect, TTS echo suppression, Tier 2 wrong/expired/replayed/correct confirmation on a harmless disposable rollback, and restart reconciliation. Assert exact tree/ref/state outcomes and no stray processes/sockets. Fixture recognition is labeled fixture recognition; it does not replace Phase 6 live acceptance.

Implement release_check.py to validate production packaging/resources, strict dependency constraints, no mandatory TraceGuard/Codex/cloud auth, configured free defaults, no remote UI assets, no unresolved placeholders/security bypasses, recorded contract/ancestry consistency, and installed CLI behavior in an isolated uv environment. Before the Phase 7 closeout commit, permit only declared active-phase deltas from the last recorded manifest; final exact Phase 7 blob verification runs after C/H. Build wheel/sdist, install the wheel through uv into a temporary environment, and test doctor and resource access from outside the repository. Disable source-tree PYTHONPATH leakage. Avoid scanning entire external directories; inspect the explicit tracked source/test/package manifest. A string scan is only a supplementary gate; inspect behavior too.

Create .github/workflows/phasepilot-safety.yml with runs-on: macos-15 as explicitly approved, and an immediate uname -m assertion for arm64. Pin actions to real verified commit SHAs, record their release provenance in comments, set least permissions contents: read, checkout persist-credentials false, bounded job timeout/concurrency, no pull_request_target for untrusted code, and no required secrets. Use uv for Python 3.12 and locked installation; install test-only Chromium explicitly; resolve locked SwiftPM dependencies and build/test with the installed compatible toolchain. Cache only dependency artifacts keyed by lockfiles/toolchain; never cache credentials, runtime state, model weights by default, or test-success artifacts as evidence.

CI runs Ruff check/format, mypy, uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml and strict zero-skip validation, swift build/test, mock smoke under five seconds, voice fixture smoke, full E2E, wheel/release checks, and real uv run --frozen phasepilot doctor --sandbox/isolation probes. Missing sandbox, wrong architecture, missing tests/browser, or unsupported toolchain is a failure, not a skipped job/continue-on-error. Cloud/live microphone checks remain separate manual evidence with no skipped pytest cases. Upload only bounded scrubbed JUnit/diagnostic artifacts with retention limits; scrub screenshots/transcripts and never upload state/SQLite/WAL/auth/code/raw audio.

Document $0 operation and CI boundaries: standard public GitHub runners are free; private minutes are quota-limited, so do not enable paid overages or larger runners. Maintain macOS 14+ application compatibility but do not call a macOS 15 job proof of a macOS 14 hardware run. Record local workflow-equivalent results and label hosted CI unobserved until an actual authorized push/run produces evidence; this prompt does not authorize pushing.

Run the entire Phase 7 command suite, inspect failures, repair only justified integration defects, and rerun affected gates then the required suite. No invented CI run URLs, fake live results, stubs, Any, skipped/flaky tests, or swallowed errors.
```

### Prompt 7.5 — Phase Closeout Audit, Gap Remediation & Handoff Lock

```text
Perform the final PhasePilot cold-eyes closeout. Read prompts.md and audit every Phase 7 file plus all seven phases' requirements against actual implementation and tests. Verify free default setup, optional adapters, typed contracts, ledger/recovery, secret scrubbing, real kernel isolation, no nested Seatbelt, immutable guarded merges, bounded retries, human Tier 2 gate, voice/PTT/text parity, local WhisperKit dependency graph, TTS/cooldown, official MCP transports, local authenticated dashboard/SSE, packaging, and ARM64 CI configuration. Do not equate green mocks with live provider/microphone/platform proof.

Write a concise remediation plan for each gap, fix it in its owning phase's allowed files, add meaningful regression coverage, and record any unavoidable external acceptance blocker explicitly. No unrelated refactor, unapproved dependency, altered requirement without operator decision, stubbed security check, Any, broad swallowed error, or weakened/omitted/flaky test. The only runner substitution already approved is macos-15 ARM64 while keeping macOS 14+ support.

Run uv sync --frozen --group dev; uv run --frozen ruff check .; uv run --frozen ruff format --check .; uv run --frozen mypy src scripts; uv run --frozen pytest -v --junitxml=.orchestrator/pytest.xml; uv run --frozen python scripts/phase_gate.py check-results --junit .orchestrator/pytest.xml; swift build --package-path macos-voice; swift test --package-path macos-voice; uv run --frozen python scripts/mock_smoke.py --max-seconds 5; uv run --frozen python scripts/voice_smoke.py --mode fixture; uv run --frozen python scripts/e2e_smoke.py; uv build; uv run --frozen python scripts/release_check.py; git diff --check. Require zero skips/xfails/xpasses, zero Swift skips/failures, no rerun-to-hide-flake behavior, and exact actual counts/durations. Validate real prior/live free-backend and M2 microphone evidence; rerun when relevant code changed. Keep hosted CI and macOS 14 runtime certification explicitly unobserved unless actually executed.

After required local gates pass create implementation commit C from reviewed source/tests/docs/workflow/lockfiles, excluding BUILD_LEDGER.md and runtime artifacts. Run uv run --frozen python scripts/phase_gate.py record --phase 7 --junit .orchestrator/pytest.xml, preserving all phase evidence. Record exact C SHA/hash manifest, final stable public interfaces/schema versions, SDK/Swift/provider versions, test counts, mock timing, real OS/Git/MCP/browser/voice-fixture evidence, separate live evidence, and any external certification limits. Regenerate PHASE_HANDOFF.md as an operations handoff with startup/shutdown, model setup, text/voice/UI/MCP use, recovery, and the exact remaining publication steps. Commit only BUILD_LEDGER.md as H.

Run uv run --frozen python scripts/phase_gate.py verify --phase 7, git diff --check, and git status --porcelain. Inspect ignored generated artifacts for credentials and remove only task-created disposable fixtures; retain deliberate private runtime state. Report C/H, actual tests, runnable startup commands, and a calibrated readiness verdict that separates locally verified behavior from unobserved hosted CI/macOS 14 execution. Stop. Do not push, publish, deploy, spend money, or send messages without an explicit subsequent instruction.
```

## Implementation reference sources

These links anchor version-sensitive decisions; each relevant kickoff must check the installed/locked version rather than copy an obsolete API. They are references, not instructions overriding this blueprint.

- Gemini headless invocation and cached authentication: [headless mode](https://geminicli.com/docs/cli/headless/), [authentication](https://geminicli.com/docs/get-started/authentication/). Free OAuth eligibility and quota vary; no fixed quota is promised.
- Gemini tool restrictions/configuration must be enforced by the installed CLI: [configuration reference](https://geminicli.com/docs/reference/configuration/), [policy engine](https://geminicli.com/docs/reference/policy-engine/). Do not confuse an approval bypass list with a tool-denial policy.
- Local adapters use the actual server contracts: [Ollama chat API](https://docs.ollama.com/api/chat), [MLX LM project](https://github.com/ml-explore/mlx-lm). Loopback and model-locality constraints here are PhasePilot policy.
- Optional Codex uses its supported native sandbox and configuration: [Codex security](https://developers.openai.com/codex/security/), [configuration reference](https://developers.openai.com/codex/config-reference/). Safe read-only mode alone does not imply tools are disabled.
- WhisperKit's upstream repository currently redirects to the Argmax Swift project; choose the WhisperKit product and inspect its resolved graph: [WhisperKit upstream](https://github.com/argmaxinc/WhisperKit), [current package manifest](https://raw.githubusercontent.com/argmaxinc/WhisperKit/main/Package.swift). Only the WhisperKit package is a direct external dependency of PhasePilot's voice executable; transitive Swift packages must be disclosed.
- macOS microphone authorization requires a usage description and permission: [Apple capture authorization](https://developer.apple.com/documentation/bundleresources/requesting-authorization-for-media-capture-on-macos). This does not require Full Disk Access.
- MCP implementation comes from the [official Python SDK](https://github.com/modelcontextprotocol/python-sdk), with the pinned version's [ASGI lifecycle guidance](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/run/asgi.md) and [transport security guidance](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/run/deploy.md). Let the SDK implement its supported protocol rather than hardcoding dates or headers.
- CI runner facts: [GitHub runner reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners), [macOS 14 retirement](https://github.com/actions/runner-images/issues/13518). The operator-approved replacement is macos-15 ARM64.
