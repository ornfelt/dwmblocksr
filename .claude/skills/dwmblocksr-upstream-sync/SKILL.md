---
name: dwmblocksr-upstream-sync
description: Port new commits from the user's dwmblocks fork (~/.config/dwmblocks, the C dwmblocks that dwmblocksr was ported from) into dwmblocksr, one at a time and in order - but only those that are applicable and worth having in dwmblocksr, judged by how dwmblocksr differs from dwmblocks. Every dwmblocks commit after the baseline has a row in UPSTREAM_SYNC.md - pending until looked at - with its origin (the user's own or a torrinfail upstream commit), kind, status, handling and the dwmblocksr commit, and upstream_info.txt names the dwmblocks commit dwmblocksr is synced through. Ports each commit by intent following the dwmblocksr-dev skill, verifies with cargo, commits each with the dwmblocks subject and a dwmblocks-commit trailer, followed by a ledger commit. Asks before anything that would change a deliberate dwmblocksr difference or when it is unclear whether a commit belongs in dwmblocksr.
disable-model-invocation: true
argument-hint: "[empty means every remaining commit within the run budget, or: setup, status, rebuild, <dwmblocks-commit>, skip <dwmblocks-commit> <reason>, replay <dwmblocks-commit>]"
---

# Sync dwmblocks commits into dwmblocksr

dwmblocksr (`~/Code2/Rust/dwmblocksr`, branch `main`, remote `origin` =
`https://github.com/ornfelt/dwmblocksr`) is a Rust port of the user's dwmblocks fork. The
**source** of this sync is that dwmblocks:

| | |
| --- | --- |
| Source repo | `~/.config/dwmblocks` (branch `master`, `https://github.com/ornfelt/dwmblocks`) |
| What it is | torrinfail/dwmblocks plus the user's changes (async commands, clickable blocks, UTF-8-safe truncation, clearing the status on exit) and the user's blocks in `blocks.def.h` - the C that dwmblocksr was ported from |
| How it gets upstream fixes | its own `dwmblocks-upstream-sync` skill lands `https://github.com/torrinfail/dwmblocks` commits there, with their upstream subject |
| Read with | `git -C ~/.config/dwmblocks ...` - no remote is added, nothing is fetched into dwmblocksr |

**Read `.claude/skills/dwmblocksr-dev/SKILL.md` before porting anything.** It is the authority
on how a dwmblocks change becomes Rust: the file mapping, how C constructs are represented, the
safety rules (never crash, async-signal-safety after `fork()`, no allocation per update), the
places a config setting lives, and the verification steps. This skill only adds *which*
dwmblocks commits to port, in which order, and how they are tracked.

dwmblocksr is not a mechanical copy of dwmblocks. It is a function-for-function replica with
deliberate differences (Rust safety, a TOML config on top of compiled-in defaults, `ASYNC` and the
battery swap decided at startup, its own program name). So a dwmblocks commit is ported only when
it is **applicable** to dwmblocksr and **beneficial** there - see "Deciding whether a commit
belongs in dwmblocksr". Every dwmblocks commit still gets a row, so `UPSTREAM_SYNC.md` always
shows what was ported and why the rest was not.

The dwmblocks commits cannot be cherry-picked (different language and files): each one is read,
its intent understood, and the equivalent change made by hand in the dwmblocksr function of the
same name.

**Never write to `~/.config/dwmblocks`.** If a dwmblocks commit looks wrong, port it right and flag
it (see "Flagged for dwmblocks") - the user fixes dwmblocks with its own tooling.

## Arguments

- **none** - port the remaining dwmblocks commits, oldest first, within the per-run budget below.
- `setup` - or the ledger does not exist yet: create `UPSTREAM_SYNC.md` with the baseline and a
  row for every dwmblocks commit after it, filled per "Picking up the current state", update
  `upstream_info.txt`, commit both (see "Committing the ledger"), then continue as **none**.
- `status` - only report the baseline, the high-water mark, the remaining list, the open questions
  and the open "Flagged for dwmblocks" entries. When the ledger disagrees with the tree, report
  what "Picking up the current state" would change. Write nothing.
