# Historical lockwindow failure callbacks:1.5.0 to1.5.1

**Confidence: verified static paths. Work status: partial for MP151-004.** This compares retained author-hosted Modern Patch1.5.0 and1.5.1 archives, not authenticated original-retail drivers or a new EXE difference. The [reproducible audit](scripts/audit_historical_lockwindow_failure.py) verifies both archive hashes, six DLL hashes, export addresses, branch witnesses and adapters. Its [manifest](evidence/audits/historical-lockwindow-failure.json) retains complete selected lockwindow envelopes and disassembly hashes. Archive members are read into memory; no DLL or API was executed.

## Shared failure-path change

Each DLL exports `_THRASH_lockwindow@0`. The inspected path requests callback argument1 before a surface vtable+64h call. Existing [DX5 interface research](original-modern-dx5-reference-pair.md) supplies that driver's wider interface context; this historical comparison does not infer every object's interface identity solely from a shared offset.

| Driver / member | Lockwindow entry |1.5.0 nonzero-result route |1.5.1 nonzero-result route |
|---|---|---|---|
| `drivers/dx5/dx5a.dll` | `600011d4` | After storing result, branch at`60001234` to existing failure continuation`60001326` | At`6000122d`, EAX0→helper`60001880`, then jump to the same continuation |
| `drivers/dx6/dx6a.dll` | `60001240` | Result failure falls through to EAX0 and stack-restoring RET | At`600012ce`, EAX0→helper`60001d90`, then EAX0 and shared return tail`600013d6` |
| `drivers/softtri/softtria.dll` | `60003530` | Branch`6000362f` goes directly to failure continuation`60003550` | Same branch targets new tail`600036c1`: PUSH0, indirect callback, jump to`60003550` |

The local result predicate is **nonzero**, not a signed HRESULT-negative test. Preserve that distinction in reconstruction. These paths add a callback0 request after an attempted lock whose result takes the failure branch; the previous failure continuation remains. No actual failed lock or resulting state restoration was observed.

## Callback adapters and ABI

In1.5.0 DX5 reads optional callback slot`6001289c`, checks null, then pushes1 and calls it directly.1.5.1 replaces this with EAX1→`60001880`. DX6 similarly changes slot`6003bcd4`'s direct PUSH1 call to EAX1→`60001d90`.

Both new adapters are17-byte bodies with the same instruction shape: preserve EBX, save incoming EAX in EBX, load the callback pointer, skip it if null, otherwise PUSH EBX and CALL EAX, restore EBX and RET. They do not explicitly discard the pushed argument, so normal return requires the callback's compatible stack-cleanup contract. They are not demonstrated Boolean-return helpers. The new failure paths reuse them with EAX0.

SoftTri instead retains the existing callback slot`600400b4` and adds a direct PUSH0/CALL through it in the new tail. This local call has no newly added null check. The callback pointer's admission/lifetime and ordinary ABI remain separate requirements; do not silently add a guard and describe it as the original behaviour.

## Interpretation and limits

The static mechanism is consistent with balancing a callback1 request with callback0 when locking fails. **The follow-up below identifies the corresponding EXE callback as critical-section enter/leave.** This report still does not prove that it fixes a reproduced freeze or restores every surrounding state. Complete successful-lock/unlock lifetimes, reentrancy, callback mutation, surface-loss/retry handling and all other changed bytes in these DLLs are not qualified by the failure-path witnesses.

MP151-004 names DX5, DX6 and SoftTri lockwindow fixes. All three historical pairs now have concrete failure-path evidence, so the entry advances from vendor-only to **partial**. It is not fully verified until registration/lifetime contracts and the claimed bug's actual effect are established. No reconstruction, compilation, target execution or Ghidra change was performed.


## EXE callback table identifies critical-section enter and leave

The extended audit extracts `nfs3.exe` from **each same pinned archive**, verifies its hash and captures the registration witness and complete59-byte callback. Both historical EXEs contain the same eight-pointer block at **`0056afd0`**. Its sixth DWORD, at offset`14h`, is **`00524550`**. At `0052472d..0052473a`, the raster initializer pushes that block pointer and selector`13h`, then calls renderer slot`009ef96c` before the following initialization call. Registration must actually reach the selected driver for this static linkage to describe its installed callback.

The1.5.1 DLLs have direct eight-DWORD bulk-copy writers to these callback-bank destinations:

