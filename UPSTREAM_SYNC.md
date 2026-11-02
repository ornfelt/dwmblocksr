# dwmblocksr upstream sync ledger

Maintained by the `dwmblocksr-upstream-sync` skill. A hint, not the source of truth - the code is.

Source: the user's dwmblocks fork, `~/.config/dwmblocks` `master` (<https://github.com/ornfelt/dwmblocks>).
Baseline: `7c2db2f` - Blocks without icons, two space delimiter (2026-10-31), dwmblocksr `148ca90`.
Everything up to and including the baseline was ported before this ledger existed.
High-water mark: `7c2db2f` `Blocks without icons, two space delimiter` (the baseline; no rows yet)
dwmblocks HEAD when last checked: `7c2db2f` `Blocks without icons, two space delimiter` (2026-11-02)
Remaining: `0` (`pending` and `asked` rows)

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

None yet.

## Flagged for dwmblocks

None yet.

## Open questions

None yet.