- `rebuild` - redo the ledger per "Picking up the current state", keeping the notes, Special
  handling entries, flags and open questions of rows the rebuild confirms. A ledger-only run.
- `<dwmblocks-commit>` - port just that dwmblocks commit, even out of order.
- `skip <dwmblocks-commit> <reason>` - record the commit as `skipped` (reason `declined`) without
  porting it, Handling `requested`, with the reason under "Special handling" in the user's words.
  Use this when the user answered "no" to an earlier question.
- `replay <dwmblocks-commit>` - redo a commit that already has a row, because the earlier port was
  wrong or incomplete, or because the user changed their mind about a skip. See "Replay".

## 1. Make sure both trees are ready

```bash
cd ~/Code2/Rust/dwmblocksr
git status --short             # must be clean before starting - otherwise stop and ask
git -C ~/.config/dwmblocks log -1 --format='%h %cs %s' master    # the source's current HEAD
```

Only **committed** dwmblocks history on `~/.config/dwmblocks`'s local `master` counts (it may be
ahead of `origin`; that is fine). Uncommitted changes there are ignored - mention them in the
report if `git -C ~/.config/dwmblocks status --short` shows any in `dwmblocks.c`, `blocks.def.h`,
`compile.sh` or `Makefile`. `blocks.h` is git-ignored there (a local copy of `blocks.def.h`,
which `compile.sh` edits temporarily); if it differs from `blocks.def.h`, say so in the report,
since the user may have changed blocks without committing them - but never port from it.

## 2. The baseline

The baseline is **`7c2db2f`** (`7c2db2fe9bd6cb6eae0851705ff494dbec9a5e8a`) - "Blocks without
icons, two space delimiter" (2026-10-31), ported as dwmblocksr `148ca90`. Everything at or before
it was mirrored into dwmblocksr by hand before this skill existed (the port itself on 2026-09-24,
then one dwmblocksr commit per dwmblocks change, with the same subject) and never comes up again.
The baseline is fixed and recorded in the ledger header; `upstream_info.txt` started there but
moves on with the high-water mark, so it is not the baseline.

```bash
BASE=7c2db2fe9bd6cb6eae0851705ff494dbec9a5e8a
git -C ~/.config/dwmblocks log --reverse --date-order --format='%h %cs %p | %s' "$BASE..master"
```

If `$BASE` is ever not an ancestor of dwmblocks' `master` (history rewritten there), stop and ask.

## 3. The ledger

`UPSTREAM_SYNC.md` in the repo root (tracked) is the progress file. Every run reads it first and
updates it last. It is a hint that makes orientation cheap, not the source of truth - the code is.

Shape:

```markdown
# dwmblocksr upstream sync ledger

Maintained by the `dwmblocksr-upstream-sync` skill. A hint, not the source of truth - the code is.

Source: the user's dwmblocks fork, `~/.config/dwmblocks` `master` (<https://github.com/ornfelt/dwmblocks>).
Baseline: `7c2db2f` - Blocks without icons, two space delimiter (2026-10-31), dwmblocksr `148ca90`.
Everything up to and including the baseline was ported before this ledger existed.
High-water mark: `<sha>` `<subject>` (every row up to and including this one is decided)
dwmblocks HEAD when last checked: `<sha>` `<subject>` (<date of the run>)
Remaining: `<n>` (`pending` and `asked` rows)

Statuses: `pending` (not looked at yet), `ported` (the change carried over 1:1 to the matching
dwmblocksr code), `adapted` (ported, but reshaped for dwmblocksr), `partial` (part ported, part
skipped - the notes say which), `skipped` (not ported - the notes start with the reason), `asked`
(waiting on an answer from the user, nothing written).

Origin: `own` (the user's own dwmblocks commit), `upstream` (a torrinfail/dwmblocks commit landed
in the fork by `dwmblocks-upstream-sync`), `merge` (a merge commit).

Kind: `code`, `config`, `docs`, `build`, `housekeeping` (see the skill's file map).

Handling: `as-is` (the dwmblocks change translated 1:1 to Rust per the dwmblocksr-dev skill, a
skip for a standard reason included), `needed` (changed, or skipped, because dwmblocksr differs
from dwmblocks), `requested` (changed, or skipped, because the user asked). Anything but `as-is`
has an entry under Special handling.

Skip reasons: `housekeeping`, `already in dwmblocksr`, `not applicable (rust)`,
`not applicable (build)`, `no counterpart`, `deviation`, `declined`, `merge, changes nothing`.

| # | Date | dwmblocks commit | Origin | Kind | Subject | Status | Handling | dwmblocksr commit | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Special handling

<one bullet per row whose Handling is not `as-is`: the row and commit, `needed` or `requested`,
what was done differently from the dwmblocks diff, and why - the dwmblocksr difference, or the
user's request in their own words>

## Flagged for dwmblocks

<one bullet per evident bug found in a ported commit's own change - see "Flagged for dwmblocks">

## Open questions

<one bullet per `asked` row: the question put to the user and what it is waiting on>
```

