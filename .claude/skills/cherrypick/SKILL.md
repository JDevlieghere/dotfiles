---
name: cherrypick
description: Cherry-pick upstream llvm/llvm-project commits, named by radar, SHA, or PR, to a swiftlang/llvm-project stable or release branch and open the PR with gh. Finds missing prerequisites, weighs picking them against resolving conflicts by hand, and recommends one. Load when asked to cherry-pick or backport an upstream LLVM/LLDB change to the Swift fork.
argument-hint: "[target branch] <rdar://N | upstream SHA | upstream PR>..."
---

# Cherrypick to the Swift fork

Trial the picks, find what they depend on, recommend how much to take, pick, let
the user sign, verify the signatures, push, open the PR.

- Hand steps 1–4 to one subagent (Agent tool, `model: sonnet`) so their output
  stays out of this context. Give it the arguments and
  `${CLAUDE_SKILL_DIR}/SKILL.md`, to run those steps itself. It returns the
  remotes, `$TARGET`, `$BRANCH`, `$WT`, `$BASE`, and step 4's verdict: each
  option's SHAs in pick order, each conflict's cause and resolution, fork-only
  changes to the touched code. It cannot ask the user: it returns the question,
  and the answer goes back with SendMessage.
- Every command that creates a commit runs as
  `GIT_EDITOR=true git -c commit.gpgsign=false …`. Signing hangs on pinentry; the
  user signs in step 6.
- Push nothing until step 7 passes.
- Work in the worktree. Never move the user's HEAD.

## 1. Setup

Run from a clone that has the Swift fork as a remote.

```bash
remote() { git remote -v | grep -E "[:/]$1(\.git)?[[:space:]]+\(fetch\)" | cut -f1 | head -1; }
SWIFT=$(remote swiftlang/llvm-project)    # PR base
FORK=$(remote JDevlieghere/llvm-project)  # PR head
LLVM=$(remote llvm/llvm-project)          # if absent: git remote add llvm git@github.com:llvm/llvm-project.git
```

**Target.** An argument that names a branch on `$SWIFT`. Otherwise the current
branch, or else its upstream, when that is `next`, `stable/*`, or
`swift/release/*` on `$SWIFT`. Otherwise ask. Say which target was inferred.

```bash
git fetch --no-tags "$SWIFT" "$TARGET" && git fetch --no-tags "$LLVM" main
```

**Picks.** Resolve each remaining argument to an upstream commit:

- SHA: itself.
- PR: `gh pr view <N> --repo llvm/llvm-project --json mergeCommit --jq .mergeCommit.oid`
- Radar: `git log --format='%H %s' --grep '<N>' "$SWIFT/$TARGET..$LLVM/main"`. No
  match: look in the radar for an upstream PR or commit, else ask.

Order them oldest first: `git rev-list --reverse --no-walk <shas>`.

**Worktree.**

```bash
BRANCH=cherrypick-<full SHA>   # several picks: cherrypick-<topic>-<last component of target>
WT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")/.claude/worktrees/$BRANCH
git worktree add -b "$BRANCH" "$WT" "$SWIFT/$TARGET"
BASE=$(git -C "$WT" rev-parse HEAD)
# Upstream commits already cherry-picked to the target.
git log --format=%b "$LLVM/main..$BASE" |
  sed -n 's/^(cherry picked from commit \([0-9a-f]\{40\}\)).*/\1/p' | sort -u > "$WT.picked"
```

An existing branch or worktree: ask before reusing or removing it.

A commit is **on the target** when it is an ancestor of `$BASE` or listed in
`$WT.picked`. Drop picks already on the target and say so.

## 2. Trial

```bash
GIT_EDITOR=true git -C "$WT" -c commit.gpgsign=false cherry-pick -x <sha>
```

Pick in order. On a conflict, diagnose it per step 3 before `cherry-pick --abort`.
An empty pick is already on the target in another form: `cherry-pick --skip`.

## 3. Dependencies

A clean pick can still be broken. For each pick, clean or not, list the upstream
commits it needs that are not on the target.

**Follow-ups.** Later upstream commits that revert, reland, or fix it:
`git log --oneline --grep '<10-char SHA>' --grep '#<PR>' "<sha>..$LLVM/main"`.
A fix joins the picks. A revert without a reland: stop and report.

**Functional.** Earlier work the pick relies on without touching the same lines,
typically something that was never cherry-picked:

- Work named in the commit message or the upstream PR (`gh pr view`): "follow-up
  to", "depends on", "stacked on", a PR number, a SHA.
- Symbols the added lines use but the diff does not define: functions, types,
  enumerators, options, settings, test helpers, lit features. When
  `git -C "$WT" grep` finds none, `git log --oneline -S'<symbol>' "$BASE..<sha>^"`
  names the commit that added it.
- Unpicked history of the code it touches:
  `git log --format='%H %s' "$BASE..<sha>^" -- <files> | grep -vFf "$WT.picked"`.
  Read the ones in the same functions. Does the pick assume a field they
  populate, an invariant they establish, a path they add, a test they make pass?

