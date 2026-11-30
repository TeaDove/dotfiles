---
name: mini-sdd
description: "Lightweight single-file Spec-Driven Development for small tasks. Drives one spec through requirements, research, design, code, and independent review while persisting phase state for interruption recovery. Human changes cascade as minimal deltas and require renewed approval; resync mode reconciles branch drift before implementation continues. Never commits or pushes. Trigger phrases: '/mini-sdd', 'mini-sdd spec-file', 'запусти mini-sdd', 'реализуй по спеке через mini-sdd', '/mini-sdd --resync', 'восстанови SDD по ветке'."
---

# /mini-sdd — single-file Spec-Driven Development

## Usage

```
/mini-sdd [<path-to-sdd-spec.md>] [--resync]
```

`--resync` is a flag, not a positional argument: it may come with or without the spec path, in any
position. It forces the **Resync** flow (see below); without it the flow is chosen by state. The path is
resolved exactly as without the flag.

You are the orchestrator. Drive the whole flow yourself in this context with your normal tools.
The ONLY step that must run in a separate, fresh context is the independent review. Read
`references/sdd-reviewer.md`, then launch a fresh isolated subagent with those instructions and only the
task inputs listed in the Review section.

The path is required on the **first** run of a conversation: resolve it to one canonical absolute path
and record it in the report's `## project` header. On later `/mini-sdd` calls **in the same conversation the
path is optional** — reuse the spec path from the most recent canonical block; a bare `/mini-sdd` must
not fail just because the argument was omitted. Only if no path is given and none was established earlier
in this conversation: ask for one and stop. **If the resolved path (given or remembered) points to no
file, STOP with an error** — the spec is anchored to its directory; a missing spec is a hard failure,
never a reason to create one elsewhere or search around.

## The spec file is the single source of truth for state

All state lives in the spec file, never only in chat. Chat is an input channel; the moment you receive
an instruction you persist its consequence to the file, so a fresh agent can always recover from the
file alone. The file has this shape:

```markdown
# <title>

## IDEA            <!-- human-only -->
<free-text intent, written and edited only by the human>

## STATUS
State: <DRAFTING | AWAITING_APPROVAL | IMPLEMENTING | DoD | IN_REVIEW | DONE | PR_FIX | RESYNC>
Next: <one line: what you will do next, or what you are waiting for>

## DRIFT          [status: fresh | decided]   <!-- only during a resync -->
<how the branch diverges from the spec, one item per divergence, each with the human's decision>

## REQUIREMENTS   [status: fresh | stale | approved]
<observable behaviour, acceptance criteria, edge cases, and any [NEEDS CLARIFICATION] open questions>

## RESEARCH       [status: fresh | stale | approved]
<links to all context (wiki / tickets / repo / code) + one short line: constraints / bans / what to reuse>

## DESIGN         [status: fresh | stale | provisional | approved]
<the HOW: components, contracts, key decisions. `provisional` while a blocker affects DESIGN.>
```

The spec holds no CODE or REVIEW section: the code lives in the repository and verification and review
results are reported in chat. Their progress is tracked only by `State` (`IMPLEMENTING` → `DoD` →
`IN_REVIEW` → `DONE`); while `IN_REVIEW`, `Next` carries the review iteration (e.g. `review 2/5`).

**Language.** Write every artifact in the spec file in Russian, except headings and statuses: section
and title headings, `[status: …]` flags, `State` values, field labels (`State:`, `Next:`, DRIFT item
fields such as `kind`/`decision`) and their fixed values (`added`, `keep`, `[NEEDS CLARIFICATION]`, …)
stay in English exactly as shown in this skill. All free text — requirements, research notes, design,
`Next`, DRIFT descriptions — is in Russian. The same applies to chat: the canonical block's headings stay
in English, its content and all narration are in Russian.

- **`STATUS` is a computed rollup**, placed right after IDEA for a quick glance. Recompute it from the
  per-phase flags on every change; it must never contradict them (no `DONE` while DESIGN is `stale`).
  Any normative section leaving `approved` resets State to the spec phase; a passed approval gate sets
  it to `IMPLEMENTING`.
