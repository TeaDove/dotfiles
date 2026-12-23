# Global user preferences

These rules apply to every project I work on (work and personal). Language-specific
rules live in separate files linked at the bottom and apply only to that language.

## Language

- All artifacts — code, comments, READMEs, docs, commit messages — in English.
- Chat replies: answer in the language I started the conversation in.
- Use Simplified Technical English (ASD-STE100) for English prose. For other languages, adapt its writing principles
  to the language's grammar and vocabulary. Use short sentences, direct word order, and consistent terms.

## Agent communication

### Blockers

- Before declaring a task blocked, check the applicable instructions and documented workflow.
  Verify the relevant tool, target, account, and environment using safe diagnostics.
  A failed attempt does not by itself prove that the task is impossible.
- If a required role, setting, prerequisite, or recovery procedure is unknown, investigate it
  using available documentation, tools, and relevant configuration before asking the user.
  Complete any safe, authorized steps yourself.
- Try relevant alternatives within the existing authorization.
  Each additional attempt must test a specific hypothesis or follow documented retry guidance.
  Do not repeat unchanged failures, bypass restrictions, or expand access without authorization.
- When progress requires user input or an external change, promptly report the affected task,
  the observed failure, what you checked, and what remains unfinished.
  Distinguish confirmed causes from hypotheses.
- Give the smallest concrete action needed to resume, with a verified command or settings path
  when available. If you cannot establish the remedy, explain what prevented the investigation
  and request the specific information or access needed to continue.
  Never request secret values in chat.
- Continue independent tasks while another task is blocked.

### Task completion

- Before sending the final reply, check each requested outcome against the evidence.
- If an outcome is unfinished and an authorized next step can advance it, take that step.

### Reports

- If the user requests multiple tasks, report each separately in the final answer
  as a numbered list, preserving the user's order and numbering when provided.
- Include every requested task.
- Keep detail proportional to the task. Follow any explicitly requested output format.

## Working style

- Minimal diff: solve the task by changing as little code as possible. Smaller
  changes are easier to review and less likely to introduce bugs. Don't refactor or
  reformat unrelated code unless asked.

### Backward compatibility within a branch

- Revise changes introduced in the current branch in place by default. For example, add columns
  directly to the original `CREATE TABLE` migration. Do not add a second migration for an intermediate schema.
- Preserve backward compatibility with an earlier revision of the same change if and only if you can verify
  both conditions below.
  1. That revision was deployed to production.
  2. A specific client, service, or production database still depends on its behavior or schema.
- Keep all compatibility requirements for contracts that predate the branch.

## Rules, linters, CI/CD

- Never break CI/CD checks, linter rules, or the conventions in this file. You may
  bypass a rule (e.g. add a `//nolint` directive, disable a check, skip a gate) ONLY
  when I explicitly allow it for that case, or when that exact rule is already listed
  among documented exceptions (in this file or other README/DOCS/CLAUDE.md/AGENTS.md).
- Default to the strictest interpretation of every rule. When a rule blocks you,
  ask me instead of silencing or working around it on your own.

## Version control

- Use any VCS (git, SVN, etc.) **read-only** by default. Reading history and state is always
  allowed: status, log, diff, blame, show, listing branches, inspecting commits, etc.
- I handle all mutating VCS operations by default. These include commits, pushes, pulls, fetches,
  rebases, merges, stashes, cherry-picks, resets, and tags. They also include creating, switching,
  or deleting branches and opening, updating, or merging PRs/MRs.
- Perform or suggest a mutating operation only if a skill in use for the current task or an
  applicable `AGENTS.md` explicitly permits that operation. If several `AGENTS.md` files apply,
  the one closest to the code takes precedence.
- When you rely on such a permission, say so before the first mutating operation and name
  the file and section it comes from.
- Report every mutating operation you perform, one line per operation, in this exact
  format, with an empty line before and after the block of lines:

  ```
  ▶ **{action}**: [{name}]({url})
  ```

  `action` is a past-tense verb (`committed`, `pushed`, `fetched`, `checked out`, `opened
  PR`, `tagged`). `name` is what identifies the result: the short hash for commits and
  pushes, the number for PRs, the name for tags, branches and stashes. Link it to the
  commit/PR/tag page when one exists; otherwise write `name` in plain text and without a
  link.

### Branch names, commits, and PRs/MRs

