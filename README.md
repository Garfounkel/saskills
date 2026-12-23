# saskills

Personal agent skills, kept in one place and symlinked into each tool that reads skills.

## Layout

Each skill is a folder at the top level holding a `SKILL.md`:

```
saskills/
├── install          # symlinks the skills into each tool
├── README.md
├── coordinate/
│   └── SKILL.md
├── explain-like-I-am-5/
│   └── SKILL.md
├── independant-review/
│   └── SKILL.md
└── renew-netbird/
    └── SKILL.md
```

A `SKILL.md` starts with YAML frontmatter:

```markdown
---
name: my-skill
description: What it does and when to use it.
argument-hint: "[optional args]"
---

# My skill

Instructions...
```

Keep skills one level deep. Claude Code only finds `<skills dir>/<name>/SKILL.md`, not nested folders.

## Install

```bash
./install                 # link every skill into all tools
./install claude          # Claude Code only
| [`council`](council/SKILL.md) | Run `council` from the coder thread that authored the MR to have Opus and Astra review it in parallel. Use `council 9` to target at least 9/10 from both reviewers. |
./install --list          # show where each skill is linked
./install --uninstall     # remove the links this script created
```

| Target   | Links into                                         |
|----------|----------------------------------------------------|
| `claude` | `$CLAUDE_CONFIG_DIR/skills` (default `~/.claude/skills`) |
| `codex`  | `$CODEX_HOME/skills` (default `~/.codex/skills`)   |
| `t3code` | both of the above (T3 Code runs Claude Code and Codex) |
| `all`    | both of the above (default)                        |

The links point back to this folder, so edits take effect without reinstalling. Rerun `./install` after adding a new skill. It never overwrites a real folder of the same name; it skips it and says so.

After installing, run `/reload-skills` in Claude Code (or start a new session) to pick up changes.

## Skills

| Skill | What it does |
|-------|--------------|
| [`coordinate`](coordinate/SKILL.md) | Turns a T3 Code thread into a coordinator that launches top-level threads with `delegate <request>` and collects their reports when you ask. In a launched thread, `delegate to a sibling: <request>` starts another thread that reports to the same coordinator. |
| [`explain-like-I-am-5`](explain-like-I-am-5/SKILL.md) | Use `/explain-like-I-am-5` to explain the current topic in words a five-year-old can understand. |
| [`independant-review`](independant-review/SKILL.md) | Starts a T3 review with a different model family one effort level higher and notifies the coding thread when done. |
| [`renew-netbird`](renew-netbird/SKILL.md) | Say “Renew NetBird” to extend an active VPN session without disconnecting. Open the link with the device code prefilled, approve sign-in on your phone, and the agent verifies the new expiry. |