Rules for the ledger:

- **One row per dwmblocks commit after the baseline, every one of them** - ported, skipped,
  `asked` or `pending`. Each run first adds `pending` rows for the commits that have none yet (the
  `git log` of section 2, minus the commits that already have a row). Housekeeping commits
  (`update diff files`, `update upstream sync ledger`, skill files, ...) get rows too: they are
  what makes the ledger complete, and they are decided in bulk without a dwmblocksr commit.
- **Chronological order, oldest first**: rows are appended in that `--date-order` order and
  existing rows never move. `#` keeps counting up. `Date` is the commit date.
- **Origin**: `merge` when the commit has more than one parent; `upstream` when its subject is a
  torrinfail commit's - check with
  `git -C ~/.config/dwmblocks log --format=%h -F --grep='<subject>' upstream/master` (an exact
  subject match), or the commit has a row in `~/.config/dwmblocks/UPSTREAM_SYNC.md`; else `own`.
- **Kind** from the files the commit touches (see the file map); a commit touching code and config
  is `code`.
- **Handling** as above; `requested` wins over `needed`. An `adapted` or `partial` row always has
  `needed` or `requested`. Something the user asks for in the run is done and documented, never
  silently folded into the commit.
- A `skipped` row's notes **start with the skip reason** from the list, then the specifics
  (`not applicable (rust): the output buffer is a bounded slice`). The dwmblocksc sync skill reads
  these reasons to decide whether dwmblocksc follows dwmblocksr's decision, so pick the reason
  precisely.
- `dwmblocksr commit` is the short sha of the dwmblocksr commit carrying the
  `dwmblocks-commit:` trailer, or `-`.
- The **high-water mark** is the last row before the first row that is still `pending` or `asked`.
  A commit ported out of order gets its row decided but does not move the mark.
- `Remaining` is the `pending` and `asked` rows, recomputed each run, not carried over.
- The `Notes` column is where the real information lives: which dwmblocksr functions changed, what
  was reshaped or dropped and why, what went into `Config::default()`, the shipped and the user's
  config, and `flagged` when the row has an entry under "Flagged for dwmblocks".
- If the ledger disagrees with dwmblocksr's `main`, **the tree wins** and the rows concerned are
  rebuilt per "Picking up the current state" in the same run.

### upstream_info.txt

`upstream_info.txt` in the repo root (tracked) names the dwmblocks commit dwmblocksr is synced
through - the high-water mark's full hash (the baseline while no row after it is decided):

```text
dwmblocks
  commit <full hash of the high-water mark>
  commit <full hash of the second tip, only while the mark is a pair>
```

It changes whenever the high-water mark moves, and is committed with the ledger.

