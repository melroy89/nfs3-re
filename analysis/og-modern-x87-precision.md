# Original versus Modern Patch: x87 precision

**Verdict:** the local binaries confirm a real precision-policy change. The original/backup executable explicitly selects single precision at six identified control blocks; Modern Patch removes those blocks and uses extended-precision initialization at the inspected application/race-render boundaries. The claim is substantially correct about that change, but its “only menu/HUD”, “80-bit everywhere”, and automatic incompatibility wording is too absolute.

This is read-only static investigation of the two supplied files, not new game, network, replay or ARM64 execution. [Byte witnesses and fingerprints](evidence/audits/og-modern-x87-precision.json) retain the actual differences. Existing Modern Patch reconstruction and raw exports were not changed.

## Exact targets

| Role | File | Bytes | SHA-256 |
|---|---|---:|---|
| Supplied original/backup | `nfs3_org.exe` | 1,589,248 | `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b` |
| Local Modern Patch-based target | `nfs3.exe` | 1,699,840 | `2a20f80465ed53d320f1a6f41c9dde2c07de0bc5525af1f23f8e6aff3e6181fb` |

Both use image base `00400000`, entry `004f7fa0`. The Wine-prefix original supplied by the user matches the project-local ignored original copy byte-for-byte. “Original” here identifies that supplied artifact; its exact retail provenance/version has not been independently authenticated. Modern Patch provenance remains as recorded in [TARGET](../docs/TARGET.md).

The saved Ghidra database still targets Modern Patch. Its function names helped identify the current application, frontend and race-render paths. Original-code conclusions below come from original PE bytes, not from assuming every Modern Patch function boundary/address transfers unchanged to the original.

## What the instructions establish

