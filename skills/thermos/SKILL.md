---
name: thermos
description: "Launch both thermo-nuclear review subagents in parallel, then synthesize their findings. Use for thermos, double thermo review, or combined bug/security and code-quality branch audits."
disable-model-invocation: true
---

# Thermos

Run independent correctness/security and maintainability reviews, then synthesize their findings. Review only; do not edit files or post PR/MR comments unless explicitly requested.

## Workflow

1. Resolve scope from the user's request: a PR, branch comparison, selected files, or uncommitted changes. For a branch audit, use the requested base or discover the repository's default branch and compare from its merge base (`git diff <base>...HEAD`). Do not assume `main` exists. If the base cannot be determined, ask for it. Include staged, unstaged, and untracked files when the requested scope includes working-tree changes; distinguish them from committed changes.
2. Collect the scoped diff, repository path, resolved base and head, and changed-file contents or accessible paths. Both reviewers must use the same scope. Trace related code as needed to establish impact; report issues introduced or worsened by the diff, not unrelated pre-existing defects.
3. Launch these two reviews in parallel when the host supports subagents:
   - [thermo-nuclear-review-subagent](../../agents/thermo-nuclear-review-subagent.md), using the [correctness/security rubric](../thermo-nuclear-review/SKILL.md).
   - [thermo-nuclear-code-quality-review-subagent](../../agents/thermo-nuclear-code-quality-review-subagent.md), using the [maintainability rubric](../thermo-nuclear-code-quality-review/SKILL.md).
   - In Cursor, use the named agent types through `Task` when available, with `run_in_background: true` if supported.
   - In Codex, use the host's available subagent tool and pass each agent the corresponding prompt and skill paths (or contents). Do not assume Cursor agent names are registered in Codex.
   - If delegation is unavailable, perform both rubric passes sequentially in the main agent and disclose that fallback. Do not claim independent subagent reviews occurred.
4. Ask each reviewer for prioritized findings with file:line references, evidence, impact, and actionable remedies. They may inspect related code but must not edit files, post comments, or spawn nested reviewers. Wait for both results; disclose failed or incomplete passes.
5. Verify material findings, resolve disagreements against the code, and deduplicate by root cause. Agreement alone is not evidence of severity. Present findings first, distinguishing correctness/security defects from maintainability recommendations, followed by a brief verdict and any coverage limitations. If no actionable issues were found, say so without claiming the code is defect-free.

If individual reviewer summaries are already visible, avoid repeating them wholesale; present the unified findings and remaining uncertainty.