**One line per tip of the mark:** should the mark ever be a pair - `~/.config/dwmblocks`'s own line
and a line merged into it both have decided commits, neither tip containing the other - each tip
gets its own line, the newest (by commit date) first, and `<mark>..master` (dwmblocks' `master`)
means `master ^<tip> ^<tip>`. A tip that is an ancestor of another tip is dropped, which is how a
pair goes back to one line. The ledger's `High-water mark:` line names both tips while it is a pair.
`git_fork_status.py` (in `my_notes/scripts/git_stats`) excludes every line when counting. This rule
is the same in every upstream-sync skill.

### Picking up the current state

The ledger can be rebuilt from dwmblocksr's `main` and dwmblocks' `master` - on setup, in
`rebuild` mode, and whenever the ledger is missing rows, has a row for a commit not in
`$BASE..master`, or disagrees with the code. For each dwmblocks commit after the baseline, in
ledger order:

1. **An earlier sync**: `git log --format='%h %s' --grep="^dwmblocks-commit: <full sha>" main`
   finds the dwmblocksr commit that carries it. Fall back to the subject (with the program-name
   swaps of section 5) for a commit made by hand without the trailer. Found: `ported`, or
   `adapted` / `partial` with `needed` when the dwmblocksr commit clearly reshaped or left out part
   of it, naming that commit.
2. **Housekeeping**: only files of the housekeeping row of the file map: `skipped`
   (`housekeeping`).
3. **Already in dwmblocksr**: no such commit, but the change is in dwmblocksr's code by intent
   (check the matching function, not the text): `skipped` (`already in dwmblocksr (<how found>)`).
   Part of it: `pending` with a note saying which part is there.
4. **A no-change merge**: `skipped` (`merge, changes nothing`).
5. Otherwise `pending`.

Recompute the high-water mark, `Remaining` and `upstream_info.txt` from the rows. Say in the report
how many rows this added or changed and which commits were found already synced.

## 4. Deciding whether a commit belongs in dwmblocksr

Read the commit (`git -C ~/.config/dwmblocks show <sha>`; a merge with `--remerge-diff`,
cross-checked with `--cc` - empty is `skipped (merge, changes nothing)`) and the dwmblocksr code it
would touch. Then decide, in this order:

1. **Housekeeping** - touches only housekeeping files: `skipped (housekeeping)`, no dwmblocksr
   commit. For a mixed commit, the housekeeping part is ignored and the rest decided on its own.
2. **Already in dwmblocksr** - dwmblocksr already does what the commit makes dwmblocks do
   (dwmblocksr was ported with fixes, and the Rust rules prevent whole classes of bugs by
   construction): `skipped (already in dwmblocksr)`, saying where.
3. **Not applicable (rust)** - the commit fixes something that cannot happen in dwmblocksr: a
   buffer overflow or cut UTF-8 character (bounded `BlockStatus`/slices), a leak, an
   uninitialized variable, a C prototype or `signal()` declaration issue, a C-only compiler
   warning or a C standard compatibility fix (C23 and the like). **Check the dwmblocksr code
   before claiming this** - name the Rust construct that rules the bug out. If dwmblocksr has the
   same logic bug in a different form (it does not crash, but writes the wrong status, misses an
   update, leaves a zombie), it *is* applicable: port the behavioural part.
4. **Not applicable (build)** - `Makefile` flags, compiler options, link lines: dwmblocksr builds
   with Cargo and its own `Makefile`. Take the change only if it has a real counterpart (a library
   to link, an install path or step). `compile.sh` is special: its *build* steps (make, install,
   sudo) have no counterpart, but its **block selection** (the sb-battery handling) is
   dwmblocksr's `battery` key and `selectblocks(hasbattery())` - a change to that is applicable
   and lands in `src/config.rs`. dwmblocks has no version; dwmblocksr's `Cargo.toml` version is
   its own and is not bumped by this skill.
5. **No counterpart** - the commit only touches code dwmblocksr never had or dropped on purpose
   (`NO_X`, the OpenBSD paths, code removed by the port): `skipped (no counterpart)`. If
   dwmblocksr has the same dead code, port the removal.
6. **Deviation** - the commit would undo or conflict with a deliberate dwmblocksr difference (see
   "dwmblocksr's deliberate differences"). Do not decide this alone: **ask** (section 5, step 6),
   recommend a path, and record `asked`. After the answer it is `adapted`/`ported` with
   `requested`, or `skipped (deviation)` / `skipped (declined)` with `requested`.
7. **Otherwise port it.** The user's own dwmblocks commits are the user's intent for their status
   bar - a new or changed block, a signal, an interval, a delimiter, a behaviour change - and
   dwmblocksr is meant to track it. Upstream torrinfail commits that land in the fork are fixes
   and small improvements to code dwmblocksr replicates - port them unless one of the points above
   applies.

When a commit is applicable only in part, port that part and record `partial` with the notes
saying which hunks were left out and why (`needed`). When genuinely unsure whether a commit is
beneficial in dwmblocksr - it is not covered by the points above, or only arguably - **ask**
rather than guess.

### dwmblocksr's deliberate differences

Check a commit against these before porting it. Each is a reason to adapt rather than translate,
or to ask:

- **Drop-in replacement**: the same status text, the same signal byte before each block, the same
  click protocol (SIGRTMIN+n with the button as the `sigqueue` value) and the same `BLOCK_BUTTON`
  for the scripts in `~/.local/bin/statusbar` and `~/.local/bin/my_scripts`. A dwmblocks change to
  any of these is ported byte for byte - and if dwmr/dwmc read it (the status text, the signal
  bytes), say in the report that they may need the matching change.
- **Never crash** (dwmblocksr-dev priority 1): no panics on command output, config or signals; only
  async-signal-safe calls between `fork()` and exec (argv/envp built before forking); signal
  handlers only `write()` to the self-pipe. A dwmblocks change is never ported with a crash or an
  unsafe call in it - port it safely and flag it (see "Flagged for dwmblocks").
- **No allocation per update**: fixed, reused buffers (`BlockStatus`, `BlockCmd.out`,
  `statusstr`, the poll arrays); only a click may allocate.
- **Configuration**: `Config::default()` in `src/config.rs` is `blocks.def.h` plus `delim`,
  `delimLen` and `ASYNC`; the TOML loader puts `~/.config/dwmblocksr/config.toml` on top, with
  validation (the signal byte, icon and delimiter fit in `CMDLENGTH`; signals at most
  `SIGRTMAX-SIGRTMIN` and below 32). **`config/config.toml` must equal `Config::default()`**
  (test `shipped_config_matches_defaults`) - so a `blocks.def.h` change goes into both.
- **Compile-time switches are config**: `ASYNC` is `config.async`; a dwmblocks change under
  `#if ASYNC` goes into `getcmd_async`, under `#else` into `getcmd_sync`.
- **The battery swap is a startup decision**: compile.sh's build-time sb-battery handling is the
  blocks' `battery` key, applied by `load()` -> `selectblocks(hasbattery())`.
- **Program name**: the executable is `dwmblocksr`, its config `~/.config/dwmblocksr/config.toml`
  (not `blocks.h`). dwmr's `statusbar` option names the program to signal.
- **SIGPIPE** is reset to `SIG_DFL` in `main()`, because Rust ignores it and the commands would
  inherit that.
- dwmblocksr's `git log` records further decisions - when in doubt, read the history of the code a
  commit touches (`git log -S '<identifier>' --oneline -- src/`).

### The file map

| dwmblocks (`~/.config/dwmblocks`) | dwmblocksr | Kind |
| --- | --- | --- |
| `dwmblocks.c` | `src/dwmblocks.rs` (`main()` in `src/main.rs`) | code |
| `blocks.def.h` (the user's blocks, `delim`, `CMDLENGTH`, `ASYNC`) | `Config::default()` in `src/config.rs` **and** `config/config.toml`, plus the user's `~/.config/dwmblocksr/config.toml` (section 5); `RawConfig`/`parse()` for a new setting | config |
| `compile.sh` | block selection: `battery` key / `hasbattery()` / `selectblocks()` in `src/config.rs`; build steps: nothing | config / build |
| `Makefile` | `Cargo.toml`, `Makefile` - usually not applicable (see point 4) | build |
| `README.md` | `README.md`, `dwmblocksr.1` (only content that applies to dwmblocksr) | docs |
| `.claude/`, `*.diff`, `UPSTREAM_SYNC.md`, `upstream_info.txt`, `.gitignore`, `LICENSE` | nothing | housekeeping |

A file not in the table: read it and decide; add it to the table in this skill if it recurs.

## 5. Port each commit, in order

The work list is the ledger's `pending` rows, oldest first (for `<dwmblocks-commit>`, just that
one). If nothing is left, say dwmblocksr is caught up and stop.

For each commit in the work list:

1. **Read and decide** per section 4. A skip needs no dwmblocksr commit: fill in the row, then
   move on (it is committed with the next ledger commit, see "Committing the ledger").
2. **Flagged for dwmblocks** - while reading, check the commit's **own change** (not the code
   around it) for an evident bug: a crash, an out-of-bounds access, a leak, a wrong condition, a
   value used before it is set, a non-async-signal-safe call after `fork()` or in a handler,
   behaviour that contradicts the commit's own message. Style is not a bug. When there is one,
   port the commit's intent **without** the bug (Handling `needed`), carry on, and add an entry
   under "Flagged for dwmblocks": the row and commit, the dwmblocks file and function, what goes
   wrong, a repro, the suggested fix for dwmblocks, and the decision, `open` until the user
   decides. Put `flagged` in the row's notes. Do not edit dwmblocks.