Intel specifies that FINIT/FNINIT initializes CW to `037f`: exceptions masked, nearest rounding, PC=`11` (64-bit significand in the 80-bit format). PC=`00` selects a 24-bit significand. This controls arithmetic precision, not the size of every value in memory. [Intel architecture manual](https://www.intel.com/content/dam/support/us/en/documents/processors/pentium4/sb/25366521.pdf)

At original `00495159..0049517f`:

```text
00495159 FINIT                         ; CW = 037f
0049515c FSTCW [0079f3ec]
00495165 MOV EAX,[0079f3ec]
0049516a MOV [0079f3f4],EAX             ; retain reset/extended CW
0049516f AND EAX,fffff0ff              ; low word 037f -> 007f
00495174 MOV [0079f3ec],EAX
00495179 FLDCW [0079f3ec]              ; PC=00, RC=00
```

The mask clears precision bits 8–9 and rounding bits 10–11, so the resulting low word is **`007f` (single precision, nearest)**, not binary64/double precision. The same reset/save/clear/load sequence appears at original AND sites `004955df`, `004a3e83`, `004a3ec9`, `004b622f`, `004bc807`. No corresponding decoded `AND EAX,fffff0ff` site remains in final Modern Patch 1.6.1. These are static instruction witnesses, not observations of every runtime path.

| Boundary | Original executable | Modern Patch executable |
|---|---|---|
| Frontend/application dispatch | `004a3e5a..64` restores saved extended CW before frontend setup; `004a3e6d..93` resets/saves/reselects single after it returns. The second frontend branch repeats this at `004a3e9b..004a3ed9`. | Loop at `004a3ea0` performs FINIT. Frontend calls at `004a3ec6`/`004a3ed7` return to that loop without the original single-precision reset blocks. |
| Loading-artwork path | Original control block above reselects single after rendering. | Current `LoadAndRenderRaceLoadingArtwork` ends at `00495165`; the old reset area is removed/NOP-padded. |
| Race-frame rendering | When flag `[007a3a70]==0`, `004bc692..9c` restores saved extended CW on entry; `004bc7f1..817` reselects single before returning. | `RenderRaceFrame` starts with FINIT at `004bc687`; the old restore/return-to-single code is removed. |

The race-frame witness is important: the original uses extended precision around race rendering as well as frontend work. Therefore “80-bit **only** in menu and HUD” is not an exact description of the inspected control flow. A more accurate summary is **single-precision game-side context with extended-precision frontend/render regions, versus Modern Patch's extended baseline at these boundaries**. Fully labeling every physics, online, replay or worker-thread interval still requires its own call/control-word trace.

The patch's bundled `readme_en.txt`, under v1.6.0 (2016-09-22), line 174, independently documents the intended change: “FPU always uses extended precision for all calculations.” That is patch-author documentation corroborated by the byte changes above, not a blanket runtime measurement.

## Why “80-bit everywhere” is shorthand

Local FPU-control helpers still exist. For example, Modern Patch's `004dfd56..004dfd6c` pushes CW `0c3f`, saves the incoming CW separately, loads the temporary word, executes FRNDINT, then restores the saved word. The temporary word has PC=`00`, but FRNDINT is not one of the arithmetic instructions controlled by PC. This is a scoped conversion/rounding helper, not evidence that normal patched race arithmetic reverts to single precision.

Thus it would be wrong to claim the control word is always `037f`, or that every result is stored in 80 bits. In fact the 747 bytes of the first reconstructed helper `00485c30` are **identical in both executables**, SHA-256 `3543671c1408e9124a8dd6dfc3166f296390b768b8ea8ab881517b3c041b237f`. Both retain its binary32 memory accesses. A change in surrounding arithmetic mode can matter without converting all data structures to double or extended storage.

## Follow-up: text/HUD changes distinguish arithmetic, storage and ABI

The later [text measurement investigation](original-modern-car-alias.md#width-dependency-removes-an-intermediate-integer-conversion) compares the supplied original with the **official Modern v1.6.1 executable**, SHA-256`240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`. This is a separate pinned Modern artifact from the local target in the initial table above; see the [three-way baseline](original-modern-differences.md#1-three-way-provenance). Its [static audit](evidence/audits/original-modern-car-alias.json) and the [numeric-scale audit](evidence/audits/original-modern-numeric-scale.json) supply the following bounded results:

| Layer | Original → official Modern | Reconstruction consequence |
|---|---|---|
| Measurement wrapper`004d1430` | Truncate x87 result through signed DWORD and FILD → return callee x87 result directly | Preserve or remove this conversion deliberately; changing only global precision does not reproduce it |
| Per-glyph accumulation`004d1000` | Identical216-byte body; binary32 FSTP after each advance in both | Extended arithmetic baseline does not mean extended storage or uninterrupted extended accumulation |
| Glyph`004d06f0`, adjustment`004d1480` | Identical complete799/110-byte bodies | Their unchanged code still depends on initialized metric data and the changed wrapper |
| Scale setter`004d1390` | Identical99-byte body and file-backed factor | No scale-setter change is established by the wrapper difference |
| Right anchor`004d10e0` | Callee discards x87 draw return → caller owns that return | Caller/callee stack effects must be matched, not inferred from the numeric type |
| Right-anchor callers | Shared wrapper changes one branch byte to execute cleanup; Modern numeric scale explicitly pops | The two identified direct callers locally compensate for the new return contract; indirect references remain unverified |

The [font-loader follow-up](original-modern-car-alias.md#complete-font-loader-and-retained-asset-candidates) further verifies equal681-byte loader bodies, equal filename formats and three byte-identical installed/backup FFN pairs. The official patch archive contains no FFN members. This narrows one possible source of differences without authenticating retail assets or observing runtime path selection. Font metrics/scale live in uninitialized storage and acquire values later; local file identity cannot substitute for loading/initialization evidence.

These findings show why a port needs **conversion boundaries, storage widths, control-word scope and x87 return ownership** in addition to a choice of `float` or `double`. They do not establish changes to every HUD component or simulation routine. The numeric-scale caller evidence places one affected use in race HUD rendering; it must not all be described as menu-only. No ARM64, replay, multiplayer or rendered-width comparison was executed in these follow-ups.

## Historical release boundary: v1.5.3 to v1.6.0

The [historical audit](scripts/audit_x87_precision_history.py) now pins this adjacent release pair using author-hosted archive/member identities already retained in the [language-history manifest](evidence/audits/language-fallback-history.json) and [1.6.0 baseline](evidence/audits/official-160-161-baseline.json). Run `python3 analysis/scripts/audit_x87_precision_history.py`; [its evidence](evidence/audits/x87-153-160-history.json) retains control helpers, caller candidates, mask scans and selected application/render boundaries. Nothing was executed from either game binary.

V1.5.3 had already centralized the original repeated control sequences:

| Historical v1.5.3 helper | Complete body and contract | Direct E8 candidates |
|---|---|---:|
| `004955c8..004955d2` | FINIT, then FLDCW from saved cell `0079f3f4`, then RET |7 |
| `004955d4..004955f9` | FINIT, save CW at `0079f3ec`, copy to `0079f3f4`, AND with `fffff0ff`, store/reload `0079f3ec`, RET |6 |

The second helper therefore saves the initialized037f control word and selects007f (24-bit significand, nearest rounding), under the documented FINIT semantics. The first restores whatever is in its saved cell; complete writer ownership is not established by its body alone. The sole executable-section occurrence of the exact `AND EAX,fffff0ff` encoding in this release is `004955e8`. Thus counting the original six inline masks as if they all persisted at the same addresses in every Modern version would be wrong.

In1.6.0, both helper envelopes are NOP-filled, no direct E8 candidates to either target remain, and that exact AND encoding is absent from executable sections. The new application loop begins with FINIT at **`004a3b4a`**, with frontend calls at `004a3b74`/`004a3b85`; do not substitute final1.6.1's loop address `004a3ea0`. At the race-render entry,1.5.3 conditionally calls the saved-CW helper from `004bc692`;1.6.0 instead begins the inspected entry sequence with FINIT at `004bc687` and bypasses the old conditional restore area. The existing original/final analysis supplies the wider context, not an assumption of equal same-address bodies.

This verifies a concrete x87 policy transition in the release pair named by MP160-012. It does not prove that every path, thread, external DLL or later control-word write uses extended precision. Binary32 memory stores and conversion rounding remain separate. Direct-call and exact-mask scans are bounded corroboration, not exhaustive semantic recovery. No additional replay, multiplayer or ARM64 compatibility conclusion follows from the historical attribution.

The loading artwork routine changes both control-word sites at the same release boundaries. The entry site is conditional on reaching `00494fc1`. The exit site follows the indirect renderer call at `00495153`.

| Build | Entry at `00494fc1` | Exit at `00495159` |
|---|---|---|
| 1.5.2 | Inline FINIT, load saved control word and wait | Inline reset, save the default word and load the single-precision word |
| 1.5.3 | Call `004955c8`, then jump to `00494fcc` | Call `004955d4`, then restore the register frame |
| 1.6.0 | Jump straight to `00494fcc` | Restore the register frame immediately |

These paired sites establish centralization in 1.5.3 and local removal in 1.6.0. The 1.5.3 entry helper has fewer explicit waits than the inline sequence. The table covers these two sites only. It does not establish the incoming x87 state or floating-point effects of the indirect renderer call.

## Assessment of the other user's claims

| Claim | Assessment |
|---|---|
| Modern Patch changes OG's single-precision arithmetic policy toward extended precision. | **Confirmed statically for the inspected controls**, with corroborating patch documentation. |
| OG uses 32-bit precision in all race/online/replay execution and extended only in menus/HUD. | **Overgeneralized.** Single-precision switches are real; race-frame rendering has a conditional extended region too. Every online/replay/worker path has not been traced. |
| Modern Patch uses binary64 `double` everywhere. | **Incorrect description:** the verified baseline is x87 extended (64-bit significand), not binary64 (53-bit significand), and binary32 memory storage remains. |
| A float-everywhere ARM64 port runs without issues. | **Not verified here:** that port's source/binary, test cases and results were not supplied. Running without a crash is also a narrower observation than deterministic equivalence. |
| That port connects but desynchronizes positions/replay trajectories. | **Not verified here.** Numerically plausible, but needs the specific port and a controlled comparison; the inspected binaries alone cannot establish those reported outcomes or their cause. |
| Using native float necessarily makes a port incompatible with both versions. | **Not established.** Native float alone does not reproduce every x87 rule, but compatibility depends on observable arithmetic, timing, serialization and protocol behavior. Neither guaranteed compatibility nor inevitable incompatibility follows solely from the type choice. |

For replay trajectories and simulation-based multiplayer, a useful decisive test is identical recorded inputs against the chosen original binary, comparing state at matched simulation ticks, then testing actual replay/network exchange. For authoritative state exchange, protocol/state reconciliation details also matter. We have not established a universal NFS3 synchronization model or cross-version compatibility from this precision inspection.

## Scope and continuation

No executable, saved Ghidra database, maintained C or raw reference export was changed. The initial precision pass did not rerun tests; later follow-ups reran static evidence scripts only, as linked above. The conclusion is the verified **precision-policy difference between these exact two files**, not complete knowledge of Modern Patch or a guarantee about any ARM64 port.

A broader Modern-versus-original audit should remain version-bound and address-mapped: precision/control-word policy first; then separately documented simulation changes, replay/network formats and other patch behavior. Import/analyze the original in a distinct Ghidra program/project if deeper original cross-references are needed; do not replace or reinterpret the current Modern Patch database as original analysis. GUI launch is not required for these headless saved-project inspections.

## Frontend background rendering removes a local x87 reset

A later complete comparison against the **official Modern v1.6.1** artifact (distinct from the local target in the initial table) verifies same-address background renderer `00495600..004956e1` (225 bytes, exclusive end). [The expanded texture/background audit](scripts/audit_texture_loading_followup.py) checks both pinned executable identities and exact removed bytes; [its manifest](evidence/audits/texture-loading-followup.json) retains full-span hashes and disassembly.

Original executes the following at `00495614..0049561f`:

```text
FINIT
FLDCW WORD [0079f3f4]
FWAIT
```

Modern replaces the eleven-byte block with `JMP 0049561f` and nine NOPs. Every other byte in the complete function is identical. The saved Modern body union excludes those nine NOPs and reports 216 bytes; that union's two changed-byte count is not complete coverage of the removed instructions.

This is **removal of a per-call reset**, not evidence that the background renderer explicitly selects extended precision in Modern. Original FINIT initializes x87 state, including control/status, tags and stack state, then loads the saved control word. The earlier startup evidence identifies the ordinary original saved extended control word, but later writes and arbitrary entry state must not be assumed impossible. Modern instead enters the retained remainder with its incoming x87 state unless another surrounding path established it.

Consequently the difference includes local stack/status/exception-state treatment as well as removal of the control-word load. If the incoming state differs from original's reset state, unchanged arithmetic need not be machine-state equivalent. Conversely a local reset's absence does not by itself prove a visible background defect, changed asset, or a particular arithmetic precision at every call.

**Bounded status: done; confidence: verified dual-binary instructions, with machine consequences derived.** Full callers, incoming control/stack state, pending exceptions and actual rendered output remain untested. For reconstruction, neither silently retain original's FINIT in a Modern-compatible function nor silently drop it from an original-compatible function without a documented state contract. No target instructions, Ghidra writes or maintained-C edits were performed.

## Packaged components are a separate control-state boundary

The [official DLL control-word follow-up](original-modern-packaged-x87.md) inventories all11 packaged DLLs and verifies a DX8 save/rounding/restore pair. That pair changes RC while preserving PC; it is not evidence that the patched game switches normal arithmetic back to24-bit precision. Other linear candidates, especially the MPRESS-named dgVoodoo payload, remain unvalidated. Full runtime control-state guarantees require actual component/caller contracts; neither this scan nor unchanged x87 instructions proves replay or multiplayer compatibility.

## Retained batch helpers do not close condition-bit liveness

The [line-boundary caller follow-up](line-boundary-x87-callers.md#batch-helper-follow-up-across-original-and-modern-baselines) verifies297 identical bytes across three batch helper bodies in original, official Modern and local analysis EXEs. Their local instructions are integer-only; one is call-free, while a conditional removal path reaches byte mover `004ea4f0`. They neither establish a new precision-policy delta nor prove the reconstructed helper's differing C0/C2/C3 bits are globally unobservable. A subsequent follow-up checks the byte-mover dispatcher and all three backends (1076 additional identical bytes), finding no explicit condition-bit reader there. Outer returns and other transform/render callees remain unresolved; x87/MMX side effects prevent a full-state transparency claim. This is additional static evidence, with no new probe or game run.

## Status-reader inventory

The [original/Modern observer inventory](original-modern-x87-observers.md) records all linear-decoded x87 status/environment-reader candidates, nonshared addresses and nine special contexts per baseline. It distinguishes four TOP-only masks from C0/C2/C3 consumers and verifies the shared saved-image atan wrapper. Lexical comparison adjacency is explicitly weaker than control-flow dominance, and the inventory does not establish whole-game condition-bit unobservability.

## Paired DLL control sites qualify whole-game precision claims

The [four-pair DLL comparison](original-modern-paired-dll-x87.md) now verifies matching control-site candidates/encodings/short contexts in author-reference versus final DX5, software, sound and Glide components. It adds older-side correspondence beyond the earlier package-only scan. Identical component instructions do not negate this chapter’s changed EXE scopes: incoming CW, runtime operands, providers and environment restoration can still differ. No universal fixed policy or replay/network equivalence is established by the102 primary and six environment-state candidates.

## Complete race-frame partition against the official final executable

The [frame audit](scripts/audit_race_frame_partition.py) compares the supplied
original with the **official final Modern** baseline, not the locally edited
Modern target from this report's initial table. Its
[manifest](evidence/audits/race-frame-partition.json) retains complete original
`004bc680..004bc81e` (414 bytes), Modern through its earlier return at
`004bc7e4` (356 bytes), the following tail and original no-op/helper bodies.
Within the complete original frame envelope, exactly three changed regions exist:

| Region | Verified change |
|---|---|
| `004bc687..004bc6a7` | Entry's conditional FINIT/saved-CW restore and EAX3/no-op call become unconditional FINIT/FWAIT, preserved ESI assignment and jump to retained frame work |
| `004bc794..004bc797` | Call operand bypasses original wrapper `004bc660`; both routes reach `0044ba30` |
| `004bc7de..004bc81e` | Exit's EAX3/no-op call and conditional FINIT/CW-save/single selection are replaced by an earlier saved-register epilogue/return and NOPs |

Original state-call targets `00431c30` and `00431c40` are each exactly five-byte
frame/return stubs. Their removal does not remove a renderer request hidden
behind those particular calls. Original wrapper `004bc660..004bc66a` merely
calls `0044ba30` within a frame; Modern reaches that same target directly at
`004bc793`. These findings qualify incidental call removals separately from
the substantive x87 policy change already described above.

Both five-byte stubs match the hosted original through 1.4.0. Their original entry bytes change in 1.5.0, the same release that skips the two race-frame calls. At those addresses, 1.5.2–1.6.1 share the final bytes, which fall within or between the [fog helpers](original-modern-state14.md). The replacement at `00431c33` is one alignment NOP after the earlier fog helper returns at `00431c32`. Compare five file-backed bytes at PE RVAs `0x31c30` and `0x31c40` in the archived executables. Same-address instruction decoding no longer identifies callable entries for the original stubs.

A linear disassembly census finds one decoded direct call to original
`004bc660`, at `004bc793`. The call still targets the wrapper in every retained
release through 1.4.0. In retained 1.5.0 it changes to a direct call to
`0044ba30`, and the old wrapper tail at `004bc664..004bc670` becomes NOPs in the
same release. Both byte sequences persist through final Modern. This check
covers decoded direct calls and the retained release members. Indirect callers
and runtime invocation frequency remain unverified.

Outside-body interval `004bc7e4..004bc830` is76 NOP-replaced bytes, beginning
inside the operand of original CALL `004bc7e3`. It contains the old conditional
control-word tail, original epilogue, alignment and separate five-byte no-op
at `004bc820`. It is not a standalone removed76-byte function. No original
call into that no-op is inferred from proximity.

**Done, verified static:** complete frame partition, same-target wrapper
bypass, no-op target bodies and outside-tail classification. The earlier x87
limits remain: intervening callbacks can change state, equal retained bytes
can consume different data, no full-frame machine-state/render equivalence is
established, and precision policy alone does not prove replay/network results.
No frame, callback, API or instruction probe was executed; executables and
saved Ghidra state were preserved.


## Removed optional startup exception unmasking

**Verified static difference, separate from precision control.** The [startup audit](scripts/audit_startup_fpuerrors_difference.py) and [manifest](evidence/audits/startup-fpuerrors-difference.json) bind the original/official final hashes, exact five call setups, removed span and retained helper bytes. Original ordinary switch slot25 is **`-fpuerrors`**; final Modern keeps that slot but its string is empty. The [parser comparison](original-modern-command-line.md) establishes slot-to-flag mapping.

Original `004a3d05` tests byte `0055eb2f` mask`02`, corresponding to bit25 of `0055eb2c`. If clear, it skips to `004a3d4a`. If set, five calls to **`004f7c90`** each supply EAX=0 and EDX masks **`0004`, `0002`, `0001`, `0008`, `0010`**, in that order. Their setup addresses are `004a3d0e`, `004a3d1a`, `004a3d26`, `004a3d32`, `004a3d3e`.

Complete helper `004f7c90..004f7cdc` is **76 bytes, identical in both executables**. When byte `005644c0` is nonzero, it saves CW and, for a nonzero mask, computes `CW = (oldCW & ~mask) | (EAX_input & mask)`, loads it, then rereads it. It returns the resulting WORD zero-extended in EAX. With the guard clear it does not access CW and returns0. The five startup return values are unused.

For the active-guard path, these calls clear mask bits`001f`: invalid operation, denormal operand, divide-by-zero, overflow and underflow become unmasked. They **leave precision/inexact maskbit`0020`, precision-control bits and rounding-control bits unchanged**. This does not select32-,64- or80-bit arithmetic. Existing later FINIT/FLDCW paths can replace this control word; the inspected startup block does not prove a persistent race/menu exception policy.

The named switch is already empty in 1.0.0, but `004a3d05..004a3d4a` remains byte-identical to the original through 1.5.3 in every retained build. Version 1.6.0 replaces all 69 bytes with NOPs, retained in 1.6.1. This dates deletion of the conditional startup code separately from removal of the ordinary switch. The 76-byte helper stays byte-identical in all thirteen EXEs. A linear disassembly finds the five original startup calls through 1.5.3 and a separate direct call at `005262d5` in every retained Modern build. That call supplies EAX=0 and EDX=`0x9f`, subject to the helper’s existing guard. Thus neither removal of all floating-point error support nor a claim that every exception is always masked follows. Other callers, guard initialization, exception delivery and user-visible failures remain unqualified. No floating-point exception or target instruction was executed.

## Bounded race scheduling and four-wheel arithmetic comparison

Fresh static comparison of the hash-pinned original and official final Modern EXEs
reproduces five identical ranges. The [audit output](evidence/audits/race-arithmetic-path.json)
retains aligned disassembly, hashes, direct/indirect calls and the selected arithmetic window.
Reproduce with `python3 analysis/scripts/audit_race_arithmetic_path.py`.
Names reuse the saved analysis; byte equality is independently checked from the two files.
All ends below are exclusive.

| Range | Role | Verified comparison |
|---|---|---|
| `004c48d0..004c4abc` | Simulation tick | Identical 492 bytes; even pre-increment ticks dispatch list `007d3690`, every tick dispatches `007d368c` |
| `0042c830..0042c94e` | Vehicle callback registration | Identical 286 bytes; loads function pointers from vehicle fields and inserts them by priority |
| `004be3a0..004be3cc` | Callback dispatch | Identical 44 bytes; context enters EAX, indirect call at `004be3c1` |
| `004ae4c1..004ae5c2` | Vehicle physics dispatch | Identical 257 bytes; category bit02 selects AI; selected non-AI branch calls `004ad7a3` at `004ae592` |
| `004ad7a3..004ae4c1` | Four-wheel integration | Identical 3,358 bytes, including the binary32 velocity update below |

The non-AI integration branch requires byte vehicle+8a==0 and a **signed raw DWORD**
comparison of vehicle+10c against `3f666666` to pass. This is not generally interchangeable
with a C floating comparison for negative values, NaNs or arbitrary bit patterns. Other
paths call `004aa8e7`; this comparison does not qualify those paths or AI dynamics.
[Existing callback lifecycle evidence](callback-list-lifecycle.md) supplies registration
and scheduling context. The five compared ranges alone do not prove every constructor's
callback-field assignments, successful initialization, actual runtime roster or all callback targets.

### A concrete storage boundary inside physics

At `004ae185..004ae1df`, three straight-line sequences load binary32 values from
vehicle+2e8/+2ec/+2f0, multiply by binary32 constant `0053dea0` (bits `3d000000`, exactly
1/32), add the binary32 velocity components at +a4/+a8/+ac and store back with `FSTP DWORD`.
The three stores are at `004ae19d`, `004ae1bb` and `004ae1d9`. Both baselines retain the
same instructions and constant. There is no call or control-word write in this window.
Thus these persistent outputs remain binary32 in Modern; the patch does not turn this
physics state into double or 80-bit storage.

Arithmetic still uses the **inherited** x87 precision/rounding mode before the stores.
This window does not independently establish that mode. The wider original/Modern CW
policy difference documented above can affect retained arithmetic elsewhere, especially
multi-operation intermediates; binary32 stores alone do not prove identical results.
Conversely, this exact 1/32 scaling window is not evidence of observed divergence: ordinary
finite scaling by a power of two is exact when representable, and exceptional/range cases
and upstream inputs require separate treatment. Do not infer desynchronization from its
presence or promise equivalence from byte equality.

### Control-word ownership remains a precise open boundary

None of these five ranges contains a direct `FINIT`/`FNINIT`, `FLDCW`, environment restore,
control-word store or integer x87 conversion. This is a **local instruction inventory**,
not a transitive guarantee: the integration routine delegates helpers, and the scheduler
executes dynamically populated callback lists. Any such callee may change the inherited
state. Existing original render-return single-precision selection and Modern render-entry
`FINIT` are established policy anchors, not a proof that every intervening path preserves CW.

Next static action: establish the selected vehicle's callback-field producer, then audit
its intervening callbacks/helpers for CW changes and floating stores/conversions. Only
after that can a particular original/Modern simulation arithmetic path have fully owned
CW state. Behavioral replay/network compatibility would additionally require matched
inputs, ticks and states; no new target instructions or probes were executed here.

For reconstruction, preserve the EAX vehicle/context contracts, explicit binary32 stores,
operation order and raw integer branch tests. A native C float expression, reassociation
or fused multiply-add is not automatically the original x87 contract. This finding adds
a concrete physics boundary; it does not qualify a game-facing replacement or whole-game
precision policy on every thread.

### Callback producer and immediate-helper follow-up

The same reproducible audit now also checks initializer `0042c400..0042c51f`
(287 identical bytes) and all **18 distinct direct callees** of `004ad7a3`.
Their saved ranges are re-read from both pinned files; all are byte-identical.
The evidence retains each helper's range/hash, call sites and integer conversions.
This extends the five-range finding above rather than replacing its limits.

Initializer `0042c423` writes `004ae4c1` into vehicle+608. Registration
`0042c8a2..0042c8b4` loads that field and inserts it into even-tick list
`007d3690` at priority30 with the vehicle as context. The preceding +60c callback
has the same priority and is inserted first for each vehicle. The [existing lifecycle
analysis](callback-list-lifecycle.md) establishes stable equal-priority insertion.
The dispatcher loads context into EAX before its indirect call. These instructions
establish the selected static assignment-to-dispatch chain in both baselines, subject
to successful setup and no subsequent overwrite/list mutation.

There are explicit alternatives: category bit02 replaces +608 with AI dynamics
`004088f0` at `0042c4ba`; the network-associated branch also writes that target at
`0042c4f8`. The latter requires `006fd50c!=0`, signed session value `006fd3b0>1`,
vehicle index+1f0 different from local index `006fd4f4` and signed index below
`006fd514`. Do not describe every multiplayer participant as executing the same
full four-wheel callback. This routing is retained in both EXEs; its existence does
not prove the network synchronization algorithm or a particular observed roster.

No direct CW-changing instruction occurs in the 18 immediate helpers, but:

| Helper | Retained integer conversions | Further dependency |
|---|---|---|
| `004a9bc4` smoothed controls/mode state | Seven `FISTP DWORD`: `004a9d7d`, `004a9e8f`, `004a9ee2`, `004a9f35`, `004a9f8f`, `004aa2cb`, `004aa35d` | Eight call sites; their transitive state effects remain outside this follow-up |
| `004aaed1` engine RPM/drive response | Three `FISTP DWORD`: `004ab111`, `004ab447`, `004ab7bd` | Seven call sites, including temporary rounding helper `004dfd56` discussed above |
| Other16 immediate helpers | No direct `FIST*` instruction | Some delegate additional math/response helpers; see evidence call lists |

`FISTP` conversion obeys the then-current rounding mode; x87 precision control and
rounding control are separate fields. Ten retained conversion sites do not imply ten
behavior changes, and no difference in their actual results has been measured. A C
cast truncates rather than automatically reproducing x87 conversion under an arbitrary
CW, and exceptional/out-of-range conversions need explicit treatment. The existing
`004dfd56` temporary-CW evidence must be followed through its actual callers rather
than assumed to set the entire integration routine's policy.

Remaining action for CW ownership: trace those further calls and earlier callbacks
on the selected list, including the +60c contact callback that precedes +608. The
producer question is now answered for this initializer; exhaustive later field writers,
active list contents and complete transitive state preservation remain open. No new
runtime test, instruction probe or executable/Ghidra mutation was performed.

### Deeper dependency inventory: retained local extended-state math

The [direct-edge inventory](evidence/audits/physics-fpu-dependencies.json), reproduced by
`python3 analysis/scripts/audit_physics_fpu_dependencies.py`, follows syntactic direct calls
and external direct branches from `004ad7a3`, separately in the pinned original and official
Modern bytes. Both visit176 saved-function entries;174 paired saved ranges are identical.
The two differing ranges are abort handler `00401010` and truncation helper `004dfd56`.
This is **not** a runtime reachability or complete call-graph claim: each inventory leaves
111 indirect call/jump sites unexpanded and one nonentry direct target, `004fe81e`, on an
abort/runtime path. Zero linear decode warnings do not prove that embedded data or all
function boundaries were recovered. The manifest records shortest syntactic routes,
call edges, imports, hashes and these omissions. It reuses Modern's saved range inventory;
explicit anchors below recover the original truncation helper's longer tail separately.

**Shared epilogue resolved by inspection.** The surviving nonentry
edge is a conditional jump at `004fe8b2` from the routine entered at
`004fe828`. The source prologue saves ECX, ESI, EDI and EBP and
allocates four local bytes. Target `004fe81e..004fe826` frees those
four bytes, restores those four registers in reverse order and
returns. Both the source through the jump and the complete epilogue
match byte for byte between the pinned executables. The target is a
shared unwind sequence with no x87 instruction or further call.
The generated inventory still records the branch as a nonentry edge.
The retained inventory identifies the operand form and static imports for
all 111 indirect sites in each baseline. Both have the same breakdown:

| Operand form | Sites per executable |
|---|---:|
| Call through a named PE import slot | 27 |
| Call through other fixed memory | 51 |
| Call through a register-based memory operand | 16 |
| Call through a register | 12 |
| Jump through a table indexed by a register | 5 |

The 27 imports have named external destinations. Their implementation
and floating-point effects remain outside the inventory. The five
indexed jumps belong to `004149e0` (two), `00417080`, `0051f320`
and `00526aeb`. For the angle path traced below, the relevant table
operand is `[edx*4+0x56cb38]` inside `0051f320`. Recovering its index
bounds and destinations would extend the precision audit to branches
outside the inspected normal route. The operand breakdown alone
establishes neither target reachability nor x87 state preservation.

A concrete retained physics-to-angle route is:

`004ad7a3` → (`004adff3`) `004aca4f` → (`004ace3b`) `004ea9c0` →
(`004ea9c9`) `004e06d9` → (`004e06e8`) `004ff624` → (`004ff637`) `0051f320`.

These named ranges match in both files. At `004ff628`, the wrapper stores an operand as
80-bit TBYTE; `004ff62c FNSAVE [ESP]` saves the environment/registers and **initializes the
FPU**, including CW037f. FNSAVE is therefore a state-changing instruction, not merely a
memory copy. The wrapper reloads two TBYTE operands and calls the angle routine; the normal
tail writes its result into the saved register image, merges low status bits and executes
`004ff650 FRSTOR [ESP]`. This preserves the caller's saved CW while returning the computed
register result; it does not promise an untouched complete FPU state. Intel documents the
save-and-initialize behavior in [Software Developer's Manual Volume1, x87 state saving](https://cdrdv2-public.intel.com/843827/253665-sdm-vol-1-dec-24.pdf).

Inside the retained angle routine, `0051f386 FNSTCW` records CW. The sequence through
`0051f39e FLDCW` computes `(savedCW | 033f) & f3ff`: masked exceptions, PC11 (64-bit
significand), nearest rounding. Special input branches can bypass this sequence. The inspected normal route
contains local extended-mode setup **inside a physics dependency in the original too**.
Do not equate the original's ordinary race single-precision baseline with every nested
math operation. Runtime branch frequency, complete exceptional paths and trajectory
impact were not measured. These retained helpers are not new Modern-only changes.

### The retained angle dispatch restores the saved word on all eight table routes

The indirect branch at `0051f479` uses the eight file-backed DWORDs
at `0056cb38..0056cb58`. Both executables have the same table and
the same code through the eight returns at `0051f480..0051f510`.
The index starts at zero at `0051f3a2`, can increment once, and
then takes two successive doubling-plus-carry operations, so the
normal path selects an index from zero through seven. The two calls
at `0051f3b6` and `0051f3ef` both pass EAX = 15 to `00526aeb`.
In both pinned files, table slot 15 at `0056cd18` points to
`00526b9f`, which spills two x87 operands and calls `005269d4`.
The selector entry, target and helper bytes match, and the inspected
call path preserves EDX. The first index bit comes from the
absolute-magnitude comparison, followed by the sign bits from
`[ESP+14h]` and `[ESP+8h]`, in that order. The early branch at
`0051f510` instead reloads both saved operands and executes
`FPATAN` without the angle routine's local control-word override.

For the ordinary finite path, let A be the reduced-angle result
before dispatch, P the stored 80-bit approximation of π at
`0056cb58`, and H the stored approximation of π/2 at `0056cb62`.
With x initially in ST(0) and y in ST(1), the three index bits from
high to low are the exchange flag (set when |y| ≥ |x|), the sign
of x and the sign of y. Both executables use the same result
operations, in the order shown. The additions and subtractions
execute before the saved control word is restored.

| Table index | Target | Saved control-word reload | Result |
|---:|---|---|---|
| 0 | `0051f480` | `0051f480` | A |
| 1 | `0051f48b` | `0051f48d` | −A |
| 2 | `0051f498` | `0051f4a0` | P − A |
| 3 | `0051f4ab` | `0051f4b5` | −(P − A) |
| 4 | `0051f4c0` | `0051f4c8` | H − A |
| 5 | `0051f4d3` | `0051f4dd` | −(H − A) |
| 6 | `0051f4e8` | `0051f4f0` | H + A |
| 7 | `0051f4fb` | `0051f505` | −(H + A) |

Each route reloads the WORD from `[ESP+18h]` before unwinding.
This resolves one of the inventory's five indirect jump sites
per build. The inventory also records 27 import-bound sites and
79 other indirect call sites per build. These counts describe
syntactic sites. They do not establish runtime frequency, effects
of imports on the x87 environment or equivalence for exceptional
angle inputs.

The two executables also match across all 408 file-backed bytes
at `0056cb28..0056ccc0` (SHA-256
`707f0eb66bbf36b9915137dc65b49a18241a3a6a6850d87e0eef458088db65f4`).
This span includes the dispatch table, the binary32 scale factors
16.0 and 0.0625, the extended-precision coefficients and result
offsets, and the 272 bytes from `0056cbb0` through the start of
the next helper's classification table. The angle routine converts
its scaled operand with FISTP at `0051f3c4`, shifts the integer
left by four, and reads a TBYTE at that offset from `0056cbb0`.
That establishes a 16-byte stride. On the ordinary path, the
absolute-value comparison at `0051f3a4` and conditional exchange at
`0051f3ad` place the smaller magnitude in ST(0). The slot-15 helper
divides the smaller by the larger. If that result is finite and
lies in [0, 1], multiplying by 16 and rounding to nearest at
`0051f3c4` yields an index from 0 through 16. These 17 slots occupy
the full 272-byte span. Decoding the TBYTE at the start of each slot
and converting to binary64 agrees with arctangent of index/16
within 2^-53. This check identifies the table's role. It does not
verify extended-precision rounding or bound exceptional intermediate
results.

### The nested divide helper restores precision before division

The slot-15 helper `005269d4..00526aeb` and its 28 file-backed data
bytes at `0056ccc0..0056ccdc` match in the two hash-pinned executables.
Several branches divide directly with `FDIVP` under the incoming
control word. Two guarded paths temporarily apply
`(savedCW | 033fh) & f3ffh` at `00526a2e` and `00526a9c`.

- The first path scales both operands by the binary32 constant
  0.9375 or 1.0625. It reloads the saved word at `00526a50` or
  `00526a67` before dividing.
- The second path can multiply an operand by the binary32 constant
  2^63, spill it to an 80-bit stack slot, reload the saved word at
  `00526ada` and retry the classification at `005269dc`. Its other
  exit reloads at `00526ae4` before dividing.

Every direct division in this helper uses the incoming control word
on ordinary execution. In the two angle calls above, that word already
selects extended precision and nearest rounding. The helper's temporary
mode and operand scaling are shared by the original and Modern Patch.
Control-word restoration does not imply identical status flags or
exception delivery. No runtime operand distribution was measured.

### Changed drivetrain truncation helper

The direct drivetrain route `004ad7a3` → (`004adc0a`) `004aaed1` → (`004ab10c`)
`004dfd56` reaches different implementations:

| Original `004dfd56..004dfd73` | Official Modern `004dfd56..004dfd6d` |
|---|---|
| Saves CW, copies it, replaces high byte with1f, loads temporary CW, FRNDINT, restores CW; waiting save/wait instructions | Pushes0c3f, saves CW into upper WORD of stack allocation, loads0c3f, FRNDINT, restores CW |
| Temporary PC11, RC11; low CW byte retained | Temporary PC00, RC11; all six exception masks set |
| 29-byte body | 23-byte body |

The historical boundary is **1.5.2 → 1.5.3**. Extracting `nfs3.exe`
from each of the 11 retained archives shows that 1.1.0 through 1.5.2
retain the 29-byte original body. Starting at 1.5.3, all retained
builds use the same 23-byte replacement followed by six NOPs. The
five-byte call at `004ab10c` stays `e8 45 4c 03 00` throughout.
This local change therefore predates the 1.5.3 → 1.6.0 removal of
the broader single-precision switches. The 1.0.0 build also retains the
original 29-byte body.

The drivetrain is one consumer of a shared helper. Running
`objdump -d -Mintel` on each file pinned in the dependency manifest
and counting decoded direct calls to `0x4dfd56` gives 467 sites in
the supplied original and 436 in official Modern. All 436 Modern
sites appear at the same addresses in the original scan. This is
a linear-disassembly census. It leaves runtime reachability
and indirect callers open. Comparing the original-only sites
against Modern's bytes gives three groups:

| Sites | Modern bytes at the original call address |
|---:|---|
| 13 | `EB 03 90 90 90` skips exactly the former call. These are the seven [menu music scaling](original-modern-music-start.md) sites at `004379a1..00437a81`, two [deadzone slider](original-modern-deadzone-sliders.md) sites, and four [HUD layout](original-modern-hud-layout.md) sites. |
| 2 | Padding at `00489bf6` and `00489c1e` after the [relocated numeric scale routine](original-modern-numeric-scale.md#correspondence-and-evidence). |
| 16 | Other bytes within rewritten spans. A same-address comparison does not establish an equivalent operation or its absence in the new control flow. |

The 16 remaining addresses fall in these rewritten regions.
These links identify the surrounding behavior or the saved Modern
range. An address match inside a replacement is not a call mapping.

| Original call sites | Paired evidence |
|---|---|
| `0046a5ad` | [Slider percentage rendering](original-modern-slider-percentage.md) replaces the truncation path with direct FISTP. |
| `00489b95` | [Relocated numeric scale](original-modern-numeric-scale.md) uses the same address inside its rewritten body. |
| `00494c71`, `00494c7c`, `00494e68`, `00494e6f`, `00494e76`, `00494e7d`, `00494f20`, `00494f2f` | [Loading artwork and localized label rewrite](original-modern-loading-artwork.md). |
| `004a4553` | [Logo centring and fade rewrite](original-modern-frontend-page.md#position-dependent-logo-fade-replaces-hard-admission-cutoffs) uses direct FISTP for the new centring expression. |
| `004be819`, `004be820`, `004be853`, `004be85a` | [Viewport initialization rewrite](original-modern-viewport-geometry.md). |
| `004d1453` | The [text measurement wrapper](original-modern-car-alias.md#width-dependency-removes-an-intermediate-integer-conversion) keeps its entry at `004d1430` but returns fractional advance directly starting in 1.5.0. The former call address lies inside the new colour setter. |

The same-address call encoding is already absent in 1.0.0 at the
eight loading-artwork and four viewport sites. The five bytes at each
of these twelve addresses match 1.1.0. The four remaining
sites (`0046a5ad`, `00489b95`, `004a4553`, `004d1453`) retain
the original call through 1.4.0 and lose it in 1.5.0. A comparison
of the five bytes at each address across all 11 retained archives
shows no subsequent reappearance. This dates removal at the original
addresses. Corresponding operations at other addresses in the early Modern
builds remain outside this same-address check.

Checking the five bytes at each of the 15 explicit bypass or NOP sites
across all 11 retained archives gives three release boundaries:

| First retained build with change | Sites changed | Prior retained build |
|---|---|---|
| 1.5.0 | Numeric scale relocation leaves padding at `00489bf6` and `00489c1e` | Both still call the helper in 1.4.0 |
| 1.5.3 | Seven menu music and two deadzone short-jump bypasses | All nine still call the helper in 1.5.2 |
| 1.6.0 | Four HUD short-jump bypasses | All four still call the helper in 1.5.3 |

Each replacement persists through the final archive. The nine 1.5.3
bypasses coincide with the helper-body replacement, while the four
HUD bypasses coincide with the later precision-policy change. This
dates the instructions. It does not attribute a common motivation
or establish the numerical result at every site.

Repeating the direct-call census for each archived executable also
finds intermediate-only call addresses. Counts below compare decoded
addresses against the preceding row. Grouped releases share the same
address set.

| Release | Calls | Added addresses | Removed addresses | Addresses absent from original |
|---|---:|---:|---:|---:|
| Supplied original | 467 | — | — | 0 |
| 1.0.0–1.3.1 | 459 | 4 | 12 | 4 |
| 1.4.0 | 459 | 4 | 4 | 4 |
| 1.5.0–1.5.2 | 458 | 9 | 10 | 9 |
| 1.5.3 | 446 | 0 | 12 | 6 |
| 1.6.0–1.6.1 | 436 | 0 | 10 | 0 |

All four call addresses added in 1.0.0 are in the rewritten viewport initializer. The original pairs `004be819/004be820` and `004be853/004be85a` correspond to `004be73d/004be744` and `004be777/004be77e`, respectively. In each pair the same FXCH register surrounds the second truncation call and the first following FISTP stores to the same local offset (`[EBP-0x18]` or `[EBP-0x14]`). The pairs still call the shared helper. This maps the conversions within the rewritten viewport code without assuming identical inputs or local arithmetic before the calls.

The four 1.4.0 substitutions are all inside the
[viewport initializer](original-modern-viewport-geometry.md).
The 126-byte span at `004be70d..004be78b` in 1.3.1 moves five
bytes earlier to `004be708..004be786` in 1.4.0. The only changed
bytes in the paired spans are the low bytes of four CALL
displacements. Calls at `004be73d`, `004be744`, `004be777` and
`004be77e` move to `004be738`, `004be73f`, `004be772` and
`004be779`, respectively. Each still calls `004dfd56`, and the
following FISTP stores still use the same four stack offsets.
This identifies the substitutions as movement of the same local
conversion sequence. Inputs from the enclosing initializer require separate checks.

In 1.5.0–1.5.2 the nine addresses absent from the original census
are listed below. Their placement comes from disassembling the
retained 1.5.0 executable. The last column dates disappearance
of the direct call at that address.

| Address | Conversion context | Call absent starting |
|---|---|---|
| `0043774e` | Scaled menu value stored by FISTP to `006fd1d0` | 1.5.3 |
| `0046a57a` | Slider percentage local at `[EBP+72h]` | 1.5.3 |
| `004a4544` | Logo centring local at `[EBP-10h]` | 1.5.3 |
| `00489b88` | Numeric-scale position local at `[EBP+34h]` | 1.6.0 |
| `004be706`, `004be714`, `004be72e`, `004be73c` | Viewport initialization | 1.6.0 |
| `004f9411` | Binary32-to-signed-DWORD conversion through a stack slot | 1.6.0 |

In the 1.5.2 → 1.5.3 pair, the menu store to `006fd1d0` and
the logo store to `[EBP-10h]` move five bytes earlier, directly
into the former call slots. The rewritten slider path stores to
the same `[EBP+72h]` at `0046a55b` after its multiply. In the
1.5.3 → 1.6.0 pair, the numeric-scale and binary32 conversion
stores similarly move into the former call addresses `00489b88`
and `004f9411`. All five inspected stores therefore follow the
ambient rounding mode at FISTP without the preceding FRNDINT
truncation. The slider rewrite also changes the operand
preparation, so this comparison alone cannot predict the result
from an original slider input.

Together with the earlier viewport rows, this accounts for every
intermediate-only address in the census. The disappearance column
does not establish the resulting value or operation at every site.

The inspected helper change therefore affects retained callers well
beyond the RPM conversion. The menu and HUD bypasses are separately
verified changes at the call sites.

Ends are exclusive. Both select truncation toward zero and restore incoming CW on their
inspected normal return. FRNDINT is not controlled by PC, so the PC difference alone is
not evidence of different ordinary finite truncation results. Exception masking/waiting
behavior and exceptional operands are distinct unresolved behavioral questions; do not
silently discard them in a native replacement. Modern's saved function boundary would
truncate the original tail if reused without inspection; explicit complete anchors in
the new evidence avoid that mistake.

This closes the question of whether the selected physics dependency tree contains local
FPU setup: it does, in both versions. It does **not** close the inherited CW at every
callback entry, indirect target effects, full math semantics, or replay/network equivalence.
The next precision work should address a specific indirect/callback boundary or a matched
behavioral experiment when authorized, rather than continue assuming all retained physics
instructions execute under a single unchanging precision setting.

### Race-loop tick call sites

The supplied original and official Modern retain the same 164 bytes at
`004c5342..004c53e6` (exclusive end, SHA-256
`470183c72bbf46053a1f1b3f27eacbb3928618a850df9b96ac335e7d119cbaec`).
This covers all four identified direct calls from the race loop to
`004c48d0`. The branch at `004c5346` selects the single-call path when
the signed division remainder is zero. With a nonzero remainder, mode
`[007cd94c]` equal to 2 also takes that path, while mode 3 calls twice
and then increments `[007d36b0]`. On the separate path at `004c53d2`,
the loop calls `004c81c0` immediately before reloading the sequence in
EAX and calling the simulation tick.

The 49-byte `004c81c0..004c81f1` body is also identical (SHA-256
`ad7007bc1ed7a0051701583b59c3d51b59053195945332c03e0b6d5192121d47`).
It reaches `004c8250` only when signed `[006fd3a0] <= 1`, session
`[006fd3b0]` is neither 0 nor 1, `[006fd50c]` is nonzero and the
sequence in AL is odd. The wrapper contains no x87 instructions. This
identifies a conditional pre-tick dependency for the input/state comparison.
Its callee, the values feeding the scheduling branches, and actual tick
cadence remain separate evidence gaps.

The hashes cover file-backed PE bytes at the listed virtual addresses
using image base `00400000`. Both full executable hashes were checked
against the original and official-final pins before disassembly.

### Replay input blocks in both executables

Direct PE reads of the hash-pinned original and official Modern confirm
identical bytes and matching [inventory hashes](evidence/audits/original-modern-function-diff.json)
for these saved ranges:

| Range (exclusive end) | Bytes | Role |
|---|---:|---|
| `004bd380..004bd3dc` | 92 | Select record or playback tick path |
| `004bd000..004bd087` | 135 | Gather and buffer participant input |
| `004bd090..004bd1df` | 335 | Decode and apply participant input |
| `004bda00..004bdb5b` | 347 | Record vehicle event priorities |
| `00477c20..00477d90` | 368 | Update recorded vehicle pose sample |
| `00477b00..00477b47` | 71 | Read optional pose extension |

The retained recording code gathers four bytes per tick and buffers them
in four 32-byte channels. Playback calls decoder `004bcee0` and copies
128 decoded bytes to `007cd548 + participantIndex*0x80`. The participant
cursor indexes the four channel starts at offsets 0, 32, 64 and 96.
See the [original layout investigation](detailed-analysis-notes.md#replay-decode-destination-and-channel-layout-004bd090).

This establishes a shared decoded control layout at the tick boundary.
Complete file format, pose-extension handling across versions, and matched
trajectory results remain open. Matching recorded input
does not establish matching initial state or arithmetic.

The compressed control blocks also use the same run-length codec. Direct
PE reads from the same pinned executables matched each of these ranges
and their hashes in the paired function inventory:

| Range (exclusive end) | Bytes | Role |
|---|---:|---|
| `004bcda0..004bced1` | 305 | Append four encoded channels |
| `004bcee0..004bcffd` | 285 | Decode four channels and advance the compressed cursor |
| `004bc9b0..004bca7f` | 207 | Encode one 32-byte channel |
| `004bca80..004bcaf1` | 113 | Decode one channel |

Disassembly of both wrappers confirms four calls to their respective
per-channel helper. The [encoder analysis](detailed-analysis-notes.md#replay-encoder-paired-stream-partition-and-expansion)
establishes the 32-byte partition for correctly aligned, intact encoder
output. This comparison covers the codec used for the selected control
stream. Loading a complete replay still requires compatible container
fields, initialization and playback state.

### Default replay resource entry points

Both pinned executables retain identical bodies for default replay save
(`004bd1e0..004bd2d3`, 243 bytes), default replay load
(`004bd2e0..004bd37d`, 157 bytes), and optional pose extension write
(`00477ac0..00477afc`, 60 bytes). The paired function inventory records
the exact hashes, confirmed by fresh reads from both PE files.

The save and load paths both reference the resource name at `00540168`.
The load path reads into `007a3e50` and calls the pose extension reader
`00477b00` when the flag at `007a5f40` is nonzero. Afterwards it calls
the preparation car-reference and model-index resolvers at `00478090`
and `00478100`. Asset resolution is thus a separate compatibility
dependency even when the compressed controls and resource entry points
match. The complete resource writer/reader chain, loaded asset identities
and cross-version playback results still require verification.

Both files store the same NUL-terminated literals: `replay.rp3` at
`00540168` and `rb+` at `00540174`. Nine immediate dependencies also
match the full SHA-256 values in the paired function inventory:

| Role | Identical function entries |
|---|---|
| Preparation car identifier encoding and population | `00478010`, `004781b0` |
| Preparation car reference and model lookup | `00478090`, `00478100` |
| Resource open, read and save | `004e28d0`, `004e2de0`, `004eeae0` |
| Buffered seek and write used by the pose extension writer | `004e9088`, `004eebd0` |

Together with the tick and codec comparisons, this confirms retained code
from the default replay entry points into resource I/O and car resolution.
The actual asset tables, file contents and downstream initialization still
matter when comparing playback across versions.

Both preparation resolvers call `00439990`. Its 84-byte body
(`00439990..004399e4`) matches in fresh reads from the pinned EXEs.
It compares exactly 16 bytes against each registry entry at entry+0x31c,
returns the index of the first match, and returns -1 at the end of the
registry. The saved comparison inventory also records identical iterator
bodies at `00438a80` (26 bytes) and `00438aa0` (33 bytes). For a fixed
identifier and ordered registry, the lookup rule is retained. Replay car
identity across installations still depends on registry population, order
and the assets behind the selected entry. See the
[car alias comparison](original-modern-car-alias.md) for separate changes
elsewhere in car naming and selection.

Registry discovery itself differs. The [paired car registry audit](original-modern-car-registry-flags.md)
locates the change at `0043a20e..0043a25c`. The original conditionally
sets record+0x380 bit 0x20 for Ferrari and Mercedes. Modern skips that
block. The flag write is separate from the identifier bytes at +0x31c
that replay lookup compares. The known consumer affects Hot Pursuit
eligibility. Evidence of a different replay lookup result would require
a change in the ordered identifier list or in the assets that a matching
entry resolves to. The registry audit reproduced from both pinned EXEs.

### Ghost loading changes the surrounding configuration

The default replay resource path above and the current-race ghost wrapper
are separate entry points. The changed ghost wrapper at `004466a0` retains
the call to reader `00477b50`, but changes the snapshot timing and the
configuration it restores after a successful load. Modern restores the
refreshed 12-byte race configuration header and three additional 11-byte
identity fields. This is a verified loading-state difference beside the
retained replay codec. It gives a concrete reason to compare initial
configuration as well as recorded controls in a cross-version test.
[Paired ghost loading audit](original-modern-ghost-loading.md).

### Retail renderer setup controls the race-frame x87 boundary

In the supplied original, the renderer dispatcher clears
`007a3a70` at `004b59d7`. How it leaves that cell depends on the
selected branch. The `nulla.dll` branch writes 1 at `004b5a16`.
The Voodoo and PowerVR candidate branches load 1 into ESI and EDI
respectively before their renderer state calls and store those
registers at `004b5bdb` and `004b5dfc`. With the ordinary callback
register-preservation contract those stores also write 1. The D3D
candidate branch has no direct store to that cell after the common
clear, through its local continuation. This is a branch analysis,
with indirect writes and alternative loaded DLLs still possible.

A nonzero value at the two race-frame tests bypasses both the
entry control-word reload and the exit reset to single precision.
The bypass preserves the incoming control word at those boundaries
unless intervening code changes it. It does not prove the precision
in effect throughout the frame. Final Modern Patch removes those
tests and reuses the same address for the adapter index, as traced
in the [renderer comparison](original-modern-renderer-lifecycle.md#retail-uses-a-different-adapter-field-and-a-fixed-follow-up-mode).

The software candidate paths (selectors 1 and 2) explicitly leave
the gate at zero. They clear ECX at `004b5a92`, call `00431c50`,
then store ECX at `004b5aaa`. The complete helper
`00431c50..00431d50` saves ECX at entry and restores it at
`00431d4d`. Its internal integer colour-table calculations do
not carry an ECX result back to the caller. The Rage candidate
branch at `004b5bef..004b5c76` has no direct write to the gate
after the common clear.

Thus the ordinary software path requests the retail race-frame
control-word transitions described above. This concerns the
candidate branches and the named state writes. The actual driver
selected by an override and any indirect changes during a frame
remain outside the result. See the
[retail selector table](original-modern-renderer-initialization.md#original-numeric-selection-before-loading).

### Original direct gate writers and the fatal Rendition path

A linear disassembly of the supplied original finds six explicit stores to `007a3a70`. Five are the common clear and the four renderer-branch stores described above. The sixth, `004b5e24`, follows the Rendition warning and an unconditional call at `004b5e1f` to `004f2a7d`. That thunk enters the [verified termination path](original-modern-startup-requirements.md#corruption-diagnostic-callers-supply-zero-or-a-language-value). The apparent store of 1 after it therefore does not establish a returning renderer setup path. The only decoded direct reads are the race-frame entry and exit comparisons.

On the original replay redraw path the screenshot helper changes `006fd3a0`, while those two comparisons still read the renderer-selected flag. For example, the normal software candidate's zero therefore allows both transitions if the flag stays zero, while the Voodoo candidate's one bypasses both if retained. This is conditional static evidence. It does not cover indirect stores or establish the renderer used during a recorded replay.

The PE section tables place `007a3a70` and both control-word cells (`0079f3ec`, `0079f3f4`) in loader-zero-filled `.bss` in both baselines. That section starts at preferred VA `0056e000` and has no file-data pointer in either executable. In the original, the zero in the saved-word cell is only the load-time value. The decoded direct writes at `0049516a`, `004955da`, `004a3e7e`, `004a3ec4`, `004b622a` and `004bc802` populate it from preceding x87 reset/save sequences. A reconstruction must preserve those initialization steps on paths that later load the saved word.

The final official executable has no decoded direct accesses to either former control-word cell. Its two explicit references to `007a3a70` are the adapter-index store at `004b583a` and the push at `0051765f`. The storage starts at zero in both executables, but the code assigns it different meanings. This direct-operand scan leaves computed and bulk accesses outside its coverage.

### The generic renderer route changes its x87 gate in 1.4.0

From 1.1.0 through 1.3.1, ordinary startup classifies the configured renderer name before calling the inherited setup dispatcher. The table follows the classifier output to the local flag write or to the common zero clear.

| Normalized leading byte | Setup index | Value after successful local setup |
|---|---:|---|
| `s` | 1 | 0. The store at `004b5aaa` uses ECX, cleared before the preserving helper `00431c50`. |
| `v` | 4 | 1. The store at `004b5bdb` uses ESI, loaded with 1 at `004b5bb4` before the renderer calls. |
| `d` | 6 | 0. The branch retains the dispatcher clear at `004b59d7`. |
| Other | 0 | 1. The generic path retains the literal store at `004b5a16` after the setup status check. |

The last row applies to the configured driver on the generic setup route. Selector 0 previously took its name from the original `nulla.dll` table entry. In 1.4.0 the classification instead reads the renderer profile's type. Generic type produces mask `01h` and returns from setup after the clear at `004b5c09`. The ordinary `v` type still sets the flag at `004b5d25`. Thus a successful generic setup changes from bypassing the two race-frame control-word transitions to permitting them, if the flag retains its setup value. This comparison concerns generic paths under each version's classifier. It does not establish that a particular external DLL takes those paths in both versions. [Early filename classifier](original-modern-renderer-initialization.md#early-modern-keeps-the-jump-table-but-narrows-startup-selection) · [1.4.0 type dispatcher](original-modern-renderer-lifecycle.md#version-140-renderer-type-setup-after-display-selection)

### Renderer-gate references across the retained releases

The direct operand census for `007a3a70` across all 13 archived EXEs separates the 1.4.0 setup rewrite from the 1.6.0 removal of the x87 gate. The six original store sites and both race-frame comparisons remain at the same addresses through 1.3.1, although the [1.1.0 selector rewrite](original-modern-renderer-initialization.md#early-modern-keeps-the-jump-table-but-narrows-startup-selection) changes which setup arms ordinary startup selects.

| Modern release | Setup stores | Race-frame gate reads |
|---|---|---|
| 1.4.0 | `004b5c09`, `004b5d25` | `004bc689`, `004bc7e8` |
| 1.5.0 | `004b59c9`, `004b5afb` | Same |
| 1.5.1 | `004b59ed`, `004b5b1f` | Same |
| 1.5.2 | `004b59fd`, `004b5b2f` | Same |
| 1.5.3 | Same as 1.5.2 | `004bc689`, `004bc7de` |
| 1.6.0–1.6.1 | Address reused for the adapter index | No decoded race-frame gate reads |

Reproduce by extracting `nfs3.exe` from each archive and filtering decoded instructions from `objdump -d -Mintel` for the exact operand `0x7a3a70`. This tracks direct references. The active control word during a frame also depends on the selected path and intervening instructions.

The instruction bytes further distinguish the changes. The paired windows at `004bc689..004bc69f` and `004bc7de..004bc818` match the original through 1.4.0. In 1.5.0 through 1.5.2, jumps skip the old `EAX=3` state-call sequences at the entry and exit, while the guarded x87 spans `004bc689..004bc69d` and `004bc7e8..004bc818` remain byte-identical to the original. In 1.5.3 the guarded paths call the factored control-word helpers. From 1.6.0 onward the two windows match final, where the guarded inline sequences are gone. Compare file-backed bytes in those half-open VA ranges across the same archives. This separates removal of the old state calls in 1.5.0 from the later precision-policy changes.

### The flag becomes the adapter index in 1.6.0

Packaged 1.5.2 and 1.5.3 both clear `007a3a70` at
`004b59fd` and set it to 1 on the renderer branch at
`004b5b2f`. Version 1.5.2 tests it around inline control-word
sequences. Version 1.5.3 still tests it at `004bc689` and
`004bc7de`, but calls the factored helpers at `004bc692`
and `004bc7e7` respectively.

In 1.5.3 the renderer-name suffix parser stores the adapter
index to `0055fdbc` at `004b5822`. The startup display
call reads it at `0051768b`. Both operand addresses change
to `007a3a70` in 1.6.0, at the same instruction sites,
while the race-frame tests disappear. The change to the
x87 path and the reuse of its old flag address therefore
occur at the same packaged boundary. Address-based data types
and names should follow the selected executable version.
See the [later adapter input trace](original-modern-renderer-lifecycle.md#the-adapter-index-input-is-retained-across-the-reorder).

In both 1.5.2 and 1.5.3, the dispatcher at `004b5a4a`
uses BSF on the renderer mask at `007a3a58`. For a nonzero
mask, jump-table entries 3 and 4 at `004b59e0` and `004b59e4`
both lead to `004b5b1b`, the branch that sets the x87 bypass
flag. Thus the branch is selected when the **lowest set bit**
is bit 3 or bit 4. A mask with a lower bit set reaches a
different entry even if bit 3 or 4 is also set. This describes
the dispatcher and its direct store. A zero mask, earlier driver
initialization failure, and indirect state changes are outside
the verified branch contract.

The ordinary INI path maps the bypass to a named renderer type.
In both releases, the bytes at `004b58ce..004b58f5` match.
After reading `[THRASH] Type` and lowercasing it, the loader
maps first bytes `d`, `v`, and `s` to masks `40h`, `10h`,
and `02h`, with a default of `01h`. It writes the mask at
`004b58f0`. Thus the normal INI route can reach the bypass
through bit 4 (`v`). None of those four outputs sets bit 3.
The retained 1.5.3 package supplies `Type=voodoo` in
`drivers/nglide/thrash.ini` and `Type=d3d` in
`drivers/dx7/thrash.ini`. This ties those two authored choices
to different frame-boundary policies when loading and renderer
initialization succeed. Other producers of bit 3 and runtime
control words remain unverified.

### Shipped renderer profiles and the race-frame bypass

The retained packages from 1.4.0 through 1.5.3 declare the following types in `drivers/*/thrash.ini`. The five archive listings contain 39 such files in total.

| Shipped profiles | Declared type | Local setup result if initialization succeeds |
|---|---|---|
| dgVoodoo, Glide3x, nGlide | `voodoo` | Sets the race-frame bypass flag to 1. |
| DX5, DX6, DX8 and DX7 (DX7 appears from 1.5.0) | `d3d` | Leaves the flag at the setup clear of 0. |
| SoftTri | `software` | Leaves the flag at the setup clear of 0. |

To reproduce the profile inventory, list each archive with `7z l -slt` and extract each listed `thrash.ini` with `7z e -so`. To verify the intermediate 1.5.0 and 1.5.1 dispatch, read seven little-endian DWORD targets at `004b59a0` and `004b59c4`, respectively. In both tables slots 3 and 4 share the arm that sets the flag, while slots 1 and 6 take separate arms. This maps the authored defaults to the executable's setup paths. It leaves the profile actually loaded, later flag changes and the precision inside the frame unobserved.

The shipped renderer choice stays `ThrashDriver=nglide` in all seven root `nfs3.ini` files from 1.4.0 through 1.6.1. This makes the 1.5.3→1.6.0 change relevant even to an untouched shipped configuration. With successful nGlide setup in 1.5.3 and the flag left at 1, the frame bypasses the entry helper at `004bc692` and the exit helper at `004bc7e7`. In 1.6.0, the same configured renderer choice reaches a frame routine with unconditional `FINIT/FWAIT` at `004bc687` and a direct exit epilogue. The frame no longer tests a renderer flag. The shipped choice is separate from the EXE's missing-key fallback, documented in the [renderer loader comparison](original-modern-renderer-loading.md). Reproduce by extracting the root `nfs3.ini` from each archive and disassembling the two frame windows above. This establishes the instruction path under the stated setup conditions. Runtime precision beyond the boundary remains open.

### Other x87 environment instructions survive the 1.6.0 cutover

A linear disassembly census of the retained 1.5.3, 1.6.0 and 1.6.1 EXEs covers `FINIT/FNINIT`, `FLDCW`, `FSTCW/FNSTCW`, `FRSTOR`, `FSAVE/FNSAVE`, `FLDENV` and `FSTENV/FNSTENV`. Of the 47 decoded sites in 1.5.3, five disappear in 1.6.0, all inside the two former precision helpers. The other 42 match at the same addresses with the same instruction bytes. Two new `FINIT` sites bring the total to 44. Between 1.6.0 and 1.6.1 the census changes only at the application-loop reset, which moves from `004a3b4a` to `004a3ea0`.

Reproduce with `objdump -d -Mintel` on each packaged EXE and compare address, opcode and instruction bytes for the listed mnemonics. This distinguishes removal of the old game-level precision helpers from the survival of local control-word loads and x87 state restores elsewhere. A surviving instruction does not establish reachability, the runtime operand, or whether the instruction changes precision as opposed to rounding or other state.

One surviving control-word helper, `004f7c90..004f7cdc`, can replace arbitrary masked bits. When byte `005644c0` is nonzero, it reads the current word. With nonzero EDX it loads `(old & ~EDX) | (EAX & EDX)` and returns the resulting word. A zero EDX only reads the word. With the byte gate clear it returns zero without touching x87. The only decoded direct caller in 1.6.0 and 1.6.1, at `005262d5`, supplies EAX=0 and EDX=`0x009f`. The original through 1.5.3 also have five decoded calls in `004a3d15..004a3d4a`, passing EAX=0 with respective masks `4, 2, 1, 8, 0x10`. All six masks leave precision-control bits 8–9 and rounding-control bits 10–11 intact. The helper and the caller setup at `005262c9..005262da` match byte for byte across all 13 retained EXEs. Reproduce by comparing both half-open PE VA ranges and filtering decoded direct calls to `0x4f7c90`. This accounts for one retained `FLDCW` at `004f7cc4`. Indirect callers and the runtime byte gate remain outside the census.

### The angle fallback uses FPATAN before any local control-word change

Both pinned executables have the same complete 512-byte body at
`0051f320..0051f520`, with SHA-256
`bed104cc803cbc0cc31697509db6f3d020cd476757d7110fa3093bd7da8b9d5f`.
After spilling its operands as TBYTEs, the entry branches to
`0051f510` if either operand's explicit significand integer bit
is clear or its masked exponent is zero or `7fffh`. The six
tests all precede the saved control-word sequence at `0051f386`.

The fallback reloads both TBYTE operands, executes FPATAN at
`0051f517`, unwinds and returns. It makes no local control-word
change. This distinguishes the fallback from the polynomial
path and its eight restore routes. On the documented physics path,
the wrapper has already initialized the FPU with FNSAVE before
calling this routine. Other callers can supply a different incoming
environment. The exact result and exception flags for special
operands remain untested.

### The physics wrapper merges only the angle call's low status byte

The complete 52-byte wrapper `004ff624..004ff658` is identical
in both executables (SHA-256
`582c24d8849b7d0ff5083f5ec3bbd46a82dbbc3d6abd4fa4c0f559ec48db755b`).
It snapshots the angle call's status with FNSTSW at `004ff63c`,
before spilling the result at `004ff63e`. The merge at
`004ff642..004ff650` ORs bits 0–7 of that snapshot into the
saved status word at `[ESP+4]`, then reloads the saved image.

This carries the six exception flags, stack-fault flag and
exception-summary bit into the restored image. The inner call's
condition codes and TOP are outside the low byte. Those bits come
from the image captured after the wrapper's initial operand pop.
The final result spill occurs after the inner status snapshot, so
flags raised by that spill are outside the merge. This records
the normal instruction sequence and leaves pending exceptions
and exceptional unwinds untested.

### The selected physics caller stores the scaled angle as binary32

The original and Modern executables match across the caller span
`004ace32..004ace43`, scaler `004ea9c0..004ea9d8` and dispatcher
`004e06d9..004e06ee`. The scaler loads two binary32 arguments
and calls the dispatcher. That routine exchanges the operands
and checks bit 0 of `00567858`. A clear bit executes FPATAN
directly. A set bit enters the previously mapped FNSAVE wrapper.
The flag's runtime value is not established by this branch trace.

On either return, `004ea9ce` multiplies the angle by the same
binary64 value at `0054b6c0` in both executables (approximately
0.159154958). That multiply is outside the wrapper's isolated
x87 environment. Then `004ace40` stores the result as binary32
at `[EBP-0ch]`, before the following vehicle-state branch.
A comparison must therefore account for the environment of
the outer multiply and store, even when the isolated angle
calculation matches. The inspected caller makes no integer
conversion at this boundary. Stored values and trajectory
effects remain untested.

### The angle dispatch bit comes from a retained startup arithmetic check

In both executables the file-backed byte at `00567858` is zero.
The matching routine at `0051f2a0..0051f31e` is referenced by
a relocated function pointer at `0056b810` in both images.
It loads fixed operands and skips the check when the unsigned
byte at `005644c1` is below 3. Otherwise it runs the arithmetic
sequence at `0051f2ce..0051f30e`. The signed-greater branch outcome
after `0052699c` sets bit 0 through OR at `0051f310`. The other
returns leave the byte unchanged.

This is the direct producer for the bit tested by the angle
dispatcher at `004e06db`. It also feeds other math dispatchers.
The original and Modern retain the same producer instructions,
initial value and relocation. The pointer alone does not establish
initialization order, the arithmetic check's result on a given
CPU or Wine configuration, or the branch taken in an observed race.

With the dispatch bit initially clear, the startup check uses
the direct FDIV at `00526476`. The fixed binary64 inputs are
4,195,835 and 3,145,727. It computes the quotient, multiplies it
by the second input, and subtracts the product from the first.
The helpers store each arithmetic result as binary64 before
passing it on in registers. For these ordinary finite operands,
the comparator at `0052699c` causes the flag to be set when
the residual exceeds the encoded binary64 threshold of
approximately `1e-8`. This is a one-sided check.

The inspected divide, multiply, subtract and compare paths
match in the two executables. The test detects a discrepancy
in divide-and-multiply arithmetic rather than reading a CPU
model identifier at the flag write. Its result also depends
on the x87 environment in effect when the initializer runs.
No hardware or Wine result was measured.

The startup dispatch is also retained. In both executables,
`004ff370` calls `004ff41c` with priority limit `21h`.
The runner scans ten six-byte records at `0056b7de..0056b81a`,
ignores records marked 2, selects the lowest eligible priority,
calls its pointer through `004ff410`, marks it 2 and repeats.
The file-backed table and the runner bytes match.

The FPU initializer `004ff5dc` has priority 2. Its admitted
path executes FNINIT and can publish the FPU classification
byte at `005644c1`. The arithmetic check `0051f2a0` has
priority 3 and reads that byte. From the file-backed initial
record state, the runner therefore dispatches the FPU initializer
before the arithmetic check. The initializer has its own skip
conditions, so that ordering alone does not establish the
control word or classification on every startup.

The classifier called by that initializer is also retained.
`004ff59c` loads the same file-backed word `127fh` from
`0056acf8` in both images and calls `0051f272`. The latter
executes FINIT, computes 1 divide by zero with the initialized
exception masks, then compares the result with its negation.
It returns classification 2 if the comparison sets ZF through
FNSTSW/SAHF, or 3 if ZF is clear. Before returning it executes
FINIT again and loads the word passed in AX at entry. That load
uses the supplied word and does not recover whatever control
word was active before the classifier call.

The initializer at `004ff5dc` can publish this classification to two cells. It saves the classifier result into DH and DL at `004ff605..004ff609`. If byte `00567834` is zero, it writes DH to the [exception-mask helper gate](#removed-optional-startup-exception-unmasking) `005644c0` at `004ff612`, then DL to the arithmetic check's input `005644c1` at `004ff618`. If the probe's saved control-word high byte fails the comparison against 3, both values stay zero on this publication path. A nonzero initial `005644c0` bypasses the probe and these writes. The classifier wrapper and initializer at `004ff59c..004ff620` match in all 13 archived EXEs. This links the surviving exception-mask caller to the retained runtime initializer without assuming the gate's live value.

The suppression byte `00567834` and the two classification bytes `005644c0..005644c2` have file-backed initial values of zero in every retained EXE. The classifier's input word at `0056acf8` is likewise file-backed and stays `0x127f` in all 13. Read PE RVAs `0x167834`, `0x1644c0` and `0x16acf8` after checking that each range lies within its section's raw extent. Across those executables, the only decoded direct reference to the suppression byte is its comparison at `004ff609`. This establishes that the shipped initial byte does not suppress publication. Computed writes and the live result at initializer entry remain open.

The arithmetic check at priority 3
admits classifications of at least 3. The compared bytes cover
the classifier, its immediate caller and the initializer.
Actual publication still depends on the initializer's gates.
The classification is an arithmetic observation encoded by the
program, with no live result measured in this comparison.

For these fixed inputs, ordinary correctly rounded arithmetic
under the classifier's `127fh` control word (24-bit significand,
round to nearest) produces a zero residual. This follows by
rounding each operation at the selected precision and then
rounding each spill to binary64. At 24 bits the quotient is
exactly `11188897 / 8388608` after rounding, and multiplying
back rounds to 4,195,835. Exact rational calculation with
53-bit and 64-bit operation precision, retaining the binary64
spills, also gives a zero residual.

Directed rounding can change the outcome. With 24-bit precision
and rounding toward negative infinity, the product rounds to
4,195,834.5 and the residual is 0.5, above the threshold even
with a correctly rounded divide. With rounding toward positive
infinity, the residual is −0.5 and the one-sided check stays
clear. These are derived cases for the direct divide path with
the bit initially clear. They neither reproduce faulty hardware
nor measure the effective startup control word.

The four direct reads of bit 0 of `00567858` found in each
executable take the same alternatives in the matched spans:

| Test | Bit clear | Bit set |
|---|---|---|
| `004e06c6` | One-argument angle path loads 1 and executes FPATAN | Calls the saved-state angle wrapper with the same prepared operands |
| `004e06db` | Two-operand angle path exchanges the operands and executes FPATAN | Calls the same saved-state wrapper |
| `005233fa` | Executes FDIVRP after loading 1 | Calls the previously mapped divide dispatch with selector `0fh` |
| `00526466` | Divides by the binary64 stack operand directly | Calls `0052700c`, which checks exponent bits and x87 TOP before dispatching |

The last read is inside the helper used by the startup arithmetic
check itself. The residual calculation documented above assumes
the initially clear bit, so it uses direct FDIV. These checks
establish the matching direct consumers and branch targets.
The complete divide workaround and any indirect users remain
outside this trace.

### The drivetrain conversion writes an integer RPM limit after restoring CW

The original and Modern caller instructions at
`004ab0e6..004ab13c` match. Two upstream arms materialize
binary32 at `[EBP-48h]`. One multiplies the integer at
profile offset `1c4h` by the vehicle float at `5f0h`.
The other converts the integer at profile offset `1c0h`.
The caller reloads that binary32 value and enters the differing
FRNDINT helper at `004ab10c`.

After the helper restores its incoming control word, the caller
performs FISTP to a signed DWORD local at `004ab111`.
For an in-range finite integer returned by FRNDINT this second
conversion preserves the value. The caller then takes the signed
minimum with profile offset `1c4h` and keeps it in `[EBP-28h]`
for later drivetrain branches. Because the multiply and binary32
spill precede FRNDINT, matching finite truncation behavior alone
does not establish an identical limit. The conversion also has
no local invalid-result check before the signed cap. The
[drivetrain trace](police-torque-runtime.md#full-drivetrain-entry-versus-actual-torque-interpolation)
covers the later branch conditions. No live RPM or exceptions were
measured here.

The free-rev route supplies a concrete consumer of that limit.
In the matching span `004ab13c..004ab203`, a nonzero vehicle
WORD at `164h` adds profile DWORD `1ch` to the limit before
comparison. When current RPM at vehicle offset `590h` is below
that limit and shift state `510h` is zero, the routine adds
250 to RPM, takes the signed minimum with the adjusted limit,
then takes the signed maximum with the profile value at `1c0h`.
It writes the result back to vehicle offset `590h` at
`004ab1f8`. The additions are 32-bit wrapping operations.

Thus a changed converted limit can affect whether this branch
runs or the value it writes when its upper cap applies. The
lower cap and state gates can also make a difference in the
limit immaterial to this write. This is a static dependency
shared by both executables. No divergent RPM or trajectory
was observed.

After the free-rev RPM write, the matching block at
`004ab3e0..004ab3ff` clears vehicle DWORDs `598h` and `594h`
and jumps to the shared response tail. That tail at
`004abd2b..004abd9c` selects the returned response using
vehicle state `164h`, the comparison against zero of float
`4f4h`, and the response locals. It does not reload the RPM
field `590h` on this path. The two file-backed response
coefficients at `0053dd44..0053dd4c` also match.

The caller at `004adc0a` stores the returned x87 value as
binary32 and splits it into a fraction scaled by profile float
`1d0h` and the remaining difference. This sequence matches in
both files. The trace therefore establishes an RPM state write
and a separate response return. It supplies no direct edge
from the newly written RPM to that return within this tail.
Later RPM consumers and any effect across simulation ticks
remain open.

A later call can consume the RPM field when the vehicle leaves the
free-rev route. At `004aaf52`, the routine reads vehicle offset
`590h` and compares it with profile offset `1c4h`. On the
torque-interpolation path, the above-redline case passes the
profile redline in EDX at `004ab493`. The other case reloads
current RPM at `004ab4bc` and passes it to the same interpolator
at `004ab4c5`. Both branches multiply its x87 result by the
per-gear factor and spill it to binary32 at `[EBP-1ch]`.
The entire `004aaed1..004abd9c` body matches between executables.

This identifies two possible later consumers of an RPM difference:
the branch that chooses the interpolation input, and the input
itself if the current-RPM branch runs. The intervening gear helper
and other RPM writers can change the value first. No observation
shows a difference surviving across ticks or changing a torque
sample. See the [drivetrain evidence](police-torque-runtime.md#full-drivetrain-entry-versus-actual-torque-interpolation).

### The torque interpolator keeps the same scaling and spill points

The complete `004a8a99..004a8bb9` body and the binary32
constant at `0053dc9c` match. The routine takes signed RPM in
EDX, scales it by exactly 1/256, and spills the coordinate to
binary32. For ordinary finite values the following comparisons
bound the coordinate to 0 through 40. It passes the coordinate
as binary64 to `004f1c30` and spills that result to binary32.
A zero absolute difference selects a single table sample.
Otherwise it uses FISTP on the returned value for index i,
and reads samples i and i+1 at profile offset `114h`, using
the profile pointer at vehicle offset `528h`.

In the two-sample branch, the routine forms the slope as the
second sample minus the first and spills it to binary32. It
then spills the intercept (first sample minus i times slope)
before evaluating the slope times the original coordinate
plus that intercept. It spills the final response to binary32
before reloading it for return in ST0. These intermediate
stores are part of the comparison contract. A fused linear
interpolation formula can round differently. The checked EXE
bytes establish the same implementation, with matching input
tables, live control words and output equivalence still to
be established for a particular vehicle and tick.

The index helper `004f1c30` calls `0050ea4e`, which duplicates
the input and truncates one copy through the changed FRNDINT
helper. It stores the integral part as binary64 and returns the
fractional remainder in ST0. If that remainder compares strictly
below zero, `004f1c30` adds the binary64 constant −1.0 to the
integral part. It then returns the integral part in ST0. Both
wrapper bodies and the −1.0 constant match across the executables.

For the ordinary finite, nonnegative torque coordinates, this
selects the floor. For example, 5377 RPM gives 21 + 1/256, so it
uses samples 21 and 22. At exactly 5376 RPM the coordinate is
21 and the caller reads only sample 21. The later integer
conversion receives an exactly representable small integer in
these cases. The FRNDINT helper's changed exception handling
still matters outside ordinary inputs. No target instructions
were executed for these examples.

The interpolator's upper coordinate is 40, corresponding to
10,240 RPM. At that endpoint or after a clamp to it, the zero
fraction branch reads only index 40. For ordinary integer RPM
below that endpoint, a fractional coordinate uses at most
indices 39 and 40. Inputs at or below zero select index 0.
These bounds describe the inspected interpolator at `004a8a99`.

Both executables populate all 41 slots at profile offset
`114h` when either checked producer runs. The matching text
parser loop at `004b167b..004b16ac` calls `004b07d0` for each
index and stores a binary32 value. The matching default loop
at `004b0d73..004b0d99` copies 41 samples from `0055f988`.
That 164-byte default table is identical (SHA-256
`ffd70a5fd9e69f0b99fc27f58ee59bbd44541d8428d5869174c8d65b3fb70b32`).
Matching loops and defaults leave the loaded text and later
profile modifications as separate inputs. The
[police torque observations](police-torque-runtime.md) cover
one installed profile and its reachability.

The numeric reader used by the 41-entry torque loop is retained
too. The parser prefix through that loop
(`004b1380..004b16ac`), indexed reader
(`004b07d0..004b0871`), and decimal conversion span
(`004f8122..004f8390`) match byte for byte in the two executables.
The indexed reader calls `004f82b6`; when token conversion at
`004f8122` returns zero, that wrapper initializes its binary64
result to +0 and loads it into ST0 at `004f8386`. The parser then
stores binary32 into the torque table.

This qualifies the [installed police profile observation](police-torque-runtime.md).
The same empty-token conversion path exists in the original
executable. Whether the original loads the same profile text and
ultimately uses the same table remains a separate asset and runtime
question.

## Race-frame call moves within its caller

At `004c546e`, both baselines skip to `004c548e` when `007d3674` is nonzero. With that field zero, original tests EDI. If EDI is nonzero, it calls `004c4490`, clears EDI and skips the race-frame call. Otherwise it loads EAX from `007d36a0` and calls `004bc680` at `004c5489`. Final Modern removes the EDI split at this site, performs the same load and calls `004bc680` at `004c547c` before calling `004c4480`. Both routes rejoin at `004c548e`.

The relocated call and old-site padding first appear in retained 1.4.0. The original has another decoded direct call to `004bc680` at `004c4541`, which does not appear in final Modern's direct-call census. These are static edges. The frequency of the enclosing branches remains unverified.

The second original call is the [synchronous replay screenshot redraw](original-modern-screenshots.md#original-replay-specific-redraw-during-screenshot-capture). After the unused-filename test returns zero, the screenshot routine passes that zero in EAX to the renderer and temporarily clears playback selector `006fd3a0` when its value was 2. The renderer saves the incoming EAX in ESI and controls its x87 reset through a separate flag, `007a3a70`. With that flag zero at entry, this redraw reaches FINIT and the saved control-word load. With the flag zero at exit, it reaches the reset and single-precision selection before the screenshot routine flushes and flips the display. Neither the zero argument nor clearing the playback selector directly selects the x87 mode.

This screenshot-specific renderer call disappears in 1.4.0, before 1.6.0 changes the renderer's own x87 entry sequence. Those two changes must be distinguished when comparing replay capture. The decoded direct calls establish where the extra reset could occur. They leave the live flag values and subsequent replay arithmetic unresolved.

### Startup selects single precision before returning in the original and 1.5.3

The original startup wrapper calls `004b6020` at `004a3393`. On its normal exit path, the initializer calls `004bf110` at `004b6214`, then runs FINIT at `004b6219`. It saves the reset word `037f` in `0079f3f4` and loads the masked word `007f` from `0079f3ec`. Thus the initializer itself leaves x87 in single precision with round-to-nearest before returning to the wrapper and its next call, `004bc980`. The saved extended word is available to later consumers such as the shutdown entry at `004b6250`.

Retained 1.5.3 calls the equivalent reset/save/mask helper `004955d4` at `004b5cef`, immediately after `004bf110`. In 1.6.0 and official 1.6.1, the corresponding tails after `004bf110` instead call `004eb3c0`, `00434870` and `004bbd80`, with no local load of the old single-precision word. The call sites are `004b5ce0..004b5cef` in 1.6.0 and `004b5d6e..004b5d7d` in 1.6.1, using exclusive ends. This dates the removal of the explicit startup precision selection between the inspected 1.5.3 and 1.6.0 releases. The final live state through the new callees and into a particular simulation tick remains unverified.

The first post-selection wrapper, `004bc980..004bc98f`, contains no x87 instruction. It calls `00434b00`, which invokes `004eb3c0` and `00434870`, then calls arena initializer `004bbd80`. The three immediate bodies contain no x87 instruction either. In particular, `00434870..00434946` installs callback pointers using integer instructions and returns without invoking them. The other two bodies delegate to the integer helper at `00503760` and the original [render arena allocation path](original-modern-heap-initialization.md#separate-render-scratch-arena-grows-to8-mib) respectively. This identifies where the precision word is inherited and where further allocator review is needed before claiming preservation through the entire wrapper.

The original arena allocator at `004e1620..004e1887` and the decoded helper region at `004e1000..004e1620` contain no x87 instructions. The allocator's immediate indirect calls resolve through the PE import table to `EnterCriticalSection` (`005344b8`) and `LeaveCriticalSection` (`00534588`). Its diagnostic branches can call `00401010` at `004e17c7` and `004e1875`. The lack of a local precision change therefore extends through the allocator body and its local metadata helpers. The imported synchronization bodies and deeper diagnostic paths remain outside this static check.

A byte comparison of retained 1.5.3, 1.6.0 and official 1.6.1 found the same bodies at `004eb3c0..004eb419`, `00503760..0050379b`, `00434870..00434946` and `004bbd80..004bbda4` (exclusive ends). The first calls the integer division body at `00503760`. The callback setup still installs pointers without invoking them. The 8 MiB arena call uses the process-heap adapter, whose final entry `004f1efc` reaches imported `HeapAlloc`. The checked game instructions in these bodies contain no x87 operations. At the 1.6.0 boundary the explicit reset and single-precision load disappear while these downstream setup bodies are retained. The imported allocator implementation and precision entering the relocated tail remain outside this check.

### The Modern application loop resets x87 before dispatching a race session

The original dispatcher starts at `004a3e34` without an unconditional x87 reset. Official 1.6.1 starts at `004a3ea0` with FINIT/FWAIT, before its exit-state test and the call to `00451940`. Both dispatchers subtract 6 from the application state and index a seven-entry table for in-range values. The first two entries (states 6 and 7) lead to the same race-session call at `004a3ef4` in both executables. They both pass EAX from `[EBP-0xc]` and EDX equal to 1 for state 7 or 0 for state 6. The original computes EDX with branches beginning at `004a3ee2`, and Modern uses SETE at `004a3eee`.

Consequently, the Modern loop explicitly establishes the reset control word `037f` before the dispatch sequence, independent of the precision left by subsystem startup. The race-session call still follows `00451940`, which delegates to `004cc970` in Modern, so the reset at the loop head alone does not prove the control word at race-session entry or through its callees. The original can inherit the single-precision selection from startup or a frontend return, subject to intervening calls. See the [paired race-session comparison](original-modern-music-selection.md) for changes within `004a3690`.

The pre-dispatch service wrapper at `00451940..00451953` and its queue consumer at `004cc970..004cc9fd` are byte-identical in the original and official 1.6.1. Both bodies use integer instructions. The consumer takes and releases the queue lock through the `EnterCriticalSection` and `LeaveCriticalSection` imports and can call the key translator at `004f0010` for a pending event. Its translation paths use integer table lookups and flag updates, with a separate call to the termination path at `004f006e`. This narrows the returning pre-dispatch path to integer game code and imported synchronization. It does not establish the behavior of the imported API implementations or of the race session after entry.

### Race-session setup reaches an indirect callback before the race loop

The full paired race-session bodies at `004a3690..004a38bc` have no local x87 precision instruction. The successful continuation at `004a37d7..004a37e8` is byte-identical. It clears EAX, services periodic callbacks via `004e7630`, synchronizes the input rings via `004c63f0`, then enters the race loop at `004c4e40`. The scheduler body `004e7630..004e7712` and input-ring range `004c63f0..004c6530` also match.

The scheduler uses integer instructions locally, but can call a registered function through EBX at `004e76a0`. It forwards the saved EAX context and the elapsed counter difference in EDX. This is a concrete boundary for tracing the inherited x87 word. Matching scheduler bytes establish the same dispatch logic, while the callback target and its effects depend on registration and timing. The input-ring helper has its own callees, so its byte match also leaves transitive behavior open.

The complete scheduler through the optional timing branches and the registration range `004e7520..004e75e0` match in both executables. A decoded direct-call census of the registration entry gives the same seven sites. Six pass literal callback addresses. The seventh loads its callback from the local at `[EBP-0x18]`.

| Registration call | Callback input in EAX |
|---|---|
| `0049e487` | From `[EBP-0x18]` |
| `004cd60d` | `004cc870` |
| `004e7001` | `004e6d68` |
| `004e89e6` | `004e85a8` |
| `004f0e89` | `004f0d20` |
| `004f4163` | `004f3ebc` |
| `00524793` | `005244e0` |

The last callback is the byte-identical renderer idle adapter. It calls the runtime slot at `009ef93c` bound as `_THRASH_idle@0` in the renderer interface. Identical registration logic cannot establish identical x87 behavior for this route because the loaded renderer implements the callback. The table records candidate registrations. It does not establish which slots are active or due before a particular race loop.

### Inspected renderer idle exports return without changing x87 state

PE export lookup for `_THRASH_idle@0` gives the following module-relative addresses. Every listed entry begins with opcode `c3` (plain RET), so calling that export directly does not execute an x87 instruction or delegate to another routine.

| Renderer DLLs inspected | Export RVA |
|---|---|
| Installed original `D3DA.DLL` and official Modern `dx5a.dll` | `1138h` |
| Installed original and official Modern `softtria.dll` | `3480h` |
| Installed original `VOODOOA.DLL` | `2620h` |
| Installed original `VOODOO2A.DLL` | `2610h` |
| Official Modern `dx6a.dll`, `dx7a.dll`, `dx8a.dll` | `11d0h`, `1370h`, `3060h` respectively |
| Official Modern `voodoo2a.dll` in the dgVoodoo, Glide3x and nGlide directories, three byte-identical copies | `28d0h` |

This resolves the idle adapter's precision effect for those provider files if the runtime slot points to the exported entry. The DLLs were read from the local original install and the official 1.6.1 archive. Alternate providers, runtime slot reassignment and the other periodic callbacks remain outside this check.

### Other fixed scheduler entries retain their local dispatch

The following original and official 1.6.1 instruction ranges match and contain no x87 instructions within the compared bytes. Some deliberately stop at a branch boundary.

| Compared span (exclusive end) | Next dependency |
|---|---|
| `004cc870..004cc88b` | Deselect raster window via `004ead90`, unregister the callback, then enter termination |
| `004e6d68..004e6d78` | Call `004e8320` |
| `004e85a8..004e85b4` | Integer flag helper `004f9070..004f908b` |
| `004f0d20..004f0d98` | Queue helpers and indirect call through record offset `+24h` at `004f0d77` |
| `004f3ebc..004f3eee` | Integer flag helper `004f9070` and branches to `004f3ab5` or `004f3eee` |

The `004e85a8` route has no x87 operation through its only local callee. For the other entries the matching local code identifies where to trace next. In particular, the queue-record callback is a separate indirect edge from the scheduler's own callback table. A match at the scheduler entry does not bind that second target.

The full Pathfinder audio callback `004e6d68..004e6d92` and its three direct callees match between the original and final Modern. All four local bodies use integer instructions. The short return reads the stream end-chunk count through `004e8320..004e8326` and returns zero when it is below the signed threshold at `005645c8`. That route ends after the getter, with no x87 access. The other route queries the stream via `004e7ce0..004e7d1b` and can advance its state through `004e6be0..004e6d66`. Those bodies reach synchronization and stream-queue helpers, respectively. Their byte matches establish retained local decisions. The longer route's transitive x87 effects and whether the callback is active at race entry remain unresolved.

The matched `004cc870` callback is a window-quit path. After the raster deselection call at `004cc873` returns, it unconditionally unregisters itself at `004cc87d` and calls the [process termination thunk](original-modern-startup-requirements.md#corruption-diagnostic-callers-supply-zero-or-a-language-value) at `004cc882`. Both executable thunks at `004f2a7d..004f2a84` match. The trailing RET is outside a normal continuing race path. The raster deselection can still invoke a runtime handler before exit, so this classification establishes the control-flow boundary without assigning an x87 contract to that handler.

The registration at `0049e487` takes its callback from incoming ECX, saved at `0049e3de` and reloaded from `[EBP-0x18]`. Both executables have one decoded direct caller of the enclosing `0049e3d0` routine, at `0043f247`. It loads ECX with `0043f1f0` at `0043f22e` and calls the integer helper `0049c0e0`, which saves and restores ECX. Thus the observed direct route registers `0043f1f0` if it reaches `0049e487`, with repeat interval 4 and initial delay 0. The caller setup, registration path, and callback body match in both binaries. The callback itself has no local x87 instructions but delegates to six routines, so this identifies the target without establishing its transitive x87 effects. Indirect callers of the registration wrapper and whether the slot is live at race entry remain unverified.

The same wrapper unregisters `0043f1f0` before returning on both ordinary outcomes of its service-discovery call at `0049e49c`. A zero result reaches unregister at `0049e4b2`, followed by the common return. A nonzero result reaches unregister at `0049e4c5` before processing the discovered entries. Both sites pass the same saved callback pointer used for registration. These instructions match across the two executables. Thus this direct registration is scoped to the discovery call on ordinary completion, narrowing the pre-race callback audit. Other registrations, concurrent scheduler activity during discovery, and nonlocal exits remain outside the finding.

The buffered sound callback at `004f3ebc` also matches through its complete local scan and processing code (`004f3ebc..004f3fce`, exclusive end), including its separate zero-return target `004f3ab5..004f3ab8`. When the flag helper `004f9070` returns nonzero, the callback immediately returns zero. When the helper returns zero and all 16 scanned records are absent or inactive (byte `+16h` is zero), the callback also returns zero without calling any other routine. Those two paths leave x87 untouched in both builds. Active records can reach stream reads and updates, synchronization, and diagnostics. Their callees and the runtime record state remain separate from this local byte match.

For the async resource callback at `004f0d20`, the first call passes the queue at `[009f0be0]+54h` to `0050e1d0`. That getter's complete body (`0050e1d0..0050e217`, exclusive end) matches in both executables. When the queue's synchronization pointer at `+18h` is nonzero, the getter returns its count directly. A zero count makes the callback return zero without dequeuing work or invoking a record callback. On this route the game executes only integer instructions, with no imported call. A null synchronization pointer instead reaches the diagnostic handler, and a nonempty queue can reach the indirect call at `004f0d77`. The x87 effects of those paths and the queue contents at race entry remain unverified.

### Playback can take a call-free input-ring reset path

At the matched call `004a37de`, the input-ring helper reads the signed playback selector `006fd3a0`. When it exceeds 1, the helper clears `00560104` at `004c6403` and jumps directly to its epilogue at `004c64d3`. This branch performs no nested calls and leaves the x87 state unchanged in both executables. When the selector is 1 or less, the matched alternative calls `004a6a10` twice, along with `004c7b50` and `004c5540`, while preparing the rings. The marker helper `004a6a10` can return immediately if `007a22e0` is zero or `007a22dc` is nonzero. Its other paths and the lock and reset helpers require separate review. The call-free finding concerns this synchronization step after the scheduler returns.

The live-input reset's two marker calls return without further calls when `007a22e0` is zero or `007a22dc` is nonzero at each invocation. The guard and epilogue match. The reset helpers `004c7b50..004c7baf` and `004c5540..004c5560` also match. The former wraps four zero fills in imported critical-section calls, and the latter clears a 16-byte record before writing `20h` to its last DWORD.

The shared fill code `004e070c..004e0815` matches, but its aligned path uses x87. These reset calls supply a zero pattern, which passes the checks at `004e0731..004e0738`. The aligned path loads binary64 +0 at `004e073c`, writes it with FST for full eight-byte chunks and pops it at `004e0766`. There is no local control-word write. With an available x87 stack slot and ordinary valid state, filling with zero is exact regardless of precision. This still uses the x87 stack and may affect status. It should not be modeled as preserving all machine state. The imported locks and active marker-wait path remain outside this conclusion.

The full active marker-wait helper `004a6a10..004a6c40` also matches byte for byte (span SHA-256 `30e29b33fbe469db9e6a1aa5e4fb343dc2e260e48709d86fb915b1d031be8adc`). Its own instructions do not change x87 state. The active paths can call the periodic scheduler at `004a6ac9` and `004a6b98`, in addition to the explicit scheduler call before the input reset. This matters when comparing when a precision change could occur. The playback shortcut skips both waits, while a live session can service pending callbacks during either wait. Which callbacks run and the x87 effects of the other delegated calls remain runtime-dependent.

### The race loop delegates precision-sensitive work

Neither decoded race-loop body at `004c4e40..004c5540` executes an x87 instruction locally. Both call the periodic scheduler near entry (original `004c4e5e`, final `004c4e5a`) and call raster deselection at `004c4e7f`. Both can call the scheduler again at `004c4e93` if the loop proceeds past its exit test. Final Modern also calls `00431c34` at `004c4e64`, where the original tested the race counter and could terminate. This Modern helper issues the [conditional renderer setup request](original-modern-renderer-loading.md#a-new-setup-request-selects4-independently). Its body has no local x87 instructions, while the cached setter may reach the loaded renderer. The absence of a local control-word write in the loop therefore leaves the scheduler, raster and renderer call paths relevant to the precision inherited by simulation code.

For Modern's added race-entry renderer request there are two local ways to skip the external call. A zero support flag at `007a3a54` returns from `00431c34` immediately. Otherwise selector `15h` reaches `00431a4c`, where the requested value 4 is compared with cached DWORD `00554e5c`. Equality branches directly to the integer return at `00431a93`. Only a different cached value causes a store of 4 followed by the indirect `_THRASH_setstate@8` call at `00431a5c`. Both skip paths leave x87 untouched. The provider path depends on the active driver, device state and cache. The [DX7 state dispatch](original-modern-renderer-loading.md#the-unchanged-dx7-dispatcher-gives-those-payloads-different-meanings) supplies a concrete external branch to include in a precision comparison when that driver is selected.

In the official 1.6.1 DX7 DLL (SHA-256 `2a3d4bc54471ed351d39d3f10e655ba15162939a850dff6c310ab22d56e4258c`), the admitted selector `15h`, payload 4 branch at `60004c44..60004ca9` uses integer instructions. It calls helper `60008a10` four times. That helper also uses integer instructions in its local body. If `6001822c` is nonzero and the signed DWORD at `60058874` is nonpositive when a call enters, the helper skips its two internal preparation calls and dispatches directly through device vtable slot `+50h` at `60008a3e`. Checks apply separately to each of the four calls. This locates the external implementation boundary for the short route. The device method, optional preparation paths and runtime branch selection remain unverified for x87 preservation.

The same DX7 request can reach arithmetic before the device state call.
With a positive pending count at `60058874`, `60008a27` calls the flush at
`60006f20`. The flush requires both `60058874` and `60058878` to be nonzero.
It then calls `6000d580` at `60006f5e`, passing the buffer from `60017108`
and the count from `60058874`. For each 32-byte record the helper loads
binary32 X and Y at offsets 0 and 4, subtracts binary32 0.5
(`6001544c`, file bytes `00 00 00 3f`), and stores each result as
binary32 in place. The helper uses the incoming x87 control word and has
no explicit control-word write. This is the same
[coordinate adjustment helper](original-modern-renderer-texel-alignment.md)
reached from a different caller. After it returns, the flush calls device
slot `+68h` and clears both pending cells.

If the setup flag at `6001822c` is clear, `60008810` can run before that
arithmetic. Its local code is integer-only, as is the optional helper
`60001830`. The indirect calls are the device slot `+14h` at `6000883c`,
the object slot `+80h` at `60001847`, and the optional callback from
`6007b874` at `60001870`. Thus the static path identifies where the
inherited precision first becomes relevant in the local flush, and where
an external implementation could already have changed it. The buffer
writes are renderer output preparation. Race-state or replay effects
would require separate evidence.

Reproduced from the pinned 1.6.1 DX7 DLL above with
`objdump -d -Mintel` over `60008810..60008860`, `60001830..6000187f`,
`60006f20..60006f89` and `6000d580..6000d5ac`, and
`objdump -s` over `6001544c..60015450`.

### Modern 1.0.0 retains the original precision switches at three boundaries

The [recovered 1.0.0 baseline](original-modern-dll-candidates.md#recovered-100-package-separates-code-changes-from-renames)
matches the author-hosted original and 1.1.0 byte for byte across the
following three EXE spans. Extract each root `nfs3.exe` and compare
the listed intervals by PE RVA after subtracting image base `00400000`.

| VA interval, exclusive end | Retained behavior |
|---|---|
| `004a3e34..004a3ef9` | Application dispatcher retains the frontend transitions back to single precision and the race-session call at `004a3ef4`. |
| `00495159..00495180` | Loading-artwork tail retains the reset, mask and single-precision load. |
| `004bc7f1..004bc818` | Race-render tail retains the single-precision restoration sequence. |

The three complete spans remain byte-identical to the hosted reference in
every retained release through 1.5.2. In 1.5.3 the four inline masks in
these spans are NOP-filled and the control changes route through the shared
helpers described above. In 1.6.0 those helpers are themselves NOP-filled.
This distinguishes the 1.5.3 refactor from the 1.6.0 policy change. Actual control words inside
race, replay and network processing remain dependent on the executed
path and intervening calls.

The two original inline masks outside those spans moved earlier. Their
five-byte encoding `25 ff f0 ff ff` at `004955df` survives through 1.3.1.
In 1.4.0 the reset/mask/load sequence is visible instead at
`00495589..004955af`, with the mask at `0049559f`. At `004b622f` the
original mask survives through 1.4.0 and becomes NOPs in 1.5.0.

In 1.5.0 the helper at `004955d4` already implements the reset, mask and
reload, with the mask at `004955ea` and FLDCW at `004955f4`.
Direct calls at `00495589` and `004b5c84` reach that helper. Thus the
loss of either original address is insufficient evidence of a loss of
single-precision selection. These witnesses date the selected code sites
and calls. They leave path frequency and runtime precision unmeasured.

A GNU `objdump -d -Mintel` sweep of the retained EXEs finds the following
decoded direct calls to `004955d4`. Addresses are hexadecimal VAs.

| Release | Call sites |
|---|---|
| 1.5.0 | `00495589`, `004b5c84` |
| 1.5.1 | `00495589`, `004b5ccf` |
| 1.5.2 | `00495589`, `004b5ce5` |
| 1.5.3 | `00495159`, `00495589`, `004a3e67`, `004a3ea8`, `004b5cef`, `004bc7e7` |
| 1.6.0 | None decoded |

The extra four 1.5.3 sites correspond to the loading-artwork return,
both frontend-return paths and the race-render return. Together with
the old mask bytes above, this traces how 1.5.3 centralized the
switch before 1.6.0 removed it. This sweep counts decoded instructions,
not runtime invocations or indirect calls.

The matching saved-control-word helper at `004955c8` also appears in
1.5.0. Its 12-byte body in 1.5.0–1.5.2 executes FINIT, loads
`0079f3f4`, waits, and returns. In 1.5.3 the body is ten bytes and has
no explicit wait around FLDCW. The same-address target in 1.4.0 starts
with a comparison against `007a27ac`, so its decoded caller does not
count as a call to this precision helper.

| Release | Decoded direct calls to saved-control-word helper |
|---|---|
| 1.5.0 | `00495272`, `004b5c95` |
| 1.5.1 | `00495272`, `004b5ce1` |
| 1.5.2 | `00495272`, `004b5cf5` |
| 1.5.3 | `00494fc1`, `00495272`, `00495614`, `004a3e5a`, `004a3e9b`, `004b5d01`, `004bc692` |
| 1.6.0 | None decoded. The helper bytes are NOPs. |

The helper loads the saved value, so its behavior depends on the
preceding writer to that cell. The call census does not measure the
control word on an executed path.

#### Saved control-word writers

A decoded direct-operand scan for `0079f3f4` in the listed archived EXEs
finds the following stores and loads. The stores publish EAX before the
mask clears its precision and rounding bits. The loads consume the
low word through FLDCW.

| Build | Direct stores | Direct FLDCW instructions |
|---|---|---:|
| 1.0.0 | `0049516a`, `004955da`, `004a3e7e`, `004a3ec4`, `004b622a`, `004bc802` | 7 |
| 1.5.0 | `0049516a`, `004955e5`, `004a3e7e`, `004a3ec4`, `004bc802` | 6 |
| 1.5.3 | `004955e3` | 1, at `004955cb` |
| 1.6.0 | None decoded | None decoded |

In 1.5.3 every decoded direct store to the cell has converged on the
single-precision helper. That helper resets x87 before saving, so its
write supplies the reset word `037f` to subsequent loads. The scan
does not establish which writer runs first or exclude indirect or
overlapping writes. Reproduce with `objdump -d -Mintel` on each
archive member and filter decoded operands for `79f3f4`.

The historical section headers also place both cells in zero-filled
storage. In the hosted original, 1.0.0, 1.5.3 and 1.6.0, the section
begins at RVA `16e000`, has a zero raw-data pointer, and contains both
cells within its declared span. The size fields used for that span are
respectively `4aa400`, `4ada00`, `4b1000` and `4b1000` bytes
(the VirtualSize fields are zero). Neither control word has a
file-backed initializer. In particular, on the inspected normal 1.5.3
startup path, the call at `004b5cef` publishes `037f` before the
restore call at `004b5d01` can read it. Initializing the saved cell to
`037f` directly in a reconstruction would bypass that ordering.

### The first reconstruction helper is unchanged across retained releases

The hosted original and all twelve retained Modern executables have the same 747 bytes at `00485c30` (SHA-256 `3543671c1408e9124a8dd6dfc3166f296390b768b8ea8ab881517b3c041b237f`). All thirteen also have the same six decoded direct call sites: `00485ff0`, `00486071`, `004861cf`, `00486247`, `0048627e` and `004862cd`. Reproduce by extracting each archived EXE, hashing 747 bytes from PE RVA `0x85c30` and filtering `objdump -d -Mintel` for direct calls to `0x485c30`.

This extends the original/local Modern comparison to the complete retained release set for this helper. It establishes continuity of the helper instructions and direct call addresses across the x87 policy transition. The control word, caller data and any indirect entry routes remain separate from this byte comparison. Existing reconstruction results apply to their tested inputs and control words.

A concrete arithmetic case distinguishes the two precision settings inside this unchanged helper. Set the binary32 line endpoints to `(-2^-23, -2^-23)` and `(1 - 2^-23, 1)`. The differences and division at `00485c5e..00485c83` give a stored slope of exactly `1 + 2^-23` under either setting. At `00485c90` the exact product of that slope and the second X coordinate is `1 - 2^-46`. With 24-bit significand precision and nearest rounding it rounds to 1, so subtracting it from the second Y coordinate produces zero. With the 64-bit significand it stays exact, yielding `2^-46`, which the binary32 intercept store at `00485c9a` can represent exactly. This is an instruction-derived difference in a local intermediate. The recorded differential harness runs at `037f`, and this case makes no claim about the returned intersection, the x87 control word at a live call, or replay divergence.

The same endpoints give a difference in the predicted output. Pass the first endpoint as the candidate, set the bounds in `{minY, minX, maxY, maxX}` order to `{-1, 0, 1, 1}`, use a nonzero return policy and start with the edge mask zero. The negative candidate X enters the left-edge branch at `00485ca9`. Since minX is zero, the Y written at `00485cb2` equals the stored intercept. Both Y values pass the bounds checks and reach the left-edge acceptance path at `00485d4d`. Both return the shared result pointer and set mask bit `0x04`, but the coordinate pair is `(0, 0)` at 24-bit precision and `(0, 2^-46)` at 64-bit precision.

Tightening maxY to zero also changes the predicted return. At 24-bit precision the stored Y equals maxY and takes the inclusive acceptance branch at `00485d0a`. At 64-bit precision the positive Y exceeds maxY, so the helper tries the upper boundary at `00485d0c`. The resulting X is negative because the numerator is `-2^-46` and the slope is positive. The lower-X comparison at `00485d1b` rejects it, and the nonzero policy makes the return null at `00485f11` without setting an edge bit. These are derived cases for nearest rounding and masked exceptions. Neither was executed, and neither establishes that a live call receives these inputs.

For these two synthetic cases, separately rounded binary64 operations predict the same coordinates and acceptance as x87 extended arithmetic. The product `1 - 2^-46` fits exactly in binary64 and its subtraction from 1 is exact. The final division on the rejecting route stays negative at binary64 precision. This is a bounded ARM64 porting example. To reproduce the older 24-bit result for this input, round the multiplication to binary32 before subtracting. Contracting those two operations into a fused multiply-add would retain the cancelled product bits and produce `2^-46` even with a binary32 destination. Preserve that rounding boundary when targeting original behavior. This calculation was checked in host arithmetic. It leaves ARM64 compiler output, other inputs, x87 exponent-range behavior and replay compatibility untested.

Binary64 does diverge from x87 extended precision on a different input to the same helper. Set `e = 2^-55`, take line endpoints `(1, 1)` and `(e, 0)`, and pass the second endpoint as the candidate. Use bounds `{1, 1, 2, 2}`, a nonzero return policy and an initially zero mask. The stored X difference rounds to 1 in binary32, so the stored slope is 1 and the stored intercept is `-e`. The candidate X is below minX, so the helper tries the left edge first.

The live Y at `00485cb8` is `1 - e` in x87 extended precision, although the preceding FST writes binary32 1 to scratch. The live comparison sees Y below minY and tries the lower edge. The resulting live X is `1 + e`, which passes the lower-X comparison, then the reloaded scratch X is 1 and passes the upper check. The helper sets mask bit `0x01`. With nearest-rounded binary64 arithmetic the live Y rounds to 1, so the lower-Y comparison passes and the helper sets the left-edge bit `0x04` instead. Both paths return stored coordinates `(1, 1)`. A port test that compares only the coordinates would miss this difference. This is derived from the instructions and checked rounding arithmetic. The game and ARM64 code were not executed.

A standalone host x87 check confirms the decisive comparison. Starting with an empty x87 stack, load each control word below, then execute `FLD m32(1)`, `FADD m32(-2^-55)`, `FST m32(scratch)`, `FCOMP m32(1)` and `FNSTSW AX`. Restore the prior control word after the sequence.

| Control word | Binary32 scratch | Status masked with `0x4500` | Live comparison |
|---|---|---|---|
| `007f` | `0x3f800000` | `0x4000` | Equal |
| `027f` | `0x3f800000` | `0x4000` | Equal |
| `037f` | `0x3f800000` | `0x0100` | Below |

This checks the arithmetic and status-producing instruction sequence on host hardware. The full NFS III helper and ARM64 code were not executed for this check.

The [native i386 differential harness](../reconstruction/tests/test_line_boundary.py) subsequently executed the full 747-byte helper and maintained C for these three cases at all three control words. The run supplied nine custom rows through `make_rows`, with return policy 1 and initial mask zero. It used the existing function and executable hash checks and a temporary output directory.

| Case | `007f` | `027f` | `037f` |
|---|---|---|---|
| Edge mask, coordinates `(1, 1)` | Accepted, `0x04` | Accepted, `0x04` | Accepted, `0x01` |
| Coordinate, left edge | Accepted, Y = 0 | Accepted, Y = `2^-46` | Accepted, Y = `2^-46` |
| Tightened upper bound | Accepted, mask `0x04` | Null, mask zero | Null, mask zero |

The maintained C matched the original return class, scratch bits and mask for all nine rows. The harness also checked input buffers and canaries. These are isolated x87 execution results. The 53-bit setting still uses x87's exponent range, and gameplay, replay and ARM64 behavior remain outside the test.

The nine rows are now a named regression check. Run `python3 -m unittest reconstruction.tests.test_line_boundary.LineBoundaryDifferential.test_precision_witnesses -v` from the repository root. It asserts the expected return, exact scratch bits and edge mask in addition to comparing the original instructions with maintained C. Its output is `analysis/tmp/line-boundary-precision-differential.json`, separate from the existing 304-row report.

Reading back the nine-row regression report shows that control words match in every original/C pair, but status words differ in all nine. Eight rows differ by `0x0100` (C0). The tightened-upper-bound case at `007f` differs by `0x4000` (C3): the original reports `0x4020` and the C translation reports `0x0020`. All observed differences in this run are confined to those condition bits. The [caller trace](line-boundary-x87-callers.md) explains why matching the functional outputs still leaves machine-state equivalence open.
