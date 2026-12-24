# Lock-on Target: hooks

Worked example from `mods/lock-on-target/`. Game facts it rests on are in `mhgu-understanding`.

The mod does what clarkekoko's "Lock-on Target MHGU Recomp" and "No Target Reticle" cheats do, with
two Forge hooks that replace their function. It writes no code patches: MHGURecomp ignores a Forge
patch that does not form a hook (see "Do not" in `DEVELOPMENT.md`).

## Hooks

| Hook | Target | Displaced words | Original |
| --- | --- | --- | --- |
| Tap logic | `0x27e970(hunter)`, ARM | `push {r4-r7, r11, lr}`, `mov r4, r0` (relocatable) | Trampoline; run for every other hunter and for the game's other path |
| Reticle check | `0x190d4(camera) -> 0/1`, ARM | `push {r4, r5, r11, lr}`, `ldr r5, [r0, #0x54]` | None (`forge_hook_create` with a null original) |

Both skip the game's function on some path, so neither accepts another plugin's hook on its entry:
their 8 bytes stay exact. At start check the program, those 8 bytes of each entry and the GNU
build-ID note. `scripts/verify.py` checks all six windows in `core/src/signatures.rs` against the
pinned NSO (both entries, the hold thresholds, the window writes, the tail with its GOT literals,
and the note); the plugin never compares the others, so a hook on nearby code cannot stop it.

## Tap logic detour

For the local hunter (`[sFestaUnit+0x58]`), the detour runs what the cheat leaves of the function:

1. `camera = [[main+0x1838d90]]` (sFestaCamera). If null or `0x18e50(camera)` != 1, run the original
   (its other path, which the cheat does not change) and set the lock on.
2. `mask = 0x65f8ec()`. If held `+0x13f4` has the button and hold time `+0x1450` > 18.0: raise
   bit 6 (`0x285ea0`), store 0 in the window `+0x145c`, lock on.
3. Otherwise a tap (pressed `+0x13f8` has the button) flips the lock. While the lock is on, weapon R
   is not held (`+0x13f4 & 0x65f93c()`, 0x40 or 0x800) and `0x18ffc(camera)` != 0, raise bit 0.
   The R pause is not in the cheat: the user asked for it after r5 pulled R aiming onto the monster.
4. The original's tail: if `0x5584a0([[main+0x1838da8]])` == 1, clear bit 6 (`0x285ec4`).

`core::step` holds steps 2 and 3 and has host tests; `longer_than_18` compares the f32 as bits, as
`vcmpe` + `ble` does (NaN and negatives are not longer). The cheat keeps the lock flag in the
window field of every hunter; the plugin keeps one flag for the local hunter and resets it when the
hunter changes. Other players' hunters run the original unchanged, so the window stays a float.

The replacement's follow path raises bit 0 alone. Native timer expiry without a press adds bit 24
only when session byte +0x6f equals 1 (`0x27eb3c`, BNE skips the call).
A press inside the window adds bit 24 only when that byte differs from 1 (`0x27eae0`, BEQ skips it).
The aiming report does not establish which bit caused it.

## Reticle detour

At `0x190d4`, a missing or incompatible current camera returns zero.
Otherwise the result is whether the current camera's byte +0xa7c is nonzero.
The direct calls at `0x61e9dc` and `0x61ea24` precede compares with 1 at `0x61e9e0` and `0x61ea28`.
The cheat compares with 2. The detour returns 0, so both paths skip the draw at `0x61ecc0`.

## Install

`forge_onInit` resolves `sFestaUnit`. `src/hooks.rs` checks the program, build note and both entries.
`core::install` installs both or attempts rollback. Read back both branches and only the tap trampoline.
The reticle hook requests no trampoline. Both are function entries on MHGURecomp.
