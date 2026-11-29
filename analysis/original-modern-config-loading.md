# Original versus Modern: config.dat load acceptance and reset paths

## Evidence boundary

Static supplied-original/official-Modern comparison; exact executable identities are in the [baseline](original-modern-differences.md). Reproduce with `python3 analysis/scripts/audit_config_loading_difference.py`. The [manifest](evidence/audits/original-modern-config-loading.json) retains matched `00472980` bodies, original timestamp helpers, Modern header/sound-mode helpers, imported API identities and file-backed header bytes. No configuration file/API/game/instruction probes were executed.

This extends [resolution defaults](original-modern-resolution-defaults.md) and [ghost restoration](original-modern-ghost-loading.md). Configuration-header acceptance does not establish complete format compatibility.

## Retained file-load prefix, removed timestamp comparison

Both routines form a path with file-backed **`%sconfig.dat`** and prefix buffer `007a3034`, check the flag at `0055eb2e & 0x20`, check existence and request resource opening. They retain a local handle test and an exact **0x20f0-byte size comparison**. The flag is a load bypass in this path; its other producers/semantics are not inferred from an old command-line name.

Original additionally calls **`00472940`** when the size matches. It obtains time values for the config path and executable path (the latter from GetModuleFileNameA), then calls imported **CompareFileTime** with those two values. A return of -1 becomes helper result 1, which sends the caller to close/delete/reset; result zero allows the read path. The call, not a guessed function label, establishes this time-comparison gate.

Its time reader `004728e0` uses `_lopen`, GetFileTime's last-write output and `_lclose`, with a local zero-handle test and default time bytes. Complete failure semantics are not re-established here. In particular, do not promote this gate to a robust timestamp-validation mechanism without checking the legacy open/error contract.

Modern replaces the size-match timestamp call block with EAX=0 and a jump to the allocation/read path (`00472a22..00472a24`); mismatch still closes/deletes and goes to defaults. There is **no corresponding file-time check in this inspected Modern load path**. The old IAT address `0053448c` now names GetProcessHeap in Modern, so importing old API labels by address would be wrong.

Both allocate/read/copy/free in the remaining sequence. Their local caller does not branch on the read helper's return before copying; full allocation/read failure behavior and complete file-content validation remain outside this chapter.

## Modern header decision tree

After loading, Modern tests globals at `00472aac..00472aea`:

| Condition | Modern action |
|---|---|
| DWORD `006fbb40` differs from **0x20f0** | Call full defaults `00472404`, then header refresh and grouped default helpers |
| Size matches, byte `006fbb45` nonzero | Keep the existing block initially, then refresh header and grouped defaults |
| Size matches, high byte zero, byte `006fbb44` < **6** | Same grouped reset route |
| Size matches, high byte zero, low byte ≥ **6** | Call `00472230`, skip grouped defaults |

Grouped reset route calls header refresh `004723f0`, display defaults `00472d10`, HUD defaults `00485880`, `00472298` and `00472248`. Some fields outside these helpers may remain loaded on the version-only reset route. It is not automatically equivalent to a complete configuration reset.

The accepted version check is a **WORD interpreted as separate bytes**, not an exact DWORD equality against 6. Ordinary values 6..255 with zero high byte follow the accepted route; the code does not reject all unknown future versions. Higher header fields are not validated by these tests.

The retained 1.5.x members use the same low-byte threshold instruction at `00472ac2` after testing AH for zero. The minimum is 4 in 1.5.0 and 5 in 1.5.1 through 1.5.3. It rises to 6 in 1.6.0 and stays there in final. In each reviewed branch, an older version below the receiving build's minimum reaches grouped defaults, including the [menu-sound default of 83](original-modern-frontend-sound.md#separate-slider-and-restore-path). Thus an original version-2 payload that reaches the post-copy checks takes grouped defaults in every reviewed build from 1.5.0 onward. A version-5 payload follows that route in 1.6.0 and final. These are derived outcomes for otherwise admitted headers. No game loaded those files during this check.

For the installed version-6 file sampled in the [frontend sound audit](original-modern-frontend-sound.md), the `0x20f0` size and version 6 satisfy the final post-copy header checks. The supplied original's post-copy span `00472aac..00472ae9` first copies `006fbbf4` to `00552920`, then checks the block size and renderer setting. That span has no version-6 rejection. Reaching it in the original still requires the timestamp gate and successful file access described above. A renderer mismatch can set the original reset flag even when the size matches. This is a conditional static comparison of two loader paths. The original was not launched against the installed file.

`00472230` only checks sound mode `006fbc00==3`; if capability helper `0040faf0` returns zero, it writes zero there. This is a narrow normalization step, not a full migration/validation of every serialized setting.

## Header producer and original reset behavior

Modern file-backed prefix `0055e8a0` contains bytes **`f0200000 06000000 00000000`**. `004723f0` copies those three DWORDs into `006fbb40`; effective values depend on any earlier source writes, which are not excluded here. This establishes the ordinary header template as size 0x20f0, next DWORD 6, then zero. **6 is not the Modern Patch release version.**

Original `004723f0` is a much larger defaults routine, not the same 18-byte header helper. Its file-backed bytes at `0055e8a0` are zero, so those source bytes must not be treated as a matching original template. Original load paths use the larger routine when no file opens or a size/time check fails, also set `0067900c`, and later compare loaded size and renderer type against current `007a3a58`. Modern replaces that sequence with the explicit size/version branching above.

This explains why the ghost wrapper's restored header matters: a ghost-supplied size/version prefix could otherwise route subsequent config loading into default initialization. It does not prove the exact contents or behavior of every original/patch-release ghost file.

## Remaining work

Verified: removed timestamp gate, retained size gate, Modern version-byte decisions and default-helper routing, and the header template/producer. Pending: all field layouts/packing, complete original default implementation, save-file semantics, read/open failures, source-template writes and cross-release compatibility. The [CPU](original-modern-cpu-tier.md), [HUD](original-modern-hud-layout.md) and resolution chapters explain selected reset consumers; they do not make this a complete serialization specification.

## View Angle reset versus accepted-header path