**Conflicts.** For each conflicted hunk, find the cause:

- Upstream commits the target lacks:
  `git log --oneline -s -L <start>,<end>:<file> "$BASE..<sha>^"`, with the hunk's
  pre-image range from `git show <sha>`, less those on the target.
- Fork-only changes: `git log --oneline "$LLVM/main..$BASE" -- <file>`. No
  prerequisite fixes these. They are resolved by hand.

Rate each dependency **required** (without it the pick does not build or the fix
does not work), **likely** (the fix assumes its behavior; say how), or drop it.
Repeat for every dependency kept: it has follow-ups and dependencies of its own.
If the set is still growing past 20 commits, stop and report what is known.

## 4. Judge

**Clean:** every pick applies cleanly and nothing required or likely is
missing. Say so and go to step 6.

Otherwise build the options. Apply each chain in the worktree to prove it is
clean, with `git -C "$WT" reset --hard "$BASE"` between attempts.

- **Chain:** every prerequisite, then the picks. No hand edits.
- **Minimal:** the picks and their required functional dependencies, conflicts
  resolved by hand. Work the resolution out far enough to describe it.
- **Hybrid:** the cheap prerequisites and a smaller resolution.

Present one row per option:

| Option | Commits | Churn | Drags in | Hand edits |
|---|---|---|---|---|

Then weigh them:

- Extra commits: how many, NFC or behavior change, how far they reach beyond the
  fix, how settled they are upstream (age, follow-ups).
- Hand edits: mechanical (moved context, renamed identifier) or semantic (logic
  rewritten against different code). Do the pick's tests still cover the result?
  A hand-resolved commit drifts from upstream, so later picks to the same code
  conflict again.
- Likely dependencies: what breaks when one is left out.

Recommend one option and give the reason. Name the option that wins at the
opposite risk tolerance. Where the release stands is the user's call; do not
guess it. If no option is sound, say that instead. Ask which option to take.

## 5. Pick

Reset to `$BASE` and apply the chosen option. When a pick stops on a conflict,
run the `resolve-conflict` agent. Give it `$WT`, each hunk's cause from step 3,
the resolution described in step 4, and step 6's cmake and ninja commands, to run
in `$WT/build`. It stages the resolution, measures its fidelity to upstream, and
builds if that calls for it. Then
`GIT_EDITOR=true git -C "$WT" -c commit.gpgsign=false cherry-pick --continue`.
Show its report and how each hand-resolved commit differs from upstream:
`git range-diff --creation-factor=100 <sha>^! <new>^!`.

## 6. Sign

```bash
TREE=$(git -C "$WT" rev-parse 'HEAD^{tree}')
```

Show the target, `git log --oneline "$BASE..HEAD"`, the PR title and body, and
this command with the values filled in, for the user to run in their own
terminal:

```
git -C <WT> rebase --force-rebase --gpg-sign <BASE>
```

**Build while waiting, only if in doubt.** Doubt means a likely dependency left
out, or a clean pick into code where the target differs from upstream, unless a
later `resolve-conflict` build covered it. Hand-resolved commits were judged in
step 5. Clean picks with every symbol present need no build. Say which it is. No
tests are run either way.

The user's rebase rewrites files in `$WT`, so build a detached copy, in the
background:

```bash
git worktree add --detach "$WT.build" "$BRANCH"
mkdir "$WT.build/build" && cd "$WT.build/build"
~/dotfiles/scripts/llvm-cmake.py -r --no-swift --projects <touched projects>
ninja <the library targets that own the touched files>
```

`--no-swift` skips LLDB's Swift plugins. Say so when the picks touch them.

Stop and wait. The user's confirmation approves the push, the PR, and
its CI comment.

## 7. Verify

```bash
git -C "$WT" log --format='%G? %h %s' "$BASE..HEAD"   # every line starts with G
git -C "$WT" rev-parse 'HEAD^{tree}'                  # equals $TREE
```

Any other letter, or a different tree: push nothing, show the output, return to
step 6. A build still running: wait for it. A failed build: push nothing and
report the error.

## 8. Push and PR

```bash
git -C "$WT" push -u "$FORK" "$BRANCH"
URL=$(gh pr create --repo swiftlang/llvm-project --base "$TARGET" \
  --head "JDevlieghere:$BRANCH" --title "$TITLE" --body-file "$WT.body")
gh pr comment "$URL" --body '@swift-ci test'   # starts PR testing
```

- One commit: the title is its subject, the body its message body.
- Several: title `Cherrypick <topic> to <target>`, body a table
  `| Upstream | PR | Subject |` in pick order, prerequisites marked.
- Add `rdar://<N>` when a radar was given and the body lacks it.
- Add one line per hand-resolved commit on what differs from upstream. Run those
  lines through the `humanizer:humanizer` skill, if available.

Report the PR URL and the worktree path. Keep the worktree. Remove the build
copy: `git worktree remove --force "$WT.build"`.
