# Original versus Modern: video-mode selection and publication

## Scope and evidence

This extends [mode admission](original-modern-display-modes.md) and [renderer lifecycle](original-modern-renderer-lifecycle.md), using the same hash-pinned supplied original/backup and official Modern v1.6.1. The [display manifest](evidence/audits/original-modern-display-modes.json) retains original `00517610..0051788d`, Modern lookup/filter/product helpers `004bedcc..004beeaf`, and application body `004beeb0..004bef9c`. Reproduce with `python3 analysis/scripts/audit_display_mode_difference.py`. No target, driver or instruction-probe execution.

Existing [screenshot admission research](screenshot-worker-admission-audit.md) already traces the live mode record and its downstream capture use. This report reuses that finding and adds the original/Modern selection comparison; it does not establish general buffer-size safety or actual advertised driver modes.

## Original hard-coded mode IDs

Original `00517610` normalizes its width/height/depth inputs as documented in the lifecycle chapter. Before calling `_THRASH_setvideomode@12`, it selects the following first argument through ordered comparisons:

| Condition, in priority order | Mode ID |
|---|---:|
| Width = 320 | 4 |
| Width = 512 | 6 |
| Width = 800 | 2 |
| Width = 960 | 10 |
| Width = 856 | 11 |
| Width = 1024 | 13 |
| Otherwise height = 502 | 17 |
| Otherwise height = 822 | 18 |
| Otherwise | 1 |

Width 320 is tested at `00517692`; remaining comparisons and branches are at `005177fd..0051788d`. These are literal width/height tests, **not complete resolution-pair matches**. In particular, do not silently replace heights 502/822 with more familiar values. The remaining two stack arguments are 2 and 1. Driver-specific ID meanings are not derived merely from these constants.

## Modern descriptor lookup

Modern `004bedcc` receives three stack DWORDs: requested width, height and depth; it restores registers through POPAD, returns its result in EAX and ends with `RET 12`. It reads descriptor `[007a3a5c]`, count at `+0x3c`, and record base at `+0x40`. Records have stride 0x28. Index zero is skipped: the scan visits indices **1 through count inclusive**, using a signed count comparison.

Only records accepted by `004bee60` are considered; the [admission report](original-modern-display-modes.md) explains that gate and its arithmetic limits. For normal positive fitting dimensions, selection is:

1. Compute requested pixel area using helper `004beea4`, which returns the low 32 bits of unsigned width × height.
2. An exact width/height/depth match ends the scan immediately with that index.
3. Equal width/height but different depth **immediately replaces the current best** with area distance zero and a depth-mismatch flag of 1, bypassing the ordinary distance/tie comparison (`004bee1f..004bee21 -> 004bee41`).
4. Otherwise calculate the signed absolute difference between the candidate and requested low-32-bit pixel areas.
5. For candidates reaching the ordinary comparison, prefer smaller area distance. For equal distance, prefer a depth match (flag 0) over mismatch (flag 1). If both are tied, retain the earlier candidate. The equal-dimensions special case above can override that preference.
6. If no candidate was selected, return **1**, without validating that record 1 exists or passes the gate.

Thus this is area-distance selection with special handling for equal dimensions and an ordinary depth tie-break, **not** nearest width/height distance or aspect-ratio distance. Eligible 1280×720 and 1152×800 have equal area; for a request of 1280×720 at the same depth, an exact 1280×720 record wins, but without that exact match, area alone cannot distinguish equal-area shapes. This is an arithmetic illustration, not a driver/probe result.

Machine limits matter: MUL discards the high product; SUB/NEG operate on 32 bits and comparisons are signed. NEG of `0x80000000` remains negative, so this is not a general mathematical absolute-distance function for arbitrary malformed/overflowing dimensions. No such input was executed. The no-candidate fallback must not be documented as a proven valid or safe mode.

## Final menu row and sentinel reselection use different orderings

