# codex-executor

An Agent Skill for orchestrating OpenAI Codex CLI (`codex exec`) as a bounded, non-interactive execution worker while keeping scoping, sandbox selection, session tracking, and independent verification in the orchestrator.

## Prerequisites

- [Codex CLI](https://github.com/openai/codex) installed and authenticated (`codex exec --help` works).
- `jq` installed for extracting `thread_id` from `--json` event streams when resuming a worker session.

## Install

To prevent Codex workers from discovering an orchestrator skill that dispatches Codex itself, install into your orchestrator's dedicated skills directory rather than `~/.codex/skills/` or a shared directory (such as `~/.agents/skills/`) that Codex also scans:

### Antigravity

```zsh
git clone https://github.com/KKenny0/codex-executor.git
mkdir -p ~/.gemini/config/skills
ln -sfn "$(pwd)/codex-executor/skills/codex-executor" ~/.gemini/config/skills/codex-executor
```

### Claude Code

```zsh
git clone https://github.com/KKenny0/codex-executor.git
mkdir -p ~/.claude/skills
ln -sfn "$(pwd)/codex-executor/skills/codex-executor" ~/.claude/skills/codex-executor
```

> Avoid installing this skill into `~/.codex/skills/` or shared cross-agent skill directories (for example via global `npx skills add ... -g` if your setup symlinks into Codex) so `codex exec` workers never load orchestrator dispatch instructions.

## Structure

```text
skills/
  codex-executor/
    SKILL.md
```

## License

[MIT](./LICENSE)
