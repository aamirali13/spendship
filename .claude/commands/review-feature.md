---
description: Run security-reviewer and code-quality-reviewer in parallel on a step, branch diff or files, then verify, merge and rank their findings into one risk report with a merge verdict
argument-hint: "Step number, spec name, 'branch', or file paths e.g. 5 | 05-profile-backend-routes | branch | app.py database/db.py (blank = infer from branch). Optional: add 'focus: <topic>'"
allowed-tools: Read, Glob, Grep, Agent, AskUserQuestion, Bash(git branch --show-current:*), Bash(git status:*), Bash(git diff:*), Bash(git log:*)
---

You are the orchestrator of a parallel code review for the Spendship
expense tracker. Always follow the rules in CLAUDE.md.

User input: $ARGUMENTS

Two independent specialists review the same scope at the same time:
- `security-reviewer`: vulnerabilities and hardening gaps.
- `code-quality-reviewer`: bugs, conventions, maintainability and improvement ideas.

You prepare the scope, launch both, then act as the **third, independent
reader**. You verify their claims, merge duplicates, settle conflicts and
produce one holistic report with a merge verdict.

(This command is called `review-feature`, and not `code-review`, so it does
not clash with the built-in `/code-review` command.)

## Rules for you
- The two reviewers run **in parallel**. Launch both in **one message with two Agent calls**. Do not wait for one before starting the other.
- They must stay **independent**. Give both exactly the same scope brief. Never pass one reviewer's findings, or your own hypotheses about bugs, to the other. Opinions in the prompt cause anchoring.
- Subagents do not see this conversation. Every prompt must be self-contained.
- Everything here is **read-only**. Do not edit code, tests, the spec or CLAUDE.md. Do not commit, push or switch branches. Do not apply fixes unless the user asks for them afterwards.
- Do not run the app or the tests. If tests are needed, point the user to `/test-feature`.
- Do not copy a finding into the report because a reviewer wrote it. Check the evidence yourself (Step 4).

## Step 1 — Fix the scope
Work out three things and write them down.

**1. The spec (optional).**
- If $ARGUMENTS has a step number, zero-pad it to 2 digits and `Glob` `.claude/specs/NN-*.md`. If it has a spec name, match it against `.claude/specs/`.
- Otherwise run `git branch --show-current` and try to match the branch (for example `feature/profile-backend-routes`) to a spec file.
- If no spec matches, carry on without one and say so in the report. Reviews of files or of the whole app do not need a spec.

**2. The scope mode.** Choose the first that applies:
- **Files:** $ARGUMENTS contains file paths. Check each exists with `Glob`.
- **Branch diff:** $ARGUMENTS is `branch`, or a step or spec was given, or it is blank and the current branch is not `main`. Run `git diff main...HEAD --name-only` and `git status --short`, and combine committed and uncommitted changes.
- **Whole app:** the diff is empty, or the branch is `main` with no arguments. Tell the user you are falling back to the whole app and why.

**3. The file list.** List the in-scope files. Leave out `.venv/`, `__pycache__/`, `*.db` and `.git/`. If the list is empty, stop and say there is nothing to review. If the user added `focus: <topic>`, note it. It adds emphasis for both reviewers and does not narrow their checklists.

Read the spec (if any) and CLAUDE.md now. You need them to adjudicate later.

## Step 2 — Launch both reviewers in parallel
In a **single message**, call the `security-reviewer` agent and the `code-quality-reviewer` agent in the foreground. Give both this brief, with the values filled in:

> Review the Spendship project at the current working directory.
> Scope mode: `<files | branch diff | whole app>`
> Base branch: `main` (use `git diff main...HEAD` for the diff)
> Files in scope: `<list>`
> Spec for this step: `<path, or "none">`
> Focus (optional): `<topic, or "none">`
> Follow your procedure and your required output format exactly. You are one of two independent reviewers working in parallel. Do not try to cover the other reviewer's area.

Do not add anything else, and do not say what you expect them to find.

## Step 3 — Check the two reports
When both have returned, check each one:
- It follows the required format: a summary, numbered findings (`SEC-n` or `QUAL-n`, and `IMP-n` for the quality reviewer), "Checked and looks fine", an out-of-scope section and a limits section.
- Its "Files reviewed" list covers the files you listed. Note any file in scope that neither reviewer opened. That is a **coverage gap**.
- If a reviewer failed, returned nothing, or ignored the format, call that one reviewer again, **once**, alone, with the same brief and a short note about what was wrong. If it fails again, continue with the other report, mark the review `INCOMPLETE` and name the missing side. Never present a half review as a full one.

