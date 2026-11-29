# Graphics menu: snapshot, Cancel and mode-request transition

## Counterparts and evidence

The static registration row `00556068` retains init callback `00448440`, redirects runtime descriptor+0ch from original **`004484e0`** to Modern **`004484bc`**, and removes the original return-zero stub at descriptor+10h. The [registration comparison](original-modern-menu-callback-table.md) proves these relationships; the Modern callback is not paired with original code at its new address.

The [audit script](scripts/audit_graphics_menu_transition_difference.py) pins executable hashes and retains complete init/transition bodies and selected Modern dependencies. [Manifest](evidence/audits/original-modern-graphics-menu-transition.json). Ends are exclusive. No display, game, callback or instruction probes were run.

| Role | Original range | Modern range |
|---|---|---|
| Init callback | `00448440..004484d7` | `00448440..004484ba` |
| Transition callback | `004484e0..00448561` | `004484bc..00448553` |

## Shared snapshot and changed initialization

Both init bodies copy **16 DWORDs / 64 bytes** from `006fbc10` into shared backup `006627b0`. They look up `CARSHADE` and `CARSHADE_TEXT` and retain the renderer-mask-dependent flags at the inspected tail: byte flag 1 for the former, WORD mask `1001h` for the latter, when `[007a3a58] & 6` is nonzero and the entry exists.

Original first calls `004482c0`, then compares signed selected index `006fbc14` against `00559218`, resetting it to zero when not less. Modern instead calls `00448394` (request-to-mode selection), `00437614` (the separately audited Race Now policy) and `004377c4` before taking the snapshot. The fog-gate helper is mapped in the follow-up below. The old index field has changed meaning; its original clamp cannot simply be transplanted into Modern.

Original additionally looks up `credits` at `00538d7c` and disables the result when signed session mode `006fd3b0 > 1`. Modern repurposes those string bytes as `%s %s` and removes that local block from the shorter init body. Its earlier call to the separately audited Race Now policy can handle Credits flags in a broader conditional context; removal of this block alone does not prove that Credits becomes universally enabled.

## Original transition

The callback computes the selected item from the signed high words of descriptor fields read at +16h/+18h, using `00604ee0 + wrap32(index*bch)`. If it is type 5 (button), it tests the codelink against `CANCEL_GRAPHICS_OPTIONS` through `004429c0`.

- On a match, copy 64 bytes from `006627b0` back to `006fbc10` and return zero.
- Otherwise call `004482c0`, read the original selected row index `006fbc14`, and store that `114h`-stride row's DWORD+4 from the original mode table at `00661220` into `006fbc18`.

The original callback has no local call to Modern's request-based selector or dimension-update helper. Its stored DWORD is not assigned Modern's packed width/height meaning; see [resolution defaults](original-modern-resolution-defaults.md).

## Modern transition

Modern reads signed WORDs at descriptor+18h and +1ah, sums them and forms the same `bch`-stride item address. These WORDs correspond to the two high-word extractions in the original. It only tests the codelink when item type is 5, but the helper changes from `004429c0` to **`0043778c`**.

That Modern helper calls `004429c0` and preserves its result on the stack. On a match it copies `00664688 → 006fd1d8` and `00664684 → 006fd1d4`. On a nonmatch it copies the latter pair only if Modern effective fog-support flag `007a3a54` is zero. It then restores the comparison result to EAX. These extra global writes are observable code effects; their full producer/ownership contracts remain separate.

If the returned comparison result is nonzero, Modern restores the same 64-byte snapshot and calls **`00448394`** to reselect/reapply the restored request before returning zero.

Otherwise it performs the new request-construction path:

1. Set bit 0 of `006fbc14` using BTS, initially requesting the 32-bit-depth choice.
2. Get the selected menu row through `00448348` and the last row through `0044837c`. Selected-row helper resets an unsigned out-of-range selected index to zero; neither helper proves the list is nonempty.
3. If the selected pointer equals the last-row pointer, store packed sentinel **`7fff7fffh`** into `006fbc18`.
4. Otherwise compare selected and last row DWORD+0ch (depth in the established mode-record layout). If unequal, toggle bit 0 of `006fbc14`. Store low WORDs of selected row+4/+8 into `006fbc18`/+1ah (width/height request).
5. Pass the selected row to `00448400`, which copies width/height/depth into `006fd1e4..006fd1ec` and calls `00485680` if width or height changed. General registers are restored and EAX is zero on return.

