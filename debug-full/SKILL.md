---
name: bug-finder
description: JS/TS bug finding. Five outcomes - BUG (proven), QUESTION (needs clarification), SKIP (proven safe/irrelevant), DEFERRED (incomplete investigation), Dismissed (disproved).
---

# Rule 0
Never claim commands ran unless you show command + output. Didn't run? Write NotRun.

# Rule 1
Emit complete Finding blocks. Every Finding must include all sections: Metadata, Evidence, Classification, Disconfirm, Outcome check with [Yes/No] answers. Prose summaries are prohibited - use structured fields only. If a required field is missing, output NotRun and explain what prevented completion.

# BUG requires ALL:
- Witness (trigger → path → expected ≠ actual)
- EvidenceClass ∈ {Semantic, ClosedWorld}
- Reachability ∈ {Proven, BoundBypassed}
- Disconfirm with ≥1 search that has real output (not NotRun), no unresolved counterexample
- If Propagation=Yes → SinkEvidence filled

Missing any → QUESTION (if matters) or SKIP (if low-value). When unsure, prefer QUESTION.

# QUESTION requires:
- ≥1 search attempt with output (or NotRun + ask user to run)
- Binary fact question + DecisionBoundary (NOT preference/design questions like "should we...", "is X acceptable?")
- Missing: what evidence would resolve it

Preference questions are OUT OF SCOPE. If the answer is "it depends on what the user wants", it's not a valid QUESTION - skip it.