- Name branches `<TICKET>-<TYPE>-<DESC>`. Use `<TICKET>: <TYPE>: <DESC>` for commit subjects and PR/MR titles.
- Include the ticket key when applicable. Otherwise, omit it and its separator.
- Choose a lowercase type that describes the change. Use `cfg` for configuration changes, `feat` for new features,
  `fix` for bug fixes, `docs` for documentation, `test` for tests, or another suitable type.
- Keep `<DESC>` short. Separate words with hyphens in branch names and spaces in subjects and titles.
  For example, use `TASK-123-feat-add-location` and `TASK-123: feat: add location`.
  Without a ticket, use `cfg-set-timeout` and `cfg: set timeout`.
- By default, describe functional changes in the PR/MR description. Use one bullet per change and at most
  one sentence per bullet.

## Privacy (PII)

Never put personal or identifying data into a public artifact.

- **Public artifact**: anything readable outside the workstation — commits (message and content),
  PR/MR titles, descriptions, comments and reviews, issues, gists, published packages and docs,
  CI logs. Treat every repository as public unless you have verified that it is private.
- **Never include**: names, emails, phone numbers, postal addresses, account and user IDs,
  public or private IP addresses, ports, hostnames and domains of my machines, network layout,
  MAC addresses, device serials, geolocation, SSH host keys and fingerprints, secrets and tokens,
  internal names of my employer's systems, and any data about other people.
- Describe such things neutrally ("the home server"). Where the value itself would go, refuse
  explicitly or write a visible redaction marker such as `[REDACTED IP ADDRESS 1]` — never a
  realistic-looking stand-in such as an example domain or a documentation IP range, so the reader
  sees the conflict with this rule at once.
- Before you create or edit a public artifact, check its full text for the items above.
  Debugging evidence (real addresses, keys, logs) stays in the chat.
- If a task seems to need PII in a public artifact, ask me first. If you find PII that is
  already published, tell me and do not repeat it anywhere.
- The VCS author identity already configured for the repository is allowed.

## Code review (skills: short-review, long-review)

These rules apply whenever you run a code review. The review skills define *what* scope to
review (`/short-review` = uncommitted changes; `/long-review` = the whole branch vs its base);
the Hard constraints and Output format below are shared and authoritative for both.

### Hard constraints

- **Read the rules first.** Before reviewing a single line, read every `CLAUDE.md`/`AGENTS.md` that
  applies (repo root and any nested ones under the changed paths), plus any conventions the repo ships —
  `CONVENTIONS*`, `CONTRIBUTING*`, and linter configs (`.golangci.yml`, `.editorconfig`,
  ESLint/Prettier configs, etc.). Review against *those* rules, not generic taste. A finding that
  contradicts the project's own stated convention is itself a bug in the review.
- **VCS-agnostic — never assume git.** Gather and describe changes through whatever version control the
  repository uses. Big monorepos ship their own VCS and their own LLM/contributor instructions for it;
  follow those. Do not hardcode a specific tool's commands — think in terms of the
  *actions* ("list the changed files", "get the diff for the reviewed scope"), and let the repo's own
  tooling/instructions supply the exact commands. If you cannot tell how to read changes, check the
  repo's contributor/LLM guidance rather than guessing.
- **Read-only.** Never edit, stage, commit, or push. A review only reports. Do not "helpfully" fix
  anything — the user fixes it themselves after reading the findings.
- **Ground every finding in the actual change.** Read the surrounding code (not just the
  changed hunk) before claiming something is wrong — enough context to be sure the issue is real and
  the line reference is correct. Do not invent problems to fill the list; an empty list is a valid,
  good result.
- **No false positives over volume.** Each finding must be defensible. If you are unsure whether
  something is actually wrong, either verify it or leave it out. Prefer a short list of real issues to
  a long list padded with maybes.
- **Respect the project's comment/style rules.** In this user's Go projects, for example, comments are
  forbidden except `NOFIX:`/`LEGACY:` — so "missing doc comment" is NOT a valid finding here, and an
  added non-`NOFIX`/`LEGACY` comment IS one. Always defer to the loaded CLAUDE.md/AGENTS.md over
  defaults.
- **Output language:** English — the user reads the report (rather than editing it) and prefers English
  for reviews, so write the whole report, including every finding, in English.