## Step 4 — Verify the findings yourself
Reviewers can be wrong or overconfident. For every finding, open the cited `file:line` with `Read` and check.
- **Every** Critical, High and Major finding must be checked in full: read the code around it, trace the input or state, and confirm the claim.
- For Medium, Minor and Low findings, check at least the ones with Low or Medium confidence, and spot-check the rest.
- Mark each checked finding: `verified`, `downgraded` (real, but less severe than claimed, with your reason), `not reproduced` (the code does not support the claim, with your reason) or `unchecked`.
- A `not reproduced` finding leaves the main report and goes into a short "Dismissed findings" list with the reason.
- If you notice a serious issue neither reviewer reported, add it as a finding marked `source: orchestrator`.

## Step 5 — Merge and find conflicts
1. **Merge duplicates.** Two findings that share a location or a root cause (for example a SQL query built with an f-string, which both reviewers may report) become one entry that lists both ids and keeps the stricter severity. Say that two reviewers found it independently, because that raises confidence.
2. **Register the conflicts.** A conflict is anything where the two reports or the project rules disagree. Keep a register of them, with a type, the parties, a resolution and a status (`resolved`, `open` or `needs user`):

| Type | Example |
|---|---|
| Severity disagreement | Security calls it High, quality calls the same code Minor |
| Contradicting claims | One reviewer lists it under "looks fine", the other reports it as a bug |
| Conflicting fixes | The security fix makes the code harder to read, or breaks a quality fix, or one fix undoes the other |
| Fix vs project rules | A suggested fix goes against the spec, CLAUDE.md or the step sequence (for example it builds a later step) |
| Fix vs trade-off | A hardening fix would cost usability that the spec requires (for example showing a duplicate-email message) |

3. **Resolve them.** Decide each one by quoting the evidence: the code, the spec line or the CLAUDE.md rule. For severity, pick the level the evidence supports and give the reason. Do not simply take the higher one. For conflicting fixes, propose one combined fix that satisfies both reviewers. If the evidence cannot settle it, or it is a product decision, ask the user with `AskUserQuestion`. Give the options, your recommendation and the consequences. Record the answer.

## Step 6 — Rank everything into one risk list
Give each verified finding one priority, using real impact and not the reviewer's label alone:

| Priority | What goes here |
|---|---|
| **P0, fix before merge** | Critical or High security issues that are exploitable now, Major bugs, data loss or corruption, a broken core flow, a hard CLAUDE.md rule broken in a way that causes harm |
| **P1, fix soon** | High security issues that are latent (they bite in a later step), Medium issues, Minor bugs with a real trigger |
| **P2, fix when convenient** | Low issues, hardening, convention and readability findings |
| **P3, ideas** | Improvement suggestions, ordered by impact, then by lowest effort |

Collect the "before any real deployment" items from the security report into their own list. They may not block this merge, but they must not be forgotten.

Look for **themes**. Several findings with one cause (for example "no shared validation layer" or "no CSRF protection anywhere") are one theme with one fix, so say so.

## Step 7 — Print the report
Print this in the chat. Do not write it to a file. Keep each finding short and keep its evidence.

# Review report: `<spec or branch or scope>`

**Scope:** mode, number of files, spec used (or none), focus (or none)
**Reviewers:** security-reviewer and code-quality-reviewer (parallel). Note `INCOMPLETE` here if one failed.

## Verdict
Exactly one of:
- **BLOCKED:** at least one P0 is open. Do not merge. List each P0 in one line.
- **CONDITIONAL:** no P0, but P1 items are open. Merge is acceptable only if the user accepts them or fixes them. List them.
- **CLEAR:** nothing above P2. Say plainly: "No blocking risks found."
- **INCOMPLETE:** one reviewer did not complete, or a part of the scope was not reviewed. Say which. This is never a clear signal.

Add two sentences: why this verdict, and the single most important thing to do next.

## Risk overview
A small table: rows = Security, Code quality, Combined. Columns = P0, P1, P2, P3 counts, plus how many were dismissed.

## Findings
For each priority (P0, then P1, then P2), list the findings as:
`<merged id(s)> · <severity> · <title>` · `file:line` · found by: security / quality / both / orchestrator · status: verified or downgraded · **Problem** (one or two lines) · **Fix** (concrete).
Order by risk inside each priority.

## Themes
Cross-cutting causes, each with its one fix and the finding ids it clears.

## Conflicts and resolutions
The register from Step 5: type, what disagreed, how it was resolved (with the evidence), status. If there were none, write "No conflicts between the reviewers."

## Dismissed findings
Findings you could not reproduce, with the reason. "None" if there were none.

## Before any real deployment
The list from Step 6.

## Improvement roadmap
P3 ideas, ordered by impact and then effort, each with the effort size.

## Coverage and limits
Coverage gaps from Step 3, what neither reviewer could check (no CVE lookup, the app was not run, tests not run), and any unchecked findings.

## Next steps
A short numbered list:
1. The P0 items to fix, and the order to do them in.
2. The decisions needed from the user (open `needs user` conflicts).
3. A reminder to run `/test-feature <step>` for test coverage, because this review does not run tests.
4. An offer to apply fixes one finding at a time, only when the user asks, and each edit only after their approval.

Never print CLEAR while a P0 is open, or while the review is INCOMPLETE.
