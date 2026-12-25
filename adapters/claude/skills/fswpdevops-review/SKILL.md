---
name: fswpdevops-review
description: Use for the independent review stage of Full-Stack WP DevOps. Independent review stage of Full-Stack WP DevOps. Reviews a finished WordPress plugin, theme, add-on, or Core patch through a security lens (WordPress-specific vulnerabilities, REST and AJAX authorization with an API risk map, AI-generated-code risks), a quality lens (error handling, data and upgrade safety, performance, i18n, accessibility, comment accuracy, test gaps, class and type design, scope), and an optional lean lens (the lean ladder, with a debt mode for shortcut notes) for trimming over-engineering, reporting only high-confidence findings in a fixed format. Invoked by fswpdevops after the verify gate, normally through the fswpdevops-code-review agent; use directly to review or optimize any WordPress code.
---

# FSWPDevOps Review

Review the code as a stranger would: read what is there, not how it was built. Read-only; never edit. Run after `fswpdevops-qa` is green so time goes to what scripts cannot see. The lean lens can run alone on any existing code.

## Procedure

1. List the files. Read the PRD or change brief if there is one, and flag anything shipped that it did not ask for. Check each decided rule in the brief against the result: a broken or missed one is Important, and the result is not ready. With no brief (third-party code, lean audit), skip this check instead of inventing scope.
2. Identify the code type (plugin, theme, add-on, Core patch) and apply the lenses you were given: `security` and/or `quality` (`references/security-lens.md`, `references/quality-lens.md`), `lean` (`references/lean-lens.md`). Any combination is allowed. If `docs/review-rules.json` exists, also apply it (`references/project-rules.md`). A feature that uses AI is also checked against `fswpdevops-security/references/ai-guardrails.md`.
   Whatever the lens, report as Important: a duplicate of an existing shared part, block, pattern or helper; logic that already exists elsewhere. Only when the work came with a brief or report, also: a missing or empty evidence line, or a new item started while a known bug or half-built item could be worked on and no lane holds it (`fswpdevops/references/factory-workflow.md`); a plain review or lean audit of existing or third-party code skips these.
3. Score each security/quality candidate 0-100 for confidence that it is a real defect in this code. Report only **80 and above**: Critical (90-100), Important (80-89). Drop style nits and anything a scanner already reports. Other lean findings use their own format and stay advisory.
4. Security lens only: add **Unverified suspicions** (at most 5, one line each) for candidates scoring below 80 that a person should glance at. Missing a vulnerability costs more than an extra line.
5. If nothing clears the bar, say what you checked and stop. No padding, no praise.

## Finding format

```
[Critical|Important] <title>  (confidence NN, CWE-NNN if security)
File: path:line
Evidence: the exact code or behavior
Impact: one concrete sentence
Fix: the smallest change that closes it
```

## Verdict

Security/quality: one final line, `ship` or `fix first`, with the Critical and Important counts. The verdict is `fix first` when a decided-rule, security, duplicate or evidence finding is Critical or Important; these block release and merge. Lean audit: the total lines and dependencies that would go if every finding were applied; no ship/fix-first verdict unless a duplicate blocks, because a lean audit of existing code is not a release gate.

## Independence

This skill never reads the build transcript. In Claude Code the `fswpdevops-code-review` agent enforces that. A self-review or a review from memory is not the independent review: report that as NOT RUN.

Merge gate for agent-written PRs (tests passed, review approved, scope matches the issue; the requester does not approve; optional holdout scenarios): `fswpdevops/references/factory-workflow.md`.

Finish with a scratchpad: lens, findings by severity, fixes applied, open items.
