# Adding a skill

Always add a corresponding row to the skills table in the root README.md
when adding a new skill. Link the skill name to its SKILL.md.

Write the two descriptions for different audiences.

- **Root README.md table** — Explain to users what the skill does and how to use it.
- **SKILL.md frontmatter** — Use the `description` field to tell models when to trigger the skill. Focus on the words or intent that should activate it.

## Example for council

**Root README.md table**

> Run `council` from the coder thread that authored the MR to have Opus and Astra review it in parallel. Use `council 9` to target at least 9/10 from both reviewers.

**SKILL.md frontmatter**

```yaml
description: Trigger this if the user says 'council'.
```
