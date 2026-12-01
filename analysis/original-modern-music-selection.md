# Original versus Modern: music selection state and continuation

Addresses are version-specific: the [120→130 worker-space relocation](original-modern-input-worker.md#historical-worker-placement-relocates-a-pre-existing-block) places a different150-byte block at0040fed0 in130. The final music label at that address must not be transferred to that historical file.

## Evidence boundary

Static comparison of the supplied original/backup and official Modern v1.6.1, whose fingerprints are in the [baseline](original-modern-differences.md). Reproduce with `python3 analysis/scripts/audit_music_selection_difference.py`. The [manifest](evidence/audits/original-modern-music-selection.json) retains matched contextual policy, original race selector, new Modern race/menu helpers, menu tables and direct caller witnesses. No game/audio/RNG/instruction probes were executed.

## Original race choice versus Modern stored progression

Original `0040ffd0` reads setting `006fbbe4`. Values 3..12 dispatch through a table to fixed results 0,1,2,3 or 8. Outside that range it calls random helper `004e0d88`, divides by 5 and returns the unsigned remainder (`00410013..00410026`). This is a per-call random-source path; no distribution, seed quality or complete no-repeat behavior is established here.

Modern replaces that caller's selection work with helper **`0040fefc`**, which updates stored track `005525f8` and style `00552854`. For ordinary settings 0..15:

| Setting | Track-state update | Style-state update |
|---|---|---|
| 0 | Copy `006fd4ac` directly | Toggle zero/nonzero via SETE |
| 1 | Copy `006fd4ac` directly | Set 0 |
| 2 | Copy `006fd4ac` directly | Set 1 |
| 3..12 | `(setting-3)>>1`, with result 4 remapped to 8 | Set 1 for even setting, 0 for odd |
| 13 | Increment stored track; unsigned values >4 become 0; result 4 becomes 8 | Toggle |
| 14 | Same increment/remap | Set 0 |
| 15 | Same increment/remap | Set 1 |

The progression's normal track sequence is **0,1,2,3,8,0**, depending on its prior value. Invalid settings/states are not normalized by a general range check; the table above is deliberately scoped. Settings0..2 copy the selected circuit index rather than incrementing the playlist: these are the three track-default choices, not the Random modes13..15. The `tracks` descriptor at `005563fc` names selection storage `006fd4ac`; race initialization also passes this same value to track-scene loading.

Direct calls are retained at **`00410426`** and race-loading call `004a3489`. The latter demonstrates a loading-sequence update, not proof of exactly one advance per completed race. The selected-circuit descriptor and the fuller initialization/seed evidence below resolve that source’s role; all application-level caller cadence remains pending.

## Modern menu subset cycles

New helper `0040ffb4` reads menu setting `006fbbec`:

| Setting | Accepted track-ID mask | Set IDs |
|---:|---:|---|
| 0 | `00be` | 1,2,3,4,5,7 |
| 1 | `0034` | 2,4,5 |
| 2 | `008a` | 1,3,7 |
| ≥3, ordinary values | No cycle | Return setting−2 |

For modes 0..2, it reads cursor `005525fc`, resets unsigned cursor ≥6 to zero, reads ID from table **`[1,2,3,4,7,5]`**, increments the cursor and tests the selected mask. It repeats until an accepted ID is found, stores the next cursor and returns that ID. Each mask intersects the fixed table, so the shown normal masks have an accepted element. This is cyclic subset selection, not a fresh random draw on every call.

Seed helper `0040ff9c` calls `005177cc` with EAX=20, indexes a 20-byte mapping at `0040ff88` and writes the resulting cursor to `005525fc`. Direct call `004b5d30` establishes a seed-initialization site. The RNG helper’s bounded return rule is now retained below; seed quality and distribution are not established. Main music routine calls the cycle helper at `0041060b` before storing its result at `0055258c`.

The `menutunes` descriptor at **`00556bf4`** selects `006fbbec`. Original list pointer `0055633e` contains IDs466..473: Random followed by seven titles. Modern pointer `00556336` contains IDs1946,1944,1945 followed by467..473. Decoding the hash-pinned official English resource gives modes0 **Random (All)**,1 **Random (Fast)**,2 **Random (Slow)**. The names therefore come from resource/list correspondence, not an inference from mask bits. Original IDs are decoded with the Modern language resource; original language provenance remains unverified.

| Internal ID | Fixed-choice title | Modern subset membership |
|---:|---|---|
| 1 | Whacked | All, Slow |
| 2 | Romulus 3 | All, Fast |
| 3 | Minotaur | All, Slow |
| 4 | Pi | All, Fast |
| 5 | Triton | All, Fast |
| 6 | Monster | None |
| 7 | Whipped | All, Slow |

The table follows the Modern fixed-setting return rule `setting−2` and the list's title IDs467..473. In particular, the mode labelled “All” excludes ID6 from both its mask and cycle table, despite a fixed choice for Monster. This is a verified selector boundary, not proof that the omission is erroneous or that the track could otherwise be played in every context. Actual musical tempo and audible playback remain untested.

## Contextual policy now checks whether playback can continue

Original **`004103a0`** treats nonzero EDX as an unconditional route through `004109d0` and `004104f0` with operation EAX=22, level `[006fbbe8]`, EBX=0, then sets byte `00552591=1`. Its zero-EDX branch either keeps an existing flagged state or performs this route, except settings 3..12 take a separate race-specific selection route using the original helper.

Modern's nonzero-EDX branch first compares the configured menu selection with current ID `[0055258c]`. For subset modes 0..2 it uses the same masks above, rejects unsigned current IDs above 7 and tests membership. For a fixed setting it compares setting−2 directly with the current ID. A match reaches a continuation gate: if `[005525a0]` is nonzero and byte `[00552591]` is nonzero, return without the restart call sequence. A mismatch, or failed continuation gate, invokes the operation-22 route and marks that byte 1.

Its zero-EDX path retains the setting-range distinction. Values 3..12 call `004109d0`, then new selection helper `0040fefc`, then `004104f0` with EAX=0, level `[006fbbf0]`, EBX=1, and clear the state byte. Other values reach the continuation/restart gate.

These are observable call and state rules. The full meanings of the backend operations and state globals are not proved here; “continue” denotes skipping that restart sequence, not proof of uninterrupted audible playback. Modern uses PUSHAD/POPAD, so a decompiler must not infer an ordinary return value from intermediate EAX values.

## Catalog conclusions and unknowns

- **MP153-004:** subset masks, cycling and Fast/Slow list labels are statically supported; musical tempo and actual playback remain unverified.
- **MP153-005:** stored race progression is supported for modes 13..15, track-default modes use the selected circuit; update placement and seeding are verified below, while exactly one advance per race and complete advertised playlist behavior remain partial.
- **MP153-003:** the race list names three Random modes and matches the helper’s style rules; asset coverage and actual playback remain unverified.
- Volume fixes (**MP153-001**) and double-fade prevention (**MP153-006**) have separate partial static support in the [start/volume and audio-exit comparison](original-modern-music-start.md): removal of circuit-dependent level subtraction and Race/Exit suppression of an extra menu restart. These findings do not follow from selection bytes alone, and audible results remain untested.

The [start/volume comparison](original-modern-music-start.md) now traces original menu randomization removal and verifies retained stop/start/level/fade bodies; this narrows the unresolved volume claims. Further work: track assets/names, setting serialization/labels, progression producers, all call cadence and volume/fade helper semantics. Original `0040fefc` is inside unrelated code, so it must not be treated as the old version of Modern's new helper merely because addresses coincide.

## Original random range versus ten stem entries: bounded genre-path evidence

A separate Luna 6 read-only review identified a useful follow-up to **MP153-002**. The parent verified the original selector, downstream builder instructions and table bytes directly; the expanded audit now retains the original ten-entry stem table at **`005525a8`** and both style-token strings.

| Raw table indexes | Stem strings |
|---|---|
| 0..3 | `home`, `lost`, `atla`, `alpi` |
| 4..7 | `home`, `lost`, `atla`, `alpi` again |
| 8..9 | `empr`, `chuck` |

As established above, the original `0040ffd0` RNG branch returns only0..4, whereas its fixed-setting branch can return8. A raw RNG return cannot directly name table slots5..9, including the distinct final stems. But duplicate stems and the separately selected style mean a table slot cannot be equated with a genre or unique song from this observation alone.

The retained builder at `0041065a` compares its current operation/selection value signed against10. Its table-index source then depends on setting `006fbbe4`: either stored `005525f8` or the saved incoming EAX value at local+286h. Later `004106b8..004106cd` selects `tech` (`005368e0`) only when `00552854 == 1` and earlier restriction flags permit it; otherwise it uses `rock` (`005368d8`). Thus genre/style is a distinct control decision, not established as indexes0..4 versus5..9.

The race list now resolves the setting ambiguity. Its descriptor at **`00556be0`** is named `tunenames` and selects storage **`006fbbe4`**. Original list pointer **`00556320`** has 14 zero-terminated WORD IDs; Modern pointer **`00556314`** has 16. The audit retains every ID and decodes it with the hash-pinned official Modern English resource. This is not authentication of the original retail language file.

| Ordinal | Original label ID / official English decoding | Modern label ID / decoding |
|---:|---|---|
| 0 | 463 / Track default (Rock) | 465 / Track default (Rock or Techno) |
| 1 | 464 / Track default (Techno) | 463 / Track default (Rock) |
| 2 | 465 / Track default (Rock or Techno) | 464 / Track default (Techno) |
| 3..12 | IDs162..171, ten individual titles | Same IDs in the same order |
| 13 | 172 / Random | 1943 / Random (Rock or Techno) |
| 14 | Absent | 1941 / Random (Rock) |
| 15 | Absent | 1942 / Random (Techno) |

The complete original loader envelope **`00410030..00410329`** is now retained. Subject to its entry gates, settings >=3 reach the selector call at **`00410132`**, use its return directly to index `005525a8`, and store that index in `005525f8`. For setting13 the selector therefore supplies only0..4: `home`, `lost`, `atla`, `alpi`, or duplicate `home`; it cannot supply `empr` at8.

At **`00410163`**, however, the loader compares the setting with **11**, not13. Only11 calls the RNG for style selection: unsigned remainder modulo100 <=50 sets `00552854=1`, otherwise0. No probability claim follows without a verified RNG contract. Other settings use parity: odd sets0, even sets1. Setting13 thus sets0, and the later suffix gate **`004101a8..004101ec`** chooses **`rock.mus`** (`00536898`); style1 would choose **`tech.mus`** (`005368a4`). Restriction flags can force Rock, so they do not restore Techno on this path. Setting11's special branch also differs from the ordinary fixed-title parity rule; whether other callers overwrite that choice remains a separate question.

**Bounded conclusion:** on this original loader path, the list's Random setting excludes the distinct `empr` stem and selects no `tech.mus` suffix. This is code-level support for part of **MP153-002**, rather than merely a modulo/table-size inference. Modern's previously retained helper explicitly gives Random modes13..15 the five-stem progression0,1,2,3,8 and respective toggle/Rock/Techno state rules. The new list labels corroborate **MP153-003**'s three mode names. The statement that exactly the “last Rock” and every Techno song were ignored across all original playback routes still requires asset-to-title mapping and caller coverage; no audible result was tested.

Next: inspect actual track assets to associate stems/styles with the ten individual title IDs, follow all playback routes and progression producers, and establish caller cadence. Original UI ordinal serialization is not proven solely by the descriptor; the shared generic selector mechanism is documented in the [Frame Size setting analysis](original-modern-frame-setting.md), while this audit records the direct music-setting consumers. No new audio, RNG or instruction probes were executed; no Ghidra changes were made.

## Local asset availability and title correspondence

The read-only [asset inventory](evidence/inventories/local-music-assets.json), reproduced with `python3 analysis/scripts/inventory_music_assets.py`, records sizes, SHA256 hashes and first16 bytes for the supplied local `.MUS`, `.MAP` and `.LIN` files. Each of `home`, `lost`, `atla`, `alpi`, `empr` has both `rock` and `tech` triples present. These files have local-installation provenance only; this is not an original-versus-Modern asset delta or a playback/decode test.

The fixed original switch pairs settings3/4 with stem0 (`home`),5/6 with1 (`lost`),7/8 with2 (`atla`),9/10 with3 (`alpi`),11/12 with8 (`empr`). Together with the retained label IDs and ordinary style parity, this associates:

| Stem | Odd-setting title / Rock rule | Even-setting title / Techno rule |
|---|---|---|
| home | Little Sweaty Sow | Hydrus 606 |
| lost | Snorkeling Cactus Weasels | Cetus 808 |
| atla | Rear Flutterblast #19 | Aquilla 303 |
| alpi | Snow Bags | Knossos |
| empr | Flimsy | Warped |

This is a selector/list association, not identification by listening or embedded song metadata. Original setting11 has the exceptional randomized style branch documented above, so its loader route cannot simply be described as always selecting `EMPRROCK.MUS`. Modern's helper uses the ordinary parity rule for all fixed settings3..12. On the inspected original Random13 route, the missing distinct Rock stem is therefore the one associated with **Flimsy**, and all five available Techno filenames are excluded. Other callers, route reachability and actual playback still require qualification.

## Modern playlist seeding and race-load update placement

New helper **`0040fed0..0040fefa`** initializes `005525f8` from `005177cc(5)`, remapping result4 to8, then initializes style `00552854` from `005177cc(2)`. Direct caller **`004b5d35`** follows menu-cursor seeding at `004b5d30`; the retained caller witness starts at instruction `004b5d21`. This establishes the two calls' local order, not the number of times the entire application reaches initialization.

The retained RNG chain **`0051778c..005177de`** establishes the bounded calls without executing them:

- `0051778c`: update unsigned state `007a32b4 = (old * 0x343fd + 0x269ec3) mod 2^32`, return the updated 32-bit value.
- `005177ac`: call that update, then return its upper16 bits by logical shift16.
- `005177cc`: preserve incoming ECX/EDX, save incoming EAX as divisor, call `005177ac`, unsigned DIV by the saved divisor, and return the remainder in EAX.

For positive divisors5,2,20 used here, return ranges are therefore0..4,0..1,0..19. Zero would fault rather than return a value. This is a range and state-transition contract; no claim of uniform independent samples or a particular startup seed follows. The game’s unsigned wrapping arithmetic must remain explicit in a C reconstruction.

The full Modern **`InitializeRaceSession` envelope `004a33f0..004a354b`** now replaces the earlier five-byte call-only witness. After a first abort poll at `004a3470` returns zero, the routine calls `004a3558`, emits a progress update and calls the selector **once at `004a3489` on this shown straight-line path**. It then polls again at `004a348e`. A nonzero result branches to the abort presentation at `004a3532`; a later nonzero track-scene loader result at `004a34c7` also branches there. The selected circuit is loaded from `006fd4ac` at `004a34bd` and passed to `004dbbe0` at `004a34c2`.

Consequently, Random modes13..15 advance before successful scene loading is known; a later abort/failure has no direct rollback of `005525f8` or `00552854` in this caller. The branch calls the [pending-overlay renderer](original-modern-pending-overlay.md), waits through `004df8e0` with EAX=200 and returns1; it is not itself session shutdown. A failed attempt that reaches the selector can therefore advance the state at that point; proving its persistent effect after outer shutdown requires the remaining callees. Fixed choices3..12 can also reach the selector through contextual routine `004103a0`, where they assign deterministic values rather than increment. This distinction explains why direct-call counts alone cannot establish one playlist advance per completed race. Remaining work is outer loading/retry cadence, cleanup effects and all indirect calls, followed by any separately authorized playback validation.

## Outer session comparison: removed style toggle and excluded rollback state

The audit now retains the complete shared address envelope **`004a3690..004a38bc`** in both executables. Its byte comparison finds exactly two changed regions:

| Region, end exclusive | Original | Modern |
|---|---|---|
| `004a36c6..004a36e1` | Test `00552854`; zero becomes1, nonzero becomes0 | `JMP 004a36e1`, followed by25 NOP bytes |
| `004a36f9..004a36fb` | Call displacement bytes for `004a3400` | Call displacement bytes for `004a33f0` |

The complete 556-byte envelope at PE RVA `0xa3690` matches the hosted original through 1.5.2. The only adjacent-release changes within it are the 27-byte style-toggle window in 1.5.3 and the two displacement bytes at `004a36f9..004a36fb` in 1.6.0. The direct call at `004a36f8` retains target `004a3400` through 1.5.3, then targets `004a33f0` in 1.6.0 and 1.6.1. Reproduce by comparing the envelope in all 13 archived EXEs and adding the signed displacement to the next instruction address `004a36fd`. This dates the call retarget separately from the outer style-toggle removal.

The 1.6.0 callee change includes two ordering differences verified in the adjacent builds. In 1.5.3, the initializer captures the progress-clock baseline at `004a345e`, after calls to `004be5e0`, `004beb80` and `004352d0`. In 1.6.0 it captures the baseline at `004a3417`, before those same three calls. The cancellation tail also changes. The 1.5.3 branch at `004a3560` returns 1 directly, after the older poll helper has handled the overlay when triggered by Escape. In 1.6.0 the tail at `004a3532` invokes the overlay and calls `004df8e0` with EAX=200 before returning 1. The music selector call remains present straight after its progress update and before a renewed abort poll in both builds. These changes document where timing starts and where cancellation is presented. Actual duration and the result of a live abort remain unmeasured. [Loading clock](original-modern-loading-timing.md) · [Cancellation behavior](original-modern-pending-overlay.md)

The moved initializer at `004a33f0..004a354b` itself changes by one byte between 1.6.0 and 1.6.1. Byte `004a3409` retargets the call at `004a3408` from `00448378` to `00448374`. The accessor and its row-selection helper move four bytes earlier together. The 52-byte spans `0044834c..00448380` in 1.6.0 and `00448348..0044837c` in 1.6.1 are byte-identical after alignment, including the unsigned index check and row field-zero load. Thus the local 1.6.1 initializer edit follows the moved accessor. Its loading and abort instruction sequences remain identical. Selected mode data and transitive callee behavior remain outside this byte comparison. [Display-mode accessor and handoff](original-modern-display-modes.md#original-accessor-counterparts-and-the-race-init-handoff)

All other bytes in this envelope match, including the settings snapshot, abort-result handling and failure restore. Original EDX is set to0 before `004e0dee`; that helper’s full body `004e0dee..004e0e2b` is byte-identical in both baselines and contains only EAX additions, six direct state stores and RET, preserving EDX. Thus the old block is a verified zero/nonzero toggle. Modern clearly bypasses the entire old toggle block. Combined with the new selector’s mode0/13 toggle, this identifies a relocation of style policy rather than two simultaneous outer/inner toggles.

At **`004a36a2..004a36c1`**, both versions copy **0x83c DWORDs = 0x20f0 bytes** from `006fbb40` to the stack. After the initializer, `CWDE` sign-extends AX at `004a36fd`, stores the result into abort flag `0055e88c`, and tests it. On nonzero, both versions call `004a35d0` with EAX=1 and then restore that same snapshot at `004a3721`. Its address interval is **`[006fbb40,006fdc30)`**: it includes the music-choice settings and selected circuit, but excludes playlist index **`005525f8`** and style **`00552854`**. The explicit rollback copy therefore cannot restore those two globals.

The full Modern shutdown body **`004a35d0..004a3681`** is retained as context. It uses PUSHAD/POPAD and invokes several graphics/scene/session helpers; it contains no direct store to either playlist global. That is a bounded direct-store observation, not proof of their preservation through every callee, callback or alias. Original shutdown has a different body and is not assumed semantically equivalent because its address matches. There is no need to finish every renderer shutdown investigation to retain the verified snapshot boundary.

There is one direct initializer call in the compared outer routine, at `004a36f8`. This proves one call on a path reaching that site, not one invocation per user-visible completed race: session entry/retry orchestration and indirect effects remain open. A reconstruction should preserve the original-versus-Modern toggle placement and snapshot exclusion as separate policy decisions, and must not silently add playlist rollback as a purported cleanup fix.

## Override wrappers follow the shifted fixed-choice index

The full same-address wrappers `00410460..004104a1` (65 bytes) and `004104b0..004104ee` (62 bytes), exclusive ends, each contain exactly one differing byte: `00410479` and `004104cf`, respectively. Both change the comparison against menu-setting DWORD `006fbbec` from **6 to 8**. Reproduce with [the wrapper audit](scripts/audit_small_wrapper_differences.py); its [manifest](evidence/audits/small-wrapper-differences.json) pins the executable identities and complete spans.

This preserves the fixed-choice exception for track ID 6, Monster: the documented original list has one random choice before its fixed titles, while Modern has three. The internal selected-track comparison at `0041047c` remains against `0055258c == 6`; that internal ID does not shift to 8.

The begin wrapper sets `00552594=1` before its checks. It skips its stop/start sequence when the menu setting is the exceptional value (old 6, Modern 8), or when selected internal track `0055258c` is 6. Otherwise it calls `004109d0`, then `004104f0` with EAX=24, EDX=`006fbbe8`, EBX=0. The end wrapper acts only when `00552594` is nonzero, clears that flag, and skips its sequence for the exceptional menu setting. Otherwise it calls the same stop helper and start routine with EAX=22, the same level source and EBX=0.

**Bounded work status: done; evidence: verified static instructions and list correspondence.** This is a setting-index adjustment, not evidence of a new audio backend or measured playback behavior. The saved names containing “ShowSix” must not be interpreted as meaning that the Modern menu index is still six. Original language-resource provenance retains the limitation stated above.

## Race-setup reconciliation stops rewriting a tune-dependent global

The complete same-address setup function `0044be60..0044c2ce` (1,134 bytes, exclusive end), saved as `ReconcileRaceSetupMenuConstraints`, differs only within `0044bea4..0044bec1`. [The focused audit](scripts/audit_race_setup_music_coupling.py) verifies both pinned executable hashes and exact original/Modern block bytes; [its manifest](evidence/audits/race-setup-music-coupling.json) records full hashes and disassembly locations.

Original computes and stores the Boolean:

`DWORD [006fbbd8] = (DWORD [006fbbe4] == 0 ? 1 : 0)`

It also loads EDI from `006fbc00` before continuing at `0044bec1`. Modern retains that EDI load at the block's beginning, jumps directly to `0044bec1`, and NOP-fills 21 bytes. The assignment to `006fbbd8` is absent from this local route; every other byte of the complete function is identical.

The archived sequence dates this removal to 1.5.3. The 29-byte race-setup span `0044bea4..0044bec1` matches the hosted original in every retained build through 1.5.2 (SHA-256 `e97c54d5387c47449385de11b6d8190efbda8732110c77679fb138158494ecd9`). In 1.5.3–1.6.1 it has SHA-256 `030a9af51d6a79a0740c3e1169e3abee396184eda232768634cf898b7e6b9907`. Extract the root executable from each archive and hash that end-exclusive PE VA span to reproduce. This coincides with removal of the [separate default write](original-modern-config-loading.md#early-audio-defaults-are-removed-from-the-broader-initializer-in-153). The field can still be populated through the serialized configuration copy.

A byte scan of the full first PE code section for little-endian `d8 bb 6f 00` finds only the store operands at `0044bebd` and `004725fa` in the hosted original and each Modern release through 1.5.2. It finds none in 1.5.3–1.6.1. A separate scan of the other file-backed sections in the hosted original, 1.5.3 and 1.6.1 finds no copies of that exact address. This bounds the evidence for direct absolute reads or pointer literals. Access through the configuration base plus offset `0x98`, other computed addressing and external consumers remain possible.

The race tune descriptor `tunenames` already establishes `006fbbe4` as its selector, as documented above. However, the full semantic role of destination `006fbbd8` is **not established by this assignment alone**. This finding should not be labelled “music mute removed” or “a specific option unlocked” without tracing that destination's readers and other writers. Nor does omission of this local store prove the destination retains its value through all later calls.

The Modern saved body union contains 1,113 bytes and five changed in-body bytes; it excludes the 21-byte NOP gap. This audit includes the removed original decision/store instructions. A reconstruction should keep this version-specific state coupling separate from generic menu constraints and preserve the chosen global's initialization/lifetime contract. Incidental EAX/flags also differ on reaching the common continuation; full machine-state equivalence is not assumed.

**Bounded work status: done for the complete function's byte differences; confidence: verified static assignment and existing source-selector evidence.** Required follow-up is destination-state semantics, all writer/consumer paths and actual menu/audio behavior. No game or instruction probes, Ghidra writes or maintained-C edits were performed.

## Direct RNG-call census: music separates from the retained shared generator

The [RNG callsite audit](scripts/audit_rng_callsite_difference.py) regenerates GNU objdump disassembly from both hash-pinned executable files, validates each selected direct CALL's E8 displacement against the PE bytes, and retains the [complete address lists](evidence/audits/rng-callsite-difference.json). This is a decoded direct-call census, not an invocation-frequency or whole-program reachability measurement.

The complete shared generator/seed envelope `004e0d88..004e0e2b` is byte-identical. Original has **194 decoded direct CALL sites** to `004e0d88`; Modern has **191**, all at addresses present in the original list. Exactly three original sites are absent from the Modern list:

| Original site | Original music use | Final-pair interpretation |
|---|---|---|
| `0041001a` | Selector `0040ffd0` calls shared generator and uses unsigned remainder modulo 5. | Modern's separately mapped selection/playlist policy replaces this original selector route. |
| `0041016f` | Setting 11 branch takes unsigned remainder modulo 100; residues 0..50 store style 1, 51..99 style 0. | The original exceptional randomized-style branch is absent from the rewritten loader; Modern fixed-setting parity policy is documented above. Residue counts are not a probability proof. |
| `0041058f` | Menu setting 0 takes remainder modulo 7, adds 1, remaps result 6 to 2, and stores the byte cursor. | The [music-start report](original-modern-music-start.md) maps Modern menu selection and startup; this old per-call draw is no longer a direct consumer of the shared generator. |

Modern's bounded LCG wrapper `005177cc` has three decoded direct callers: `0040fed7`, `0040feed` and `0040ffa1`, in the already documented race/style initialization and weighted menu-cursor initialization. Its state at `007a32b4` is distinct from the retained shared six-DWORD state `005644e0..005644f4`. This establishes an additional kind of change beyond track ranges: these inspected music routes no longer advance the old shared state through their original direct calls, while the old generator remains available to other subsystems.

The [vehicle-dispatch report](original-modern-vehicle-dispatch.md#7-shared-rng-algorithm-retained-consumption-can-change) independently establishes shared render consumers and retained initial bytes. Changed consumption can alter later shared values under matching seeds and differing call histories; the census does not identify a physical simulation dependency or demonstrate replay/multiplayer desynchronization. Other gates and indirect calls can change execution frequency even at the 191 unchanged direct sites. Linear disassembly can also miss alternate boundaries or decode embedded data; no target instruction was executed.

**Bounded status: done for complete decoded direct-call lists and generator/seed identity. Confidence: verified static within the declared decoding scope.** Original and Modern do not need a same-address counterpart for each new RNG wrapper: the evidence here is a changed music dependency on two distinct generators, not a claimed one-for-one replacement of every old RNG consumer. Complete seed order, synchronization, indirect consumers and observed random trajectories remain unresolved.

### Startup seed source is the clock result

The expanded [RNG audit](scripts/audit_rng_callsite_difference.py) verifies the only decoded direct caller of Modern seed setter `00517784`: application startup calls it at `004a3e02`, immediately after `CALL 004f2790` at `004a3dfd`. There are no intervening instructions. Clock helper `004f2790..004f279b` preserves ECX/EDX, calls IAT `00534664`, restores those registers and returns EAX. The manifest resolves that import as **WINMM.dll `timeGetTime`**. Setter `00517784..0051778a` writes EAX directly to DWORD `007a32b4` and returns.

Thus on this startup path the LCG seed is the clock API's raw 32-bit return, without local mixing, masking or an explicit fixed seed. The [clock-source comparison](original-modern-clock-source.md) explains the broader timer replacement; the seed provenance here follows the actual return-value flow rather than inferring it from a nearby timer call. Same captured clock value and same subsequent LCG call sequence yield the same LCG sequence mathematically; neither condition is guaranteed across launches.

**Status: startup seed source verified statically.** Actual seed values, invocation count, clock quality, indirect writes/reseeding and cross-thread ordering remain untested. This does not change the separate shared generator's state or establish gameplay/replay dependence on the music LCG. The earlier “no particular startup seed” limitation concerns the actual numeric seed and remains valid; its source is now identified.

## Removed race-loading music wrapper and adjacent shutdown no-op

The expanded [music audit](scripts/audit_music_selection_difference.py)
retains original wrapper `00477fd0..00477ff4` (36 bytes), its direct caller at
`004a34ad`, both complete outside-body intervals and assertions in
[the manifest](evidence/audits/original-modern-music-selection.json).
This classifies all64 changed bytes in interval `00477fc2..00478010`:

| Subrange | Original role | Modern |
|---|---|---|
| `00477fc2..00477fd0` |14 alignment bytes | Identical |
| `00477fd0..00477ff4` | Conditional race-music loading wrapper | NOPs |
| `00477ff4..00478000` |12 alignment bytes | NOPs |
| `00478000..00478005` | Five-byte frame/return no-op | NOPs |
| `00478005..00478010` |11 alignment bytes | NOPs |

The race-loading caller switches targets in **1.5.3**. The call stays
at `004a34a4` across that boundary, while the old 36-byte wrapper becomes
all NOPs. The retained release sequence is:

| Modern Patch | Call site | Target |
|---|---|---|
| 1.0.0–1.3.1 | `004a34ad` | `00477fd0` |
| 1.4.0 | `004a349f` | `00477fd0` |
| 1.5.0–1.5.2 | `004a34a4` | `00477fd0` |
| 1.5.3 | `004a34a4` | `0040fefc` |
| 1.6.0–1.6.1 | `004a3489` | `0040fefc` |

To reproduce, extract each retained `nfs3.exe`, decode the five-byte
relative call at the listed address and inspect the 36 bytes from
`00477fd0`. This dates replacement of this direct caller. Audible
results remain untested.

The original wrapper first checks `006fbb54`. Nonzero skips its work. Zero
loads selected circuit `006fd4ac` into EAX, calls original music loader
`00410030`, calls cancellation/service poll `004a33d0`, then compares abort
global `0055e88c` with0 before restoring EBP and returning. It does not assign
a local normalized Boolean result. The final comparison's flags and whatever
EAX the poll returns are distinct outputs; callers must not infer one from
the other.

Modern's [complete initialization envelope](#modern-playlist-seeding-and-race-load-update-placement)
already establishes the replacement placement: revised selector `0040fefc`
is called directly at `004a3489`, followed by poll `004a348e` and a branch
using its EAX. There is no equivalent `006fbb54` test at that shown call site.
This is a local gating/placement difference, not proof that all earlier
admission or downstream music conditions were removed. The original loader
and Modern selector have separately documented different responsibilities;
they must not be treated as identical functions solely because both sit on
this loading route.

The separate original no-op `00478000` is called during original race
shutdown; the [shutdown-wrapper investigation](original-modern-heap-initialization.md#removed-wrappers-relocate-arena-lifetime-and-shorten-race-shutdown)
also retains the surrounding shutdown sequence. Its omission does not by
itself remove a resource release or audio operation. Full register/stack
state and the rest of shutdown remain separate contracts.

**Status:** done, verified static for the wrapper, caller and64-byte interval
partition. The [gate producer](original-modern-config-loading.md#mediaaudio-gate-snapshots-the-original-remote-prefix-classification) is now verified as an original remote-prefix classification snapshot versus Modern zero. Its complete source/lifetime, full admission/abort
cadence, loaded-file identity, actual playback and user-visible outcomes remain
unresolved. No game, audio API, loader or instruction probe was executed;
executable/database bytes were preserved.

## Historical Romulus default is not the final Modern default

**Verified static stores and choice-list bindings; playback untested.** The [default-history audit](evidence/audits/menu-music-default-history.json), reproduced with `python3 analysis/scripts/audit_menu_music_default_history.py`, pins supplied original, author-hosted1.1.0 and official final EXEs. It reuses the independently documented setting/list identity and final selection behavior above.

| Inspected EXE | Default write to menu setting`006fbbec` | Choice-list label ID | Official final English decoding |
|---|---|---:|---|
| Supplied original | `00472605` stores EDX=0 after MOV EDX,EDI / XOR EDX,EDI | 466 | Random |
| Modern1.1.0 | `00472605` stores EAX=2, loaded at`004725cd` | 468 | Romulus 3 |
| Official final1.6.1 | `00472248` zeroes EAX, then stores it to race/menu selectors at`0047224a/0047224f` | 1946 | Random (All) |

The early/original comparison covers the entire83-byte straight-line audio-default block `004725be..00472611`, exclusive end. Exactly six bytes differ, all at `00472605..0047260b`: original's six-byte `MOV [006fbbec],EDX` becomes five-byte `MOV [006fbbec],EAX` plus NOP. Both blocks load EAX=2 and zero EDX by XOR with its copied source; the change selects the existing constant rather than introducing a new track-number literal. No intervening call occurs inside this block.

Original and1.1.0 descriptor `00556bf4` both bind `menutunes` to `006fbbec` and the same list `[466,467,468,469,470,471,472,473]`. Thus ordinal2 selects ID468. Final uses `[1946,1944,1945,467,468,469,470,471,472,473]`: the same track's fixed-choice ordinal is now4, while the default0 selects the cyclic subset helper. Numeric selector0 in original/final therefore does not imply identical random-selection behavior. The existing final helper excludes track ID6 from its “All” cycle; do not silently expand the label into a universal playlist claim.

**MP100-034 advances to partial historical support:** an inspected early Modern EXE implements the advertised Romulus default, whereas final Modern does not retain it. The retained 1.0.0 EXE already implements the setting. Its 83-byte
defaults block matches 1.1.0 (SHA-256
`d8ac980c3fc9154e5a2142141bd97c94c84b5a2e42df43450ff78c4b160c6da5`),
as do the 20-byte descriptor at `00556bf4`, the `menutunes` key
at `005382b4`, and the terminated choice table at `0055633e`.
The 1.0.0 EXE extracted from `history/nfs3_modern_patch_v1.0.0.7z`
has SHA-256 `988fbf599af256d1486bef967959893c6b26c9fa8ed21b76310bbb7798b4d9df`. The packaged 1.4.0 and 1.5.0 comparison below dates the later change. Label text is decoded from the hash-pinned official final English resource, not authenticated original/early language files. Initialization/reset admission, saved-user overrides, later writers, successful track loading and audible output remain separate requirements. See [configuration loading](original-modern-config-loading.md#removed-inline-defaults-at-00472566-replacement-initialization-matters) for the already established move from original inline defaults to grouped final helpers.

## Original temporary music copy is removed from the inspected loading route

**Verified static copy-loop removal and changed filename construction; no I/O executed.** The [copy-removal audit](evidence/audits/music-copy-removal.json), reproduced with `python3 analysis/scripts/audit_music_copy_removal.py`, pins supplied original/official final EXEs and complete copy/start envelopes. It complements the already mapped original loading call to`00410030` and final replacement selector route above.

Original complete routine `00410030..00410329` (761 bytes) constructs a source ending in `rock.mus` or `tech.mus` and destination from format`%stemp.mus`, using separate base-path globals. It requests buffer/chunk capacity`00080000h` (**512 KiB**), obtains a source quantity through`004e43a0`, opens source/destination through`004e28d0/004e2ae0`, then loops through source seek`004e2e60`, read`004e2de0` and destination write`004e2e20`. The latter wrappers retain code-bound diagnostic names`readhandle`/`writehandle` and their worker calls. They are byte-identical in the final pair. The chunk length is shortened when signed remaining source quantity is below capacity; a final-block flag or abort condition ends the loop. It closes both handles and frees the temporary buffer on the shown cleanup path.

The immediate read/write results are not tested by this loop before it advances its requested-byte progress. This inspection does not establish correct handling of short I/O, failed opens, allocation failure, invalid source quantity, encoded-handle dispatch or every cleanup outcome. The original routine also performs selection/style updates and progress reporting; its removal must not be summarized as deletion of an isolated generic memcpy. The final EXE replaces **all761 bytes** with NOPs; the old source/destination literal slots at`00536880/00536898/005368a4` begin with NUL in final.

| Music-start construction in`004107c0` | Original | Final Modern |
|---|---|---|
|Before playback request |Format`%stemp`, then append`.mus` |Retain the already built source path; scan past NUL, subtract5 from EDI, then append`.mus` over the four-character`.lin`/`.map` suffix |
|Changed prefix |`00410917..00410947` builds temporary name |`00410917..00410932` selects source suffix replacement, followed by skipped NOPs |
|String-copy tail |`00410947..00410960` |Identical bytes |
|Downstream request |Path pointer in EDX at call`00410965` to`004e6f0c` |Same request site/target, with changed filename contents |

The retained earlier path builder appends`.lin` or`.map` according to its branch; the final replacement assumes an appropriate four-character suffix and valid NUL-terminated path. It is a byte-string rewrite, not UTF16. Unbounded construction and shared path/base state remain reconstruction concerns; no new bounds checks or silent bug fixes are proposed.

**MP100-037 advances to partial support:** the inspected original preloading copy is removed and final requests a source-directory`.mus` filename instead of temporary music. That does not prove successful streaming/playback or absence of every other copy path. The vendor's proposed slow-CD rationale, fixed10 MiB per race, SSD-write savings, measured loading improvement, and universal race-start admission remain unverified. The retained-release comparison below confirms the source-path change in 1.0.0. The 512 KiB is a requested chunk capacity, **not total bytes copied or saved**. Existing retained music helpers still have their separate backend/state dependencies. No file copy, game, audio API, instruction probe or Ghidra mutation was performed.

### First track by seed residue

A fresh read of the pinned final Modern EXE confirms the 20 seed entries
at `0040ff88`. Counting the first accepted track for each residue using
the six-entry cycle and the three masks gives:

| Mode | Track IDs and counts out of 20 residues |
|---|---|
| All | 1: 1, 2: 5, 3: 3, 4: 5, 5: 5, 7: 1 |
| Fast | 2: 6, 4: 8, 5: 6 |
| Slow | 1: 6, 3: 8, 7: 6 |

The counts describe the first selection after this seeding path with
the selected mode already set. They establish the weighting in the
mapping. Measured probabilities also depend on the incoming RNG state
and when the seed helper runs. Later selections advance the cycle.

### Packaged 1.5.2 to 1.5.3 menu seed boundary

The retained packaged executables have 28 NOP bytes at
`0040ff80..0040ff9c` in 1.5.1 and 1.5.2. In 1.5.3 and 1.6.0,
that span contains the same track and seed tables as official final.
The 23-byte seed helper at `0040ff9c` also matches final in both
releases. Direct call encodings target it from `004b5cb1` in 1.5.3,
`004b5ca2` in 1.6.0, and `004b5d30` in final. Thus the mapping and
its initialization call already exist in the inspected 1.5.3 package.
The finding dates this implementation at the specified addresses.
An equivalent implementation elsewhere in earlier builds remains open.

The race seed helper `0040fed0..0040fefa` likewise matches final byte
for byte in 1.5.3 and 1.6.0. In 1.5.2 the same span contains other
instructions. The menu seed calls above are immediately followed by
race seed calls at `004b5cb6` and `004b5ca7`, respectively. The
82-byte private RNG chain at `0051778c..005177de` is also identical in
1.5.3, 1.6.0 and final. The seed arithmetic and call order therefore
already match the final implementation in packaged 1.5.3. This comparison
does not establish equal incoming seed state or playback choices.

The complete 132-byte race selector `0040fefc..0040ff80` also matches
final in packaged 1.5.3 and 1.6.0. In packaged 1.5.2, 131 of those
bytes differ from final. This extends the dated result from seeding to
the state update itself, including the three Random modes and the
0, 1, 2, 3, 8 progression. The paired comparison supports the
implementation described by MP153-003. Caller cadence and actual
track playback remain unverified.

Both final selector call routes are already present in packaged 1.5.3.
The call at `00410426` is unchanged through final. The race loading
call sits at `004a34a4` in 1.5.3 and `004a3489` in 1.6.0 and final.
Aligned disassembly confirms that each loading site follows a call to
`00495230` and precedes the poll at `004a33d0`. Surrounding control
flow differs, so the retained local order does not establish equal
invocation counts per race.

Packaged 1.5.3's `tunenames` descriptor at `00556be0` binds the
same selector and 16 label IDs as final. Packaged 1.5.2 instead points
to the shorter list at `00556320`. The 1.5.3 package's
`fedata/text/text.eng` (SHA-256
`26b6415603a3bd20645ed905bbcc3f1ca8eb9dc2fa3488ed9ac9b95231bc4dd5`)
decodes ordinals 13–15 as Random (Rock or Techno), Random (Rock), and
Random (Techno). This verifies the historical labels and descriptor
binding alongside the executable's mode rules. Playback remains untested.

The 1.5.2 pointer resolves to 14 entries followed by a zero terminator.
Its last entry is ID 172, the single Random choice. The 1.5.3 list
replaces that tail with IDs 1943, 1941 and 1942, followed by a zero
terminator. Together with the 1.5.3 English strings and selector code,
this verifies the addition claimed by MP153-003 at the package level.
Runtime audio output remains untested.

The packaged menu labels also match the dated code change. In 1.5.2,
`menutunes` points to `0055633e` and starts with ID 466 (Random).
In 1.5.3 it points to `00556336` and starts with IDs 1946, 1944 and
1945 (Random (All), Random (Fast), and Random (Slow)). The seven fixed
choices keep IDs 467–473 in order. These labels were decoded through
the offset table in each package's own English text member. Together
with the verified seed mapping and selector, this dates the menu
bindings described in MP153-004. Track tempo and playback remain untested.

### Saved ordinal interpretation at the 1.5.3 boundary

The packaged 1.5.2 and 1.5.3 config decisions at `00472aac` both
accept a matching size `0x20f0` with zero high version byte and low
version byte at least 5. The music list expansion therefore did not
raise the minimum accepted header version. The 1.5.3 accepted branch
calls the audio-mode normalizer and skips the grouped defaults.

If a saved menu music ordinal arrives unchanged at the selector, its
meaning can change. Ordinal 2 names Romulus 3 in 1.5.2 and Random
(Slow) in 1.5.3. Romulus 3 moves to ordinal 4. This is established by
the packaged descriptor lists. The complete upgrade path and all
possible writers of the saved ordinal remain unverified.

The first three race music choices also change meaning if their stored
ordinal reaches the selector unchanged:

| Ordinal | Packaged 1.5.2 | Packaged 1.5.3 |
|---:|---|---|
| 0 | Track default (Rock) | Track default (Rock or Techno) |
| 1 | Track default (Techno) | Track default (Rock) |
| 2 | Track default (Rock or Techno) | Track default (Techno) |

Each label was decoded from its own package's English resource. The
ten fixed tracks retain ordinals 3–12. Preserving the three old
track-default choices by meaning would map 0→1, 1→2 and 2→0.
This is a correspondence between the lists. Whether any upgrade code
applies that mapping remains unverified.

Packaged 1.5.3 explicitly clears both music ordinals on its grouped
reset path: `00472ae6` calls `00472248`, which writes zero at
`0047224a` (race, `006fbbe4`) and `0047224f` (menu, `006fbbec`).
Those zero ordinals select Track default (Rock or Techno) and Random
(All), respectively. The corresponding 1.5.2 grouped reset calls
`00472230` at `00472ae1`. That helper sets volume fields and returns
without writing either ordinal. This comparison describes the local
reset helpers. Earlier full-block initialization and later writes
remain separate from the observed stores.

Both packaged releases also have identical bytes at
`00472a22..00472a34`. After the size match, they clear EAX and jump
to the config read path at `00472a5b`, skipping the space formerly
used by the original executable timestamp check. An older config
timestamp alone therefore does not trigger the original deletion
route at this site. This narrows the saved ordinal question to the
loaded contents and their later consumers.
[Configuration loader comparison](original-modern-config-loading.md).

The 81-byte read-and-copy span `00472a5b..00472aac` also matches in
the 1.5.2 and 1.5.3 package executables. After reading into a temporary
buffer, it copies DWORDs and trailing bytes into the configuration
block at `006fbb40`. The saved race and menu ordinals lie at offsets
`0xa4` and `0xac` in that block. When the copy covers those fields,
it transfers their bytes unchanged. This rules out a translation
inside the direct copy. Later writers after the accepted-header
decision still need tracing to establish a complete upgrade outcome.

The 1.5.3 config loader's common continuation
`00472aeb..00472b48` contains no direct store to either music
ordinal. It publishes timer, language and volume-related values and
conditionally invokes `00472b60` at `00472b34` when
`0055b038` is nonzero. This bounds the remaining migration question
to delegated calls and later initialization. It does not establish
end-to-end preservation across those calls.

A 1.5.3 relocation cross-check finds 20 HIGHLOW operands
whose stored DWORD equals one of the two ordinal addresses.
Eighteen are in code. Linear disassembly resolves sixteen reads
or comparisons and two direct stores, both in the grouped
reset helper at `0047224a` and `0047224f`. The two data matches
are the descriptor destinations at `00556bf0` and `00556c04`.
This finds no additional absolute direct store that could
remap an accepted config. Descriptor-based writes, block copies
and computed addresses remain possible. To reproduce, enumerate
type-3 base relocations in the archived 1.5.3 EXE and compare each
file-backed target DWORD with `006fbbe4` and `006fbbec`.

### Romulus default reverts between 1.4.0 and 1.5.0

At `00472605`, retained packaged versions 1.1.0 through 1.4.0
write EAX to the menu tune ordinal at `006fbbec`. In 1.4.0 the
preceding block loads EAX=2, selecting Romulus 3. Packaged 1.5.0
changes the store to EDX. Its preceding setup clears EDI and EDX,
and XOR EDX,EDI before the store keeps EDX zero. The 1.5.1 and
1.5.2 packages retain the same EDX store bytes. This dates the
return to ordinal 0 at this defaults site to the 1.4.0 → 1.5.0
boundary. Saved settings and playback remain separate.

The packaged 1.4.0 and 1.5.0 menu descriptors both point to
`0055633e`, with the same eight label IDs (466–473) and zero
terminator. Each package's own English text resolves ordinal 2 to
Romulus 3 and ordinal 0 to Random. This confirms that the reset
default changed between those builds while the two option ordinals
kept their meaning.

### Direct source playback predates removal of the old loader

The retained 1.0.0–1.4.0 EXEs already jump from `00410217`
to `00410311`, skipping the former file-copy region. The
target tests the saved pointer and continues to cleanup and
return. The five-byte jump is `e9 f5 00 00 00` in all six.

The source-path suffix replacement at `00410917..00410932`
is byte-identical in all 12 retained Modern EXEs, including
1.0.0. It locates the terminator, backs up to the final
four-character suffix and jumps to the common append code
at `00410947`. Thus 1.0.0 already changes the inspected
playback route to the source path. The entire 761-byte old
loader window first becomes NOPs in 1.5.3 and remains so
through 1.6.1. Read the ranges from each PE by RVA to
reproduce the comparison. Actual disk I/O, playback and
performance remain unverified.

The full 761-byte window at PE RVA `0x10030` has three byte
identities across the twelve retained Modern executables. These
fingerprints cover the entire original loader window, including
code that earlier Modern versions already bypassed.

| Modern Patch | SHA-256 of the loader window |
|---|---|
| 1.0.0–1.4.0 | `136c009acbd9b8ba7ab4cec2eb2e8b48737497dd727c225fc9b0ea38c5284f8b` |
| 1.5.0–1.5.2 | `77faf0db87f42c5818193c8cd9dffc4b4e4ffba5e00bf7ebe6e65aa92438ef48` |
| 1.5.3–1.6.1 | `f98d653d591c851e37bb93216b6f503a1c5c53ac28c2ded1591cf44d4845f2c9` (761 NOPs) |

A case-insensitive ASCII scan finds one `temp.mus` occurrence in each retained 1.0.0–1.4.0 executable, in the original format slot at `00536880`. Starting with 1.5.0, the ten bytes in that slot are zero and the literal is absent through 1.6.1. The old source-name slots at `00536898` and `005368a4` still resolve to `rock.mus` and `tech.mus` through 1.5.2. Both start with NUL in 1.5.3–1.6.1. The copy bypass thus precedes removal of the temporary filename in 1.5.0 and clearing of the source-name slots alongside the old loader in 1.5.3. These are fixed-slot observations for the two source names.

In 1.5.0–1.5.2 the direct call at `00477fe1` still reaches
the old loader at `00410030`. The source-building path
now falls into an epilogue at `00410214` and returns at
`00410220`. The earlier jump to the conditional cleanup at
`00410311` is gone. The old call to `004e1620` at
`00410089` is also replaced with NOPs, with the altered
branch at `00410081` jumping to `0041008e`. In 1.5.3
the direct loader call is absent and the whole loader window
is NOPs. These observations separate retirement of the
remaining loader call from the earlier removal of the
temporary copy. They do not establish the lifetime of
every resource managed by the old helpers.

The early Modern calls are to the game's pool allocator and
release helper, not to file I/O. In 1.4.0 the loader saves
the allocator result from EAX to `[EBP+0x7a]` at
`00410094`. The copy-bypass path reloads that same pointer
at `00410214` and passes it to `004e1890` if nonzero.
The 1.5.0–1.5.2 rewrite removes both the allocation and its
paired release on this path. On the ordinary non-abort path this allocation still requests
`0x80000` bytes (512 KiB). The loader puts that value in EDX
at `00410046`. The poll at `0041006d` calls `004a33d0`,
which reads key index 1 via `004eb1c0`. When the key byte is
zero, both helpers return without modifying EDX, and the
loader reaches the allocation if the abort flag remains zero.
The alternate key-down path sets the abort flag and calls
the loading overlay before the loader rechecks the flag.
The loader window `00410046..0041008e`, poll body
`004a33d0..004a33fb` and getter `004eb1c0..004eb1c8`
match in all six retained EXEs from 1.0.0 through 1.4.0. See the
[game pool comparison](original-modern-heap-initialization.md)
for the independently identified allocator and release helpers.


## Two retained RemoteOnly audio checks

The hosted original and all twelve retained Modern releases (1.0.0–1.6.1) match byte for byte over both spans below. These checks survive the [1.4.0 removal of the INI producer](original-modern-language-table.md#remoteonly-reader-removal-is-dated-131-to-140).

| PE VA range (end exclusive) | SHA-256 | Effect of nonzero `006fbb54` |
|---|---|---|
| `00418990..004189f0` | `85bd6c371fd46ea07b4ffaef5abaaa7303f671ec057005671b05aecd26127a4b` | Branches at `004189ab` to the indexed value path. If the requested value changes, that path updates `00552844 + 4*index`, calling `00418930` first only for a signed increase. It bypasses the alternate branch at `004189f0`. |
| `00418c60..00418cbb` | `9d49b06c6c60f3cb52d43b67f2c41cc49c3f479e377b262da13e24f4774e8f78` | Branches at `00418c7d` directly to the return, skipping the Pathfinder event interrupt at `004e7208` and subsequent call to `004e70fc`. |

Reproduce by reading each span from its PE RVA and disassembling from the listed entry. The zero case still checks the other audio state fields before admitting the alternate path. This establishes local control flow and a surviving state update. Audibility and call-site reachability in a live session remain untested.

### The indexed update can still request sound

The decoded direct caller at `00483558` passes the selected value in EAX and the index from `[ESI+4]` in EDX. It skips the call when the value is `-1`. On the indexed path described above, a signed increase invokes `00418930`, which stores the requested value at `0055283c + 4*index`, calls sound dispatcher `004182b0` with request selector `0x31`, then stores the returned value at `00571110 + 4*index`. The caller subsequently updates `00552844 + 4*index`. A decrease updates only that last slot locally. An equal value exits without updating either slot.

The direct-call span `00483553..0048355d` decodes the same way in the hosted original, Modern 1.0.0 and official 1.6.1. The complete helper `00418930..00418981` is byte-identical across those three executables (SHA-256 `f07eaa416ae076d490236cb6d819fb22a6d97e3491b46fb7b21e6bd8eb85aaf9`). Thus a nonzero flag can leave a sound request available on the indexed path. Dispatcher admission and audible playback require separate evidence.

The complete dispatcher `004182b0..004184f0` also matches across the hosted original and all twelve retained Modern releases (SHA-256 `f387050d6242cfc285d844568ae5f2b9a690135b12e3a6fe70eb4eba2aa2c3b4`). At `004182bf` it checks the independent sound-state DWORD `0055290c`. If zero, it returns `-1` without submitting a request. Otherwise it writes the incoming `0x31` to the request DWORD at `004182e0`, computes the remaining fields and calls `004e9ba0` at `004184d7`. It returns that call's result and increments `00552928`. No direct reference to `006fbb54` occurs in this dispatcher. This identifies the local submission gate. Backend acceptance and the sound associated with request `0x31` remain unverified.

### The flag also skips a race-state Pathfinder update

The branch at `0041334a` jumps directly to the epilogue at `004136cb` when `006fbb54` is nonzero. This skips the write to `0055284c` and the conditional calls to the Pathfinder controller setter (`0041352a`), event interrupt (`0041356e`) and pending-event setter (`0041358e` and `004136c6`). The zero route still has independent sound and race-state conditions. See the [Pathfinder helper analysis](detailed-analysis-notes.md) for the three callee contracts at `004e705c`, `004e7208` and `004e70fc`.

Compare PE RVA `0x13336` for `0x395` bytes. The hosted original and all twelve retained Modern releases have SHA-256 `782b537c9f7ffb83e70a42fcb2a421230be89777bab81ada0a51b3b98656f644` over that span. This is a retained branch whose normal configuration input changed in 1.4.0. The selected events and audible results remain untested.

### Music stream storage creation depends on the flag

The default creator at `00410330` and sized creator at `00410370` both return immediately when `006fbb54` is nonzero. They leave the stream pointer at `00552598` untouched. When the flag is zero and the separate audio gate `00552910` is nonzero, both call `004e4790` with EDX `0x4000` and EBX zero, then store its return value. The default request passes `0x4b000` (300 KiB) in EAX. The sized request shifts incoming EAX left by 10, retaining the low 32 bits. These are requested sizes. See the [allocator contract](detailed-analysis-notes.md) for the separate initialization and failure paths.

The combined PE VA span `00410330..0041039f` matches in the hosted original, Modern 1.0.0 and official 1.6.1 (SHA-256 `dfeb82c3809f3b1d8881928d91d9dbd47c93eb4347c9439cdec78e67c68a4c54`). The [configuration change](original-modern-language-table.md#remoteonly-reader-removal-is-dated-131-to-140) therefore removed the normal user-controlled input to these branches while retaining both creators.

### The same flag gates two music cleanup routines

A nonzero `006fbb54` returns before cleanup in both routines. At `00410a40`, the skipped body calls `004e8b60`, `004e7b28` and `004e7388`, updates `005525a0` and conditionally releases the resource at `00570a50`. At `00410aa0`, the skipped body calls the shutdown helper `004e784c`, releases the stream object through `004e4b50` and clears `00552598`. A zero flag still requires the separate audio-state checks in each routine.

The complete range `00410a40..00410acf` has SHA-256 `0950f65a446825273e8918904dd190f1a2328e47eb814158c14b9e8bcdc39fbe` in the hosted original, Modern 1.0.0 and official 1.6.1. This documents the effect of the branch at each cleanup entry. Which resources are live at a given call and how teardown behaves in Wine remain unverified.

### Both start paths update state before testing the flag

In the hosted original and official 1.6.1, the first start path stores a byte to `00552590` at `0041052c` and publishes the selected track ID from EDI to `0055258c` at `00410537`. The nonzero `RemoteOnly` branch at `0041053f` then exits to `004107a7`. Consequently the stored track selection can change even when this path skips stream startup.

The second start path clears `00552590` at `004107f1` before testing the flag. Its rejection at `004107f9` still returns directly in both executables. The epilogue moves from `004109c1` to `00410990` as the start body changes. See the [paired start routines](original-modern-music-start.md) for downstream stream and volume work. These are observed store and branch instructions. Actual stream state and audible playback remain untested.

### Early Modern supplies a relative source music directory

The hosted original, Modern 1.0.0 and official 1.6.1 all push path slot `007a2a34` and format `%s%s` at `0041084c..0041085a`; the preceding branch pushes a name from the table at `005525a8`. In the original installer-record layout that slot is record index 8. Modern 1.0.0 initializes it from zero-based string 5 in the consecutive NUL-terminated defaults at `0053ec2c`, written into 128-byte slots from `007a27b4`. That entry is `.\GameData\Audio\PC\`. Official 1.6.1 also initializes the same slot to a [relative PC audio directory](original-modern-startup-paths.md#original-installer-records-and-final-path-slots).

Thus 1.0.0 changes both the producer of the directory prefix and the filename used for playback. The song path is relative to the process's effective working directory. Later writes and successful file access were not tested.

Across all twelve retained Modern releases, the two argument pushes at `0041084c..00410856` are byte-identical. The initializer tables retain the PC audio prefix at index 5 while changing its spelling:

| Releases | Source table VA | Initialized prefix |
|---|---|---|
| 1.0.0–1.3.1 | `0053ec2c` | `.\GameData\Audio\PC\` |
| 1.4.0–1.5.3 | `0053eb20` | `.\gamedata\audio\pc\` |
| 1.6.0–1.6.1 | `0053f42c` | `.\gamedata\audio\pc\` |

Reproduce by extracting each executable, reading the sixth NUL-terminated string from the listed table and comparing the two pushes. The 1.4.0 table rewrite preserves the music slot address and changes its casing. Behaviour on a case-sensitive host remains untested.

The ten little-endian pointers at `005525a8` resolve to the same ordered stems in the hosted original and all twelve retained Modern EXEs: `home, lost, atla, alpi, home, lost, atla, alpi, empr, chuck`. To reproduce, read 40 bytes at RVA `0x1525a8` and resolve each pointer as a NUL-terminated string using the executable's image base. This preserves the repeated entries at indices 4–7 and the `empr` entry at index 8. The [1.5.3 Random change](#packaged-152-to-153-menu-seed-boundary) changes which existing indices the selector can supply. The stem table itself already contains those names in the original.