The [graphics transition](original-modern-graphics-menu-transition.md#modern-transition) stores packed7fff7fffh when the selected menu pointer equals the last-row pointer. The [request reselector](original-modern-resolution-defaults.md) later zero-extends those WORDs into width/height32767 and calls004bedcc. This does not persist the original row's identity: menu rows are sorted lexicographically by width/height/depth, while the requested-mode search uses pixel-area distance.

The expanded display audit retains a static arithmetic example with two hypothetical eligible32-bit entries. Both meet the existing integer aspect gate; independent flag/buffer gates are explicit premises, not observed provider results:

| Candidate | Integer aspect100W/H |Pixel area |Distance from32767² |
|---|---:|---:|---:|
|1800×1440 |125 |2,592,000 |1,071,084,289 |
|1920×1080 |177 |2,073,600 |1,071,602,689 |

The final lexicographic row is1920×1080. With exactly these candidates, requested depth32, no exact sentinel-sized mode and ordinary fitting arithmetic, reselection chooses1800×1440 because its area is closer to32767²=1,073,676,289. There is no depth tie to resolve. This follows the already captured instructions; it is not a new probe or an installed mode list.

Thus the sentinel can represent an area-preference request that differs from the row originally selected as the final menu entry. Do not reconstruct it as an unconditional “return last sorted row” shortcut or claim that it preserves an arbitrary selected resolution across reinitialization. Actual provider lists, user selection, settings lifetime and any visible change remain unverified. Original's numeric mode-selection policy is separately mapped above; this example concerns Modern's two linked policies.

## Historical1.3.1 uses a different scalar sentinel

`python3 analysis/scripts/audit_resolution_sentinel_release_boundary.py` compares the author-hosted1.3.0/1.3.1 EXEs, separately from retail-original/final correspondence. The [manifest](evidence/audits/resolution-sentinel-release-boundary.json) pins archive/member hashes, complete collectors/selector/update bodies, transition envelopes and startup calls. These versions must not inherit the final patch's packed WORD request format.

Both historical builds score a mode as low32 bits of **width*height+depth**. In1.3.0, selected-row helper004483dc stores that concrete scalar to006fbc18. In1.3.1:

1. List initializer004482c0 resets maximum-score cell007a27b0 to0 alongside count reset.
2. Admitted menu rows update that maximum on a signed-greater comparison.
3. Selected-row update004483dc compares its score with the tracked maximum. Equality stores **7fffffffh** to006fbc18; other rows store their scalar score.
4. The separately entered active-dimension publisher004483f8 updates006fd1e4..006fd1ec. The driver-ID-to-menu selector now calls this entry directly, preserving the stored sentinel rather than rewriting the persistent request to the newly selected concrete score.

The graphics transition envelope004484e0..00448558 is byte-identical across these two versions and still calls004483dc for an accepted selection. Complete score selector004bee80..004bef4b also matches: it filters driver records, minimizes signed absolute score distance, keeps earlier candidates on equal distance, and falls back to index1 when none is selected. Startup at00473279 loads006fbc18, calls that selector, then maps the resulting driver index through004483a0.

For ordinary nonnegative fitting scores below7fffffffh, minimizing distance to that sentinel selects the largest eligible score in the newly queried set. This supplies **partial static support for MP131-004**, the release's biggest-resolution persistence claim. It is not a display hotplug observation, proof of complete settings serialization, or an all-input maximum algorithm: products/addition wrap32, signed absolute distance has its INT_MIN boundary, score includes depth, and menu/full-driver candidate sets may differ.

The historical change also separates request storage from active dimension publication; the latter invokes00485680 on a width/height change rather than assuming every changed scalar denotes changed dimensions. Entire helper/caller lifetimes and actual output remain unverified. Final1.6.1 later uses **7fff7fffh packed dimensions** and its own area/depth policy as documented above; do not implement the1.3.1 mechanism by substituting those later semantics. No target instructions or provider/window events were executed.

## Modern application and live record

`004beeb0` takes the requested index in EAX, clamps signed values below 1 to 1, and forms `record_base + index*0x28` using low-32-bit arithmetic. Its branches are materially different:

- **Same current index** (`0055fec0`): jump directly to `004bef47`, skipping the count check and driver mode call.
- **Different index**: require signed index within `1..count`, call `_THRASH_flushwindow@0` and `_THRASH_pageflip@0`, then preparation helper `004bef9d`. Read record `+0x14`, cap it to unsigned 2, and derive another argument from a signed comparison with record `+0x18`. Resize/setup through `004cdbd0` before requesting `_THRASH_setvideomode@12` at `004bef24`.
- **Driver returns zero**: branch to final preparation helper; skip current-index update and live-record publication. This local path does not undo the earlier resize/setup call; complete recovery elsewhere remains unverified.
- **Driver succeeds**: update `0055fec0` and `007a3a68`, invoke `00431900`, then join the same-current path.

The shared publication path refreshes the about descriptor, calls `004cdbd0` with record width/height, requests SetForegroundWindow for `[009f3d24]`, copies ten DWORDs into **`007cdae0`**, updates rectangle state through `004bebb0`, and copies eight DWORDs from `007cda60` to `007cdac0`.

The record pointer was formed **before** descriptor refresh at `004bef47` and is then reused; there is no local recomputation from the refreshed descriptor. Pointer stability across the driver's about call is therefore a dependency, not something this function verifies. The same-current path likewise depends on the current index and driver catalog remaining coherent.

PUSHAD/POPAD preserve the caller's general registers; there is no independent Boolean success result written to saved EAX in this function. A C reconstruction must not invent one because the internal driver call has such a return.

## What this resolves and what remains

Verified: original's literal mode-ID decision tree, Modern's descriptor search and tie rules, fallback index, application branch order and live-record publication. This explains how Modern handles a dynamic list beyond original's hard-coded startup selection.

The [default-request comparison](original-modern-resolution-defaults.md) now traces the fixed/large requests supplied by the inspected default-settings path. That path does not establish a desktop-metrics producer. Still unresolved: complete first-run/saved-setting routing (**MP100-011**), all driver catalog invariants, exact renderer argument meanings, descriptor/pointer lifetime, recovery after a failed switch and runtime visual/compatibility behavior. The vendor's “nearest Windows default resolution” claim is not fully verified merely by finding a general nearest-area helper.

## Pending-display recovery retargets the mode-application call

The expanded [display-mode audit](scripts/audit_display_mode_difference.py) now verifies complete same-address callback `0044b1a0..0044b206` (102 bytes, exclusive end) in both binaries. Its only two differing bytes are in the relative CALL at `0044b1e5`, selecting original `004bef50` versus Modern `004beeb0`. The [manifest](evidence/audits/original-modern-display-modes.json) also now retains original application body `004bef50..004bf10f` (447 bytes), alongside the previously captured 237-byte Modern application body. These are corresponding caller roles, not evidence that same-address original bytes at Modern's moved entry implement the same function.

The callback checks pending global `00559444`; when zero it returns 0. Otherwise it writes 13 through incoming EDX, repeatedly calls `004f0710` with EAX=0 and `004c9860`, and polls the pending global until it becomes zero. No local timeout is present in this loop. It then calls renderer slot `009ef918` (the retained `_THRASH_treset@0` binding), sets EAX=1, writes zero to current-index cell `0055fec0`, and makes the version-specific mode-application call.

Both versions subsequently invoke the optional callback at incoming context `+0c`, refresh through `0044a9e0`, and return EAX=1. The mode application's returned EAX is not used as an admission check before those operations. In Modern the application routine restores general registers with PUSHAD/POPAD, as established above. Therefore **callback result 1 is not proof of a successful renderer mode change**. Likewise the initial renderer reset request is not proof that every driver resource was released.

Original's application body also clamps a requested signed index below 1 to 1 and uses descriptor records of stride `28h`; it obtains the about descriptor through `009ef980`. This follow-up retains that complete original body for further comparison but does not claim that all its renderer calls, failure handling or publication paths are equivalent to Modern's previously analysed routine.

**Bounded work status: done for the complete recovery callback and callsite correspondence. Confidence: verified static instructions and existing export evidence.** Required follow-up is the producers/clearing protocol of `00559444`, full original/Modern application failure-path comparison, callback lifetime and actual recovery observation. A C reconstruction must retain the pending-loop and return semantics until those contracts are qualified. No target execution, Ghidra writes or maintained-C edits were performed.

## Original application failure gate and preparation sequence are now paired

The expanded audit now directly checks original application's driver-result gate `004bf060` and Modern's `004bef2a`. **Both test EAX after `_THRASH_setvideomode@12` and skip current-index/live-record publication on zero.** Failure gating is therefore retained behavior, not a new check introduced by Modern. Original failure reaches its post-request surface sequence at `004bf0d7`; Modern reaches its preparation-helper call at `004bef94`.

Original duplicates a 47-byte preparation sequence at `004bf022..004bf051` and `004bf0d7..004bf106`. Modern factors it into `004bef9d..004befcd` (48 bytes, including RET). The audit verifies equality of all 47 instruction bytes after normalizing the single direct CALL displacement. The sequence passes 2 through renderer slot `009ef938`, calls state wrapper `00431900` with EAX=3/EDX=`ff000000`, then calls renderer slots `009ef970`, `009ef940`, `009ef970`, `009ef940` in that order. Slot bindings remain those of the pinned renderer-loader evidence; this comparison does not execute the driver operations.

Both different-index paths retain a flush/pageflip pair before that sequence and a second sequence after the mode request. Thus much of the apparent application-size reduction is factoring duplicated instructions, not removal of every preparation operation. Their transitive effects still depend on the renderer.

A separate interface change precedes the request: original caps record DWORD `+14` using a **signed** comparison against 2; Modern uses an **unsigned** comparison. Ordinary nonnegative values 0..2 pass through and larger positive values cap to 2 in both. Values with the high bit set can differ: original treats them as signed negative and retains them, Modern caps them to 2. Both derive the subsequent Boolean from a signed comparison with record `+18`. The enumerator's ordinary record-admission evidence is not a universal proof that every application caller/driver supplies only those ordinary values.

The timing of local setup/publication also differs:

| Step | Original `004bef50` | Modern `004beeb0` |
|---|---|---|
| Initial descriptor source | Fresh about-export call | Cached descriptor |
| Same-current-index route | Copies ten record DWORDs and updates/copies rectangle state | Joins descriptor-refresh/window/publication route |
| Window resize/setup before driver request | No `004cdbd0` call in this complete body | Calls `004cdbd0` before requesting mode |
| Successful request | Publishes current index/record and retained state/rectangle updates | Publishes index/state, then refreshes descriptor, resize/setup and foreground request before record/rectangle publication |
| Zero driver result | Skips publication; still executes post sequence | Skips publication; still executes preparation helper |

Modern therefore can have performed local resize/setup even when the later driver request fails; this local body supplies no explicit rollback of that earlier operation. Original's absence of that call in its complete body does not exclude equivalent work inside the driver or other callers. The retained recovery callback discussed above still does not turn either local result into a verified successful switch.

**Follow-up status: done for failure-branch correspondence, exact preparation factoring and argument signedness. Confidence: verified static bodies.** Remaining scope is full `004cdbd0` side effects/rollback, descriptor stability, all caller/record invariants, driver implementations and observed recovery. Do not claim mode-application equivalence or a newly added failure check from this refactoring alone. No executable, Ghidra or runtime state was changed.

## Outside-body video-mode tail is unrelated to the new RNG

The Modern outside-body interval **`005177de..00517890`** is178 NOP bytes, all changed from original. Its original bytes lie in the longer registered video-mode callback`00517610..0051788d`, followed by three zero alignment bytes. The final original JMP at`00517888` ends at exclusive`0051788d`; that endpoint corrects the earlier report’s one-byte-short notation and matches the existing retained capture. The interval’s initial address is not a new original function entry.

Modern RNG helpers at`00517784..005177de` occupy part of the former video-mode address range. They are separately established by their caller/dataflow evidence in the [music/RNG comparison](original-modern-music-selection.md), not counterparts of original video-mode blocks at those addresses. The video-mode operation instead has mapped Modern renderer/application counterparts above. The outside-body inventory now routes this removed original tail accordingly; provider mode-ID meanings, complete callee contracts and actual driver/display acceptance remain unverified.

### 1.4.0 moves the scalar maximum to a different address

The retained 1.3.1 and 1.4.0 package executables (SHA-256
`199aa49dc76e7a2549949760b3d00d9118340a288cc77d4642c4a4d37c9a4664`
and `7cfecaac5e78dcbd8de059ea4e25bee1922c37df867e4d794c9b05960984d80d`)
preserve the same scalar sentinel policy in the checked bodies. In
1.4.0 the operands at `0044826d`, `00448275`, `004482c9` and
`004483e6` all change from `007a27b0` to `00559214`.

To repeat the comparison, extract `nfs3.exe` from each retained archive
with `7z x -so` and compare the PE bytes in the half-open VA ranges
`00448210..004482b9`, `004482c0..004482e7` and
`004483a0..00448419`. Each range matches after replacing its old
little-endian address operands `b0 27 7a 00` with `14 92 55 00`.
The score selector at `004bee80..004bef4b` matches byte for byte.

Version 1.4.0 uses the former address for the loading budget setting.
Its settings loader writes `007a27b0` at `004b5629`, and its
loading-clock helper reads it at `004a357e`. A reconstruction should
give the two fields distinct names and use the address map for the exact
build. The matched ranges establish the storage move and retained
local policy. Indirect references and runtime mode persistence remain
unverified. See the [packaged loading setting](original-modern-loading-timing.md#packaged-loading-setting-and-separate-title-delay).

### 1.5.0 changes the stored request format and sentinel trigger

The retained 1.5.0 archive's `nfs3.exe` (SHA-256
`d9db8ead63a9697c4c6c3933e720cd93565f67bd4b264e8bbc0d98d03c236dae`)
already uses the packed request documented for final. Compare disassembly
of the 1.4.0 writer at `004483dc..004483f8` with the 1.5.0 writer at
`00448508..0044854a` and reader at `0044838e..004483c3` using
`objdump -d -Mintel` on the extracted executables.

| Checked behavior | 1.4.0 | 1.5.0 |
|---|---|---|
| Ordinary request in `006fbc18` | Scalar width × height + depth | Width in the low WORD, height in the high WORD |
| Special request | `7fffffffh` when the chosen row's score equals the tracked maximum | `7fff7fffh` when the chosen row pointer equals the final row pointer |
| Replay of the stored request | Scalar score passed to `004bee80` | Zero-extended width and height plus separately selected depth passed to `004bedcc` |

In 1.5.0, helper `00448378` returns the final row pointer as
`00a18330 + (count - 1) * 0x114` for nonzero count. The writer compares
that pointer at `00448516` and stores the packed sentinel at `0044851a`.
The ordinary branch writes the two WORDs at `00448539` and `00448542`.
The reader takes them from `006fbc18` and `006fbc1a` before calling
the selector at `004483be`.

This dates the format change to the checked 1.4.0 → 1.5.0 boundary.
If an old scalar sentinel reached the new reader verbatim, it would
decode as width 65535 and height 32767. The [1.5.0 header gate](original-modern-config-loading.md#the-150-header-gate-resets-the-ordinary-140-resolution-request)
replaces the request for a successfully loaded block with the ordinary
1.4.0 version-2 header. Runtime mode choice and display behavior remain
untested.

### The packed request ranking is retained through 1.6.1

The complete selector at `004bedcc..004bee5f` is byte-identical in
the retained 1.5.0, 1.5.1, 1.5.2, 1.5.3 and 1.6.0 executables.
The eligibility and area-helper span `004bee60..004beeb0` also matches
the final 1.6.1 build. All ranges are half-open.

In 1.6.1, the selector reads the cached descriptor where 1.6.0 made
a renderer call. After accounting for the one-byte shrink at that
instruction, the ranking and fallback span `004bede3..004bee56`
in 1.6.0 matches `004bede2..004bee55` in 1.6.1 except for the two
relative call displacements. Those calls still reach `004bee60` and
`004beea4`. The suffix reorders the saved-EAX store and stack
restoration as described in the
[descriptor caching comparison](original-modern-display-modes.md#depth-narrowing-and-descriptor-caching-occur-in-different-releases).

The ordinary area ranking, exact-dimensions override and index-1
fallback therefore carry across the checked versions. The renderer
query and the cached pointer can supply different records or have
different side effects. An identical ranking loop does not establish
identical mode selection during a live session.

### 1.6.1 changes the ordering of descriptor refresh and mode setup

The [paired-release evidence](original-modern-display-modes.md#depth-narrowing-and-descriptor-caching-occur-in-different-releases)
also provides the pinned 1.6.0 and 1.6.1 executables for comparing
mode application at `004beeb0`. Disassemble from that entry through
`004bef8f` in 1.6.0 and through `004bef9d` in 1.6.1, with
exclusive end addresses.

| Path | 1.6.0 | 1.6.1 |
|---|---|---|
| Descriptor used to form the record pointer | Queries the renderer at `004beec0` | Reads the cached descriptor at `004beec0` |
| Same index | Skips the driver mode call and enters publication at `004bef3e` | Skips the driver mode call and refreshes the cache at `004bef47` before publication |
| Different valid index | Calls the driver at `004bef1b` before invoking the dimension helper on the success path | Adds a dimension-helper call at `004bef18` before calling the driver at `004bef24`. Success then reaches the shared refresh and publication path |
| Driver returns zero | Skips shared publication | Skips shared refresh and publication after the early dimension-helper call has run |

The 1.6.1 refresh helper `004f853c` queries the same renderer slot
and writes the result to `007a3a5c` at `004f8542`. The caller
continues to use its earlier ESI record pointer. This dates two
separate changes to the checked release pair. The descriptor query
moves later on same-index and successful paths, and dimension setup
can now precede a rejected driver mode request. Actual window effects
and transitive recovery remain unverified.

#### A rejected 1.6.1 request can still update window geometry

The complete centring and rectangle helpers at
`004cdbd0..004cdc14` and `004cdb10..004cdbcd` are byte-identical in
1.6.0 and 1.6.1. The [window geometry comparison](original-modern-window-geometry.md#three-complete-sizing-helpers-are-unchanged)
identifies their imports and register inputs. Moving the call earlier
in 1.6.1 means that before the driver decides whether to switch modes,
the game has already requested SetWindowPos at `004cdb64` using the
candidate dimensions. It then reads back the client rectangle and
publishes origin to `009f3d34/38` and size to `009f38e4/e8`. Those
stores execute on ordinary API returns regardless of their success
codes.

If the driver returns zero, `004bef2c` branches to `004bef94`.
That path calls `004bef9d` and returns without updating the current
mode index or taking the shared publication path. The cleanup helper
calls renderer slots and `00431900`; its direct body does not call
the rectangle helpers or restore a saved rectangle. An indirect
renderer effect remains possible. Thus a rejected request can leave
the current mode index and observed client geometry reflecting
different operations. Actual window movement and later recovery
remain untested.

### Hide16bitModes also changes the depth requested on replay

From 1.5.0 onward, replay of the packed resolution requests
depth 32 when `Hide16bitModes` is nonzero, regardless of
bit 0 in saved cell `006fbc14`. When the setting is zero,
bit 0 selects 32 if set or 16 if clear. This is separate
from the [menu's grouping of equal dimensions](original-modern-display-modes.md#3-menu-list-append-becomes-sorted-insertiondeduplication).

The 25-byte branch begins at `00448394` in 1.5.0,
`0044839e` in 1.5.1–1.6.0, and `0044839a` in 1.6.1.
It has identical bytes in all six retained releases:
`31c0b020833d98277a0000750c0fba2514bc6f00007202b010`.
The resulting depth is passed alongside the saved width
and height to `004bedcc`. It is a request used in ranking,
and the available eligible rows still determine the result.

The complete 105-byte replay wrapper also matches across the six
retained releases after masking the four displacement bytes of each
CALL at entry offsets `+0x01`, `+0x30` and `+0x62`.
Follow the call at `00472dde` to locate its entry in each EXE.
The middle call always targets the ranking routine `004bedcc`.
The wrapper then scans 276-byte menu rows for the returned renderer
mode index, publishes the matching row index at `00a1825c`, and
passes that row to a final helper. A miss publishes index zero and
passes the base row address. This confirms stable wrapper logic
despite relocation. The first and last call targets move, and the
comparison does not establish their transitive equivalence or the
validity of the fallback row.

The final helper publishes the chosen row's width, height and depth
(`+0x04/+0x08/+0x0c`) to `006fd1e4/006fd1e8/006fd1ec` with DF clear.
Its complete 37-byte body differs only in the relative displacement
of the call at `+0x1e`, which always targets `00485680`. The helper
runs that call if width or height changed. A depth-only change still
writes the new depth and skips the call. The publisher is at
`004483f7` in 1.5.0, `00448404` in 1.5.1–1.6.0 and
`00448400` in 1.6.1. Follow the replay wrapper's call at `+0x62`
to reproduce the comparison. A fallback uses these same writes with
row zero's contents. Actual row population and downstream rendering
remain outside this check.

In final 1.6.1, the count at `00a18260` and row zero at
`00a18330` lie in the zero-fill `.bss` extent. On the first
rebuild with count zero and DF clear, `00448320` clears 51
DWORDs of labels, ending exactly at the row bank, then calls
`004bed90`. The enumerator starts at driver row 1, exits before
any callback if the descriptor count is zero, and invokes the
collector only for rows accepted by `004bee60`. If no callback
runs and no other writer has touched either cell, the menu count
and first row remain zero. The wrapper's row search then exits
without inspecting a record and passes the base row to the
publisher, which copies zero width, height and depth. This is a
conditional path derived from the executable. Whether an actual
driver supplies this state and how later rendering responds
remain untested.

The same conditional zero-row publication is present from retained
1.5.0 onward. In all six EXEs, the initializer reached by the wrapper's
first call is 37 bytes and differs only in the displacement of its call
to `004bed90`. The count gate and label-only clear match, as does the
zero-fill extent containing the count and row zero. The 60-byte window
`004bed90..004bedcc` is identical in 1.5.0–1.6.0 (SHA-256
`3e81e19d2f5040c7d1ae63fc1e1a8378b244ac913dda15aa97cf95ad5c02d8fe`).
Those versions get the descriptor through the indirect call via
`009ef980`; 1.6.1 loads `007a3a5c` directly. Given a valid descriptor
with count zero, both forms skip the collector, so the empty-list
outcome above does not depend on matching descriptor acquisition.

The 1.6.1 descriptor substitution shortens the load at `004bed99` and `004beddd) by one byte each. Align the enumerator suffixes at `004bed9f..004bedcb` (1.6.0) and `004bed9e..004bedca` (1.6.1). Only the low displacement byte of the call to fixed eligibility helper `004bee60` differs. The adjacent selector suffixes at `004bede3..004bee5f` and `004bede2..004bee5e` likewise retain their call targets `004bee60` and `004beea4`, with adjusted displacements. Their epilogues exchange the order of restoring ESP from EBP and storing EAX through `[EBP+0x1c]`. The saved EAX destination still uses EBP in both. This byte-level alignment isolates the descriptor source change from the retained loops and selection arithmetic. A fresh about result and a cached descriptor can still differ at runtime.

The graphics-menu commit path sets bit 0 at `00448500` before
examining the selected and final rows. If those pointers match,
it saves the packed sentinel and leaves the bit set. Otherwise it
compares the depth DWORDs at row offset `+0x0c`. Equal depths
leave the bit set. Unequal depths clear it via BTC at `0044852e`
after the earlier BTS, then the path stores the selected width
and height. The bit therefore encodes equality with the final
row's depth on the ordinary commit path. The replay reader's
fixed mapping of 1 to 32 and 0 to 16 only reproduces the selected
depth when the final row is 32-bit and the candidate is 16 or 32.
The availability and sort order of the driver's modes matter.

The complete 54-byte window at PE RVA `48500h` is identical
from 1.5.0 through 1.6.1 except for the displacements of the
two row-accessor calls. The paired default write and settings
restore paths can initialize the bit separately. This comparison
covers the graphics-menu commit path and local replay preference.

The final-row accessor in 1.6.1 at `0044837c` returns
`00a18330 + (count - 1) * 0x114` for a nonempty list.
With `Hide16bitModes=0`, the collector compares width first,
then height, then depth at `00448254`. A wider 16-bit row can
therefore sort after a narrower 32-bit row.

For example, consider a driver table supplying eligible
1280×720×16, 1280×720×32 and 1920×1080×16 rows. The last
menu row is 1920×1080×16. If the player commits the first
1280×720 row, its depth matches the last row's, so the save
path writes ordinary dimensions and leaves bit 0 set.
On restore, the reader requests 1280×720×32. That row is an
exact match and wins over the 16-bit row in the same driver
table. This is an instruction-derived example with an unchanged
mode table, rather than a captured driver session.

### 1.5.2 redirects four mode-application callers

The adjacent 1.5.1 and 1.5.2 EXEs show that the descriptor call at
`004beec0` arrives with a new application body. The inspected
entry window `004beeb0..004bef16` is NOP-filled in 1.5.1.
In 1.5.2, the body starts at `004beeb0`, clamps signed requested
indices below 1, and queries the renderer for the mode count and
record base. Four direct caller sites switch together:

| Call sites | 1.5.1 target | 1.5.2 target |
|---|---|---|
| `0044b1e5`, `004a3422`, `004a35e8`, `00517776` | `004bef50` | `004beeb0` |

Reproduce by extracting each archive's root EXE and disassembling
the five-byte CALLs and the entry window above. The instruction
comparison dates the redirection and the new descriptor read at this
site. It does not establish that the earlier target never queried
the renderer or that both paths choose the same mode at runtime.

The old 447-byte body at `004bef50..004bf10f` matches the hosted
original in every retained Modern release from 1.0.0 through 1.5.1.
Its SHA-256 is
`79c65010b5d10696515607cd701f323ca39b9bdd5a83d47b1661b1943de3f6b7`.
In 1.5.2, address `004bef50` lands inside the replacement body,
before its return, and no longer starts the old routine. Linear
disassembly finds the four direct calls above and no direct jumps
to the old entry in 1.5.1. It finds neither direct calls nor direct
jumps to that address in 1.5.2. This establishes retirement of the
old entry at that address. Computed references are outside the scan.

Of the supplied original and twelve retained Modern EXEs, only 1.5.2
has a decoded direct call to the existing screen-sized window helper
at `004cdc20`. The call at `004bef53` arrived with the replacement
mode-application body. It is taken when bit 0 of `00564390` is set.
The other branch centers the selected mode dimensions. Startup sets
that bit when `WindowedMode` is zero and clears it for any nonzero
value. The toggle at `00517d70` can also flip it. At `00517e37..00517e46`,
the default callback initializer passes that address in EDX and encoded
selector `0x17` in EAX to the registrar at `0050c5d4`. Both the toggle and
the full default registration routine match byte for byte in the original
and all twelve retained Modern releases. Compare end-exclusive PE VA
ranges `00517d70..00517d9a` (SHA-256
`31b46afc3464f5d267791deb44ae6a326657e732cfed3247f0d8b31f34f8c2a1`) and
`00517de0..00517e48` (SHA-256
`a8097249e85c601ccdc1bed049df345892a58a9853553150e37e6bdce8376850`).
The [selector dispatcher](detailed-analysis-notes.md#encoded-selector-callback-registration-and-guarded-dispatch)
can invoke it indirectly. One static source in 1.5.2 is queued
keyboard scan index `0x11`: with `[00564850] == 0` and
`[00564835] != 0`, the translator at `004f0010` selects
table `005649a9`, whose byte at `005649ba` is `0x17`.
This lookup applies when the queue record has no pretranslated word.
The adapter at `004f00e0` masks the dequeue result to 16 bits before
tail-jumping to the dispatcher. The key-down handler extracts message
scan bits 16–22 at `004cd04f..004cd055` and writes the indexed
held-key state at `004cd07a`. The state byte `00564835` is index
`0x1d` in that array. Under the standard Windows scan mapping,
`0x1d` corresponds to Ctrl and `0x11` to the physical US-QWERTY W
position. This supports Ctrl+W on the unremapped queue route when the
higher-priority state byte is clear. The optional remap and the active
input route can affect delivery. Live activation remains unverified.
[Windows scan-code table](https://learn.microsoft.com/en-us/windows/win32/inputdev/about-keyboard-input#scan-codes)

The supplied original and all twelve retained Modern executables have
selector byte `0x17` at `005649ba`. They also match over the local
key-down scan extraction and indexed-state write, the Ctrl table
selection instructions, and the 15-byte queue dispatch adapter at
`004f00e0`. The checked mapping is inherited. The 1.5.2 change is in how
mode application uses the resulting state. See the [flag producer analysis](original-modern-nglide-window-history.md#sizing-flag-producer-later-toggle-and-mode-request-order).
Both branches request foreground focus. Version 1.5.3 removes the choice and retains
the centring and focus path. Reproduce the direct-call census by
searching the linear `objdump -d -Mintel` output for calls resolving
to `004cdc20`. This covers decoded direct calls only. See the
[window handling comparison](original-modern-window-handling.md#direct-foreground-requests-across-builds)
for the conditions on reaching the focus call.

### Replacement body fingerprints

All three implementations start at `004beeb0`. Extract the root
EXE for each release and hash the file-backed bytes from that entry
through its final RET. The ranges below exclude padding.

| Release | End (exclusive) | Bytes | SHA-256 |
|---|---|---:|---|
| 1.5.2 | `004bef9f` | 239 | `c4098b78e087db97e57e99add2800aa23f90f55f8cf3e9bb15d17d22a70cbce0` |
| 1.5.3 and 1.6.0 | `004bef8f` | 223 | `7bbbb89cba721a06d62c2286868e51709528eca18442a0b5a0f8020c2f8378a5` |
| 1.6.1 | `004bef9d` | 237 | `6f140aa2f9aef3eef21462d342a40e51ad35401e5a053e3c58723735fa9f8671` |

The [selected-dimension centring change in 1.5.3](original-modern-nglide-window-history.md#exe-mode-publication-changes-to-selected-dimension-centring)
therefore remains byte-identical in 1.6.0 at this entry. The next
local changes are the [1.6.1 refresh and setup ordering](#161-changes-the-ordering-of-descriptor-refresh-and-mode-setup).
The matching 1.5.3 and 1.6.0 bodies can still invoke different
renderer DLL code or receive different mode records.

### First-release startup request changes units

The original and 1.0.0 startup callers both load `0055fecc` at `004b6102` and pass it in EAX to `004bee80`. The original asks for width 640. It filters on `3 * width == 4 * height` and depth 15 or 16, then minimizes the signed absolute width difference. Version 1.0.0 instead asks for score `307216` and compares it with the low-32-bit value of `width * height + depth`. For ordinary positive dimensions, its new filter accepts integer `100 * width / height` results from 124 through 178 inclusive and depths of at least 16. Both keep the bit-0-required and bit-1-clear check on the mode flags byte at record offset `+0x10`, keep the earlier candidate on a tie, and return index 1 when none qualifies. Thus the same startup storage and call target carry different request units. Selected modes depend on the driver's records.

The score `307216` and the complete 203-byte selector at `004bee80..004bef4b` match across all six retained releases from 1.0.0 through 1.4.0. In 1.5.0 the file-backed DWORD at `0055fecc` becomes zero and the decoded startup read at `004b6102` disappears. It remains zero through 1.5.3. In 1.6.0 and 1.6.1 it instead contains binary32 90.0 for the [projection cache](original-modern-projection.md). This chronology distinguishes retirement of the old startup input from a later reuse of its storage. Computed accesses are outside the direct-reference check.
