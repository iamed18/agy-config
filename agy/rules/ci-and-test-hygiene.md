---
trigger: model_decision
description: Pre-push verification, CI failure/rerun discipline, and cross-platform race-free test rules; read before writing tests, pushing/creating PRs, or rerunning failed CI.
---

# CI & Test Hygiene

- **Verify before pushing:** Run local lint/format/unit/script checks before `git push` or `gh pr create`. Check platform-gated code (`#[cfg(...)]`, mobile/Windows) via target or remote verification when available; otherwise explicitly audit for strict flags (`-Werror`, `-D warnings`) and note the gap.
- **No blind CI reruns:** Read the failing job log first (via the Jobs API if the run is still in progress). Fix in-repo test races or flakes before merging instead of bypassing with `gh run rerun`; never rerun an un-rebased commit missing a merged fix. Cap reruns at 1 per run ID, only for external infra faults.
- **Broadcast swarm pitfalls:** When one branch hits a cross-OS or harness failure, warn sibling workers and audit open branches before they push.
- **Race-free, cross-OS tests:** Never mutate process-global env vars (`set_var`/`remove_var`) in parallel tests (inject config or use a subprocess); await bounded timeouts or rendered UI rows after async I/O/state updates (no bare `try_acquire()`/immediate clicks); avoid Windows-illegal path chars (`<>:"/\|?*`) in cross-OS tests; accept `ConnectionAborted`/`10053` on large pre-body HTTP rejections; pass opaque CLI tokens as `--flag=<val>`.
