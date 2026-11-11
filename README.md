# enjoy-programming

An [Agent Skill](https://agentskills.io) for pair programming where the human
writes the code and the agent plans, researches, briefs, tests, and reviews.
It's based on
[How to keep enjoying programming in a world of LLMs](https://discourse.haskell.org/t/how-to-keep-enjoying-programming-in-a-world-of-llms/14705)
and designed to sit on top of whatever planning, review and debugging process
you already use.

The skill lives in [`skills/enjoy-programming/`](skills/enjoy-programming/SKILL.md).

## Install

Skills are plain directories with a `SKILL.md`, so installing means putting
(or symlinking) that directory where your tool looks for skills. Symlinks
keep every tool in sync with this repo:

```sh
git clone <this repo> ~/some/path
SKILL=~/some/path/skills/enjoy-programming
```

| Tool | Personal (all projects) | Per project |
|------|-------------------------|-------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Zed | `~/.agents/skills/` | `.agents/skills/` |
| VS Code (Copilot) | `~/.agents/skills/`, `~/.claude/skills/` or `~/.copilot/skills/` | `.agents/skills/`, `.claude/skills/` or `.github/skills/` |
| Codex, Gemini CLI, Cursor, others | usually `~/.agents/skills/`, check the tool's docs | usually `.agents/skills/` |

For all of them at once:

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s "$SKILL" ~/.agents/skills/enjoy-programming   # Zed, VS Code, Codex, ...
ln -s "$SKILL" ~/.claude/skills/enjoy-programming   # Claude Code
```

For a single project, link or copy the directory into that project's
`.agents/skills/` (plus `.claude/skills/` for Claude Code) instead.

## Use

Invoke it explicitly (`/enjoy-programming` in Claude Code, Zed, and VS Code).
The agent may also offer it when you start nontrivial work, but only uses it
once you accept. To make it slash-command only in Claude Code, add
`disable-model-invocation: true` to the frontmatter (the agent then can't offer it).

The skill only decides who writes the code and how often the agent hands back
to you. Specs, plans, reviews and debugging come from whatever else is
loaded (for example [Superpowers](https://github.com/obra/superpowers)) or the
agent's defaults. Where another skill tells the agent to implement
or to work through tasks on its own, this skill takes precedence.