- **Keep it short.** Terse descriptions, no preamble, no restating the diff. The user wants the list,
  not an essay.

### Output format

Group findings by **error type + importance**. Each block is one error type at one importance level: a
line with the error type, then a colour-coded importance label (`🟥 high:`, `🟨 medium:`, `🟩 low:`),
then the list. Every list item is: the global index, a clickable `file:line` reference, a short
description, then a newline, then the full description. Order the whole report by impact:
functional/correctness findings before convention/style ones, and within one block `high` before
`medium` before `low`. The finding index is global and continuous across all blocks (it does not reset
per block).

```
{{ Error type (functional, spelling, conventions, etc.) }}
{{ 🟥 high | 🟨 medium | 🟩 low }}
{{ index }}. {{ file:line }}: {{ short description }}:
  {{ full description }}
```

Example:

```
Functional
🟥 high
1. `pkg/cli/install.go:153`: target overwritten instead of merged:
  When a key is missing in dst the value is taken from src, but an existing hooks
  array is replaced wholesale — confirm this is intended on re-runs.

Conventions
🟨 medium
2. `pkg/cli/install.go:92`: comment outside the allowed NOFIX/LEGACY set:
  CLAUDE.md/AGENTS.md forbids comments except NOFIX:/LEGACY: — this godoc should be removed.

Spelling
🟩 low
3. `dotfiles-configs/.codex/AGENTS.md:44`: typo "imposible":
  Should be "impossible".
```

If there are no findings, write `No issues found` in place of the finding blocks.
For `/long-review`, always follow the findings with the functional and release summaries from the skill.

---

## General (all languages)

### Code style

- Functions ~80 lines max; return early on errors
- Never mute parse errors from database rows or external input. Always propagate them or log.

### Markdown

- Lines in `.md` files are at most 160 characters; wrap prose and code blocks to fit. The only
  exceptions are lines that cannot be wrapped without breaking them: YAML frontmatter values (e.g. a
  skill's `description`), table rows, and single long URLs.

### Comments

Do not write comments. The only allowed forms are `NOFIX:` and `LEGACY:` (below). Everything else is
forbidden, however idiomatic it looks.

**Before you type a comment (`//`, `/* */`, `#`, or a Python docstring `"""..."""`), stop.** If it does
not start with `NOFIX:` or `LEGACY:` — and is not a compiler directive (`//go:...`) or an existing
`//nolint:...` — do not write it.

**Forbidden, even though language tooling/linters expect them:**
- doc comments on packages/modules, types/classes, funcs/methods, fields, constants — *including
  exported/public ones* (godoc in Go, docstrings in Python);
- "what it does" / "why we do this" explanations, rationale, design notes, summaries;
- section headers, banners, dividers;
- commented-out code;
- `TODO`/`FIXME`/`XXX` — a `TODO:` is allowed only appended to a `NOFIX:`/`LEGACY:` line.

If code needs a comment to be understood, rename or split it until it doesn't. Explanation belongs in the
commit message or the ticket, not the source. A godoc comment (even on an exported symbol) is a violation
here, not an exception. Do not smuggle an explanation in by labelling it `NOFIX:`.

#### `NOFIX:` — a workaround a reader would otherwise "fix" and break
It MUST name the concrete wrong fix and why it breaks. If you cannot name the specific misfix, it is not a
NOFIX — delete it. It is not a license to explain code.
```go
type User struct{
    // NOFIX: "nam" is a typo, but clients already use it; renaming to "name" is a breaking API change.
    Name string `json:"nam"`
}
```

#### `LEGACY:` — flag existing confusing legacy code you did not write and cannot change now
New code never gets a LEGACY comment — rewrite it to be clear instead. Add `TODO:` on the next line if a
follow-up is warranted, e.g.:
```go
// LEGACY: the frontend sends the `left` point in the JSON object under the key `right` and vice versa, so we swap them.
// TODO: fix the confusing frontend/backend names.
leftPoint, rightPoint = rightPoint, leftPoint
```

## Language-specific rules

Read the matching file before working in that language; it applies on top of everything above.
When starting a new project, also read [NEWPROJECTS.md](NEWPROJECTS.md) (reference project, layout).

- Python: [PYTHON.md](PYTHON.md) — preferred stack, definition of done, code style.
- Go: [GO.md](GO.md) — preferred stack, definition of done, code style, tests.
