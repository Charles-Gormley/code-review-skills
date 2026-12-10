---
name: charlie-code-review
description: Review a working-tree diff, branch, commit, or pull request using code-review, security review through Claude Security when available, DSA, OOP design, and clean-code lenses. Use when Charlie requests a combined code review or invokes charlie-code-review; inspect existing CodeRabbit feedback when reviewing a PR.
---

# Charlie Code Review

Run one coordinated review with five explicit results: **code-review, security-review, dsa, oop-design, and clean-code**. Produce a single deduplicated findings report. A successful ordinary review is not evidence that the security scan ran.

## Sources

Read these installed sources before applying their lenses. Resolve `~` to the current user's home directory; sibling paths are relative to this skill directory.

- **code-review:** `~/.claude/plugins/marketplaces/claude-plugins-official/plugins/code-review/commands/code-review.md`
- **security-review:** the accepted provider is **Claude Security**, at `~/.claude/plugins/marketplaces/claude-plugins-official/plugins/claude-security/skills/claude-security/SKILL.md`. Follow its installed job recipe and actual plugin invocation environment.
- **dsa:** `../dsa/SKILL.md`; read `../dsa/references/complexity.md` and the relevant structure/algorithm reference, such as `hashing.md`.
- **oop-design:** `../oop-design/SKILL.md`; read its design-pattern reference only when a concrete design problem needs it.
- **clean-code:** `../clean-code/SKILL.md`; load its supporting references only for relevant topics.

If a source moved, locate its installed replacement without installing or downloading a replacement automatically. If it is missing, identify that lens as unavailable and continue the available lenses. Do not silently substitute a different skill or claim the missing one ran. This skill coordinates the sources rather than copying their manuals into a second maintained version.

## Establish scope

1. Resolve the requested repository, worktree, branch/head SHA and comparison base. Inspect status so existing user changes are not mistaken for review edits. For a PR, read its current metadata and complete diff; for local changes include relevant new implementation and tests, excluding scratch, credentials and generated output.
2. Read applicable ancestor `CLAUDE.md`/`AGENTS.md`, repository conventions, and the stated acceptance criteria. Identify intended behavior, unchanged behavior, trust boundaries and explicit exclusions.
3. Make a short checklist: scope, independent review, security availability, design/complexity lenses, findings validation, evidence, report.

Review the target the user requested. An explicit request to review a draft PR or already-reviewed changes overrides the source code-review command's skip rules for those conditions. Do not alter draft/readiness state. If the target is ambiguous, inspect available context before asking for clarification.

## Code review and independent passes

Apply the code-review source's high-signal standard and independent review method. Use four bounded passes when agent tools are available: two instruction-compliance passes, one diff-only bug pass, and one contextual correctness/authorization pass. Schedule in waves if necessary. Give each reviewer the title, intent, exact target/base and scope exclusions; ask for concrete findings with paths, lines and consequences. Avoid tool probes; call tools only to obtain needed evidence.

Use models actually available in the environment; do not pretend unavailable Claude model names were used. If independent agents are unavailable, perform sequential passes and disclose that independence was not achieved.

Trace changed behavior through callers and consumers, including permission checks, aliases, overrides, configuration, empty/error states and allowed-user paths. Validate significant candidate findings independently when possible. Reject pre-existing, unreachable, speculative or merely stylistic observations; keep real unresolved policy questions separate from regressions.

## Security review through Claude Security

Check the required **Workflow** tool before starting this lane. When it is available, invoke the installed Claude Security skill for the appropriate scan job and follow its recipe, supported target rules, confirmation requirements and reporting procedure. Preserve its real plugin environment; do not guess substituted script/resource paths.