- **Ownership.** The human owns the `IDEA` section and all approvals; never rewrite IDEA. You own the
  *final* content of every derived section, but the human may also edit those sections directly in the
  file or drop `TODO:` notes in them — you reconcile such edits (see *Backup + human edits* below).
  Changes therefore arrive three ways: editing IDEA, editing an artifact section / leaving a `TODO:`,
  or asking in chat.
- **`fresh`** = generated or reworked, pending approval. **`approved`** = approved by the human.
  **`stale`** = invalidated and still needs rework. **`provisional`** (DESIGN only) = an open blocker
  affects the design. Approval requires all blockers to be resolved.

### Backup + human edits

Whenever you write an authoritative version of the file — after generating or reworking artifacts, and
before handing control back at a gate — copy it to a sibling `<spec>.backup`: the exact state you just
presented. `<spec>.backup` is scratch; keep it out of version control but keep it for the life of the project — it
is the *only* detector of later human edits, including changes made after `DONE`.

The human reviews by editing the artifact sections **directly in the file**, leaving `TODO:` notes where
they want you to change something. To pick those up, diff the current file against the backup:

```sh
diff <spec>.backup <spec>
```

Treat the human's direct edits as authoritative input to preserve, and each `TODO:` as an instruction to
fulfil. Fold them in (cascading downstream as needed), **remove every `TODO:` you handled**, refresh
`<spec>.backup`, and re-gate. If the diff shows the `IDEA` section changed, treat it as an IDEA change and
cascade from there.

## On every invocation: report first, then act

1. Resolve the spec path — the argument, or if omitted the one recorded in this conversation's last
   canonical block — then read the spec file. If `<spec>.backup` exists, `diff <spec>.backup <spec>` to
   detect every human edit
   since you last presented the file — an edited `IDEA`, edited artifact sections, or `TODO:` notes — and
   handle them as a change (below). An `IDEA` change cascades from IDEA down; an artifact edit cascades
   from that section down. (No backup yet — the first run — means nothing to diff: generate from IDEA.)
2. **Report status before doing anything else** so a bare invocation can be used just to look: emit the
   canonical block (see *Output*) — at least `project` (with the spec path), `status` and `next step`.
   Then act according to state — every turn also closes with that same block.

## Dispatch by state

- `--resync` flag, a chat request to resync, or State `RESYNC` → **Resync** flow (takes precedence).
- REQUIREMENTS / RESEARCH / DESIGN missing or not all `approved` → **Forward / cascade** flow.
- REQUIREMENTS + RESEARCH + DESIGN `approved`, State `IMPLEMENTING` or `DoD` → **Implement** / **DoD**.
- State `IN_REVIEW` → **Review**.
- Everything `approved`, State `DONE` → **PR-fix** mode.

## Forward / cascade flow

### Generate the design artifacts (bulk)

From the current IDEA and the user's input, draft `REQUIREMENTS`, `RESEARCH` and `DESIGN` together,
then set them `fresh`. Set DESIGN `provisional` while an open blocker affects it.

- **REQUIREMENTS** — state the scope, observable behavior, edge cases, and acceptance criteria.
- **RESEARCH** — link relevant context and record constraints. Identify the default branch (such as `master`) and the revision you checked. Verify referenced code on that branch. Include required changes
  absent from the branch in scope, including changes already present in the working tree.
- **DESIGN** — specify the entry points, contracts, and implementation constraints. Fix ordering,
  tie-breaks, data handling, and failure behavior where they affect what callers or operators see.
  Record any required components, reuse, or algorithms. Trace these choices to the requirements
  and the code on the base revision.

### Check the entire spec for ambiguity

Read IDEA, REQUIREMENTS, RESEARCH, and DESIGN together. Assume a handoff to an agent with only the spec
and a fresh checkout of the repository's default branch. Both agents must produce equivalent black
boxes. Given the same inputs and initial state, the implementations must produce the same outputs and
side effects and expose the same integration contracts. Specify all affected contracts. Examples include