3. **Port it** following the dwmblocksr-dev skill: map each hunk to the Rust function of the same
   name (lower-cased: `setupX` is `setupx`), keep dwmblocks' comments, naming and order, new
   globals as `Dwmblocks` fields (statics only for what a signal handler reads).
4. **Config** - a `blocks.def.h` change goes into `Config::default()` **and** `config/config.toml`
   (commented like the existing blocks; `\uXXXX` escapes for icons as the file already writes
   them), and into `RawConfig`/`parse()` with validation when it is a new setting; update the unit
   tests that check the blocks (`shipped_config_matches_defaults`, `icons_match_blocks_h`, ...).
   Then the **user's copy**, `~/.config/dwmblocksr/config.toml`: if it was identical to the shipped
   `config/config.toml` before this change
   (`git show HEAD:config/config.toml | diff - ~/.config/dwmblocksr/config.toml`), apply the same
   change to it so the two stay identical; otherwise leave it alone and say in the report exactly
   what to add. This standing rule is the user's request and overrides dwmblocksr-dev's "do not
   edit it unless asked". The user's copy is never part of a commit, and no backup copy is made.
5. **Docs** - update `dwmblocksr.1` and `README.md` when user-visible behaviour, blocks or config
   keys change, even when the dwmblocks commit did not touch its README.