The [View Angle comparison](original-modern-projection.md#view-angle-option-list-and-release-note-correspondence) establishes that selector `006fbc40` changes meaning:0 selects fixed90 in original but Automatic in final Modern. It lies at offset`100h` from the inspected loaded-block destination `006fbb40`. This identifies a field location within the observed memory block, not a complete save-file layout or a proof that every read/copy succeeded.

The config audit now asserts the header decision bytes and direct display-default call. For matching size and version WORD`0006..00ff`, the header route calls the narrow sound normalizer `00472230` and jumps past grouped defaults. Neither that local decision nor the complete normalizer remaps View Angle. Rejected header versions enter grouped defaults; Modern `00472d9a` then explicitly writes selector0, as separately asserted by the projection audit. Size mismatch additionally invokes full defaults before those grouped helpers.

Thus the verified local policy is **accepted-header bypass versus explicit reset**, not an unconditional conversion of old Wide to new Normal. If a successfully copied block supplies ordinal0 and it survives later writes, final Modern interprets it as Automatic; ordinal1 retains the75-degree choice. This conditional consequence does not prove that an arbitrary original file reaches the accepted route, that no other helper migrates fields, or that a real user's setting changed. Full read/copy contracts, original header production, saved-format versions and later writers remain required before claiming cross-version configuration compatibility. No config file or game execution was used.

## Original header initialization narrows the migration example

The original prefix `004723f0..0047242c` sets up a zero-fill of the configuration block, then stores size`20f0` at `006fbb40`. Before the fill, EDI is set to `006fbb44` and ESI to `0055e8b8`. The captured fill adapter `004e0640..004e0658` and its complete nested fill code `004ff4c0..004ff563` do not modify ESI/EDI. Two MOVSD instructions at `0047242a/2b` then copy the eight template bytes into header+4/+8, assuming ordinary clear DF. The audit verifies that this original file-backed template is all zero. This is a different template location from final Modern's `0055e8a0`; treating the two as matching version6 producers would be incorrect.

**Qualification:** this is only a file-backed/unmodified-template counterfactual. The [startup version producer](#original-startup-populates-the-header-template-from-a-version-resource) writes this template before later initialization; zero is not an established ordinary original version. With the template unmodified, this prefix initializes version0. If such a header survives subsequent original initialization, saving and loading intact, Modern's verified decision tree takes the grouped-reset route, which explicitly selects Automatic FOV. It does **not** take the accepted-header bypass considered in the preceding conditional example. This materially limits that example: an original ordinal0 is not evidence of silent accepted-header reinterpretation unless its header also qualifies. The exact reset mechanism can still lead to Automatic, but for a different reason.

The prefix establishes neither every later original header write nor the contents of an actual saved file. Full original defaults, template mutation, save/read contracts and file provenance remain open. This finding is static instruction/data analysis; no config was created, loaded or modified and no new instruction probe was run.

## Save-entry policy: removed flag gate, added header refresh

The audit now compares complete `00472820..004728d3` (179 bytes) in both executables. All differences are confined to the13-byte region `0047282e..0047283b`; the initial14 bytes and remaining152 bytes are identical. Original tests byte `0055eb2e` against mask20h and skips to epilogue `004728ca` when set. Modern replaces that test/conditional jump with a call to its header refresh `004723f0` and eight NOPs.

This is a real policy difference: the inspected Modern save entry no longer honors that local flag as a bypass, and refreshes the three header DWORDs before its remaining admission checks. The retained checks require `006fd3a0 == 0`, a nonzero result from the `20f0h`-byte disk-space check, and `0055e88c == 0` to proceed to copying and writing. The header refresh nevertheless happens before them, so it can mutate memory even on a later no-save return. This is not an unconditional-save claim or proof that all callers ignore the flag.

The identical suffix copies the configuration block to a temporary buffer, clears temporary offset`1860h`, formats `%sconfig.dat`, requests writing through `004eeae0`, then frees the buffer. Equality of this sequence does not establish allocation/read/write success, external helper purity or complete serialized-field validation. In particular, Modern's earlier header refresh means equal copy instructions can copy different header contents. The ordinary template is size`20f0`, version6, third DWORD0; earlier template writes remain unexcluded. No save routine or file API was executed.

The save copy includes the two [mode dimension fields](original-modern-projection.md)
at offsets `16a4h` and `16a8h` and the View Angle selector at
`100h`. At `00472869` ECX is set to `20f0h` and the allocator
at `004e1620` preserves it on ordinary return. With clear DF, the
copy starting at `00472882` transfers all three fields into the
temporary buffer. The subsequent clear at `00472898` touches
only offset `1860h`. This is the byte range passed to the writer
in both versions. It establishes serialization of the current
field bytes, while actual persistence and later field values
remain unverified.


This narrows the migration story further: Modern actively stamps its header on this save entry, rather than relying solely on a first-load reset. The remainder of the original defaults routine and actual saved-file history remain separate unknowns; the prefix evidence above must not be promoted into a whole-lifetime version invariant.

Offset `1860h` in the save buffer maps back to live DWORD
`006fd3a0`, the [playback selector](original-modern-replay-mirror.md).
It is the same field checked at save admission. Both versions
skip the write if that live value is nonzero at the check.
If the write path proceeds, `00472898` explicitly stores zero
in the serialized copy. That instruction does not write to the
live selector. A reconstruction should reproduce both the
admission test and the buffer write. The original reason for
keeping both operations is unknown.

The load-side `20f0h` copy includes this playback field. In final
Modern, the accepted-header path at `00472ac6` calls the sound
normalizer and jumps over the full defaults routine. The loader
body after the copy contains no direct store to `006fd3a0` on
this path. The separate network-related clear at `00472b1f`
targets `006fd50c`. The bad-size route calls `00472404`,
whose initial zero-fill covers playback and whose later store
at `00472442` also addresses it. The version-only reset bypasses
that full fill. This establishes the local reset boundaries.
Transitive writes and eventual playback-state admission remain open.

In the supplied original, full defaults starts at `004723f0`.
It fills the same `20f0h` bytes at `006fbb40` using `004e0640`.
Final Modern moves this fill to `00472404`, then calls its separate
header refresher. Both full-defaults bodies explicitly write
ECX to the playback selector at `00472442` and the session selector
at `00472448`. Final Modern zeros ECX at `00472427` before
`004f2790`, whose ordinary epilogue restores it. The fill and the
later selector stores are thus retained reset mechanisms even
though Modern separates header refresh from full initialization.

## Removed save gate belongs to the original -msdemo flag

The [command-line audit](original-modern-command-line.md#table-contents-change-while-layout-remains) establishes that switch index21 sets bit21 of DWORD `0055eb2c`, equivalent to mask20h of byte `0055eb2e`. The config audit now independently pins slot21 at `0055eb88`: original points to literal `-msdemo`; final Modern points to an empty string. Thus the original save bypass described above has a concrete named-switch producer. Calling it a universal “disable saves” option would overstate its contract: the same bit has multiple consumers, and the name's intended demo-mode semantics are not inferred from its spelling.

The corresponding config-load prefix still checks this byte/mask in both executables. Final Modern therefore removes the named table switch and the inspected save-side gate while retaining a load-side bit consumer. These are three separate facts; the retained check is not proof that an ordinary named Modern command-line argument can set it, and the empty slot does not prove the bit is permanently zero. Alternate writes, empty-argument matching, external mutation and transitive policy remain outside the reviewed path. This distinction matters when reproducing the actual version's behavior rather than simply deleting all code associated with a removed switch.

## Sound-mode identity: D3D/EAX falls back to Stereo

The narrow normalizer now has a verified setting identity. Both descriptors at `00556c08` name `audiomode`, reference the same terminated choice list `00556364`, and store the ordinal at `006fbc00`. IDs155..158 decode in official final English as Stereo, Mono, Dolby Surround, D3D/EAX. Thus Modern `00472230` changes **D3D/EAX (3) to Stereo (0)** when `0040faf0` returns0; it leaves other mode ordinals alone in this body.

Complete capability helper `0040faf0..0040fb0f` is byte-identical between original and final Modern. It supplies EAX`ffffffff` to `004e21b0`, tests returned mask`20000h`, and returns normalized0/1. The audited mechanism is therefore a changed configuration consumer using a retained capability predicate, not evidence that the underlying audio provider itself was replaced. Backend flag production, refresh timing and actual device availability transitions remain unverified.

This supplies partial static support for MP153-010, whose wording describes a previously selected EAX mode becoming unavailable. The accepted-header route demonstrably reaches this normalizer; it is not merely an unused helper or a string match. The historical comparison below dates the introduction to 1.5.3. Other callers, provider/device behavior, audible fallback and original retail label provenance remain open. No audio backend, device or game instructions were run.

### Capability predicate dispatches rather than returning a cached flag

The expanded audit compares complete `004e21b0..004e2221` (113 bytes), identical in both baselines. It lazily installs service pointer `00500c80` at `00a09b08` when zero, calls `004e1dd4`, obtains a value through `004eba70`, and pushes that value to indirect callback `009ef61c`. A zero value from `004eba70` first takes a diagnostic path; whether that diagnostic returns is not assumed universally. The callback result is ORed with`10000h` only when signed-positive, then returned through EAX; ECX/EDX are restored on ordinary return. The existing [capability preservation notes](detailed-analysis-notes.md#audio-capability-query-preservation-refinement) corroborate the register contract.

There is no cached capability-result return in this body: each normal invocation reaches the driver callback. That resolves the immediate cache question but does not prove the provider itself refreshes hardware state or that a device change is detected at a particular time. The service-pointer initialization and diagnostics also prevent treating this query as a proven pure function.

The outer `0040faf0` tests bit`20000h` without separately rejecting negative results. Since the query forwards nonpositive values unchanged, a hypothetical negative callback value containing that bit would satisfy the capability predicate. This is a conditional bit-contract limitation, not evidence that the driver returns such an error or that EAX is misdetected. Required follow-up is the resolved callback's result domain/lifecycle; actual provider testing remains separate. Preserve the bit test rather than silently replacing it with a signed-positive-success test during reconstruction.

## Executable-update deletion: config and both player specifications

The expanded audit now retains complete paired loader `004dc940..004dca4e` (270 bytes), filename builder `004dc800..004dc8af` (175 bytes), and deletion adapter `004e28a0..004e28bb`. This supplies a second caller of the original timestamp helper `00472940`, alongside the config caller already described. No settings file was read, deleted or rewritten during this inspection.

The player loader selects `player1` for input EAX0 and `player2` for EAX1 using file-backed strings `00549784`/`0054978c`; other values leave the local selection null and return. Other early checks remain before file handling. It builds the path, obtains the executable name with `GetModuleFileNameA`, and checks the target's existence through `004e0e60`.

| Existing-file path | Supplied original | Official Modern |
|---|---|---|
| Timestamp admission | `004dc9d5` calls `00472940` with specification/executable paths | Replaced by branch directly to read path `004dc9eb` |
| Timestamp helper returns nonzero | `004dc9e0` calls `004e28a0`, then enters default/rewrite route `004dca37` | This local deletion route is bypassed;30 NOP bytes occupy `004dc9cd..004dc9eb` |
| Other load/default/validation work | Surrounding paths retained | Same bytes outside changed envelope `004dc9c7..004dc9eb` in the complete loader |

The byte-identical suffix at `004dc9eb..004dca4e` in the paired loader
distinguishes three paths. If the call to `004e0fe0` returns zero,
`004dca2e` calls the default helper `004dc670` and exits without
calling `004dca50`. With a nonzero result, the loader calls `004dc8b0`
only if the earlier return from `004e43a0` is signed-positive. It then
calls `004e1890` and tests the low byte returned by `004dc710`. A
nonzero low byte leads to `004dca50`; zero exits directly. The retained
default-and-rewrite entry at `004dca37` calls both `004dc670` and
`004dca50`, which distinguishes it from the zero-result path. These
are local branch contracts. The helper return meanings, on-disk field
validation and write success require separate evidence.

The load-side copy helper at `004dc8b0..004dc932` is byte-identical
in both executables. It selects the same destination buffer for each
player as the save wrapper below. With a non-null source in EDX, a
valid player selector in EAX and a positive byte count in EBX, it
copies 48-byte records. A count below 48 skips copying. After that
first check, `004dc8eb` compares the record's **starting offset**
against the byte count and `004dc8f3` caps the loop at 50 records.
Assuming clear DF, a count of 2,400 therefore copies exactly 50
records, matching the write request. Counts of at least 48 that
are not multiples of 48 can select a final full-record copy beyond
the nominal byte count, subject to the 50-record cap. The helper
alone does not establish which lengths reach it or how the resource
loader sizes its allocation. No malformed files were tested.

The save wrapper at `004dca50..004dcae2` is also byte-identical
across the supplied original and official final. EAX 0 selects the
`player1` name and buffer `008b9200`; EAX 1 selects `player2` and
`008b88a0`. Other selectors exit before filename construction. The
wrapper checks `004721f0` before calling the filename builder, so the
same save instructions inherit Modern's changed prefix. The save path
sets EBX to `0x960` (2,400 bytes) before calling `004dc710`, then passes
the pathname in EAX and the buffer in EDX to the
[resource save adapter](physics-parser-defaults.md) at `004eebb0`.
The wrapper returns the adapter's result. In both binaries, the complete
body of `004dc710` preserves EBX, so the `0x960` set at `004dcac4`
survives that call. The adapter delegates to the byte-identical
`004eeae0..004eeba2`. It saves the count in EBP at `004eeaeb` and,
after a successful open, restores it into EBX for the write call
`004e2e20` at `004eeb4b`. Thus both versions request a 2,400-byte
write. Actual bytes committed to disk and serialized field meanings
remain unverified.

The deletion adapter calls imported `KERNEL32.dll!DeleteFileA` through IAT `005344b0` in both binaries; this is API identity evidence rather than a guessed function name. Combined with the config load comparison, this gives bounded static support for MP100-045: the inspected timestamp-to-executable deletion gates are removed for config.dat and both selected player specifications. It does **not** promise files are never deleted or rewritten: missing-file handling, config size rejection, validation/default routes and I/O failures still exist. Actual update scenarios, file permissions, and helper error contracts remain untested.

Modern 1.0.0 already bypasses both timestamp checks. At
`00472a22` the config loader zeros EAX and jumps to `00472a5b`
instead of using the original timestamp comparison. The player
loader bypasses the timestamp helper and branches to its read path
at `004dc9eb` when the file-existence check succeeds. The 1.0.0
and 1.1.0 EXEs match byte for byte at PE RVAs `72a22h` (7 bytes)
and `dc9c7h` (36 bytes). These local comparisons date both
bypasses. Actual upgrade behavior remains unverified.

A direct byte comparison of the supplied original and the `nfs3.exe`
members of all 11 retained Modern archives (1.1.0 through 1.6.1)
found two changes in the inspected player-file code:

| Address range (end exclusive) | Result |
|---|---|
| `004dc800..004dc8af` | Filename builder matches the original through 1.3.1. The 1.4.0 bytes match every retained later release. |
| `004dc9c7..004dc9eb` | The timestamp-bypass bytes match across all retained Modern releases from 1.1.0. |
| `004dc940..004dc9c7`, `004dc9eb..004dca4e` | Load entry and suffix match the original throughout. |
| `004dc670..004dc710`, `004dc710..004dc7fd`, `004dc8b0..004dc932` | Defaults, validation/refresh and record-copy code match the original throughout. |
| `004dca50..004dcae2`, `004eeae0..004eeba2` | The player save wrapper and shared write-request routine match the original throughout. |

The comparison uses PE-mapped bytes at the listed virtual addresses.
It establishes where the inspected instructions diverge. Other callees,
global initialization and runtime file behavior can still differ.

All 11 retained Modern builds have the same four-byte config bypass
at `00472a22` (`31 c0 eb 35`). It clears EAX and jumps to `00472a5b`.
The skipped bytes have a separate release history. Through 1.4.0,
the skipped code still contains the original reset-flag store to
`0067900c` at `00472a37` and a jump at `00472a59` to `00472aac`.
In 1.5.0 that store is replaced by padding and the skipped block
jumps from `00472a54` to `00472ac8`. Starting in 1.5.3 the target
is `00472acd`. These changes are in bytes skipped by the inspected
entry path, whose bypass destination remains constant. Other incoming
branches to the skipped span were not checked.

The player filename builder changes independently. Original copies prefix `007a2fb4`, appends literal `carspecs\`, the selected player name, then `.spc`, into shared buffer `00564188`. Modern copies prefix `007a30b4`, skips the `carspecs\` append with `JMP 004dc85c` and 37 NOPs, then appends name/extension. The audit verifies all other builder bytes identical. These buffers and unbounded string-copy loops imply shared scratch/length dependencies; reentrancy and arbitrary path safety are not established.

The change first appears in **1.4.0** across the 11 retained release archives. At `004dc809`, 1.1.0 through 1.3.1 load `007a2fb4` and still append `carspecs\`. The 1.3.1 initializer loads its slot table from `0053ec2c` at `004a6f06`, supplying `.\FeData\Stats\` in slot 16 and `.\FeData\Audio\` in slot 18. From 1.4.0 through the final 1.6.1 archive, the builder loads `007a30b4` and skips the append. The 1.4.0 initializer loads its table from `0053eb20` at `004a6ec7`, supplying `.\fedata\stats\` in slot 16 and `.\fedata\stats\carspecs\` in slot 18. The later releases retain these slot values. The initialized relative player path therefore stays the same apart from case across this boundary. This is verified by static inspection of the archived executables.

The final prefix producers are not traced here, so this builder change alone does not prove a root-directory location. Likewise, both config routines using `%sconfig.dat` with prefix `007a3034` does not establish what initializes that prefix. MP100-044's complete config relocation and MP100-046's driver-change reset policy therefore remain separate questions; neither is silently accepted from the timestamp finding.

The subsequent [versioned prefix audit](original-modern-startup-paths.md#config-path-history-root-relative-then-restored) now establishes final default prefixes and the1.1.0→1.2.0 config relocation reversal. This narrows the prefix limitation above for ordinary initialization; later mutation and actual I/O remain unverified.

The [paired startup slot comparison](original-modern-startup-paths.md#original-installer-records-and-final-path-slots) also resolves the original local values. With the inspected `install.win`, original startup writes `.\FeData\stats\` to `007a2fb4` and `.\FeData\config\` to `007a3034`. The original and final builders therefore derive the same relative `FeData\stats\carspecs\player1.spc`, `FeData\stats\carspecs\player2.spc` and `FeData\config\config.dat` under their respective working directories, apart from case. The changed player builder moves the `carspecs\` component into the initialized prefix. A direct immediate-operand scan of the original disassembly found no reference to `007a30b4`, which the inspected installer fills with `G:\FeData\audio\`. An indirect original consumer of that record remains possible. This comparison establishes the ordinary path derivation for the inspected inputs. Actual working directories, reads and writes remain unobserved.

## Renderer-type mismatch no longer requests the original startup reset

The audit now retains paired startup prefixes `004730d0..0047319a` and original saved-type producer `00472e70..00472e88`, alongside the complete config-load bodies. These tie an already observed loader comparison to a concrete graphics-defaults consumer.

Original defaults copy current DWORD `007a3a58` to saved configuration field `006fbc10` at `00472e72`/`00472e83`. On config loading, `00472ad1..00472ae9` compares those DWORDs and writes1 to `0067900c` when they differ. This is a renderer-type mask comparison, not a string comparison of DLL filenames or a complete graphics-device identity check. Same-type DLL changes need not differ under this predicate.

Later original startup performs this conditional chain at `0047316e..0047319a`: require `0055b03c != 0` and `0055e88c == 0`, call `00472fc0`, then test `0067900c`. A nonzero flag causes a store of the current EDX to that cell and a call to graphics defaults `00472d10`. The existing [default-initialization report](original-modern-resolution-defaults.md#original-default-path) documents resulting setting writes and resolution selection. The complete77-byte helper `00472fc0..0047300d` is now retained: it pushes EDX on entry and pops it before its ordinary RET. The caller loaded EDX from `0055e88c` and passed only its zero branch, so the later store clears the flag on ordinary return. Other config-failure paths also set the flag, so it is not exclusively a renderer-change indicator.

Modern's complete load body instead uses the size/version decisions documented above, without that saved/current renderer-type comparison. Its startup path calls `00472fc0` at `0047315b` under its own outer gate, then unconditionally jumps from `00473160` to `0047319a`; `00473162..0047319a` contains56 NOP bytes. It bypasses the original flag test/default call. This is control-flow evidence in the relevant caller, not merely noticing old bytes were overwritten.

Modern also repurposes `0067900c` as the INI `WindowedMode` setting, independently traced in [startup policy](original-modern-startup-policy.md#3-current-settings-exact-defaults-and-immediate-effects). Carrying the original reset-flag name or semantics onto that address would be incorrect. Its final graphics settings can still change through header/version reset, default initialization, mode selection and other paths; this comparison does not promise universal persistence.

MP100-046 gains **partial static support**: the specific original type-mismatch-to-startup-defaults route is removed. All renderer/device changes, later default callers, actual settings survival and v1.0.0 introduction remain unverified. No renderer was switched, no config was written and no target instructions were executed for this audit.

## Removed inline defaults at 00472566: replacement initialization matters

The [bounded default-block audit](scripts/audit_removed_default_block.py) pins
[complete removed bytes and the Modern sound helper](evidence/audits/removed-default-block.json).
It classifies the previously unrouted197-byte outside-function interval
`00472566..0047262b`. Every Modern byte there is NOP. Immediately before it,
original `00472561` calls `00472250`, whereas Modern jumps to `0047262b`.
That call is removed too; it is not part of the197-byte NOP interval.

| Original subrange | Inspected operation | Modern disposition |
|---|---|---|
| `00472566..004725be` | Conditional writes to six profile-header+18h cells, using EBX or literal1 according to `006fbb4c` | Old stores skipped; [HUD defaults](original-modern-hud-layout.md#3-header-default-changes-preserve-offsets-not-guessed-widget-names) separately initialize the headers |
| `004725be..00472611` | Inline audio default constants/selectors | Grouped reset calls sound helper `00472248..00472295` |
| `00472611..0047262b` | Calls `0040faf0`, stores sound mode3 on nonzero or0 otherwise | Modern sound helper retains this capability-dependent choice |

The complete retained capability predicate returns normalized0/1. This matters
because Modern subsequently writes small constants using MOV AL: here the
upper EAX bytes are known zero, rather than implicitly assumed so.

| Destination | Original inline default | Modern sound-helper default |
|---|---:|---:|
| `006fbbe8`, `006fbbf0`, `006fbbf4`, `006fbbf8` |100 |95 |
| `006fbbfc` |127 |108 |
| `006fbbe4` |2 |0 |
| `006fbbe0` |1 |1 |
| `006fbbec`, `006fbbdc` |0 |0 |
| `006fbc00` (audio mode) | Capability ?3:0 | Capability ?3:0 |
| `006fbbd8` |1 | No direct store in this helper |
| `006fd1d0` | No direct store in this block |83 |

These numbers are stored integers, not measured loudness or percentages.
The [frontend-sound comparison](original-modern-frontend-sound.md) establishes
`006fd1d0`'s new slider route; the [music policy](original-modern-music-start.md)
qualifies selection consumers. Missing stores in one block do not prove missing
initialization elsewhere. Modern's grouped reset route is documented above;
this local comparison is not a proof that every caller initializes all fields
or that saved settings are always reset.

**Status:** done for this removed interval's instruction roles, replacement
control transfer and compared sound defaults; verified static evidence.
The [original language mapper `00472250`](original-modern-language-table.md#removed-defaults-time-language-mapper-00472250) is now fully captured and its local contract verified. Full initializer register/data provenance, all
field identities, persistence and audible results remain separate follow-ups.
No game, audio API or instruction probe was executed; executable and saved
Ghidra bytes were preserved.

## Changed audio defaults have named slider bindings

The expanded [default-block evidence](evidence/audits/removed-default-block.json)
retains complete paired audio-menu initializer `00437e00..0043806b` and its
embedded tokens. The five binding regions below are byte-identical between
original and final; the initializer's only changed29-byte region is
`00437e42..00437e5f`, the separate [frontend-sound setup](original-modern-frontend-sound.md).
Thus these names come from code-bound controls, rather than guessing from
neighboring globals or preview sounds.

| Control token | Setting address | Original default | Modern default | Approximate normalized slider position, old→new |
|---|---|---:|---:|---|
| `ASLD_MENUMUSIC` | `006fbbe8` |100 |95 |78.7%→74.8% |
| `ASLD_RACEMUSIC` | `006fbbf0` |100 |95 |78.7%→74.8% |
| `ASLD_SOUNDFX` | `006fbbf4` |100 |95 |78.7%→74.8% |
| `ASLD_ENGINEVOLUME` | `006fbbf8` |100 |95 |78.7%→74.8% |
| `ASLD_SPEECHVOLUME` | `006fbbfc` |127 |108 |100%→85.0% |

The initializer obtains these controls by their tokens, loads their signed
integer settings with FILD, multiplies by binary64 constant `00537600`
(approximately1/127), and supplies the value to slider initialization.
For the sound-effects/engine controls, `00559234` selects between configured
values and separate live values `00552920/24`; the table describes the
configured-default branch. Fractions are arithmetic illustrations rounded to
one decimal, not rendered or executed slider observations. Existing
[slider callback evidence](original-modern-music-start.md#five-audio-slider-callbacks-remove-explicit-truncation)
separately establishes reverse conversion and changed rounding.

The selector change `006fbbe4:2→0` belongs to the independently verified
[`tunenames` race-music list](original-modern-music-selection.md#local-asset-availability-and-title-correspondence),
not an audio-volume field. Keep selector meaning and volume scaling separate.
No loudness, decibels, backend mixing law, successful audio output or universal
configuration-reset behavior is inferred from these stored defaults.

## Media/audio gate snapshots the original remote-prefix classification

The expanded [config audit](scripts/audit_config_loading_difference.py)
retains the original classifier and asserts the producer instructions in
[the manifest](evidence/audits/original-modern-config-loading.json). This
resolves the immediate source of gate **`006fbb54`**, previously observed in
music, movie, title and other admission checks.

| Producer | Original | Final Modern |
|---|---|---|
| Config-load tail | `00472b38` calls `004b62a0`; `00472b43` stores returned EAX to `006fbb54` | `00472b1d` clears ECX; `00472b25` stores zero to `006fbb54` |
| Stored contract |0/1 result of six-byte prefix comparison | Literal0 on this path |

The independently documented [startup classifier](original-modern-startup-requirements.md)
decodes six file-backed bytes `65 58 60 62 67 58` by adding13 modulo256,
producing `remote`. It compares those six bytes case-sensitively against
source buffer `007a26b4`, returning1 on prefix equality and0 otherwise.
Therefore `remote` and `remoteSuffix` satisfy the same local prefix test;
`Remote` does not. These are static comparison examples, not executed inputs.
The gate is a **snapshot of the classifier result**, not a live repeated
inspection of that source buffer at every consumer.

This ties together existing findings without inferring a broader mode name:

- [Removed music wrapper](original-modern-music-selection.md#removed-race-loading-music-wrapper-and-adjacent-shutdown-no-op) skips original loading/polling when the stored classification is nonzero.
- [Idle movie admission](original-modern-idle-movie.md) retains a nonzero-gate rejection in both versions; the ordinary Modern config producer shown here writes zero.
- [Title delay](original-modern-title-delay.md) removes the original gate from its local draw/wait path as part of a separate policy rewrite.
- Other retained audio checks can still inspect this field. A zero producer does not by itself prove successful playback or explain every downstream condition.

**Status:** done, verified static for original classifier-to-field publication
and Modern zero publication. **Still unresolved:** all producer/caller and
lifetime paths for `007a26b4`, later direct/aliased/bulk writes to `006fbb54`, all
config/ghost restoration paths and observed runtime outcomes. Do not rename
this a multiplayer/remote-player or generic audio-disable Boolean from the
literal alone. Nor does this evidence authenticate installation/media origin.
No classifier, file API, game or instruction probe was executed; executables
and saved Ghidra state were preserved.

The selected source writer is now established: the [original installation reader](original-modern-language-table.md#original-installation-reader-also-produces-the-remote-prefix-source) copies its second nonempty processed `install.win` result into `007a26b4`. Actual source contents, failed/long reads and other writers remain unverified.


## Original startup populates the header template from a version resource

**Verified static evidence; done for this bounded producer.** The [audit script](scripts/audit_startup_version_header.py) and [manifest](evidence/audits/startup-version-header.json) bind these findings to the original and official final executable hashes and retain disassembly hashes.

Original `004a38f0..004a39d2` queries version information for the initial filename `nfs3.exe`. If the initial size query fails, it obtains the current module filename and retries. It allocates the reported size, requests file version information, and queries `\StringFileInfo\040904b0\FileVersion`. The original executable's corresponding resource string is **`27, 2.0`**. On the successful query path it copies at most the supplied limit; startup `004a3a56..004a3a60` supplies destination `0055e898` and limit31. A resource in this inspected executable is not proof that a runtime query opened this same file: the initial filename can resolve to a different `nfs3.exe`.

At `004a3a97`, startup calls scanner `004f0548` with format **`%d, %d.%d`** and destinations, in conversion order: local `EBP-10h`, **`0055e8b8`**, **`0055e8ba`**. These last two addresses overlap under a conventional 32-bit integer conversion. The caller rejects a zero result; it does not require exactly three successful conversions. At this initial producer-only checkpoint, scanner widths and overlap effects were pending; the [follow-up below](#scanner-width-and-conditional-version2-header) resolves the plain-decimal store width. Malformed-input and overflow behavior remain pending. This identifies the startup writer; the follow-up below establishes conditional resulting bytes, while real saved-file headers remain unqualified. The follow-up establishes version components2 and0 for successful conversions of the observed string; runtime resource selection remains conditional.

Final Modern replaces the inspected startup read/scan callsite `004a3a56..004a3ab9` with99 NOP bytes. It instead contains file-backed `27, 2.0` at `0055e898` and the distinct header template at `0055e8a0`: size`20f0`, version6, zero. Its unrelated directory helper now occupies `004a38f0`, as documented in [startup paths](original-modern-startup-paths.md). Do not carry the original version-reader identity onto that same Modern address.

**Correction to the earlier zero-template discussion:** eight initial zero bytes at original `0055e8b8` do not establish ordinary startup version0. A concrete producer is now identified. The earlier unmodified-template/reset example remains conditional only. **Next phase:** use the scanner qualification below, then follow initialization order and later header writes before asserting original-to-Modern configuration acceptance. This affects configuration migration/reconstruction semantics; it does not block reference export. No game, scanner, Windows API or instruction probe was executed.


## Scanner width and conditional version2 header

**Verified static store contract.** The extended [audit](evidence/audits/startup-version-header.json) retains original and Modern disassembly for the wrapper and scanner paths. Original `004f0548` builds the argument-list cursor and calls `004f0520`, which supplies string read/unread callbacks `004f04f0`/`004f051c` to `0050c650`. Format decoder `0050c904` resets conversion flags to their low two bits; plain `%d` has none of the `h`, `l`, `L` or `I64` modifiers. Dispatcher `0050c7c4` selects signed base10 parsing through `0050d0f0`.

The ordinary accumulator `0050d35f..0050d38e` uses32-bit multiply/add. After a successful conversion, `0050d4cd..0050d4dc` consumes the next four-byte argument pointer, and **`0050d500` writes a DWORD** through ES. The separate `h` path writes a WORD at `0050d4eb`; it is not selected by this format. Thus the two startup destinations separated by two bytes really overlap; their spacing does not make `%d` a16-bit conversion.

For successful conversions of the inspected resource string `27, 2.0`, the stores are:

| Conversion | Destination | Store |
|---|---|---|
| 27 | local `EBP-10h` | DWORD27 |
| 2 | `0055e8b8` | bytes `02 00 00 00` |
| 0 | `0055e8ba` | bytes `00 00 00 00`, overlapping the preceding store |

With the remaining two template bytes still initially zero and no intervening later writes, the eight-byte template is **`02 00 00 00 00 00 00 00`**. The previously captured default initializer copies this to header+4/+8. Its low version WORD is therefore2, not0 or6, under these stated conditions. If such a header is saved and supplied unchanged to Modern's loader with size`20f0`, version2 fails its minimum6 test and reaches grouped defaults, including the Automatic FOV reset. This is a conditional migration consequence, not an observed save/load session or universal original-file classification.

**Remaining:** actual resource-file selection (initial `nfs3.exe` versus current-module fallback), success/partial-conversion paths, malformed/overflow behavior, initialization ordering, later template/header writes and authentic saved-file provenance. The ordinary integer store width is done; those lifetime/I/O questions remain pending. No scanner or instruction probe was executed, and no C source was reconstructed.


## Version-reader failure gates and string-copy boundary

The [extended static audit](evidence/audits/startup-version-header.json) captures complete copy helper `004e0e30..004e0e59` alongside the reader and scanner. The original reader starts its success flag at0. Zero size after the filename retry, allocation failure, failed version-data/query calls, or zero queried string length return0. After allocation, data/query failures and success reach the free call `004a39c2 ->004f79f0`. The success flag becomes1 at `004a39ac`, before copying; success means this local resource-query/copy path was admitted, not that the string is numerically valid.

The count passed to the copy is unsigned `min(queried length,31)` for this startup caller. `004e0e30` copies until source NUL or count exhaustion, then fills the remaining count with zeros. It **does not append a byte beyond that count**. The original destination's32 file-backed bytes at `0055e898..0055e8b8` are initially zero. Because this call writes at most31 bytes, byte `0055e8b7` remains available as a terminator **if no other write altered it**. The helper alone is not a universal NUL-termination guarantee for arbitrary destinations, and no claim is made about an invalid source pointer or false API length.

The next scanner gate at `004a3a9f` is `TEST EAX,EAX; JNE`: zero reaches the failure handler, while any nonzero result continues. This admits partial assignment counts1/2 as well as3; the scanner also has an EOF-style `ffffffff` return at `0050c8f2`, which this caller would likewise accept if reached. That is a verified caller predicate and scanner return possibility, not a demonstrated malformed-resource execution. Consequently, do not silently replace the original gate with `result == 3` in a faithful reconstruction or assume every admitted path writes both version destinations.

The original imports `GetFileVersionInfoA`, `GetFileVersionInfoSizeA` and `VerQueryValueA` from `VERSION.dll`. All three names and the static `VERSION.dll` descriptor are absent from final Modern's ordinary import directory. Together with the removed callsite and static template, this establishes removal of this static startup dependency. It does not exclude dynamically resolved or external-provider version APIs throughout the process. Remaining lifetime/file-provenance questions above are unchanged. No API, copy helper or scanner was executed.


## Historical version5 to6 resets the changed Frame Size ordinal

The [1.5.3→1.6.0 header/default audit](original-modern-frame-setting.md#historical-config-version5-to6-selects-reset-rather-than-ordinal-conversion) verifies template version5→6 and the matching acceptance-threshold byte. Version5 takes grouped defaults in1.6.0, whose display-default routine explicitly writes Frame Size0. This narrows the ordinal-migration unknown to a conditional reset mechanism, not a tested real-file upgrade or a1→new-value conversion. Actual files, template/later writers and overrides remain unverified.

## The 1.5.0 header gate resets the ordinary 1.4.0 resolution request

The earlier archive members establish a different post-copy policy.
In 1.1.0, `00472ac0` checks the declared block size against `0x20f0`.
A match skips this local defaults call and reset-flag store. The
61-byte span `00472aac..00472ae9` is identical in 1.2.0 through 1.4.0.
In those builds, a size mismatch calls defaults and marks the reset
flag. A size match still marks the flag if the unsigned stored
display request at `006fbc18` is below `0x2710`. Neither prefix checks
the version WORD. The minimum-version reset documented below appears
in 1.5.0. These checks describe the post-copy route. File-time gates,
flag consumers and actual mode selection are separate.

The [resolution format comparison](original-modern-mode-selection.md#150-changes-the-stored-request-format-and-sentinel-trigger)
pins the two packaged executables by SHA-256. Their header and load
paths explain what happens when the ordinary 1.4.0 configuration
reaches 1.5.0:

- In 1.4.0, the file-backed template at `0055e8b8` is
  `02 00 00 00 00 00 00 00`. Default initialization writes size
  `20f0h` and copies the template at `0047242a..0047242c`. The save
  path copies from `006fbb40` at `00472870..0047288b` without stamping
  a new header in its entry prefix.
- In 1.5.0, the template at `0055e8a0` is
  `f0 20 00 00 04 00 00 00 00 00 00 00`. After loading, the branch
  at `00472aac..00472acd` accepts size `20f0h` and version WORD
  `0004h..00ffh`. A matching-size version-2 block reaches the grouped
  reset at `00472acd`. Its display-default call to `00472d10` writes
  a new packed resolution request at `00472dce`, and the loader
  then stamps version WORD 4 at `00472ae1`.

Thus a successfully loaded 1.4.0 block with its ordinary version-2
header takes the reset path and replaces the stored resolution before
reselection. A block bearing an accepted header bypasses this local
reset. The evidence comes from the data bytes and disassembly of those
ranges. Actual save provenance, other writers and live upgrade behavior
remain unverified.

### Later header revisions also reset the packed resolution

The retained release executables match the SHA-256 of the `nfs3.exe`
members extracted from their corresponding archives. Compare the 12
data bytes at `0055e8a0` and disassemble `00472aac..00472aeb` and
`00472d10..00472e70` with `objdump -d -Mintel`. For a successfully
loaded block of size `20f0h`, the checked decisions are:

| Release | Template version and minimum accepted low byte | Reset path | Accepted path |
|---|---:|---|---|
| 1.5.0 | 4 | Display defaults at `00472acd`, then direct version WORD store | Jumps past defaults |
| 1.5.1 | 5 | Display defaults at `00472acd`, then direct version WORD store | Jumps past defaults |
| 1.5.2 | 5 | Header refresh at `00472acd`, display defaults at `00472ad2` | Jumps past defaults |
| 1.5.3 | 5 | Header refresh at `00472ad2`, display defaults at `00472ad7` | Runs the sound normalizer and skips display defaults |
| 1.6.0 | 6 | Header refresh at `00472ad2`, display defaults at `00472ad7` | Runs the sound normalizer and skips display defaults |

Every checked gate also requires a zero high byte. Every checked
display-default path writes a packed request to `006fbc18` at
`00472dce`. Consequently, version 4 enters the reset route starting
in 1.5.1, and version 5 enters it starting in 1.6.0. The latter boundary
also covers the [Frame Size change](original-modern-frame-setting.md#historical-config-version5-to6-selects-reset-rather-than-ordinal-conversion).
The 1.5.1 through 1.5.3 loaders accept ordinary version-5 headers and
skip the local display reset. These branches establish how an admitted
block is treated. Actual files, later overrides, and the selected
display mode were not observed.

### Save-time stamping can change the version of an accepted block

The [1.5.2 ghost fix comparison](original-modern-ghost-loading.md#release-boundary-verified-in-packaged-151-and-152)
dates the switch from a flag gate to header refresh at `0047282e`.
The complete 179-byte save body at `00472820..004728d3` differs only
in those 13 bytes across the retained 1.5.0–1.6.0 executables. In
1.5.2, 1.5.3 and 1.6.0, the call copies three DWORDs from `0055e8a0`
to `006fbb40` before the remaining save checks. Their templates come
from the release table above.

For example, a version-6 block with size `20f0h` passes the inspected
1.5.3 header gate because its version high byte is zero and its low
byte is at least 5. If the save entry subsequently runs with the
unmodified template, it stamps version 5 in memory. A successful
write through that path produces a version-5 header, which enters
the grouped reset on the next load in 1.6.0. The version stamp itself
covers only the first 12 bytes and performs no conversion of the
packed resolution or other payload fields. This is a consequence
of the checked branches and copy ranges. No downgrade or file write
was observed.

### Early Modern version 2 moves from startup stores to file data

The recovered 1.0.0 EXE retains the original config block size
`20f0h` and the two-dword copy from `0055e8b8` at
`0047242a..0047242c`. Its eight file-backed template bytes start
at zero. The 1.0.0, 1.1.0 and 1.2.0 EXEs contain identical stores
at `004a3a43` and `004a3a4c` that write WORDs 2 and 0 to
`0055e8b8` and `0055e8ba`. This produces the version-2 prefix
on the path that executes those stores before the template copy.

In the retained 1.3.0, 1.3.1 and 1.4.0 EXEs, the template already
contains `02 00 00 00 00 00 00 00` on disk and the old same-address
stores are absent. Compare PE RVA `15e8b8` for eight bytes and
RVA `a3a43` for 18 bytes. This dates the change in the initial
source of the version bytes. Actual saved-file headers and later
writes are outside this comparison.

The recovered 1.0.0 post-copy span `00472aac..00472ae9` matches
1.1.0 byte for byte. Both compare the declared size at `006fbb40`
with `20f0h` at `00472ac0`. A match jumps straight to
`00472ae9`; a mismatch sets `0067900c` to 1 and calls defaults.
In this span, the version WORD does not participate in the decision.
The hosted original has a further renderer-identity comparison
between `007a3a58` and saved field `006fbc10` after the size gate.
That comparison is absent from the matched 1.0.0 and 1.1.0 tails.
As documented above, 1.2.0 adds a separate stored-resolution check
and 1.5.0 introduces the version-WORD test. These are bounded
post-copy decisions, independent of the earlier file-read checks.

### The low saved score requests graphics defaults later

For a matching-size block in 1.2.0–1.4.0, the unsigned comparison
at `00472acc` sends values below `2710h` (10,000) directly to the
flag store at `00472adf`. That path skips the general config
defaults call at `00472ada`. A score of exactly 10,000 skips both
operations. The score is the stored scalar request at `006fbc18`,
as described in the [historical mode comparison](original-modern-mode-selection.md#historical131-uses-a-different-scalar-sentinel).

The eventual consumer is the retained startup block at
`0047316e..0047319a`. With `0055b03c` nonzero and abort flag
`0055e88c` zero, it calls the EDX-preserving helper `00472fc0`,
then tests the reset flag. A set flag is cleared with the preserved
zero in EDX and triggers graphics defaults at `00473195`.
The complete 44-byte startup block and 77-byte helper match the
hosted original in all four releases from 1.2.0 through 1.4.0.
The low score therefore requests a deferred graphics reset on this
path. Alternate startup outcomes and actual file upgrades remain open.

### The old reset cell becomes the windowed-mode setting

The 1.5.0 post-copy tail replaces the `2710h` test and deferred
flag store with the size/version gates and immediate grouped
defaults described above. A decoded direct-operand scan of 1.5.0
and 1.5.1 finds one remaining reference to `0067900c`, the
config-loader store at `00472a63`. Neither contains the literal
`WindowedMode` key.

In 1.5.2, the key at `0053edd8` is passed to the integer-profile
reader at `004b56ea` with default zero. The result is stored to
`0067900c` at `004b56ef` and read by display setup at `004b5bd1`.
The old config-loader store still exists in that release. This
dates the selected reuse to 1.5.2 and distinguishes it from the
1.5.0 removal of the deferred reset consumer. Execution ordering
outside the inspected paths and actual windowed presentation
remain outside this check.

The normal 1.5.2 startup sequence calls the INI reader
`004b5580` at `004a3a6f`, then calls the display startup wrapper
`004a3390` at `004a3d6c`. That wrapper calls `004b5b86`.
Its read of `0067900c` at `004b5bd1` writes the Boolean inverse
to `00564390`: zero requests the value 1, any nonzero setting
requests 0. The same initializer calls the config loader at
`004b5ca2` later. Thus the inspected display flag captures the
INI result before the config load can write the shared cell.
Other later reads or writers and actual window creation remain
outside this ordering check.

The 1.5.2 raster setup consumes bit 0 of that display flag at
`0050818a`. A clear bit branches to `00508265` to zero AL.
A set bit loads AL=1. Both routes store it at `009f3d2d`
through `0050819f`. The [window setup trace](original-modern-window-handling.md)
identifies the downstream use of this state byte as the BL input to
the window initializer at `0050844e`. The INI option therefore
feeds an existing window setup input through two Boolean conversions.
Values read on other initializer paths and live window presentation
remain separate.

In the 1.5.2 window code, `004cd946` stores BL to `009f3d2d`.
That address equals context base `009f38d0` plus `45dh`. The
window creation wrapper passes that exact base in EAX at
`004cd4eb` and calls `004cd350`. The callee reads the same byte
at `004cd35d` to select the style branch before CreateWindowExA
at `004cd46e`. A zero byte selects the adjusted client-rectangle
path. A nonzero byte selects origin zero and dimensions from the
system metrics. The [window geometry comparison](original-modern-window-geometry.md)
records the style constants and API arguments. This is the static
link from the saved raster flag to window style selection, conditional
on reaching that creation path with the same context state.

The 18-byte conversion from the INI cell `0067900c` to display
flags `00564390` is byte-identical at each entry below. In 1.5.1
there is no decoded load of the former reset cell into EAX in
display setup.

| Release | Conversion entry |
|---|---|
| 1.5.2 and 1.5.3 | `004b5bd1` |
| 1.6.0 | `004b5bc2` |
| 1.6.1 | `004b5c50` |

The subsequent raster bit test and state publication at
`0050818a..005081a4`, including the zero branch at
`00508265..0050826c`, also match across those four EXEs.
Compare the root archive members at these VAs using
`objdump -d -Mintel`. This verifies that the local Boolean
mapping persists despite relocation. It leaves renderer-specific
presentation and other flag producers outside the comparison.

The legacy store at `00472a63` survives in all four releases
from 1.5.2 through 1.6.1. On the matching-file-length path,
`00472a22` clears EAX and `00472a24` jumps to `00472a5b`,
where the loader proceeds to store that zero to `0067900c`
before allocating the load buffer. This write depends on
the earlier file admission and length checks. It does not
depend on the later declared-size or version checks. A decoded
direct-operand scan in final finds the INI store, the display
flag read and this legacy store. The checked normal 1.5.2
startup already captures the display flag before that zero write.
Other aliases and any effect of rereading the cell after config
load remain outside the scan.

Final 1.6.1 retains the same ordering on the inspected startup path.
Application setup calls INI reader `004b5580` at `004a3e4e`,
then display setup `004b5c00` at `004a3e8d`. The reader's
`004b5702` store supplies the value read at `004b5c50`, and
`004b5c5d` publishes the inverted Boolean to `00564390`.
The display initializer loads the saved configuration only later,
at `004b5d21`. Consequently the legacy clear on the matching-length
config path does not undo the display flag already published by
this initializer. This is a static ordering result for the selected
startup path, independent of successful renderer or window creation.

### Accepted-config audio-mode normalization in 1.5.3

The accepted version-5 config branch in 1.5.3 calls `00472230`
at `00472ac6`. The new 24-byte body at that target has one
direct setting write, to `006fbc00` (audio mode), on the
D3D/EAX rejection branch. It returns before the adjacent
grouped-defaults helper at `00472248`. That separate helper
contains the two music ordinal clears. The capability predicate
at `0040faf0..0040fb0f` matches 1.5.2, where `00472230`
instead enters the grouped audio defaults code.

This dates the accepted-config normalization mechanism for
MP153-010. The normalizer's own instructions leave the saved
music ordinals untouched. Its capability call can dispatch to
the audio backend, so indirect effects and actual device
availability remain outside this static check.


### Early audio defaults are removed from the broader initializer in 1.5.3

In 1.5.2, `00472561..00472573` seeds registers and jumps to `004725f2`. That local block stores 1 to `006fbbe0` and `006fbbd8`, 2 to the race-music ordinal `006fbbe4`, and 0 to `006fbbec` and `006fbbdc`. It also calls `0040faf0` and stores audio mode 3 or 0 based on the result. In 1.5.3, the entry at `00472561` jumps directly to `0047262b`, and the 57-byte block at `004725f2..0047262b` becomes NOPs.

The separate grouped-reset helper at `00472248` retains the local audio-mode choice, sets `006fbbe0` to 1 and clears `006fbbec` and `006fbbdc`. It also clears the race-music ordinal to 0 and contains no direct write to `006fbbd8`. These observations explain the 75 differing bytes in the broader initializer at this release boundary. Both builds first zero-fill the `0x20f0`-byte block at `006fbb40` via `00472407..00472418`. The field is at offset `0x98`, so this call clears it. The 1.5.2 inline default subsequently writes 1. The 1.5.3 initializer skips that write, and its accepted-file copy can still populate offset `0x98` from disk. An instruction-operand search for the exact address in both archived EXEs finds two direct stores in 1.5.2 (the default and the [race tune assignment](original-modern-music-selection.md)) and none in 1.5.3. The explicit initialization therefore changes from clear-then-set to clear without a corresponding direct store. This check leaves computed writes and the field's complete semantic role unresolved.

### The capability mask test also accepts certain DLL error results

The bundled sound DLL's capability export at RVA `0x1428`
has concrete negative-result paths. A failed capability method
call at RVA `0x1477` takes the path assigning −1 at `0x1482`.
The creation-call result branches at `0x14e5..0x150b` can
assign −10 or −18. These paths converge on the store at
`0x14bf` and return the assigned value. The game-side wrapper
passes such nonpositive values through unchanged, and the
outer predicate tests bit `0x20000`. All three negative values
have that bit set, so under these failure paths the predicate
would report the bit present and the saved EAX ordinal would
survive. This is conditional static behavior. The underlying
API failures and subsequent audio initialization were not observed.

Reproduce by resolving `_iSNDdirectcaps@4` in the paired sound
DLLs and disassembling the result paths, then following
`004e220a..004e2221` and `0040faf0..0040fb0f` in the game EXE.

The 24-byte normalizer at `00472230`, the 31-byte predicate
at `0040faf0` and the seven-byte accepted-header call and
jump at `00472ac6` match across 1.5.3, 1.6.0 and 1.6.1.
Compare those PE ranges in the three archived executables to
reproduce. The local bit test therefore retains the same handling
of negative values through final. The receiving header minimum
rises from 5 to 6 in 1.6.0, so an otherwise valid version-5 file
takes the reset route there instead of reaching this branch.

The separate sound-start path performs a signed check. If the
capability callback returns any of these negative values at
`004e22a9`, the branch at `004e22b1` skips the backend start
call at `004e230f` and records the error at `009ef60c`. The
14-byte query/branch block, six-byte start call and 20-byte
error return block at `004e235a` match the hosted original
and all twelve retained Modern releases. This confirms that
a negative result can preserve the EAX selection in the saved
configuration check while a separate start attempt skips the
audio backend on the same result. The two paths can issue
separate queries. No shared runtime result is assumed.

### Fog and Rear View Detail in the 1.5.0 config block

The 1.5.0 save routine copies `0x20f0` bytes from `006fbb40` into the temporary file buffer at `0047287e..0047288b`. That places the Fog selector `006fd1d4` and Rear View Detail selector `006fd1d8` at file offsets `0x1694` and `0x1698`, respectively, as little-endian DWORDs. The explicit buffer clear at `00472898` targets `0x1860`, outside both fields. The reader copies the data back to the same base at `00472a94` onward. After acceptance of a `0x20f0` header with version WORD `0004..00ff`, the jump at `00472ac6` skips the grouped defaults. These are static copy and acceptance rules. They do not establish a successful save, a particular value in an installed file, or preservation by later [menu capability and Cancel handling](original-modern-graphics-menu-transition.md#the-two-fog-cancel-paths-already-differ-in-150).

The installed original `nfs3_org.exe` also saves the full block from `006fbb40`, so the same two file offsets exist in its serialized layout. Its initializer zero-fills the entire block at `0047240e`, covering both cells. A decoded direct-operand search with `objdump -d -Mintel` found no explicit references to `006fd1d4` or `006fd1d8` in either the installed original (SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`) or retained 1.4.0. Thus the save layout alone supplies no evidence that an original file carried Fog or Rear View Detail settings at those offsets. Bulk copies and computed writes can still affect the bytes. An accepted old file may supply values there without having authored them as those options; actual contents and later initialization need separate checks.

The load branch determines whether the serialized selectors reach the next stage or are replaced by graphics defaults. The retained version thresholds imply the following for a successfully copied, correctly sized block:

| Saved version WORD | Keeps the loaded selectors through the local header decision | Runs grouped defaults |
|---|---|---|
| `0004` | 1.5.0 | 1.5.1–1.6.1 |
| `0005` | 1.5.0–1.5.3 | 1.6.0–1.6.1 |
| `0006` | 1.5.0–1.6.1 | None in the checked series |

The accepted branch from 1.5.3 onward calls the narrow sound normalizer before skipping the graphics defaults. The rejected branch calls the display initializer, whose 27-byte tail at `00472e02..00472e1d` matches in every retained 1.5.0–1.6.1 EXE. That tail replaces Rear View Detail with its tier-table value and Fog with the raw EAX value from mode selection. The adjacent fog table load is into EDX and does not supply the Fog store. See the [default producer trace](original-modern-resolution-defaults.md) for the register evidence. This is a version-dependent overwrite of both selectors. Later menu gates and successful disk I/O are separate from this local decision.

A read-only check of the installed `FEDATA/CONFIG/config.dat` found a file length and declared size of `0x20f0`, version WORD 6, Fog DWORD 1 (On), and Rear View Detail DWORD 0 (High). The installed Modern executable's copy/header window `00472a94..00472aea`, sound normalizer `00472230..00472248` and save routine `00472820..004728d3` match official 1.6.1 byte for byte. If this file is selected and successfully read, its header takes the accepted route and the local graphics defaults are skipped. This is an installed-file observation and a static branch match. It leaves save provenance, effective driver capability and live rendering unverified.

The same installed profile requests `ThrashDriver=nglide` in `nfs3.ini`. Its `drivers/nglide/thrash.ini` specifies `File=voodoo2a.dll`, `Type=voodoo` and `FogSupport=1`. Thus the saved Fog value and the requested renderer's initial support value are both 1 if the files are successfully read. The installed and official 1.6.1 EXEs match in the reader window `004b597b..004b599e`, support-trial window `004b5ba0..004b5bd2` and context helper `00431c1c..00431c33`. The trial at `004b5bc7` can still clear support, and the context helper intersects the resulting support with the live option and scene context. These are inputs to the reconstruction contract. Successful provider loading, the live trial result and visible fog remain unverified.
