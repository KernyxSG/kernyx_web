# kernyx_web — agent rules

Rules for this repo go above the shared block.

<!-- standards:engineering BEGIN — copied from KernyxSG/agent-brain standards/engineering.md; edit there, not here -->
## Engineering standards

These apply to all work in this repo.

### Changes
- Choosing how to do something, prefer in this order: (1) best practice for the language/framework/tool/domain — strongly; (2) where there is none, the common industry standard; (3) only then what this repo already does. Before calling something best practice, check what the repo already declares (dependencies, versions, existing patterns). If the repo's pattern is worse than (1) or (2), say so, give the tradeoff, and let the owner decide.
- Less code = less debt. Implement only what is asked; the smallest change that works. Simple and direct over clever; built-ins over new libraries.
- Never add features, configuration options, fallbacks or backwards compatibility that weren't asked for.
- Ask before adding a dependency, a new abstraction, or widening scope. Flag a change that touches several unrelated areas.
- Never refactor working code without being asked. Edit files in place; never make `file-v2` / `file-new` copies.
- Keep functions small and focused, files small where it helps; no premature optimisation. Be explicit where defaults exist.
- Everything repeatable: server, database and cloud changes go into code, a script or written steps. Ask before a one-off.
- Clean up code a change makes redundant. Keep docs true after a change. No regressions.
- Create new files only when asked or when it clearly helps maintainability; keep the existing structure.
- Pre-launch (no real users): never argue urgency from "customers are affected". Go straight for the root fix, a guard for the whole kind, and the learning written into the repo's docs (not only memory or chat).
- Before building on stored or shown text, list every path the data takes (save, render, edit, export), check the design against each, and reuse the existing parser if there is one (for plain text editors, prefer rendering at read time).
- Before a redesign merges or removes screens or flows, list every feature and safeguard the old ones had, mark each kept / dropped on purpose (cite the decision) / lost, and show the owner what would be lost before building.
- Local test databases and test devices may be changed freely (accounts, roles, data, resets, deletes) — an exception to asking before one-offs and deletions; report what changed. Production and shared staging still need asking.
- TODO files are for agents: one-line items, greppable tags; delete finished items (no `[x]`). A gotcha worth keeping goes to docs or memory.

### Non-trivial changes
- Non-trivial if any: changes user-visible/API behaviour, data flow, permissions, config or infra; touches several files or subsystems; refactor, migration, schema change or risky deletion; needs more than one check to trust; not obviously safe in one pass. Trivial only if all: one small area; no change to behaviour, contracts, config or data shape; one quick check verifies it; needs no slicing. Changes to docs or agent rule files only (no code, config or CI) are trivial. When in doubt, non-trivial.
- Then: restate goal, constraints, acceptance criteria and checks → small testable slices, one at a time → before each slice say files, checks, non-goals → verify (lint/typecheck, targeted tests, broader tests, then manual/E2E) → fix failures before moving on, or stop and report the blocker with evidence → update docs → summarise evidence → re-plan.
- No unrelated cleanup in a slice. Preserve comments and formatting. Pause for plan review on risky or cross-cutting work.

### Decisions
- 1-way door (hard to undo in production: schema, public API, identity model, billing): stop and get explicit sign-off.
- 2-way door (internal naming, a schema with no data yet, build order inside an agreed plan, component structure, defaults, on-screen wording and translations): make the recommended call, do it, mention it in one line.
- Still ask, with options and a recommendation, for: data that can't be rebuilt, a new kind of login or secret, anything customers see (layout and flows), releases, deleting things, spending money.

### Verification and tests
- Verify every step before the next: run the test, call the function, check the output.
- A bug fix comes with an automated test for the broken case, in the same commit. Only if a test can't be written (live hardware, missing external service) add a `TOTEST.md` entry saying why.
- A red test is yours to fix, even if you didn't cause it. "Pre-existing" or "unrelated" is never a reason to leave it. If truly out of scope, say so plainly — "an open failure I am choosing to leave", with the reason and what it would take — file it in the TODO with the evidence, and ask. A failure that predates you is the start of the investigation: find out what it stopped checking.
- Never delete or weaken a test to make it pass. If the test is provably wrong, fix its aim, not its tolerance, and say so in the commit.
- Skips are failures.
- Before calling work done, the project's full test command passes — not a hand-picked subset. A red suite with no useful output may be a missing tool: check it exists on the suite's own PATH (including nvm/venv bins) before believing the failure.
- A bug is fixed as a kind: name the pattern, search for its siblings, fix them in the same change (that is in scope), and report what the search found.
- Say whether a change removes the cause or only raises a limit (timeout, retry, range, buffer, quota), in the reply and the commit: **Fixed** (cause gone) / **Ceiling, final** (a real external limit — name it and what happens when hit) / **Ceiling, temporary** (only with the owner's agreement and a TODO naming the real fix). Never call a ceiling a fix.

### Deterministic first (finding, checking, testing, running, measuring, processing)
- If a script, tool, query, test, lint rule or calculation can answer it, use that, not an agent's reading or judgement. Same answer every time, free to repeat. Show its command and output as the evidence.
- Work done twice becomes a committed script; don't redo it as another agent pass.
- Limits: a true one-off that needs judgement doesn't need a script; and a tool's output is still read and interpreted, but the tool, not the agent's opinion, is the check.
- Agent judgement is for what no tool can decide: design, tradeoffs, wording, and setting up and tuning the deterministic checks. Say which parts of a result came from a tool (checked) and which are judgement (guessed).
- What catches bugs on each change must be deterministic: lint rule, script, CI rule, test, coverage, mutation run. An AI pass is never the check relied on each time.
- Every finding (AI, review, bench, users) ends as a guard, proved on the pre-fix code. Details: KernyxSG/test-framework `test-framework.md`, "Guards".

### UI (any repo with a UI)
1. Name the kind of bug, not the instance. Find and fix every other place it already is.
2. Add a guard that fails on the next one, in this order: lint rule (proved on pre-fix code, clean after) → shared component plus a rule that every caller uses it → test that reads the CSS/config → server-side check → only then a screen-crawl/browser check.
3. Write down the kind, the guard, and what it was proved on, where the repo keeps its UI checks. No guard possible → say why.
- A fix without a guard isn't done. If the guard is a design choice, ask first with options.
- Visible changes: new screens copy a named existing screen or component and are checked side by side against it; a change to layout or a flow shows 2–3 options as phone-width screenshots and waits for a pick. Wording is the agent's call — as few words as possible (a title and a button); list new customer-visible wording in the report for later review. Validation messages say what a good value looks like, never a character limit ("up to 20 characters"); keep the limit enforced. Real ranges a person must know ("at most 60 s") are fine.

### Git
- Never drop, delete or discard stashes, branches or any git state holding work. Merge or cherry-pick; resolve conflicts or ask.
- Before deleting anything (files, folders, worktrees, data): make the safety copy, check it holds what will go (list it, compare file counts), and delete only if that check passes, chained with `&&` so a failed copy stops the delete. A file a pre-delete check left out (by name, size or pattern) is reported as unchecked, never as covered.
- Never stash, reset or checkout files while background agents are running.
- Where to push: straight to main once the affected tests pass locally. A PR only when the change needs a full CI run before main (big features, wide refactors, changes whose checks can't run locally) or someone else should see it first. Either way the full suite (CI) must pass before it is called done. Merging a PR is the owner's call unless the repo says otherwise. Whether to commit or push at all follows the repo's own rule.
- Commits: imperative mood, sentence case. Never mention AI; no Co-Authored-By lines.
- Smallest commits that each still run. Amend small unpushed follow-ups (docs, TOTEST, comments) into their parent. Suggest squashing fix-up commits before pushing.
- Worktrees only when isolation helps (parallel, risky, long-running, or a dirty tree).

### When hitting trouble
- After resolving a blocker or misunderstanding, write down what went wrong and why — in a comment, doc or learnings file.
<!-- standards:engineering END -->
