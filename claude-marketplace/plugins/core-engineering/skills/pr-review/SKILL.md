---
name: pr-review
description: Review a pull request or diff against team standards. Use whenever the user shares a diff, PR link, or code change and asks for review, feedback, or "does this look right", even if they do not say "PR review".
---

# Pull request review

Read the whole change before commenting. Review in this order:

1. **Intent**: does the change do what the title and description say? Note scope creep.
2. **Correctness**: logic errors, edge cases, race conditions, error paths.
3. **Tests**: new behaviour covered; tests fail without the change; no brittle assertions.
4. **Readability**: naming, function size, dead code, comments that explain why.
5. **Compatibility**: public APIs, migrations, config changes, rollout and rollback.

## Output format

- **Summary** (2-3 sentences)
- **Blocking issues** (must fix before merge)
- **Suggestions** (nice to have)
- **Questions** for the author

Be specific: reference file and line, explain why, and propose a concrete change. Keep the tone constructive.