- If Workflow is unavailable or the pipeline cannot start, report **security-review: not run — Claude Security pipeline unavailable** and explain the specific blocker. Continue the other review lenses.
- Never emulate the pipeline by dispatching your own security researchers or manufacturing scan results, votes, SARIF or a verification status.
- The changes scan covers committed changes only. Do not commit or stash user changes merely to fit the scan. Select a supported codebase/scoped scan only when it matches the user's requested scope; otherwise explain the unscanned portion.
- Read any completed scan as evidence for its recorded revision and coverage only. After fixes, do not imply an earlier scan covers the new source.
- Ordinary authorization/security reasoning remains part of code review, but label it accurately. It is not a substitute Claude Security scan.

Do not ask for a new approval flow just because the review concerns security; follow the actual installed scan requirements and existing user authorization.

## DSA, OOP and clean-code lenses

**DSA:** Identify input sizes, dominant operations, average/worst-case time and auxiliary space. Check repeated database/provider lookups, unbounded traversal, duplicate-key behavior, recursion, ordering and cache lifetime. Prefer request-scoped reuse for authorization data over cross-request permission caching. Flag consequential scale or correctness problems, not micro-optimizations without evidence.

**OOP design:** Check cohesive ownership, encapsulation, abstraction, dependency direction and composition. Keep destination/command metadata together when it represents one concept; derive indexes or projections instead of maintaining parallel mappings. Preserve override semantics when moving metadata. Do not force classes or inheritance into simple functions or transport records.

**Clean code:** Look for duplicated policy, misleading names, unnecessary wrappers, dead paths, speculative abstractions and tests that mirror implementation rather than behavior. Prefer the smallest coherent correction, including removal of replaced paths and migration of their callers. Follow established repository conventions over generic no-null, naming-prefix or function-size rules. Comments that explain a real constraint are useful; don't remove them for style alone.

Treat a maintainer's suggestion as a design hypothesis worth investigating. Counterexamples to a literal suggestion do not by themselves justify the current design. Explore whether a small consolidation addresses the underlying concern while preserving behavior.

## PR feedback and checks

For a PR, inspect existing human reviews, inline threads, CodeRabbit feedback and CI/check output. Associate each result with its commit SHA. Distinguish resolved/outdated threads, old-head results, pending checks and current-head results.

Validate feedback against the code before adopting it. Record each material comment as fixed, already addressed, not applicable with a code-backed reason, or blocked by a named decision/environment. A passing CodeRabbit check does not prove every review thread is resolved. Do not post comments, request review, trigger bots, resolve threads, rename branches, or change PR state without authorization for that action.

## Fixes and verification

Default to review-only. If the user has authorized fixes, implement concrete findings in the assigned worktree, preserve unrelated behavior, add meaningful regressions and run focused plus adjacent checks. Commit, push, or edit a PR only when authorized; preserve configured identity and repository ticket conventions. Never rewrite published history merely to tidy attribution or identifiers.

Re-read the final diff after changes and rerun affected checks. Keep test claims precise: static inspection, compilation, unit tests, integration results and live authenticated workflows prove different things. Reuse earlier evidence only when the relevant source hashes are unchanged. Never count skipped tests as passed or an old combined-tree run as exact PR-head verification.

When monitoring is requested, use bounded polling and follow the new head through actionable feedback and resulting checks. Report an actual external blocker if checks cannot progress or required logs/access are unavailable. Do not create schedules, provision infrastructure, disable checks, weaken tests or expand scope merely to make a review green.

## Deliver one report

Lead with actionable findings ordered by severity, each with the trigger, consequence, tight file/line reference and correction direction. Deduplicate overlapping lens findings.

Then state:

- Target/base/head reviewed and a result for each of the five lenses.
- Independent-review coverage and any source/tool/model limitations.
- CodeRabbit/human-comment dispositions and current-head check status, when applicable.
- Actual fixes, exact verification and remaining proof gaps.
- Verdict: **no blocking findings**, **needs changes**, or **blocked**, with the reason.

Say plainly when there are no findings. Never invent issues to fill a lens, human authorship, a security-scan result, or completed checks. Keep reports local unless the user requested another destination; exclude scratch reports and raw evidence from commits unless explicitly requested.
