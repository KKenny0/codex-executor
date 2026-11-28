---
name: codex-executor
description: >-
  Orchestrate Codex CLI (`codex exec`) as an execution worker while retaining
  scoping and verification. Trigger when delegating bounded implementation,
  debugging, code review, or parallel worktree edits to Codex in any project
  directory.
---

# Codex Executor

Run `codex exec` non-interactively in Fast mode (`-c service_tier=fast`) as the execution worker for bounded tasks. The orchestrator owns task scoping, sandbox selection, and independent verification; Codex owns isolated execution inside the granted boundary. Only orchestrator agents invoke this skill—never recurse into `codex exec` from inside a Codex worker session.

## Workflow

1. **Scope**: Define the target directory (`target_dir`, defaulting to the current workspace root), task objective, editable file or directory boundary, sandbox mode, and exact verification command.
   - *Done when*: Target directory, every allowed path, constraint, and pass/fail check is explicit in the brief.
2. **Dispatch**: Write the brief to a temporary file outside tracked source directories (e.g., `/tmp/`), then invoke `codex exec` via stdin with `-c service_tier=fast`, `-C "$target_dir"`, and `-o "$out_path"`. Add `--skip-git-repo-check` when `$target_dir` is not inside a Git repository.
   - *Done when*: The `codex exec` process exits and its output file (or JSONL stream) is captured.
3. **Verify**: Inspect changes directly (`git status` and `git diff` in a Git repo; direct file inspection in a non-Git directory), then run the verification command yourself in `$target_dir`.
   - *Done when*: Every modified file is accounted for within the scoped boundary and the verification command passes after the final edit.
4. **Resume or Clean Up**: When verification reveals gaps, continue the same worker context from `$target_dir` using `codex exec resume -c service_tier=fast --last` (or an explicit session ID, because `resume` has no `-C` flag and filters `--last` by current working directory), supplying exact failure evidence, then repeat Step 3. Remove any temporary brief or output files before reporting completion.
   - *Done when*: Target directory contains only intended changes, temporary files are removed, and all checks pass.

## Dispatch Modes

Always include `-c service_tier=fast` for both `codex exec` and `codex exec resume` unless the user explicitly asks to disable Fast mode. Pick the minimal additional flags matching the task (consult `codex exec --help` for additional flags):

| Task shape | Flags to include |
| --- | --- |
| Read-only analysis or review | `-s read-only --ephemeral` |
| Single-task directory edits | `-s workspace-write` |
| Concurrent edits on the same Git repo | `-s workspace-write --worktree` |
| Target directory without `.git` | `--skip-git-repo-check` |
| Structured machine-readable return | `--output-schema <schema.json> -o <result.json>` |
| Event-level execution trace | `--json` |

## Shell Invocation (`zsh` / `bash`)

Pass briefs from a temporary file via stdin redirection to avoid shell quoting issues, and capture the final message to a file:

```zsh
codex exec -c service_tier=fast -C "$target_dir" -s workspace-write -o "$out_path" - < "$brief_path"
```

Add `--skip-git-repo-check` when `$target_dir` is not inside a Git repository.

For follow-up iterations on the last session, run `resume` from `$target_dir` (or replace `--last` with the exact session ID captured via `--json`):

```zsh
(cd "$target_dir" && codex exec resume -c service_tier=fast --last -o "$out_path" - < "$delta_path")
```