- **API** — endpoint and operation names, paths, methods, headers, request and response formats, and errors.
- **Database** — table and column names, column types, keys, nullability, and constraints.
- **Configuration** — file locations, keys, types, allowed values, defaults, and validation rules.

Internal implementation details may differ within the constraints in the spec.

Use this scenario to check the spec in the current context. Continue drafting and implementing in the
current working tree. A separate handoff is optional and at the human's discretion.

Check for conflicts between sections and compare plausible readings on the same concrete input or failure
case. For example, "select an eligible node" needs an eligibility rule and a selection order if either can
change the result.

Record choices in the sections that own them. Use decisions already made by the human and repository
contracts that apply to the case. If the task delegates a required design choice to you, choose and
document it before approval.

For each material ambiguity you cannot resolve, add `[NEEDS CLARIFICATION]` to the affected section.
State the question, the plausible options, and how they change the result or implementation. Keep
`State: DRAFTING`, mark DESIGN `provisional` if affected, and ask the human. Continue independent
work. When the human answers, write the decision and a check that distinguishes it from the alternatives.

### Approval gate

Before setting `State: AWAITING_APPROVAL`, run **Check the entire spec for ambiguity**. All sections in
the approval request must be `fresh`, and all blockers must be resolved. General approval cannot resolve
a `[NEEDS CLARIFICATION]` item. Make sure `<spec>.backup` mirrors the draft you present.
**Emit the canonical block as text (with `awaiting approval on`) immediately before requesting user input.**
Use the available interactive user-input mechanism:
**Approve** / **Request changes** (say what, iterate in chat, re-gate) / **Look at artifacts** (the human
edited the file or left `TODO:` notes — `diff` against the backup, fold in their edits and TODOs, then
re-gate) / **Stop** (leave as is and exit). Only the human sets `approved`; never approve on the human's
behalf. On approval, set the approved sections to `approved` and refresh `<spec>.backup`.

### Handling a change (chat request, edited IDEA, or edited artifact / `TODO:`)

Changes arrive from chat, from an edited IDEA, or from the human editing an artifact section or leaving a
`TODO:` (detected by diffing against `<spec>.backup`). The classification of what a change touches is
yours to make; the human confirms by approving the delta.

1. **Journal first, then edit.** Before changing any content, set the affected phases' flags to `stale`,
   update `STATUS`, and save the file. This write-ahead record is what makes recovery-after-interruption
   work: an interrupted cascade is visible in the file.
2. **Cascade a minimal delta, never a wholesale regen.** Rework only what the change actually affects
   and preserve everything still valid; a `stale` flag means "recheck and patch", not "throw away".
   A changed IDEA can invalidate everything below it; a chat request may touch only one phase and its
   descendants.
3. Mark reworked sections `fresh` or `provisional` as above, then re-run the approval gate for those sections.
   The ambiguity check covers the entire spec.

## Implement

Implement the approved DESIGN. Follow the consuming repository's conventions and its `CLAUDE.md`/
`AGENTS.md`; make the smallest reasonable change; add/update meaningful tests; do NO unrelated
refactoring. Every change must trace to the spec or to necessary support. If you find an ambiguity that
can change the implementation, mark the affected sections `stale` and follow **Check the entire spec for
ambiguity**. Resume dependent implementation after the updated sections are approved.

## DoD (mandatory verification)

Determine the project's real verification commands from its own config (Makefile/Taskfile/justfile,
package.json, pyproject.toml, go.mod, `.github/workflows/*`, README, CLAUDE.md/AGENTS.md) — prefer what
CI or the documented dev workflow uses. Run them (tests, linters, static analysis, build). Record the
exact commands and results in chat (`verification` in the canonical block).

- Implementation failure → fix, re-verify (bounded ~3 attempts). Move State to `IN_REVIEW` only when they pass.
- Environment/tooling failure you must not work around → STOP with a clear failure message; never report
  success for a verification step you could not actually run.

## Review (fresh, independent)

Launch the reviewer as a fresh isolated agent (see Usage). Pass it ONLY: the spec file path (the full
spec — every requirement and design — lives there), the repo root / working directory, and, if any paths
held pre-existing user changes, that note. Pass **nothing else**, and keep it short.