The sentinel records the final-row choice in the persistent request while the selected actual row is still used for current dimensions. It is not a literal 32767×32767 render size, and it does not universally preserve that row's identity: [lexicographic final-row order and later area-distance reselection can disagree](original-modern-mode-selection.md#final-menu-row-and-sentinel-reselection-use-different-orderings). The nearest-area/default interpretation and arithmetic limits are covered by the existing [mode-selection](original-modern-mode-selection.md) and [requested-defaults](original-modern-resolution-defaults.md) reports.

## Reconstruction implications and remaining evidence

This is a changed transition implementation, not just a moved pointer. Preserve version-specific field meanings, the 64-byte snapshot, the comparison helper's hidden global writes, Cancel's reselection and the final-row/depth encoding. The backup is shared scratch storage: nesting or concurrent entry into this settings flow cannot be assumed safe without mapping all its writers and menu-stack ordering.

Nonempty mode lists, valid item/descriptor pointers, initialized snapshots and ordinary forward string-copy state remain preconditions rather than proven global invariants. Runtime display changes, settings serialization and failure behaviour are untested. Original and Modern enumerate/select through different helpers; similar selected rows do not prove equivalent outputs.

Next: trace snapshot/global producers and descriptor transition invocation ordering, then qualify mode-list boundary cases and settings persistence when runtime comparison is in scope. No historical release date or release-note fix is inferred solely from this final executable pair. Existing bytes, saved Ghidra state, reference exports and maintained C are preserved.

## Fog gating and saved-setting shadow pair

