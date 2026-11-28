# codex-executor

An Agent Skill for orchestrating OpenAI Codex CLI (`codex exec`) as a bounded, non-interactive execution worker in Fast mode while keeping scoping, sandbox selection, and independent verification in the orchestrator.

## Prerequisites

- [Codex CLI](https://github.com/openai/codex) installed and authenticated (`codex exec --help` works).

## Install

### Antigravity only (physically isolated from Codex CLI)

To ensure Codex workers never discover an orchestrator skill that dispatches Codex itself, symlink the skill directly into Antigravity's global skills directory rather than `~/.codex/skills/`:

```zsh
git clone git@github.com:KKenny0/codex-executor.git
ln -s "$(pwd)/codex-executor/skills/codex-executor" ~/.gemini/config/skills/codex-executor
```

### Cross-agent install via `skills` CLI

```zsh
npx skills add KKenny0/codex-executor -g
```

> Avoid installing this skill into `~/.codex/skills/` so `codex exec` workers do not load orchestrator dispatch instructions.

## Structure

```text
skills/
  codex-executor/
    SKILL.md
```

## License

[MIT](./LICENSE)