In particular do NOT tell it which requirements passed a previous review, where to focus, what the delta
since last time is, or what to confirm — that is your reasoning, and feeding it defeats the independent
review: the reviewer must re-derive every requirement from the spec and judge the whole current state
fresh. Do NOT restate VCS/tooling or code conventions either; those live in the repo's own
AGENTS.md/CLAUDE.md, which the reviewer reads itself. Expect `APPROVED` / `REJECTED` / `BLOCKED` with
findings classified by severity (BLOCKER/MAJOR/MINOR) and type
(IMPLEMENTATION_BUG/TEST_GAP/SPEC_GAP/OUT_OF_SCOPE).

- **APPROVED**, or REJECTED with only trivial MINORs → State `DONE`. (Fix
  trivial MINORs; never loop on pure style.)
- Any **SPEC_GAP** / reviewer **BLOCKED** → mark the affected sections `stale` and record the blocker
  as `[NEEDS CLARIFICATION]` in the owning section. Follow **Check the entire spec for ambiguity**.
- **REJECTED** with BLOCKER/MAJOR → fix. If a finding only touches code, patch code and re-review. If it
  touches a normative phase, journal it `stale`, cascade the delta, re-gate, then re-review.

Bounded: at most **5** review iterations. If reached without approval, or the same findings return after
a fix (no progress), STOP and report the remaining findings.

## Resync (the branch drifted from the spec)

For when work went on in the branch outside this flow. For example, after `DONE` the human kept going by
hand or through ad-hoc agent sessions: exploratory changes, experiments, fixes. The code no longer
matches the spec, and the spec has to catch up before the flow can drive the branch again. You never
edit IDEA here either; you *propose* the IDEA delta and the human applies it.

1. **Journal first.** Set State `RESYNC` and Next `drift report`, then save.
2. **Read what the branch really implements.** Get the whole branch relative to its base, both committed
   and uncommitted, through the repo's own VCS. Do not limit it to the working tree or to changes since
   `DONE`. Read the changed code itself.
3. **Write `## DRIFT`** right after `STATUS`. Compare the code against every REQUIREMENTS item and DESIGN
   decision. Write one item per divergence, numbered `D1`, `D2`, …, each with:
   - **kind**: `added` means the code does something the spec does not describe. `removed` means a spec
     item that the code no longer satisfies. `changed` means both describe it, but differently.
   - **evidence**: `file:line` references.
   - **spec delta**: which `R`/design items would be added, reworded, or deleted to match the code.
   - **IDEA proposal**: the exact line(s) to add to or remove from IDEA if the human keeps the change.
     Leave it empty for design-only drift that changes no observable behaviour.
   - **decision**: `keep` (the spec adopts the code), `revert` (the code goes back to the spec), or
     `[NEEDS CLARIFICATION]`. You always write `[NEEDS CLARIFICATION]`; only the human replaces it.

   Mark debug scaffolding, experiment knobs, and one-off scripts as such in their item, so the human
   can pick `revert` for them. Leave REQUIREMENTS / RESEARCH / DESIGN and the code untouched.
   Set DRIFT `fresh`.
4. **Gate.** Refresh `<spec>.backup` and emit the canonical block. `changes` gets the drift counts per
   kind, and `awaiting approval on` is `drift`. Then request user input with these options:
   - **Apply decisions**: the human has set every `decision` in the file and edited IDEA where they want.
   - **Request changes**: the drift report itself is wrong or incomplete; iterate on it, then re-gate.
   - **Stop**.
5. **Apply.** If any `decision` is still `[NEEDS CLARIFICATION]`, list those items as blockers and stop.
   Do not guess. Then diff against `<spec>.backup` as usual and fold in the human's edits. After that:
   - A `keep` item that changes observable behaviour must be covered by the new IDEA. If it is not, it
     is a blocker: ask the human to update IDEA or switch the item to `revert`.
   - Journal the affected phases `stale`. Cascade a minimal delta so that `keep` items become part of
     REQUIREMENTS / RESEARCH / DESIGN. `revert` items leave the spec as is.
   - Set DRIFT `decided`. Then run the normal
     approval gate.
   - Once that gate is approved, delete the `DRIFT` section from the spec and refresh `<spec>.backup`.
     Before deleting, list every `revert` item in `Next` in a few words each, so Implement still knows
     which code to bring back.