This follow-up reuses the existing [fog-gate research](detailed-analysis-notes.md#fog-option-gates-and-settings-copies-0043778c00437801) and retains its complete code spans against the pinned official executable:

| Range, end exclusive | Verified behaviour |
|---|---|
| `004377c4..00437801` | Input EAX is the menu descriptor/context. PUSHAD preserves general registers. Copy `006fd1d8 → 00664688` and `006fd1d4 → 00664684`. Load `007a3a54` into ECX; if zero, clear `006fd1d4`. Apply that gate to two named entries and POPAD/RET. Arithmetic flags are not preserved by PUSHAD. |
| `00437801..0043781d` | Use EBX as context, EAX as token and ECX as gate. Look up entry via `00442a40`; ignore a missing entry. For nonzero gate clear bit 0 of entry byte+4; otherwise set it, preserving the other bits. |
| `00538a20` / `00538a2c` | Exact tokens `GRAPH_FOG` and `GRAPH_FOG_CASCADE`. |

The renderer [configuration loader](original-modern-renderer-loading.md) normalizes `THRASH/FogSupport` into `007a3a54`; the later [renderer initialization query](original-modern-renderer-initialization.md) may clear it when the driver query returns zero. It is therefore an **effective fog-support gate in Modern**, not the original renderer selector merely because the address is reused. This corrects the earlier wording in this chapter. Actual driver fog rendering is not proven by the flag.

Together with restore helper `0043778c`, the new evidence closes the ordinary shadow-copy direction: gate application saves the pair before possibly clearing the live value; a matching Cancel token restores both. On a nonmatching token, the restore helper only restores `006fd1d4` when the gate is zero. Do not erase these writes during C reconstruction or silently assume the two settings' complete semantic types from the fog-token names alone.

Three direct calls to `004377c4` are now independently checked at `00448458`, `00448642` and `0044d2c0`. The latter two witnesses show a related init context and another settings snapshot context; they do not by themselves identify every enclosing menu or prove lifecycle ordering. The first graphics init applies the gate **before** the 64-byte snapshot. The `00448620..00448647` witness takes that snapshot **before** applying the gate. Those orders are observably different and should not be merged into one generic sequence without verifying caller contracts.

The saved pair and the 64-byte snapshot are separate shared storage. All writers, nested menu admission and reentrancy remain unenumerated. A bounded direct-call census from retained disassembly is not proof that indirect callers do not exist. No new target execution or Ghidra edits were made.

## Authored fog controls bind the verified selector

The expanded graphics audit verifies `fedata/menus/graphics.mnu` and `advgrph.mnu` against the pinned official archive. Graphics contains an authored `nextmenu=advgrph` route. Advanced Graphics contains these two controls:

| Section | `codelink` | `listname` | Other relevant authored fields |
|---|---|---|---|
| button | `GRAPH_FOG` | `fog` | `buttontype=arrowtab`, ypos1, priority9 |
| cascade | `GRAPH_FOG_CASCADE` | `fog` | ypos1, priority0, maxvisitem5 |

The two codelinks are exactly the entries processed by the support-gate helper documented above. The descriptor at `00556924` binds name `fog`, list pointer `005561be`, and selector DWORD `006fd1d4`; its list WORDs are `00e5,00e4,0000`. These are two nonzero list entries followed by zero, not five selectable values merely because the authored visible cap is5. Localized labels and input-to-ordinal writes remain separate contracts; no Off/On wording is invented from the numeric IDs here.

The [scene-admission comparison](original-modern-state14.md#modern-scene-entry-recomputes-fog-admission) establishes that `006fd1d4` participates in the bitwise admission computation `007a3a54 & 006fd1d4 & 00559234`. Thus this asset/descriptor/consumer chain connects the fog controls to the setting used by the inspected render path, beyond finding a label in strings. The support gate can disable the controls and clear the selector as already described; scene context and renderer behavior still matter.

For the comparison, local uppercase backup `fedata_org/menus/ADVGRPH.MNU` contains no item with `listname=fog`, while official Modern contains the two above. Both file hashes and selected fields are retained. This backup is **not authenticated as retail or paired to the supplied original executable**; its absence is bounded asset evidence, not proof that no original menu/configuration/command route could affect fog.

**MP150-008 now has partial static support:** a concrete menu route and bound fog-control mechanism are verified in final Modern, with a qualified backup contrast. Complete input dispatch, actual ordinal changes, renderer output and historical introduction remain unverified. No menu, driver, game or new instruction probe was executed, and the established Ghidra project is unchanged.

### Fog first appears in Advanced Graphics at the 1.5.0 boundary

The retained 1.4.0 and 1.5.0 `graphics.mnu` both route to `advgrph`. The 1.4.0 `advgrph.mnu` has neither fog item. The 1.5.0 member adds both `GRAPH_FOG` and `GRAPH_FOG_CASCADE`, each with `listname=fog`. Their paired Advanced Graphics member SHA-256 values are `b6f849e1042d04f532d854996914e3726b1b7a1f71d2364a44f0f7ceebee8a74` and `0b6a4c2bd318a554b9a2c1743391e56505a5594c15bf41ca4feba88a66878bb9`.

The descriptor slot at `00556924` changes from `buyERTS_at75` in 1.4.0 to `fog` in 1.5.0. It binds list `005561be` and live selector `006fd1d4` in 1.5.0. The list entries 229 and 228 decode as **Off** and **On** in that release's own English asset. The support helper starting at `004377c8` looks up both authored codelinks and clears the live selector when support `007a3a54` is zero. This dates the menu and code binding for MP150-008 to 1.5.0. Actual input dispatch and renderer output remain unverified.

Reproduce with the retained 1.4.0 and 1.5.0 archives: compare `fedata/menus/advgrph.mnu`, read the five DWORDs at descriptor VA `00556924` in each EXE, and resolve the English offsets at `4 * text ID` in `fedata/text/text.eng`.

With the shipped 1.5.0 driver profile selected and read successfully, the configuration inputs are:

| `FogSupport` | Shipped profiles | Initial support at `007a3a54` |
|---|---|---:|
| 1 | DX6, dgVoodoo, Glide3x, nGlide | 1 |
| 0 | DX7, DX8 | 0 |
| Absent | DX5, SoftTri | 0 (parser fallback) |

Read `drivers/*/thrash.ini` in the same archive to reproduce the matrix. In the checked 1.5.0 menu helper, `004377e9` clears the live selection when support is zero. After each successful item lookup, `00437816` clears bit 0 of item byte `+4` for nonzero support, while `0043781c` sets it for zero support. This records the actual menu-state update and distinguishes a shipped opt-in from a claim about fog output. Renderer initialization and subsequent scene-context changes can affect the live result.

## SFX intensity control admits an additional renderer-state bit

The complete paired local tail **`00448728..00448765`**,61 bytes, differs at exactly one byte: TEST mask at`0044873e` changes **40h → 50h**. Both versions look up token **`SFX_INTENSITY`** at`00538e3c` through`00442a40`; a missing item skips setup. For a present item they test global byte`007a3a58`.

If no tested bit is set, the retained branch ORs item byte+4 with1. Otherwise it loads binary32 global`006fbc38`, stores that value to item+54h, passes callback`00448570` in EDX and calls`0046cac0`. The remaining instructions and return tail match byte-for-byte. For equal state with bit10h set and bit40h clear, Modern therefore takes the setup branch where original takes the OR-mask01h branch. States with bit40h already set, or neither bit set, select the same local branch.

This establishes an additional control-admission case, not a proven renderer identity or visible improvement. The admitted branch does not locally clear item byte+4 bit0, so final enabled state also depends on prior item state and the called setup helper. The expanded audit retains both61-byte tails, exact changed offset, token and masks. Actual menu input, helper effects, renderer output and historical attribution remain unverified.

### SFX setup helper and writeback contract

The paired helper **`0046cac0..0046cac8`** is an identical8-byte leaf: it writes EDX to item DWORD+78h and returns. It has no calls, flag clear or scalar-result transformation. Thus the newly admitted setup path installs callback`00448570`; this helper does **not** establish that a previously disabled control becomes enabled. Normal valid-pointer storage and EBP/stack requirements apply.

That callback’s complete40-byte body **`00448570..00448598`** also matches. It gates through`0044a660` with type0fh; on admission it passes the item to getter`0046c9b0` with EDX0 and FSTP-stores the returned x87 value as binary32 global **`006fbc38`**. The complete67-byte getter matches as well: it dispatches according to item WORD+42h, spills its selected leaf result to binary32 and reloads it into ST0. Leaf interpretation, input scaling and exception behaviour are not fully qualified here.

The audit retains all three bodies and hashes. Together they establish a concrete setting round trip: setup seeds item+54h from006fbc38 and registers a writeback callback; when that callback is actually invoked and admitted, its getter result updates the same global. Invocation timing, ownership/reentrancy, initial disable state and resulting renderer output remain untested.

## Related setup replaces the original local credits-entry gate

The paired57-byte setup span **`00448620..00448659`** begins with the same64-byte settings snapshot (`006fbc10 → 006627b0`). Original then supplies a local buffer at`EBP-114h` to`00448330`, looks up exact token **`credits`** at original`00538d7c`, and—if the item exists and signed DWORD`006fd3b0 > 1`—ORs item byte+4 with1. No matching local clear occurs in this block.

Modern instead calls`00448368`, saves its EAX result to local`EBP-4`, then calls the separately documented Race Now policy`00437614` and fog support policy`004377c4` with context in EAX. It jumps across16 NOPs to the shared continuation`00448659`. Modern helper`00448368` obtains the selected mode-record pointer through`00448348` and returns DWORD record+10h. The later test at`00448709` reads this new local instead of original`EBP-104h`; the follow-up below verifies their record-field offset correspondence without asserting equal values.

Token storage also changed: Modern`00538d7c` contains **`%s %s`**, not`credits`. The removed original lookup is not a removed credits feature, and interpreting Modern’s same address with the original string label would be wrong. The audit now retains both setup blocks and both string values. Full enclosing-function contracts, the record producers/value correspondence and final menu outcomes remain unresolved.

### Mode-copy field correspondence is now established

Original helper **`00448330..00448394`**,100 bytes, saves the incoming ESI destination, selects a276-byte record from **`00661220 + 276*[006fbc14]`**, copies69 DWORDs through a local276-byte buffer, then copies69 DWORDs into that destination and returns its pointer in EAX. Its signed check resets the selector to0 when `count <= selector`; it is not an explicit lower-bound check. The caller supplies destination`EBP-114h`, so its later test at`EBP-104h` reads **record+10h**. Valid indices, accessible storage, direction flag and non-overlapping intended buffers remain prerequisites.

Modern helpers **`00448348..00448371`**,41 bytes combined, use selector`00a1825c`, unsigned count`00a18260`, and record bank **`00a18330`** with the same276-byte stride. They reset the selector when unsigned`selector >= count`, obtain the record pointer and return DWORD+10h directly; the caller saves that result at`EBP-4`. The unsigned check catches negative bit patterns for ordinary small counts, unlike original’s signed check, but neither check proves a valid record exists when count is zero.

Thus the local-test rewrite preserves the **field offset**, while replacing two276-byte copies with a direct field load through changed selector/storage policy. The [producer/control linkage](original-modern-display-modes.md#field10-retains-the-z-buffer-indication-while-the-label-suffix-disappears) now verifies this field is the signed driver+18h>=2 indication consumed by named Z_BUFFER controls. Equality of source records, complete provider record semantics and arbitrary-input equivalence are not established. The paired audit retains both helper envelopes; the older unresolved-offset wording is superseded by this verified dataflow.

## Outside-body graphics interval partition

The outside-function inventory now partitions the complete2759-byte interval **`00448439..00448f00`**, with266 differing positions, into contiguous hashed spans. Differences are confined to the seven leading boundary bytes, graphics init/transition region`00448440..00448570`, related setup rewrite`00448631..00448659`, local field-test rewrite`00448709..00448710`, SFX tail`00448728..00448765`, and Cancel callback`00448770..004487ce`. All other partition spans match. The manifest records per-part counts rather than treating the whole saved-function gap as a new function.

The leading boundary is particularly unsuitable for decompilation: original instruction`00448437` is an alignment LEA whose operands cross the inventory start`00448439`. The Cancel callback differs only in its call at`004487a8`: original calls string comparator`004429c0`, Modern calls fog-aware restore/comparison helper`0043778c`, already documented above; the64-byte settings restore and return tail are retained. This completes byte localization and research routing for the interval, while record-value correspondence, enclosing callback registration/lifecycle and runtime behaviour remain bounded by their individual findings. No Ghidra function boundary was changed.

### Snapshot extent at the fog-policy call site

Both pinned EXEs load ECX=`0x176c`, ESI=`006fbb4c` and
EDI=`00662ca0` at `0044d2aa..0044d2b9`. The original copies
`0x5db` DWORDs and computes a trailing-byte count from the
original length. That remainder is zero. Modern copies the same
`0x5db` DWORDs, then calls `004377c4`. With the expected clear
direction flag, the snapshot covers the same 5,996 bytes in both
versions. The additional fog policy is a separate effect after
the copy.

A second setup site applies the same SFX intensity mask change.
Both pinned EXEs load token `SFX_INTENSITY` from `005393d0` at
`0044d35d`, then look it up through `00442a40`. For a present
item, `0044d36d` tests byte `007a3a58` with mask `0x40` in the
original and `0x50` in Modern. If only bit `0x10` is set among
those tested bits, original sets item+4 bit 0 and skips setup.
Modern instead enters `0044d37c`, which begins by loading the
intensity value at `006fbc38`. The one-byte difference at
`0044d373` therefore belongs to the same control policy as
`0044873e`, in a separate setup path.

The companion transition at `0044d45d` uses the literal
`PSGRAPH_CANCEL` at `005393f8` in both pinned EXEs. The item type
must be 5 before the comparison runs. Original calls `004429c0`
and Modern calls `0043778c`. On a match, Modern restores the fog
shadow pair in that helper before entering the shared snapshot
restore path, which sets up a copy from `00662ca0` at
`0044d476`. This identifies the second fog-aware call as the
player settings graphics Cancel path. Actual menu transitions
remain untested.

The restore instructions at `0044d476..0044d495` are identical in
both pinned EXEs. With the expected clear direction flag, they copy
`0x176c` bytes from `00662ca0` back to `006fbb4c`, ending just
before `006fd2b8`. The two fog settings restored by Modern's helper,
`006fd1d4` and `006fd1d8`, lie inside that destination range.
On a matching Cancel path that reaches and completes the bulk copy,
the snapshot therefore supplies the final values for both fields.
The helper's earlier writes alone cannot establish a different final
Cancel value. The nonmatching path has a separate gate and bypasses
the bulk restore.

Both pinned EXEs retain the same 24-byte `psgraph` registration at
`00555d98`. The name points to `00537c94` and the three callback
slots point to `0044d2a0` (setup), `0044d420` (transition containing
the Cancel comparison), and `0044d3e0`. The official package's
`fedata/menus/psgraph.mnu` contains codelinks `SFX_INTENSITY` and
`PSGRAPH_CANCEL`. Thus the shared registration and packaged controls
tie both changes to the player settings graphics screen. Observed
menu behavior remains unverified.

In the registered transition body `0044d420..0044d4c0`, only
the three call-displacement bytes at `0044d45e..0044d461` differ.
Both versions compare the saved Frame Size value at `00662da0`
against the live value at `006fbc4c` before restoring the snapshot.
If those values differ, the retained tail obtains the view-0 vehicle
from `00422bd0` and passes its category bit 0x20 as a normalized 0/1
to `004be5e0`. That initializer itself changes between versions.
The retained call site therefore carries restored settings into
version-specific viewport geometry. See the
[viewport comparison](original-modern-viewport-geometry.md).

A paired read of the registered setup entry `0044d2a0..0044d3de`
through its RET identifies exactly 17 differing bytes. Sixteen
belong to the snapshot-tail replacement at `0044d2b9..0044d2c9`
and one to the SFX intensity mask at `0044d373`. The following
two alignment bytes match. Together with the three transition
displacement bytes, these account for all 20 differences in the
indexed interval `0044c2ce..0044de80`. Runtime menu and driver
behavior remain outside this static comparison.

## Requested settings and applied renderer mode have separate commit points

In final 1.6.1, the graphics menu writes the packed request before
calling `00448400`. That helper stores the selected row's dimensions
and depth at `00448411..0044841a` and calls the HUD preset initializer
if either dimension changed. It makes no direct renderer mode request.
The menu's zero return at `00448550..00448553` therefore carries no
mode-application result. See the [HUD dependency](original-modern-hud-layout.md)
for the consumers of those configured dimensions.

Two renderer paths have different write ordering for `0055fec0`:

| Path | When the mode index is written | If the driver returns zero |
|---|---|---|
| Runtime mode application at `004beeb0` | At `004bef2e`, after the driver succeeds | Keeps the previous index and skips live-record publication |
| Renderer initialization at `00517620` | At `00517687`, before the driver call at `00517696` | Branches to `0051777e`, which returns zero without restoring the index |

The second path uses its separate initialization width, height and
depth globals. It is not evidence that the menu immediately invokes
it. The inspected renderer-failure branches neither restore the menu
snapshot nor undo the HUD writes locally. A later caller can still
restore or override these fields. Disk persistence and visible recovery
remain unverified. See the [mode-application comparison](original-modern-mode-selection.md)
and [renderer lifecycle](original-modern-renderer-lifecycle.md).

The 61-byte graphics-menu setup tail at PE RVA `48728h`
matches in all 12 retained Modern releases. The original
uses `40h` at `0044873e`, while 1.0.0 already uses `50h`.
This dates admission of the Voodoo renderer bit to the
slider setup and callback registration path, alongside
the [effect-side mask changes](original-modern-effect-renderer-masks.md).
The admitted path does not by itself clear a disabled
item's flags. Actual menu interactivity remains untested.

The callback setter, writeback callback and item-value getter
are byte-identical in the hosted original and every retained
Modern EXE. Read the spans at PE RVAs `6cac0h` (8 bytes),
`48570h` (40 bytes) and `6c9b0h` (67 bytes). Thus 1.0.0's
newly admitted renderer path uses the existing callback mechanism
and writes the same setting. This comparison stops at the getter's
dispatched leaves and leaves runtime callback invocation untested.

The packaged `fedata/menus/advgrph.mnu` in each of the
12 retained Modern archives includes the slider codelink
`SFX_INTENSITY` and text key `kMenuADVGRPHAlphaInt001`.
In 1.0.0 the slider block sets `percenttype=0` and `ypos=6`.
The 1.6.0 block still has the same codelink but sets
`percenttype=1` and `ypos=7`. The binding therefore survives
layout and presentation edits. The asset and EXE checks
establish the shipped control and its setup path from 1.0.0.
Actual control availability still depends on active menu state.

### The two Fog Cancel paths already differ in 1.5.0

The 1.4.0 callbacks at `004487a8` and `0044d45d` both call the token comparator `004429c0`. In 1.5.0 both call the fog-aware wrapper at `00437790`. It restores the separate fog/rear-view shadow pair on a matching token, and on a nonmatch restores only fog when the renderer support flag is zero. The same policy is present at the relocated final wrapper described above.

The callbacks then apply different matching-token snapshots. The ordinary graphics Cancel copies 64 bytes to `006fbc10..006fbc50`, which leaves both shadow-restored selectors intact. Player Settings Graphics Cancel copies `0x176c` bytes to `006fbb4c..006fd2b8`, which includes both selectors. On that route the broad snapshot supplies their final values when the copy completes. This distinction is verified in the shipped 1.5.0 code and matters when preserving Cancel behavior in C. It does not establish disk persistence or a visible menu result.


## The 1.6.1 mode-helper relocation leaves menu entries in place

The 304-byte window `00448440..00448570` differs at five bytes between 1.6.0 and 1.6.1. Each is the low byte of a relative CALL displacement. The calls at `0044844a` and `004484f9` follow the saved-mode selector from `00448398` to `00448394`. The calls at `00448508`, `0044850f` and `0044854a` follow the selected-row accessor, last-row accessor and mode publisher four bytes earlier. No other instructions or padding in this menu window change. The [display-mode comparison](original-modern-display-modes.md#3-menu-list-append-becomes-sorted-insertiondeduplication) traces those moved bodies. Identical local instructions after resolving the calls do not establish equal driver behavior.
