---
name: codex-executor
description: >-
  Orchestrate Codex CLI (`codex exec`) as an execution worker while retaining
  scoping and verification. Trigger when delegating bounded implementation,
  debugging, code review, or parallel worktree edits to Codex in any project
  directory.
---

# Codex Executor

Run `codex exec` non-interactively as a bounded execution worker. The orchestrator owns task scoping, sandbox selection, and independent verification; Codex owns isolated execution inside the granted boundary. Only external orchestrator agents invoke this skill—never recurse into `codex exec` from inside a Codex worker session.

## Workflow

1. **Scope**: Define `target_dir` (defaulting to the current workspace root), task objective, editable file boundary (or read-only scope), sandbox mode, any optional flags (`--model`, `-c service_tier=fast`), and the exact verification command (or clean-tree check for read-only tasks). Record a pre-dispatch `git status --porcelain` baseline if the tree already has uncommitted edits.
   - *Done when*: Target directory, every allowed path, sandbox mode, baseline state, and pass/fail check are explicit in the brief.
2. **Dispatch**: Create an isolated per-run directory (`run_dir=$(mktemp -d "${TMPDIR:-/tmp}/codex-exec.XXXXXX")`) and write `$run_dir/brief.md`, then invoke `codex exec` via stdin (`- < "$run_dir/brief.md"`) with `-C "$target_dir"`, `-o "$run_dir/out-1.txt"`, and `--json > "$run_dir/events-1.jsonl" 2> "$run_dir/err-1.txt"` so the session ID and diagnostics are captured. Add `--skip-git-repo-check` when `$target_dir` is outside a Git repository.
   - *Done when*: The `codex exec` process exits and its exit status, `out-1.txt`, `events-1.jsonl`, and `err-1.txt` are captured.
3. **Verify**: Check exit status `0`, read `$run_dir/out-1.txt`, and inspect `$run_dir/err-1.txt` for sandbox denials, timeouts, or errors, then inspect the workspace directly against the pre-dispatch baseline:
   - *Edit tasks*: Check `git status` and `git diff` (or inspect files directly outside Git), revert or remediate any out-of-scope edits, and run the verification command yourself in `$target_dir`.
   - *Read-only tasks*: Confirm `git status --porcelain` matches the pre-dispatch baseline.
   - *Done when*: Exit status is `0`, no unaddressed errors or out-of-scope edits remain (matches baseline for read-only), and the verification command passes after the final edit.
4. **Resume or Clean Up**: When verification reveals gaps (cap at 2 follow-up turns before escalating), extract `session_id=$(jq -er 'select(.type=="thread.started") | .thread_id' "$run_dir/events-1.jsonl" | head -n 1)` and continue that exact worker context from `$target_dir` using `codex exec resume "$session_id"` (prefer the explicit session ID over `--last` to avoid races when concurrent workers share `$target_dir`; `resume` has no `-C` flag). Write `$run_dir/delta-2.md` and capture to `out-2.txt` / `events-2.jsonl` / `err-2.txt` so Turn 1 logs stay intact, then repeat Step 3. Remove `$run_dir` before reporting completion.
   - *Done when*: Target directory contains only intended changes, `$run_dir` is removed, and all checks pass.

## Dispatch Modes

Pick the minimal flags matching the task (consult `codex exec --help` for full options):

| Task shape | Flags to include |
| --- | --- |
| Read-only analysis or review | `-s read-only --ephemeral` |
| Single-task directory edits | `-s workspace-write` |
| Concurrent edits on the same Git repo | `-s workspace-write --worktree` |
| Target directory without `.git` | `--skip-git-repo-check` |
| Fast service tier (optional, when supported) | `-c service_tier=fast` |
| Model override | `-m <model>` |
| Structured machine-readable return | `--output-schema <schema.json> -o <result.json>` |

## Shell Invocation (`zsh` / `bash`)

Create an isolated per-run directory and pass briefs via stdin redirection to avoid shell quoting issues, capturing the final message, JSONL events (for `thread_id`), and stderr separately:

```zsh
run_dir=$(mktemp -d "${TMPDIR:-/tmp}/codex-exec.XXXXXX")
codex exec -C "$target_dir" -s workspace-write --json -o "$run_dir/out-1.txt" - < "$run_dir/brief.md" > "$run_dir/events-1.jsonl" 2> "$run_dir/err-1.txt"
```

Add `--skip-git-repo-check` when `$target_dir` is outside a Git repository. For read-only tasks, swap `-s workspace-write` for `-s read-only --ephemeral` (omitting `--json` if no follow-up is needed).

For follow-up iterations on the exact worker session, extract `thread_id` and run `resume` from `$target_dir`:

```zsh
session_id=$(jq -er 'select(.type=="thread.started") | .thread_id' "$run_dir/events-1.jsonl" | head -n 1)
cd "$target_dir" && codex exec resume "$session_id" --json -o "$run_dir/out-2.txt" - < "$run_dir/delta-2.md" > "$run_dir/events-2.jsonl" 2> "$run_dir/err-2.txt"
```

Use `--last` in place of `"$session_id"` only when a single worker ran in `$target_dir` without `--json`.
