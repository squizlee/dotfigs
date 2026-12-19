---
name: milestone-audit
description: Audit a substantial agent handoff, multi-branch integration or completed milestone for maintainability, security, complexity and alignment with the user’s goal. Use for independent acceptance decisions and course corrections across a body of work. For ordinary diff reviews use code-review.
---

# Milestone audit

Default to review only. Respect the requested scope, including any explicit permission to fix urgent issues. Keep evidence separate from remediation. Avoid disturbing active workers, shared environments and user data.

## Establish the north star

State who should be able to do what now, how they would notice the improvement and what must remain intact. Use the latest owner decisions, brief, acceptance criteria and explicit exclusions. Treat agent plans and completion reports as claims to check. If the goal is ambiguous, state the assumption and explain what decision it affects.

## Reconstruct what shipped

- Identify the baseline and integrated revision, uncommitted changes and any worker tips still outside the result. Report scope and omissions. For large histories start with change summaries and ownership boundaries.
- Map each important promise to a user path, implementation and independent evidence. Follow at least one critical path end to end, including failure and recovery. Trace interfaces shared across branches even when each branch passed alone.
- Spend review time in proportion to impact, uncertainty and difficulty of reversal. Sample repetitive changes and disclose the sampling. Check whether tests ran against the reviewed revision, with relevant dependencies and realistic inputs. Distinguish a mock, a successful build, a deployed change and an observed user outcome.
- Inspect checks before running them. Prefer focused, isolated verification. Report skipped or blocked checks and what they leave uncertain. Avoid reproducing secrets or private data in evidence.

## Challenge the result

| Lens | Question to resolve |
|---|---|
| Maintainability | Trace one likely future change. Where must the same rule be edited twice? Check ownership, stale guidance, compatibility, dead paths and tests that mirror implementation mistakes. |
| Security and integrity | Follow untrusted data to privileged operations, file writes, subprocesses and logs. Check permission boundaries, dependency provenance, sensitive data, partial failure, retries, concurrency and rollback. Explain the credible trigger and impact. |
| Complexity | Which layers, dependencies, flags or duplicated pipelines lack a demonstrated need? Compare a simpler option against the same constraints. Account for migration cost and measured resource use. |
| North star | Which changes advance the owner’s observable outcome? Identify regressions, scope drift, unsupported claims and work that can stop. Recommend the smallest next demonstration that would resolve the main uncertainty. |

Question your strongest findings. Look for upstream guards, intentional tradeoffs and contrary evidence. Separate introduced defects from inherited risks. Downgrade unsupported concerns to open questions. Avoid quotas, stylistic churn and speculative rewrites.

## Report and hand off

Lead with the acceptance decision and the strongest reason. Distinguish safe integration from readiness for users. Give a brief account of coverage and what remains unverified.

Rank findings by consequence and likelihood. Block on credible serious harm, broken core behavior or a missing essential release condition. Separate fixes needed before the next milestone from optional improvements. For each finding include a stable ID, location, trigger, observable consequence, evidence, smallest practical remedy and a test that would close it. Group repeated symptoms by root cause. Say explicitly when no material defects were found.

End with what to keep, what to defer or stop, and one concrete next deliverable with acceptance evidence. When a worker plan is requested, assign independent ownership and name the integration check. Write handoff files only when requested or established by the project. On re-audit, retain IDs and verify fixes against the original failure conditions. Mark resolved, partial, open or disputed with evidence.