| Driver | Copy destination | Lock callback cell | Cell offset |
|---|---|---|---|
| DX5 | `60012888` | `6001289c` | `14h` |
| DX6 | `6003bcc0` | `6003bcd4` | `14h` |
| SoftTri | `600400a0` | `600400b4` | `14h` |

The [existing DX5 registration analysis](original-modern-dx5-reference-pair.md#lock-failure-now-notifies-the-callback) already establishes its selector13h route. The copy witnesses corroborate the other bank layouts; the follow-up below resolves the1.5.1 DX6/SoftTri selector13h dispatch/admission. Alternate writers and lifetime remain separate. Bulk-copy layout is not an observed registration session.

Complete callback **`00524550..0052458b`** is identical in both historical EXEs. It reads its stack argument. Nonzero passes pointer`[00564480]` to imported **EnterCriticalSection** (`005344b8`); zero passes that pointer to imported **LeaveCriticalSection** (`00534588`). After the API call, both branches publish the original raw argument at `00567180`, then execute **RET4**. This verifies the stack cleanup required by the driver calls; the nonzero branch also explicitly saves/restores EBX. It does not normalize arbitrary nonzero arguments or return a documented success Boolean.

**Conditional mechanism:** with this block installed, a stable/valid critical-section pointer and ordinary callback return, the pre-lock callback1 enters the section. The new failure callback0 leaves it before the prior failure return. The old inspected failure paths omitted that release request; ordinary unlock callbacks were a different route. This is concrete synchronization evidence, not merely an unnamed notification. Do not describe it as a generic kernel-mutex unlock or claim every possible recursive acquisition is balanced.

**Still pending at this checkpoint:** complete creation/destruction and aliases of `[00564480]` (selected setup paths are qualified below), callback-bank mutation, complete registration dispatch and admission, other lock/unlock/error paths, reentrancy and a real failed-lock/deadlock reproduction. The release note remains **partial** despite the stronger mechanism evidence. No critical section, driver callback, API or game instruction was executed.


## Critical-section setup narrows the pointer-lifetime prerequisite

The audit now captures complete **`004eb2e0..004eb333`** (83-byte pool helper), **`004df740..004df799`** (89-byte initialization entry) and raster admission **`005246d2..00524712`**. Each span is byte-identical in the same-archive1.5.0/1.5.1 EXEs; their hashes are asserted equal. This is retained setup context for the driver fix, not an additional historical change.

The pool helper checks initialization flag`009ef5b8`, calls setup if needed, and obtains a node through free-list head`00564a64`. If needed it calls replenisher`004eb260`. If the head remains null, it returns0. Otherwise it advances the free-list head from node+`18h`, requests zeroing of the first`18h` bytes through`004e070c`, calls imported **InitializeCriticalSection** at`004eb326` with that node pointer, and returns the node. The instruction sequence supplies a24-byte object; this is not a claim that every pool field or replenisher contract is reconstructed.

Two verified publication paths are:

| Caller | Observed publication / admission |
|---|---|
| `004df740` initialization entry | Sets its initialization flag1, calls producer at`004df78c`, stores returned EAX to`00564480` at`004df791` |
| Raster startup | At`005246d2`, existing nonnull pointer bypasses creation; null reaches call`00524706`, then store`0052470b`, and jumps back to`005246db` |

The raster path does **not** locally retest the returned pointer after publication. The callback likewise passes the global to Enter/Leave without a null check. Thus this setup trace narrows ownership evidence but does not justify assuming allocation/initialization always succeeds. The pool helper's failure return, initialization exceptions, concurrent first use, other publishers, object destruction and pointer mutation require their own qualification.

For the inspected valid initialized path, the added failure callback0 therefore has a real critical-section release consumer. It still does not prove the section is dedicated solely to renderer locking: the global has additional consumers outside these captured paths. Full shared-lock ordering, recursion and a live deadlock reproduction remain unresolved. No object was allocated, initialized, entered, left or deleted during this analysis.


## Correspondence with supplied original and official final EXEs

The audit now also verifies the supplied original and official final executable SHA-256 identities from the [baseline comparison](original-modern-differences.md). Their complete eight-pointer table at`0056afd0` is identical to both historical EXEs. The following selected spans are asserted byte-identical **across all four EXEs**:

| Span (end exclusive) | Bytes | Retained role |
|---|---:|---|
| `00524550..0052458b` | 59 | Enter/Leave callback, raw argument publication and RET4 |
| `004eb2e0..004eb333` | 83 | Pool-node critical-section initialization helper |
| `004df740..004df799` | 89 | General initialization/publication path |
| `0052471d..00524740` | 35 | Renderer setup and callback-table registration witness |

All four use matching inspected Initialize/Enter/LeaveCriticalSection import bindings. The audit retains separate hashes and disassembly for original/final instead of transferring historical labels by address alone. This establishes original/final **EXE-side correspondence within these ranges**, not byte equality of every driver, callback target, indirect export slot or surrounding startup path.

The [existing hosted-reference/final DX5 comparison](original-modern-dx5-reference-pair.md#lock-failure-now-notifies-the-callback) independently identifies the same failure-notification mechanism and registration offset in that driver pair. Its reference archive is not authenticated as every retail installation, and DX6/SoftTri's new evidence remains the explicitly dated historical pair. Do not describe all three as original-retail driver comparisons.

The combined interpretation is therefore a changed driver failure path using a **retained EXE critical-section callback**, with1.5.0→1.5.1 dating for the three selected drivers. EXE callback preservation is established; complete call admission, valid object lifetime and actual failure recovery remain pending. No executable/database bytes, driver state or critical-section objects were changed.


## DX6 and SoftTri selector13h registration routes

The extended audit now verifies the **1.5.1** registration dispatch, not just bank offsets. Its manifest retains the selected export-entry prefixes, DX6 table entry, copy blocks and instruction witnesses. These are static routes; successful invocation and callback lifetime remain conditional.

**DX6:** exported `_THRASH_setstate@8` begins at`60003310`. Its stack loads put selector in EDI and payload in EBX, with EBP zeroed. Selector19 (`13h`) passes the upper-bound checks and reaches indirect jump`6000333e` through table`60003f0c`. Entry19 is **`600036d1`**. That block compares payload EBX against EBP0: null jumps away to`60003cca`, while nonnull sets ESI=EBX, ECX8, EDI=`6003bcc0` and copies eight DWORDs. Callback cell`6003bcd4` therefore receives payload+`14h` on that admitted path.

**SoftTri:** exported `_THRASH_setstate@8` begins at`600030c0`, loading selector into EAX and payload into EDX. Ordered comparisons send19 past17, below104 and21, then above18 to`60003228`; equality against19 admits the eight-DWORD copy from EDX to`600400a0`. The branch returns1 with RET8 after restoring EDI/ESI. There is **no local null test of the payload pointer on this copy path**. Callback cell`600400b4` receives payload+`14h`, assuming accessible storage and ordinary clear DF for the REP MOVSD.

This closes the selected DX6/SoftTri1.5.1 selector-to-bank edges behind the critical-section callback interpretation. It does not make null input safe, prove all export slots were resolved successfully, exclude callback replacement, or establish thread/teardown ordering. Full historical registration equivalence, remaining setters/aliases and live failure behaviour remain pending. MP151-004 remains partial; no API or target instruction was executed.

## DX6 retains its page-flip implementation in 1.5.1

The pinned 1.5.0 and 1.5.1 DX6 DLLs both export `_THRASH_pageflip@0` at RVA `0x1190`. The entry at `60001190..600011cd` and its tail implementation at `600069a0..60006af3` match byte for byte. The entry handles pending work before jumping to the same implementation. The path through `600069bb` invokes vtable slot `0x2c`, returns zero for status `0x887601c2`, and branches to the success tail on status zero. Compare those ranges with `objdump -s` on the two pinned archive members. This distinguishes the changed DX6 lock body from its retained page-flip body. SoftTri changed both at this release boundary. Transitive helper behavior and actual device results remain untested. [SoftTri comparison](original-modern-software-reference-pair.md#both-failure-notifications-first-appear-in-151)

The same two ranges match in all ten retained packages with a DX6 driver, from 1.2.0 through 1.6.1. To reproduce the historical comparison, extract `drivers/dx6/dx6.dll` from 1.2.0–1.3.1 and `drivers/dx6/dx6a.dll` from 1.4.0 onward. Compare the bytes reported by `objdump -s` for the entry and tail ranges above. This extends the local code comparison across the retained DX6 history, including the later backend changes in 1.6.1.

## Executable page-flip slot and direct call sites

The original and final executable loader tables both bind `_THRASH_pageflip@0` to slot `009ef940`. A linear `objdump -d -Mintel` scan for calls naming that slot finds 21 sites in the original and 17 in final, with 13 addresses shared. The final-only sites are `00494c50`, `004beeef`, `004befba` and `004befc6`. The original-only sites are `00494c99`, `004955c3`, `004bf01c`, `004bf03f`, `004bf04b`, `004bf0f4`, `004bf100` and `004c454c`. Address differences can include relocated calls. The counts cover explicit slot operands and do not establish frame frequency, indirect calls or which renderer was loaded. The mode-change call at `004beeef` is independently traced in the [mode-selection analysis](original-modern-mode-selection.md#modern-application-and-live-record). The slot mapping comes from the [loader audit](evidence/audits/original-modern-thrash-loader.json).

Two original-only addresses have different explanations. Original `00494c99` and final `00494c50` end the corresponding draw path with the same ordered calls to `004d1000`, `004d1340`, the flush slot and the page-flip slot. The final call is 73 bytes earlier, so this pair represents a relocated flip within the matched path. By contrast, original `004c454c` is inside the replay-specific redraw before screenshot capture. The queued capture path introduced in 1.4.0 removes that explicit flush and flip. These findings distinguish a relocation from an omitted request without inferring a change in per-frame flip frequency. [Screenshot evidence](original-modern-screenshots.md#original-replay-specific-redraw-during-screenshot-capture)

The five original-only calls around `004bf01c..004bf100` and three final-only calls around `004beeef..004befc6` belong to mode application and window preparation. The original calls flush then flip, clears and flips twice before `_THRASH_setvideomode@12` at `004bf05a`, and clears and flips twice in the common tail. Final keeps the flush and flip on its different-index path, then invokes shared preparation helper `004bef9d` before the mode request at `004bef24` and again at the common exit `004bef94`. That helper contains the two clear/flip pairs at `004befba` and `004befc6`. Thus three static call sites can still issue five flip requests on that different-index path when each call returns normally. Same-index and rejected-index paths differ. The address count alone does not give the number of requests issued on a particular transition. [Mode application](original-modern-mode-selection.md#modern-application-and-live-record)

The remaining original-only call at `004955c3` is in the loading-progress region. The original flushes at `004955bd`, flips at `004955c3`, then executes FINIT at `004955c9`. The flip at `004955c3` persists in all retained patches through 1.3.1. In 1.4.0 the same address is a `RET 4`, and the explicit flip at that site is absent in every later build checked. The other loading-region flip at `00495569` survives at that address throughout. Reproduce with a slot-operand scan of `00495560..004955e0`. This accounts for the last original-only address in the direct call census. [Loading progress and cancellation](original-modern-loading-timing.md#consumer-and-input-cancellation)

The relocated overlay flip was already at `00494c53` in Modern 1.0.0 and stays there through 1.3.1. Version 1.4.0 moves it three more bytes to `00494c50` and retains that site through 1.6.1. The historical tail keeps the font calls followed by flush and flip, so the move is part of the overlay rewrite rather than another removed flip. Reproduce by extracting the twelve `nfs3.exe` members and scanning `objdump -d -Mintel` for the call naming `009ef940` in the `00494c00` page. [Overlay history](original-modern-pending-overlay.md)

The mode-application helper first appears in retained 1.5.2. Earlier builds through 1.5.1 retain all five original slot-call addresses. In 1.5.2 the caller flips at `004beef0` and calls helper `004bef9f` before the mode request and again on exit. The helper flips at `004befbc` and `004befc8`. In 1.5.3 and 1.6.0 it moves to `004bef8f` and keeps the two calls, now at `004befac` and `004befb8`. The final addresses are listed above. A scan of the twelve archived EXEs for calls naming `009ef940` in the mode-application region reproduces this sequence.

| Executable releases | Explicit calls to page-flip slot | Change at the boundary |
|---|---:|---|
| Original and 1.0.0–1.3.1 | 21 | The loading-overlay call relocates in 1.0.0 |
| 1.4.0–1.5.1 | 19 | Two calls disappear, one in loading progress and one in replay screenshot capture. The overlay call moves again. |
| 1.5.2–1.6.1 | 17 | Five mode-application sites become three through a shared helper. |

The address-set comparisons at 1.3.1→1.4.0 and 1.5.1→1.5.2 show no other differences in calls naming this slot. The count is from the executable disassembly and excludes indirect aliases.
