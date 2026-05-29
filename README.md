# ClaudeSkills

Useful [Claude Code](https://claude.com/claude-code) skills I use for **gamedev** and **SaaS** vibecoding — reusable, battle-tested instructions that teach Claude how to perform specific engineering tasks the right way.

## What is a skill?

A **skill** is a self-contained Markdown file (`SKILL.md`) with YAML frontmatter that Claude Code loads on demand. When your request matches a skill's `description`, Claude invokes it and follows its instructions — turning hard-won, project-specific knowledge into a repeatable procedure instead of advice it has to rediscover every time.

```markdown
---
name: my-skill
description: Use when <trigger> — <what it does>. Keywords: ...
---

# Step-by-step instructions Claude follows...
```

The `description` is what Claude matches against to decide whether the skill applies, so it carries the trigger conditions and keywords. The body is the actual procedure: the recipe, the gotchas, the canonical example to clone.

## Skills in this repo

| Skill | What it does |
|-------|--------------|
| [`create-placeable-object`](skills/create-placeable-object/SKILL.md) | Add a new placeable/buildable object (furniture, decor, station, appliance) to a Unity simulation from isometric sprites — generating its prefab, `ObjectData` config and build-palette button — and fix footprint/rotation/orientation mismatches. A real-world example of a deeply project-specific skill that encodes the non-obvious gotchas (orientation axis, PPU, usage slots, slot-highlight host node) so they never have to be relearned. |

> Note: `create-placeable-object` was written for a specific Unity project (*School Simulator v4*) and references that project's class names and paths. It is published here as a worked example of how to capture domain knowledge in a skill — adapt the paths and types to your own codebase.

## Installation

Skills can live at the **user** level (available in every project) or the **project** level (committed alongside a repo).

**User-level** — available everywhere:

```bash
# clone, then copy a skill into your global skills directory
git clone https://github.com/valeriybv/ClaudeSkills.git
cp -r claude-code-skills/skills/create-placeable-object ~/.claude/skills/
```

**Project-level** — scoped to one repo and shareable with your team:

```bash
cp -r claude-code-skills/skills/create-placeable-object <your-project>/.claude/skills/
```

Claude Code auto-discovers anything under a `skills/` directory in those locations. To use a skill, just describe the task — Claude matches it against the skill's `description` — or invoke it explicitly with `/create-placeable-object`.

## Writing your own

The best skills come from a task you've done the hard way once and don't want to redo from scratch:

1. Pick a task with non-obvious steps, sharp edges, or a canonical "clone this" example.
2. Write a tight `description` with the trigger conditions and keywords Claude should match on.
3. In the body, give the recipe, point at a reference implementation, and — most importantly — list the gotchas that bite.

## License

[MIT](LICENSE)

## Contributing

PRs welcome. Keep each skill self-contained in its own folder under `skills/`, and make the `description` precise about *when* it applies.
