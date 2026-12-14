# PhasePilot

Architectural blueprint and 7-phase, 35-prompt engineering specification for a macOS ARM64 local autonomous development orchestrator.

> **Repository Scope:** This repository currently contains the complete design and build specification ([prompts.md](prompts.md)) rather than implemented application source code. No runnable runtime, build artifact, or test suite exists in this repository yet.

## Planned Architecture (Spec Overview)

The blueprint in [prompts.md](prompts.md) organizes implementation into 7 incremental phases (`35` structured prompts):

1. **Phase 1 — Bootstrap, Typed Models & Atomic State Ledger:** Strict Pydantic settings, owner-only `.orchestrator` runtime state locking, secret scrubbing, and SQLite telemetry.
2. **Phase 2 — macOS Seatbelt Sandbox Runner:** Default-deny `/usr/bin/sandbox-exec` kernel isolation, stripped command environment, and adversarial isolation tests.
3. **Phase 3 — Isolated Git Worktree Engine:** Safe worktree lifecycle, diff/symlink security guard, and verification attestation before merge.
4. **Phase 4 — Pluggable Planner & Worker Backends:** Strict schema adapters for local Ollama/MLX, Gemini CLI, and optional Codex workers.
5. **Phase 5 — Interval Loop, Circuit Breaker & Risk-Tiered Router:** Task spec CLI (`phasepilot init`, `phasepilot serve`), retry budgets, and bounded confirmation codes.
6. **Phase 6 — Native macOS Swift Voice Daemon:** Local audio capture, WhisperKit transcription, wake-word / push-to-talk parity, and TTS integration.
7. **Phase 7 — MCP Server, Local SSE Dashboard & CI Hardening:** End-to-end integration and GitHub Actions macOS ARM64 runner checks.

## Target Environment (From Spec)

- **Host:** macOS 14+ (Apple Silicon ARM64)
- **Toolchains:** Python 3.12+ (`uv`), SwiftPM (Phase 6), `pnpm` (optional JS CLIs)

## Contents

- [`prompts.md`](prompts.md) — Complete 7-phase architectural contract, schemas, security boundaries, and 35 copy-paste implementation prompts.

## Using the Blueprint

Follow the **Operator Quick Start** in [prompts.md](prompts.md) to clone the specification into an isolated workspace (`~/AgentWorkspace/PhasePilot`) and execute each phase sequentially with verification closeouts.

## Limitations & Hosting Notes

- Specification-only repository; no executable application or automated tests exist yet.
- Not applicable for web deployment.
