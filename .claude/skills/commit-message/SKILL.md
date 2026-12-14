---
name: commit-message
description: Conventions for drafting git commit messages. Load when asked to write a commit message, draft a commit, or run `git commit`. Covers subject-line bracket prefixes, NFC tagging, line-length and wrapping rules, imperative mood, body content focused on the why, and trailers like rdar:// references and `Assisted-by: Claude`.
---

# Commit messages

Draft commit messages in this format. Do not run `git commit` — output the message and let the user commit. Commit signing prompts a GPG pinentry that hangs Claude Code.

## Workflow

1. Run `git status` and `git diff --staged` (or `git diff` if nothing is staged) to see the actual change.
2. Run `git log -n 10 --oneline` in the same repo to match the local prefix conventions (component tags differ between repos — `[lldb]`, `[clang]`, `[DWARFLinker]`, etc.).
3. Draft subject + body following the rules below.
4. Run the draft through the `humanizer:humanizer` skill, if available.
5. Present the message to the user. Do not commit.

If the staged diff spans multiple unrelated logical changes, say so and suggest splitting before drafting — one logical change per commit.

## Subject line

Format: `[component] Imperative summary`

- **Bracket prefix** identifies the subsystem. Match what `git log` in the current repo uses.
- **One thing per bracket pair.** Never `[lldb, CMake]`. Use separate pairs when nesting is genuinely needed: `[lldb][CMake]`. Prefer a single pair when one suffices.
- **Aim for 50 characters, hard cap ~72** including the bracket prefix. GitHub will append ` (#NNNNN)` on squash-merge — that does not count against the limit.
- **Imperative mood, present tense.** "Add", "Fix", "Support" — not "Added", "Fixes", "Adding".
- **Sentence case** for the first word after the bracket. Capitalize proper nouns and identifiers as written in code.
- **No trailing period.**
- **`(NFC)` suffix** for non-functional changes (refactors, renames, comment-only, formatting). Use `(NFCI)` when the change is intended to be non-functional but you can't fully prove it (e.g. threading a parameter that should not change behavior). The suffix goes at the end of the subject, before any PR number.

Examples (good):
- `[lldb] Assert that CommandObject::DoExecute sets a return status`
- `[lldb-dap] Make lldbDAP an OBJECT library (NFC)`
- `[DWARFLinker] Emit DW_IDX_parent in the accelerator table`
- `[lldb][CMake] Force OBJECT libraries to also be STATIC`

Anti-patterns:
- `[lldb, dap] Fixed bug` — comma-listed tags, past tense, vague.
- `Updates the linker to handle Swift modules.` — no bracket, third-person, trailing period.
- `[lldb] Refactor` — too vague; say what was refactored and how.

## Body

Optional but usually present. Separate from the subject by one blank line. Wrap at 72 characters.

Write an executive summary: short, but not cryptic. Someone who knows the area should understand the problem and the fix in one read, without opening the diff or the PR. The default shape is two short paragraphs:

1. **The problem.** What breaks or is missing, and when. A few plain sentences.
2. **The fix.** What the change does, in a sentence or two.

Go past that only when the summary would be wrong or unintelligible without the extra piece.

What stays out (it belongs in the PR description, the issue, or the Radar):

- The investigation: how the bug was found, error transcripts, reproduction steps, measurements.
- Root-cause mechanics beyond the clause needed to state the problem.
- History: which commit exposed it, alternatives considered, follow-ups. Name a prior commit by short SHA only when the change reverts or directly fixes it.
- Restating what the diff already shows line by line.
- Marketing language ("greatly improves", "robust", "comprehensive").
- TODOs that belong in tracker tickets.

Accuracy is not a reason to keep a sentence. A draft of the example below also carried the CMake error transcript, why a prior full build does not help, and the commit that exposed the second race. All true, all cut:

```
[lldb] Fix framework install racing the script bindings

In a framework build, install-liblldb copies LLDB.framework while
lldb-python and lldb-lua may still be staging the bindings into it,
and the bindings' own install targets write the same files
concurrently. Either can make a parallel install fail.

Make install-liblldb wait for the staging targets and install the
bindings after it, through a helper shared by Python and Lua.
```

Imperative mood and present tense apply in the body too: "Pass STATIC alongside OBJECT so..." not "Passed STATIC...".

## Trailers

Place at the end of the body, separated by one blank line. One trailer per line.

- `rdar://NNNNNNNNN` — Apple-internal Radar reference, only include when the change is explicitly tied to a Radar.
- `Assisted-by: Claude` — when Claude materially helped author the change (drafted code, designed the approach). Omit for purely mechanical assistance.
- `Fixes #NNNNN` / `Closes #NNNNN` — only when the change actually closes a public GitHub issue.

Do not add `Co-Authored-By: Claude` or any other Claude attribution beyond `Assisted-by:` unless the user asks.

## When the body should be empty

A bare subject is fine for changes whose subject is fully self-describing and whose motivation is obvious from the diff (mechanical fixes, test updates after a rename, reverting a clearly-named commit). When in doubt, write the body.

## Output format

Return the message in a fenced block so the user can copy-paste:

```
[component] Imperative summary

What breaks or is missing, and when, in a few sentences wrapped at 72
columns.

What the change does.

rdar://NNNNNNNNN
Assisted-by: Claude
```

Do not prepend "Here is the commit message:" or similar — just the block.