6. **Ask first** - stop before committing when the port needs a decision that is the user's: a
   deliberate dwmblocksr difference would change, the drop-in protocol would change, the change is
   applicable only arguably, or porting it safely needs a restructure dwmblocks' change does not
   have. Explain what the commit does, what would change in dwmblocksr and why, with a recommended
   path, and wait. Leave the tree as it was (`git reset --hard HEAD && git clean -fd` after showing
   the planned change - the tree was clean at the start; restore the user's config copy if it was
   touched), record the row as `asked` with the question under "Open questions", and do not
   continue with later commits. Porting it after a "yes" is `requested`.
7. **Verify** (see below). Fix failures caused by this port; report pre-existing ones.
8. **Commit** - one dwmblocksr commit per dwmblocks commit, never squashed:

   ```bash
   git commit -m "<dwmblocks subject>" -m "<body>" -m "dwmblocks-commit: <full dwmblocks sha>"
   ```

   - **Subject**: the dwmblocks commit's subject, unchanged except for program names
     (`dwmblocks` -> `dwmblocksr`, `blocks.h`/`blocks.def.h` -> `config.toml` where it names the
     config file). Earlier mirrored commits kept the subject exactly (`Blocks without icons, two
     space delimiter` in both repos).
   - **Body**: what the change does in dwmblocksr and why (dwmblocks' body is the starting point;
     rewrite what does not apply, e.g. "the icon fields are empty in config/config.toml and
     Config::default()"), what was adapted from the dwmblocks diff, and what was tested. Wrap
     at 72.
   - **Trailer**: the last line is `dwmblocks-commit: <full 40-char dwmblocks sha>`, so a rebuild
     can match the commit exactly. For a `partial` port the trailer is the same; the body says what
     was left out.
   - **No `Co-Authored-By`** or any other attribution line, on this commit or the ledger commit.
   - The ledger is **not** part of this commit: edit `UPSTREAM_SYNC.md` and `upstream_info.txt`
     only after it exists.
9. **Record** the row (status, origin, kind, handling, dwmblocksr commit, notes), its Special
   handling / Flagged for dwmblocks entries, add pending rows for new dwmblocks commits, move the
   high-water mark, update `upstream_info.txt`, and commit the ledger:

   ```bash
   git add UPSTREAM_SYNC.md upstream_info.txt && git commit -m "update upstream sync ledger"
   ```

Then move on to the next commit.

### Committing the ledger

The ledger and `upstream_info.txt` are committed in the `update upstream sync ledger` commit after
each ported commit (step 9). A run that changes them without porting a commit - skips, `asked`,
`skip`, `setup`, `rebuild` - commits them the same way. When such decisions come before a ported
commit in the same run, fold them into that commit's ledger commit instead. A run of nothing but
housekeeping skips makes one ledger commit at the end. No attribution trailer.

### Replay

`replay <dwmblocks-commit>` never rewrites a commit already in `main` (it may be pushed). For a
ported commit, the correction - the rest of a `partial` port, a wrong translation, a fix the user
wants after a flag - is a new dwmblocksr commit on top, named for what it does and the dwmblocks
commit it follows up (e.g. `getcmd: <what was fixed> (follow-up to dwmblocks <short sha>)`), with
the same `dwmblocks-commit:` trailer, verified like any other, followed by the ledger commit. The
existing row is updated in place, never duplicated: Handling becomes `requested` when the user
asked for it, the Special handling entry says what was redone and quotes the request. For a commit
not ported yet (`asked`, `skipped`), replay ports it per this section.

## How much per run

One dwmblocks commit at a time - one dwmblocksr commit (plus its ledger commit) per ported
dwmblocks commit - but keep going through the work list until roughly **500 changed lines** of
dwmblocks diff have been ported in the run (`git -C ~/.config/dwmblocks show --numstat <sha>`, not
counting housekeeping files or skipped commits), or stop earlier at a logical point: a question for
the user, a large commit better done in its own run, or a group of related commits just completed
(a fix and its follow-up). Do not stop in the middle of such a group because the budget is reached;
finish it, then stop. Skips cost nothing against the budget - decide them all the way to the next
commit that needs porting.

Do not push. The user pushes. Do not run `sudo make install`; that is the user's call.

## Verification

dwmblocksr-dev's "Verifying a change", every time code or config changed:

```sh
cargo build && cargo clippy --all-targets   # no new warnings from the changed code
cargo test                                   # includes shipped_config_matches_defaults
cargo build --release
```

For a `code` commit that changes behaviour (status text, signals, clicks, async/sync commands,
exit), also run dwmblocksr-dev's functional test in a local Xvfb - root name read byte for byte
with a tiny `XFetchName` program and `od -c`, compared against `~/.config/dwmblocks/dwmblocks.c`
built in a scratch dir at the ported commit with the same blocks, with `-DASYNC=1` and `-DASYNC=0`
- and exercise what the commit changed. A config-only commit needs `cargo test` passing with the
new `config/config.toml`. If a check cannot run, say so; never report it as passed.

## Report

At the end, list per dwmblocks commit: sha, date, origin, kind, subject, the status and handling
with the skip reason or what was adapted, or the question it stopped on. Give any "Flagged for
dwmblocks" entry with its repro and suggested fix, any special handling with its reason, and what
was done to `~/.config/dwmblocksr/config.toml` (updated, or what the user must add). Say how many
`pending` rows were added and which rows a rebuild changed. Include the checks run and their
results, the dwmblocksr commits created, the new high-water mark and `upstream_info.txt`, and how
many rows remain. Remind the user that the dwmblocksc sync (`/dwmblocksc-upstream-sync` in
`~/Code2/C/dwmblocksc`) can now follow the rows decided in this run. If stopped on a question,
name the commit it is waiting on.