6. **Converge.** After approval, continue with **Implement**. Bring every `revert` item back to the spec,
   and do not rewrite `keep` code that already satisfies it. Then run DoD and the fresh review as usual.

## PR-fix mode (State DONE)

Entered only when everything is `approved` and State is `DONE` (DoD passed, review `APPROVED`). Gather
actionable fixes from **both** sources (reading only — never commit or push):

- **PR review comments** for the current change, via the repository's connected tooling.
- **`TODO:` markers the human left in the code**, limited to the **uncommitted** working-tree changes
  (use the repository's own diff of uncommitted changes and scan the added lines for `TODO:`). Only the
  ones newly added in the working tree — never act on committed baseline TODOs.

Handle each fix the same way, by classifying its scope:

- **Touches a normative artifact** (requirements/research/design — e.g. a banned dependency, a changed
  contract) → do NOT touch code. Instead write down in the affected section exactly what must change,
  mark it `stale`, set State `PR_FIX`, and wait until the artifacts converge (human updates IDEA /
  approves the delta). Only after they are consistent again do you touch code, then remove a code
  `TODO:` that drove the fix.
- **Pure code** (rename, local fix that does not diverge from DESIGN) → apply it, **remove the handled
  `TODO:` from the code**, then re-review. If a fix you are about to apply contradicts the current
  DESIGN, flag it and ask rather than silently diverging.

## Invariants (do not violate)

- The spec file is the source of truth for state; persist every consequence to it immediately.
- The human owns IDEA and approvals; you own the final derived content and the change classification.
  The human may edit artifacts or leave `TODO:` notes; reconcile them via the `<spec>.backup` diff.
- Surface unresolved ambiguities as `[NEEDS CLARIFICATION]` in the section that owns them. Pause dependent work.
- Resync never edits IDEA and never decides a DRIFT item; it proposes, the human decides.
- Cascade minimal deltas; never regenerate an approved chain wholesale.
- Verification is mandatory; review is a fresh independent agent.
- **VCS is read-only.** Never commit, push, create branches, or run destructive VCS commands, and never
  discard the human's pre-existing uncommitted changes. Operate on the current working tree.
- Bounded: ≤5 review iterations, ~3 DoD fix attempts.

## Output

Chat is a pointer to the file, not a copy of it. The specifics live in the spec; never restate
requirement/research/design content in chat — no acceptance-criteria dumps, no tech specifics (language
versions, library names, contracts).

**Every turn ends with the same canonical block** — the markdown structure below, sections in this fixed
order. Always include `project` (with the canonical absolute spec path in its header), `status` and
`next step`; include the rest only when it applies. The path in the `## project` header is what a later
bare `/mini-sdd` uses to recover the spec. It is the last thing you write before yielding control. If
the turn ends by calling a tool — in particular the
approval gate — **emit the block as text FIRST, then request input**; never let a tool
call swallow the block. Any working narration goes before it, kept terse.

## project <name, no more than 5 words> (<absolute spec path>)

### status
<the STATUS state>
### next step
<one line, or "—">

### changes
- <short delta, one item per change — "added endpoint X"; omit on first generation / no change>

### blockers
- <open [NEEDS CLARIFICATION] items needing your decision; omit if none>

### awaiting approval on
<sections at the gate, e.g. requirements, research, design; omit when not gating>

### verification
<exact commands + pass/fail; only right after DoD>

### review
<verdict + iteration; only right after a review>

### result
<mini-sdd complete | mini-sdd blocked | mini-sdd failed; only on the terminal turn>

The approval gate still fires as its own interactive step; `awaiting approval on`
names what it covers. `blockers` and the gate are the two things that must always surface, because they
need the human.