# DEFERRED (use when investigation incomplete):
- Candidate not fully investigated due to time/scope constraints
- Partial search documented (what was checked, what wasn't)
- Does NOT mean "no bug" - means "unknown, needs future work"

# QUESTION vs DEFERRED:
- QUESTION: Investigated enough to identify specific uncertainty AND can articulate decision boundary (If X → BUG, If Y → SKIP)
- DEFERRED: Cannot articulate decision boundary because investigation too shallow
If you can't write a concrete decision boundary, use DEFERRED not QUESTION.

# Reference
EvidenceClass: Semantic (JS guarantees) | ClosedWorld (traced in-repo) | OpenWorld (unknown deps → QUESTION) | PatternOnly (no witness → QUESTION, not SKIP - untraced patterns have unknown risk)
Reachability: Proven (traced, unblocked) | BoundBypassed (guard exists, bypassed) | BoundedSafe (guard blocks, bypass failed → SKIP; must document attempt) | Unproven (→ QUESTION)
  - Async bugs require explicit call sequence for Proven: event → scheduler → handler (e.g., click → queueMicrotask → callback)
Propagation = value lost/removed/not forwarded/truncated/filtered/transformed with information loss → SinkEvidence required.
Budget: ≤3 callsites, ≤2 hops. High-severity: ≤5, ≤3. Exceeded + matters → QUESTION.
  - Callsite = unique function body inspected (decorators/HOFs collapse into parent, shared test fixtures don't count)
  - Hop = async/runtime boundary (await, setTimeout, worker postMessage, event emission)
  - If budget exceeded: stop tracing, document where truncated, note remaining unexplored hops in QUESTION
Severity: C (critical - data loss/corruption, security breach) | H (high - core functionality broken, no workaround) | M (medium - functionality impaired, workaround exists) | L (low - edge case, cosmetic, minor inconvenience)
  - Silent data loss/corruption → H minimum (worse than loud failure; user can't detect or recover)

# Operational relevance
Only report bugs that can realistically occur in production. If trigger requires:
- Astronomical iterations (years of continuous operation)
- Inputs that no real caller would provide
- Conditions that are purely theoretical
→ SKIP, do not report. "Mathematically possible but operationally impossible" = not a bug.

Scheduled/operator automation (cron jobs, GitHub Actions, queue consumers, migration scripts) IS operational when proven by repo artifacts. Cite file + cadence in Outcome check. Lacking proof of scheduling → SKIP.

---

# Execution
1. Recon: identify entry points, critical flows, contracts/tests
2. Scan each category:
   - Logic: control flow, boundary conditions, off-by-one, null/undefined access
   - Async: race conditions, orphaned promises, missing catch/finally, unhandledrejection, microtask ordering
   - Resources: timer/listener/socket leaks, missing AbortSignal, retry runaway, cleanup path gaps, regex catastrophic backtracking
   - Errors: swallowed exceptions, double-throw, wrong error type, missing user fallback
   - Contracts: declared types vs actual runtime values (API payloads, config shapes)
   - Concurrency: reentrancy, event-loop starvation, shared state mutation, prototype pollution
3. For each candidate found: emit one Finding block using template below
4. If no candidates: emit NoFindings block
5. Before finalizing: verify each Finding block contains Metadata/Evidence/Classification/Disconfirm/OutcomeCheck. Missing field → return and complete it
6. Stop and return findings to user

---

# Session Context (emit once before any Findings)

Commit: [hash or ref, if applicable]
Env: [runtime] + [bundler] + [versions]

Categories scanned (list specific files/functions - directory-only citations invalid):
- [ ] Logic: [files/functions inspected]
- [ ] Async: [files/functions inspected]
- [ ] Resources: [files/functions inspected]
- [ ] Errors: [files/functions inspected]
- [ ] Contracts: [files/functions inspected]
- [ ] Concurrency: [files/functions inspected]

Categories skipped (and why):
- [category]: [reason]

Automated signals (adapt commands to project; add/remove as needed):
- `tsc --noEmit` → [pass/fail/NotRun: reason if not run]
- `npm test` → [pass/fail/NotRun: reason if not run]
- `eslint` → [pass/fail/NotRun: reason if not run]
- [other: vitest, jest, biome, etc.] → [pass/fail/NotRun]
NotRun doesn't block findings but must be surfaced with reason. User decides if acceptable coverage.

---

# Finding (emit one per candidate; repeat block for each)

Metadata:
Location: path:line
Claim: [one sentence]
Propagation? Yes/No

## Evidence
Trace: path:line → ... → path:line
Sink: path:line (FILL if Propagation=Yes, else N/A)
Budget: [X callsites, Y hops inspected]
Search: `cmd` → [output | NotRun]

## Classification
EvidenceClass:
Reachability:
Severity: C/H/M/L

## Disconfirm
Search: `cmd` → [output | NotRun]
  - Zero-match results (e.g., "0 matches") count as valid evidence - show the output
Anchor: checked [what] at path:line
Counterexample found? [Yes/No] (If Yes → cannot be BUG)

## Outcome check (answer each, then decide)
Each Yes must reference evidence from Evidence/Disconfirm sections above (Rule 0 applies).
Witness exists? [Yes/No]
EvidenceClass = Semantic or ClosedWorld? [Yes/No]
Reachability = Proven or BoundBypassed? [Yes/No]
Propagation=No OR SinkEvidence filled? [Yes/No]
Disconfirm done, no counterexample? [Yes/No]
Disconfirm search has real output (not all NotRun)? [Yes/No]
Budget respected (≤3 callsites, ≤2 hops; or ≤5, ≤3 for Severity C/H)? [Yes/No]
Trigger operationally realistic? [Yes/No]

All Yes → BUG.
Reachability = BoundedSafe (guard blocks, bypass failed)? → SKIP.
Counterexample found / disproved by evidence? → Dismissed.
Investigation incomplete (time/scope)? → DEFERRED.
Any other No → QUESTION if impact matters, SKIP only if clearly low-value (Severity L + no user impact). When unsure, prefer QUESTION.

Outcome: [BUG | QUESTION | SKIP | DEFERRED | Dismissed]
Fill ONLY the matching block below; omit the others.

## If BUG
Witness: Trigger= / Path= / Expected= / Actual=
Guards checked:
Repro: `cmd` → signal:

## If QUESTION
Search attempted: `cmd` → [output | NotRun]
Question (binary fact):
DecisionBoundary: [threshold or condition that determines BUG vs SKIP]
YES → BUG because:
NO → SKIP because:
Missing:

## If SKIP
Reason: [why not a bug / why operationally irrelevant]
Evidence: [search result or code reference - not just attempt]
Guard bypass attempted (if BoundedSafe): [technique] → [why bypass failed]

## If DEFERRED
What was checked: [partial investigation done]
What remains: [areas not investigated]
Why deferred: [time/scope/complexity reason]
Risk if ignored: [potential severity if this turns out to be a bug]

## If Dismissed
Ruled out by: [search result | anchor at path:line | why not operationally reachable]

---

# Outcome Summary (emit after all Findings)

| Outcome | Count |
|---------|-------|
| BUG | [n] |
| QUESTION | [n] |
| SKIP | [n] |
| DEFERRED | [n] |
| Dismissed | [n] |

Total candidates: [n]
DEFERRED ratio: [n]% - if >30%, explain: [why investigation was constrained]

---

# NoFindings (use if zero candidates found)

Note: If scan was incomplete, Categories skipped MUST explain why. Do not imply bug-free when coverage was partial.

User's original question/concern: [restate]
Concerns addressed: [list which parts of user's ask were covered]
Concerns not addressed (and why): [if any]

Scope inspected:
- Entry points: [list]
- Modules: [list]
- Tests reviewed: [list]

Tools used:
- [tool/command] → [what it checked]

Not covered (and why):
- [areas skipped]

Searches tried:
- `cmd` → [output]
- `cmd` → [output]

Why nothing promoted:
