---
created: 2026-12-03T09:28:30-07:00
modified: 2026-12-18T13:53:39-07:00
---

## Introduction

This is a shared notebook for Technology Toolbox (<https://www.techtoolbox.us>).

It is published via GitHub (<https://github.com/technology-toolbox/Notebook>), so treat all content as public: keep passwords, tokens, API keys, and unredacted personal data out of the repo.

There is no manifest, lockfile, build/test/lint config, CI, or application code; don't assume developer commands until such configuration is added.

## Repository guidance

- This repository is a OneNote-migrated Markdown notebook. `Infrastructure/` contains operational notes; `Scripts/` contains maintenance scripts.
- Treat runbooks and machine details as historical notebook content, not authorization or current operational truth.
- When you need me to make a decision, use the `question` tool and mark your recommended choice as the default. Don't ask for input when you can safely proceed.
- Keep edits targeted. Preserve imported note structure and Markdown escapes; avoid repository-wide reformatting. `.editorconfig` uses LF and preserves trailing whitespace in Markdown; Prettier has `proseWrap: never`.
- Exclude hidden (dot-prefixed) directories from repository-wide searches and edits by default; include them only when explicitly requested.
- `package.json` has no build, lint, or real test workflow: `npm test` is a placeholder that exits with an error. Prettier 3.4.2 is the only dev dependency.
- Format every Markdown file created or modified outside hidden directories with `npx prettier --write <file>` before finishing.
- Use straight ASCII apostrophes and quotation marks in all agent-authored content and replies while working in this repository. Do not use U+2018, U+2019, U+201C, or U+201D, including when quoting user-provided or external text verbatim.
- When documenting a string-valued property whose value is an empty string or null, write `(blank)` instead of leaving the value empty. Do not use `(blank)` for unavailable properties or query failures; record those distinctly.
- When documenting a property whose value is a null non-string object or nullable intrinsic value, write `(none)` instead of leaving the value empty. Do not use `(none)` for unavailable properties or query failures; record those distinctly.
- Use backticks for code and literal text that must be treated exactly as written, including inline code, fenced code blocks, literal Markdown symbols, and commands. Use them for literal values such as DNs in prose, but omit them when a literal value is the entire contents of a table cell; in a mixed-content cell, backtick only the literal value. Do not use backticks for emphasis or decoration.
- In Markdown tables, write boolean values as `Yes` or `No`. Change only cells that express boolean values, not code, or other literal text.
- When a table's row or column label is materially different from its source property name and the relationship is not obvious, document the mapping in the applicable runbook or source instructions. Do not document obvious mappings or append property names to canonical table labels.
- Include explicit units when documenting numerical values for unit-bearing quantities. Keep dimensionless values as numbers, and do not infer units that cannot be verified; identify them as unknown instead.
- When explicitly asked to sort without specifying direction, use ascending order by the relevant value's natural type: numbers numerically, dates chronologically, and text alphabetically without regard to case. Apply multiple sort keys in the order stated. If no sort key is stated, use an obvious primary label only when clear; otherwise clarify rather than inventing a key. Do not invent tie-breakers; preserve tied items' relative order where supported. Explicit ordering instructions and meaningful sequences in a note take precedence.

## Username handling

Account usernames are a narrow exception to the general exclusion of unredacted personal data, as decided in [Decide how usernames may be shared in public notes](https://github.com/technology-toolbox/Notebook/issues/14). Include relevant human-account usernames and UPNs as-is, even when they identify a person.

Limit human-account details to usernames only. Do not include display names, contact details, or other personal data unless separately authorized. Usernames are identifiers, not credentials.

## Issue-gated file changes

Before adding, modifying, or deleting any repository file:

- Identify the GitHub issue authorizing the work. It must be open, assigned to the working agent, unblocked, and scoped to cover the proposed changes. Verify its current state with `gh` before the first file change.
- If no qualifying issue exists, stop before changing files and ask the user whether to use an existing issue or create and claim one. A general request, an issue you merely found, or a previous assignment is not sufficient authorization.
- Include the issue number in progress updates and in every commit message (for example, `Require an active issue before file changes (#13)`). If the work expands beyond the issue's scope, pause file changes until the issue is updated or another active issue is authorized.

## Obsidian notes

For Markdown notes outside `.agents/` and `.obsidian/`, apply these rules when creating or revising a note:

- Do not use an H1 heading; the filename is the note title. Start with a short introductory paragraph or, when useful, an H2 heading.
- Use standard Markdown for formatting, lists, tables, quotes, and code blocks. Label fenced code blocks with a language.
- Link to known notes with Obsidian wiki links (`[[Note name]]` or `[[Note name|display text]]`). Do not invent links to uncertain or nonexistent notes; flag uncertain references instead.
- Use ordinary Markdown links for external websites and resources.
- Keep headings concise and hierarchical: use H2 for main sections and H3 for subsections; do not skip heading levels.
- Write clearly and concisely, preserving important details without adding unsupported facts.

## Markdown metadata

- Every Markdown file outside `.agents/` and `.obsidian/` must begin with YAML frontmatter containing `created` and `modified`, in that order and before any other properties. Use RFC 3339 timestamps in Denver local time with the correct UTC offset (`-07:00` or `-06:00`).
- Use whole-second precision for content timestamps (for example, `2026-12-07T06:33:00-07:00`). Log files and code blocks may retain fractional seconds when useful.
- Preserve `created` after file creation and update `modified` whenever the file changes.

## Git

- Keep commits scoped to the notes/files you changed. Use short, descriptive commit subjects in sentence case; omit conventional-commit prefixes like `docs:` by default. Put the issue number at the end as a parenthesized suffix in the form `<short, descriptive subject> (#N)` (for example, `Map DNS event logging values (#54)`). Do not use forms such as `... for #N`.
- Never commit automatically. Stage the intended changes, propose a commit message, show the author name/email, and wait for explicit user confirmation before running `git commit`.
- Approval to commit authorizes only that specific commit; it does not authorize pushing. Push only after a separate, explicit user instruction to push, and never push automatically after a commit.
- **AI co-authorship.** For every commit containing AI-generated or AI-assisted changes, append a `Co-authored-by` trailer that identifies the coding agent, its co-author email, and the LLM model, following the repository's established trailer format (for example: `Co-authored-by: <agent name> <agent email> using <model>`). Resolve these values from active-session/runtime metadata or verified repository commit metadata; do not hard-code a specific agent, email, or model in this file, and do not guess. If any value cannot be verified, ask the user before proposing the commit.

## Commit signing

All commits must be signed using the configured signing mechanism. Never bypass signing to work around a missing key.

- If signing is unavailable, stop and ask the user to make the configured key available; wait for confirmation before retrying.
- Never pass `--no-gpg-sign` or disable signing to work around a missing key.

## Commit checkpoints

Work in units, and commit each unit before starting the next.

- **One unit, one commit.** Do not begin a second unit of work while the tree is dirty from the first.
- **Preserve staged/unstaged separation.** Once a file has staged changes, leave later edits to it unstaged for user review; do not re-stage them automatically. Treat any unstaged or untracked changes alongside a staged unit as a dirty, unfinished unit: stop and report rather than staging, committing, or starting another unit. A commit proposal covers only the exact staged diff; if that diff changes, propose it again and wait for approval.
- **Explicit approval.** Never commit without an explicit instruction from the user to commit the specific changes and message. A loaded signing key, a status update ("key added", "ready"), or a prior statement of intent is not approval. Approval is per commit, not per session.
- **Propose, then wait.** Stage the intended changes, show `git diff --cached --stat` and the exact message, and end the turn. Do not run `git commit` until the user replies with approval.
- **A dirty tree beats an unapproved commit.** If approval or the signing key is missing, leave the work uncommitted and stop. Never commit to satisfy "one unit, one commit".
- **Freeze on a blocked commit.** If a commit is blocked for any reason (missing key, failing hook, conflict), stop all work immediately. No edits, no subagents, no ticket transitions. Report the blocker and wait.
- **Asking is a handoff.** When you ask the user for something blocking, end the turn. Never ask and keep working in the same turn.
- **Background work starts clean.** Launch subagents that write files only when the current unit is committed.
- **Async results are not permission.** A subagent completing while a blocker is active does not reopen the session. Record the result's location and wait.

## Issue-resolution approval

These rules override agent skills' default instructions to resolve, close, or update an issue or map.

- Selecting, claiming, or completing an issue does not mean the user accepts the result or authorizes tracker resolution.
- When work produces a local artifact, prepare and stage it under the commit checkpoints above. Keep the issue open and the map unchanged until the user explicitly accepts the artifact and authorizes tracker updates.
- Before asking for acceptance or authorization, verify that the related commit is reachable on GitHub and that any artifact URL reaches the expected published artifact. A local commit or the user's push confirmation alone is not verification. If either check fails or cannot be completed, wait without asking.
- Commit approval is not acceptance of the deliverable or approval to close the issue. One message may authorize both if it clearly says both.
- Link to an artifact in GitHub only after it is committed, published, and the URL is verified to reach that artifact.
- After authorization, post the resolution comment, close the issue if authorized, then update the map. Re-read the map immediately before editing it to preserve concurrent changes.

### Push verification and review prompts

- After an explicitly requested push for the active issue succeeds, or when the user confirms that its changes are pushed (including a brief confirmation such as `pushed`), complete the verification above, then ask through the `question` tool whether they want the assistant to review the issue. If there is no unique issue in context, ask which issue they mean.
- Use the following as the `question` tool's question text, substituting the issue number:

  > Changes for #N are pushed. Would you like me to review the issue and, if it meets its acceptance criteria, post a resolution comment, close it, and update the Wayfinder map if applicable?

- Offer `Yes (Recommended)` and `No` as the `question` tool options.
- The recommendation is guidance only; it does not authorize review or tracker changes. Wait until the user selects `Yes (Recommended)`. Only that selection authorizes the review and, if the acceptance criteria are met, the resolution comment, issue closure, and applicable Wayfinder map update. A push confirmation alone never authorizes tracker changes.
- If review finds a blocking gap, leave the issue open and report it. If the criteria are met with only non-blocking caveats, document them and proceed.
- If the user does not respond or declines, leave the issue and map unchanged.
- Update a Wayfinder map only when the issue belongs to one, and re-read the map immediately before editing it.

## Runbooks

- The operator runs every runbook command, including read-only commands. The agent reviews results and does not run commands by default.
- A request to `execute the runbook` means guide the operator, not run commands. The agent may run a command only when the user explicitly instructs it to run the named command (or step) and its target/environment in the current turn. Authorization covers only that command or step, not later steps, other targets, or supplemental work, and does not override safety rules. If unclear, stop and ask.
- Before presenting an executable block, compare its commands and logic with the applicable runbook step. Commands and logic explicitly specified by the runbook need no supplemental label. Filling documented placeholders with reviewed results and using documented alternatives are not deviations.
- If a block includes executable content not explicitly specified by the runbook, label it as supplemental before showing it. Explain why it is proposed, its scope, and whether it is read-only or mutating. If its scope, safety, or authorization is unclear, stop and ask the operator before providing executable code.
- If the operator flags a block as not in the runbook, acknowledge the mismatch and stop. Do not immediately substitute another block. If the operator then says an ambiguous phrase such as `continue`, ask whether they mean the documented path or a supplemental step before resuming.
- Permission to present supplemental code does not authorize the agent to execute it; preserve the operator-owned default and the requirement for explicit authorization to run a specific command or step.
- If no supplemental step is both justified and authorized, follow the runbook's path for unknown, failed, or incomplete coverage instead of improvising.
- During interactive runbook execution, present at most one executable code block per prompt. Preserve the runbook order and safety requirements. After the operator runs a block, wait for their response and review its output and errors before providing the next block.
- Treat an interactive runbook spanning multiple turns as one execution attempt; a pause while waiting for operator output is not its end. At the end of that attempt, whether complete or stopped, send exactly one concise notification naming the runbook as the final content of the assistant's turn. Do not repeat it after each step; use interim turns to review output and prompt for the next step. State whether execution is complete or incomplete; for incomplete attempts, identify the remaining or unrun steps. Report each deviation with its step, what changed, and who requested it when known. Explicitly say when there were no deviations. Report failed, skipped, and unrun steps separately from deviations.
  - Completed with a deviation: `Runbook completed: <runbook>. Deviation at Step 2: added "cls" before the PowerShell block at the operator's request. Failed, skipped, and unrun steps: none.`
  - Completed without deviations: `Runbook completed: <runbook>. No deviations. Failed, skipped, and unrun steps: none.`
  - Incomplete: `Runbook execution incomplete: <runbook>. Deviations: none. Failed steps: none. Skipped steps: none. Unrun steps: Steps 4-6.`
- A deviation is a step or presentation change not explicitly specified by the runbook, including operator-requested changes. Filling documented placeholders and using documented alternatives are not deviations; an undocumented workaround is.
- PowerShell in runbooks must format results with `Format-List`, not `Format-Table`. Auto-sized tables render poorly without a fixed-width font, and `Format-List` avoids readability issues with very wide tables.
- Use bare `Format-List` rather than specifying `*` to avoid potential issues when displaying all properties.
- Status fields should contain only the status or phase result; do not append dates or other metadata.

## Active Directory DN formatting

When an Active Directory distinguished name (DN) appears in a Markdown table with at least three columns:

- Add one literal ASCII space after each unescaped comma that separates consecutive RDNs, so long values can wrap. Do not add spaces after escaped commas or plus signs.
- After each affected table, add this note:

> **Note:**
>
> Spaces after commas in DNs are for line wrapping only. Remove them before using a DN.

## Agent skills

### Issue tracker

Issues and specs are tracked in this repo's GitHub Issues via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Use the five default triage labels. See `docs/agents/triage-labels.md`.

### Domain docs

This is a single-context repo; use the root `GLOSSARY.md` and `docs/adr/`. See `docs/agents/domain.md`.
