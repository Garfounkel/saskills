# Council

Call `council` from the **coder thread that authored the MR** so it can use
the implementation context to verify feedback and fix issues. Opus and Astra
review independently in parallel. Use `council 9` to target at least 9/10
from both reviewers.

This is a two-reviewer adaptation of [tstack’s original council skill](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md).
