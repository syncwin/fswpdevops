# Agent factory workflow

A loop where an agent builds and automated checks decide. Use it when an agent writes the change. Humans own the issue and the approval.

## Loop

1. **Issue first.** Every change starts as a written issue: the problem, then acceptance criteria (how we know it is fixed). No issue, no work. Keep issues small and well described.
2. **Tests first.** Write or name the tests that prove each criterion before any code. Use what the repo already runs: PHPCS, PHPUnit, Plugin Check, a block or e2e test. The merge gate only knows what the tests know, so a criterion with no test is not covered; say so in the issue.
3. **Own worktree and branch.** The agent works in its own worktree on its own branch, then opens a PR that links the issue.
4. **CI runs the tests.** On failure the result goes back to the agent to fix. Allow a bounded number of tries (default 3), then stop and report what failed and what was tried.
5. **Merge gate.** Merge only when all three hold: tests passed, review approved, scope matches the issue (nothing extra, nothing missing).
6. **Human review on every PR.** Whoever requested the change is not the one who approves it. No PR merges without a review, and no setup skips review.
7. **Holdout scenarios (optional, larger work).** Acceptance tests the building agent never sees, kept with the reviewer and run against the PR. A failure goes back as a plain description of the broken behaviour, not the test itself.
8. **Start small.** Small issues, review always on. Split across agents only as in Parallel work below; add holdouts once the loop runs cleanly.

## Evidence block (required)

| Line | Evidence to write |
|---|---|
| Half-built items | the half-built item this finishes, or "none left" and where you looked |
| Already built? | code, merged PRs and branches searched, and what was found |
| Related feedback | earlier requests merged into this one, or "none" |
| Decided and open | decisions with their source; open questions asked and answered (never assumed) |
| Reused parts | `file:line` of each shared part reused, or the new shared part and its home |
| Foundations | what this depends on, each one finished, tested and released, or "none"; until then the dependent work does not start |
| Docs | AGENTS.md, PRD and architecture doc read; result checked against them; what was updated |
| Mockups | UI work: asked, the answer, the chosen option (link or file); else `no UI change` or `fix restores approved look` |
| QA | each check PASS, FAIL or NOT RUN |
| Independent review | who reviewed (not the builder), lenses run including lean, verdict |

1. The brief (PRD or change brief) carries the first eight lines, the report all ten. "None" is a valid answer only with where you looked.
2. A brief or report with a missing or empty line is sent back once, then reported to the user. It is never accepted as done.
3. The reviewer raises an Important finding (blocks the merge) for: a missing line, a duplicate of an existing shared part, logic that already exists elsewhere, or new work started while a half-built item waits.
4. A self-review or a review done from memory never counts as the independent review. If no separate reviewer is available, write NOT RUN and ask the user before merging.
5. A decision made during the work is added to the PRD (its Decisions log); the PRD is never replaced or rewritten unless the user asks.
6. A mistake of the same kind seen a second time becomes a check (a line here, a review lens or a validator rule), not another note.

## Parallel work

- Default split: Agent 1 bugs, Agent 2 small, half-built and pending items, Agent 3 one major item. Own branch and worktree each, cut from the latest `origin/main`, no shared files, at most three at once, merged and checked together.
- Before starting them, ask the user once in a question box: agents in this chat (default) or separate sessions.
- When a version only waits for the user's test or release, the next version starts on its own branch; the waiting version takes only its own fixes.
- After merges, list leftover worktrees and branches, back them up, and remove them only with a yes.

## Issue template

```
Problem: what is wrong or missing, for whom
Acceptance criteria:
- [ ] criterion, each checkable by a test
Tests: file or command that proves each criterion
Out of scope: what this change must not touch
```
