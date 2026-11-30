# Environment grid: admission policy, renderer mask and vector argument

## Evidence boundary

[The static audit](scripts/audit_environment_grid_difference.py) verifies both pinned executable hashes, three complete same-address function envelopes and the complete new Modern admission helper. [Its manifest](evidence/audits/environment-grid-difference.json) retains span hashes and disassembly locations. No environment, game or instruction probes were executed.

| Saved Modern entry / label | Complete envelope, exclusive end | Difference |
|---|---|---|
| `00479500` BuildPairedNineVectorStrips | `00479500..00479671` (369 bytes) | One binary32 argument 4.0→3.5 |
| `0047a190` DispatchGatedEnvironmentGridWithAuxiliaryPass | `0047a190..0047a1e8` (88 bytes) | Inline gate replaced by helper call |
| `0047b850` BuildEnvironmentGridQuadCommandChain | `0047b850..0047ba68` (536 bytes) | Byte TEST mask `40h`→`50h` |

The matched envelopes include internal NOP gaps. Names are saved analysis labels. Original bytes at new helper `0047b380` are retained only as a same-address witness, not asserted to be its functional counterpart.

## Dispatcher changes its exact admission predicate

Original `0047a1a4..0047a1b2` skips the grid when DWORD `006fbc2c == 1` or incoming context DWORD `[EDX] == 1`. Otherwise it calls grid builder `0047b850`, then optionally calls auxiliary routine `004946e0` when `0055d260` is nonzero.

Modern replaces that inline block with a call to `0047b380`, testing its Boolean return. The complete helper `0047b380..0047b39f` returns 1 precisely when:

`006fbc2c == 0 && (context_tag != 1 || 006fd1d8 == 0)`

Otherwise it returns 0. Consequently:

| Input class | Original | Modern |
|---|---|---|
| `006fbc2c=0`, tag other than 1 | Admit | Admit |
| `006fbc2c=0`, tag 1, `006fd1d8=0` | Skip | Admit |
| `006fbc2c=0`, tag 1, `006fd1d8!=0` | Skip | Skip |
| `006fbc2c=1` | Skip | Skip |
| Other nonzero `006fbc2c`, tag other than 1 | Admit | Skip |

The [night-lighting comparison](original-modern-night-lighting.md) and related settings research establish `006fd1d8=0` as the High rear-view-detail ordinal. The helper's exact predicate is verified independently of assigning a universal semantic meaning to context tag 1 or the other admission field. No input-range validation is added here.

Both versions retain the skipped-path tick copy `007d3684`→`0055d154`, optional auxiliary call and the `00479ed0` call placement controlled by `0055d2a4`. The first 20 dispatcher bytes and all bytes from `0047a1b2` onward are identical. Modern's saved union omits one NOP at `0047a1b1`; the full 88-byte envelope includes it.

## Grid renderer mask admits another renderer type

At `0047b8f4`, the only grid-builder edit changes `TEST BYTE [007a3a58],40h` to mask `50h`. The following zero branch still skips to `0047b91b`, and every other byte in this 536-byte function remains identical. This is the same OR-of-bits policy as the [eleven grouped effect-rendering changes](original-modern-effect-renderer-masks.md): bit `10h` alone now admits the block, while original required bit `40h`. Existing loader evidence maps configured type prefixes `d`→`40h`, `v`→`10h`; this is not validation of particular DLL output.

Other branch conditions still apply before the test. This local mask expansion does not establish that every grid command is generated or that every renderer gets identical output.

## Vector helper changes one floating-point argument

At `0047954c`, original pushes bits `40800000` (4.0); Modern pushes `40600000` (3.5). This argument reaches retained call `004e0050` at `00479559`, alongside local vector pointers and EAX=1. All other bytes in the 369-byte caller are identical.

The verified change is a numerical argument decrease of 0.5, not merely constant relocation. The parameter's complete units and effect require the callee contract and caller/resource context. It is not labelled a geometry-width, brightness or timing change on the basis of one immediate alone.

## Reconstruction and follow-up

**Bounded work status: done for the listed code differences. Confidence: verified static predicates, bytes and argument values.** Preserve zero-versus-one distinctions, all other nonzero values, skipped-path tick publication, bit-mask OR semantics and the exact binary32 argument. Do not silently normalize malformed settings to Boolean values.

**Pending:** complete context/setting producers, the vector callee's parameter semantics, all caller cadence, renderer command data and visual behavior. These affect interface/data reconstruction and runtime validation. No executable bytes, Ghidra state or maintained C were changed.

### Mirror admission dates to Modern 1.5.0

The 31-byte helper at PE RVA `7b380h` and 39-byte dispatcher
window at RVA `7a1a4h` match the final EXE in all six retained
releases from 1.5.0 onward. In the hosted original and 1.0.0–1.4.0,
the dispatcher window instead matches the original inline gate.
The original bytes at the helper address are simply an
address-aligned comparison.

This dates the environment-grid path's mirror admission to
1.5.0, with Horizon Detail ordinal 0 and Rear View Detail
High on that branch. The change is separate from the
[vehicle-lighting admission](original-modern-night-lighting.md#medium-first-admits-mirror-vehicle-lighting-in-152).
The grid gate alone does not identify which visible weather
effects the grid supplies or whether they draw in a live race.

### 1.5.0 reduces an offset used to build the projected strips

The retained 1.4.0 and 1.5.0 EXEs differ at exactly one byte in `00479500..00479671`, at `0047954f`. Thus the 4.0→3.5 argument change is dated to the release that advertises the wide-angle horizon fix. The grid quad builder `0047b850..0047ba68` already uses mask `50h` in 1.4.0 and matches 1.5.0 byte for byte.

In the strip builder, `0047953d` subtracts the vector at `[EBP-5ch]` from the one at `[EBP-44h]`, storing the difference at `[EBP-20h]`. The [vector scaling helper](detailed-analysis-notes.md) at `00479559` scales the difference into `[EBP-14h]`. Calls at `00479566`, `00479579` and `0047958c` subtract that scaled vector from three local points. The shifted points feed the later nine-sample strip calls, including `00479620`. For the same incoming vector, 1.5.0 shortens that initial offset by one eighth before rounding. The later call at `004795c8` still scales by the separately computed value at `[EBP-8]`.

This establishes a geometry change at the right release boundary. Attribution to [MP150-007](original-modern-projection.md#the-150-wide-angle-edge-glitch-remains-unattributed) still requires showing that the affected strips draw the horizon edge in the reported view. No frame or live command list was observed.

The changed offset reaches actual strip draw commands. In both historical builds, the scene pass tests the parsed horizon configuration field `0055d160` at `0047a932`, calls `00479b90` when the field is nonzero, and reaches the changed geometry helper at `00479be8`. The [setup and resource comparison](setup-normalizer-gameplay-domain.md#observed-consumer-and-capacity-relevance) traces the emitted quad's texture pointer to the environment strip table. Both call sequences and the parser store at `004787e8` are identical across 1.4.0 and 1.5.0. This connects the numerical change to a horizon-configured rendering pass. The changed multiplier has no local Wide-only guard, so a visible effect specific to Wide could depend on which vertices reach the screen edge. The exact visible contribution still requires comparing the same track, view, and frame.

The positional field at `004787e8` corresponds to the installed HRZ label **Has a pixmap**. The parser reads the two fields stored at `0055d158/5c` (Black Horizon and Mirror Flag), then the radius and rotation before writing the next integer to `0055d160`. A read-only label census of `GAMEDATA/TRACKS/TRK*/*.HRZ` found 28 files with value 1 and eight with value 0. All four variants of `TRK002` and `TRK006` have value 0. All four variants of the other seven tracks have value 1. For a controlled comparison, `TRK000/3TR00.HRZ` is a positive case for the textured strip pass and `TRK002/3TR02.HRZ` is a negative control for that pass. These are file and parser observations. Actual runtime file selection and subsequent draw admission remain unverified.

The pixmap-disabled tracks only control for the optional `00479b90` pass. The two other direct callers of the changed geometry helper are at `004796cb` and `00479a03`. Both are reached from the ordinary scene branch at `0047a90e` and `0047a92d`, before it checks Has a pixmap at `0047a932`. Their respective quad-command allocation sites are `00479814` and `00479b4b`. The caller ranges `00479680..00479850`, `004799d0..00479b90` and the dispatch window `0047a8fe..0047a942` match byte for byte across 1.4.0 and 1.5.0. A pixmap-disabled track can therefore still exercise the 4.0→3.5 change through these passes. To isolate the multiplier in a frame comparison, distinguish the three submitters by call site and hold the track and view constant.

All three strip submitters call the shared projector at `00479370`. Its full `00479370..004794fc` body matches between 1.4.0 and 1.5.0. It writes projected coordinates into 32-byte vertex records and publishes one outcode byte per vertex. For ordinary nonnegative finite screen coordinates and a passing depth test, bits `1/2` mark X below/above the bounds and bits `8/4` mark Y below/above. Depth rejection writes `10h` instead. The bounds are the binary32 endpoints set at `004bf1e8/1f0/1f8/205`, including through the [physical clip wrapper](original-modern-projection.md#the-game-sends-the-physical-viewport-to-the-renderer-clip-call) at `004becbf`. That bound setter also matches through its return. Thus the altered strip inputs reach a retained projection and outcode calculation using physical clip bounds. This confirms an available route for edge coverage to change without a rewrite of the clip tests. Observing a changed vertex or outcode for an actual Wide frame remains pending.

### Original and Modern release history

The hosted original and all twelve retained Modern executables form two exact byte groups for each of the following complete ranges. The installed `nfs3_org.exe` (SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`) independently matches the hosted original in both ranges below and the dispatcher at `0047a190..0047a1e8`. This establishes agreement for those three routines. The installed backup has separate provenance.

| Range | Hosted original | Modern 1.0.0–1.4.0 | Modern 1.5.0–1.6.1 |
|---|---|---|---|
| Strip builder `00479500..00479671` | 4.0, span SHA-256 prefix `636b5c66917e` | Same as original | 3.5, `ac0bd4b558fb` |
| Grid quad builder `0047b850..0047ba68` | Mask `40h`, `fc724009e806` | Mask `50h`, `f0ed8d5fd869` | Same as 1.0.0 |

Reproduce by extracting `nfs3.exe` from `history/nfs3_orig.7z`, the eleven `history/nfs3_modern_patch_v*.7z` archives, and the final `nfs3_modern_patch.7z` under `analysis/captures/modern-differences/upstream/`. Read the corresponding PE RVA ranges and compare the complete bytes. For reconstruction, retain 4.0 for the hosted original strip behavior and use 3.5 for the final Modern behavior. The grid renderer admission diverges earlier and can be selected independently.

The installed Modern `nfs3.exe` (SHA-256 `2a20f80465ed53d320f1a6f41c9dde2c07de0bc5525af1f23f8e6aff3e6181fb`) matches official 1.6.1 (SHA-256 `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`) byte for byte in the two builders above, the dispatcher `0047a190..0047a1e8`, the gate helper `0047b380..0047b39f`, and the projector `00479370..004794fc`. A local run can therefore exercise the verified Modern implementation in these spans. To date the visual change to 1.5.0, compare the archived 1.4.0 and 1.5.0 builds under matched conditions.

Run this read-only check from the project root with Python 3, `pefile` and `7z`. It verifies all three routine histories together and compares each span byte for byte.

```python
from pathlib import Path
import subprocess

import pefile

upstream = Path("analysis/captures/modern-differences/upstream")
history = upstream / "history"
archives = [
    history / "nfs3_orig.7z",
    *sorted(history.glob("nfs3_modern_patch_v*.7z")),
    upstream / "nfs3_modern_patch.7z",
]
spans = [(0x79500, 369), (0x7B850, 536), (0x7A190, 88)]
rows = {}
for archive in archives:
    raw = subprocess.check_output(["7z", "e", "-so", str(archive), "nfs3.exe"])
    pe = pefile.PE(data=raw)
    rows[archive.name] = tuple(pe.get_data(rva, size) for rva, size in spans)

original = rows["nfs3_orig.7z"]
first = rows["nfs3_modern_patch_v1.0.0.7z"]
cutover = rows["nfs3_modern_patch_v1.5.0.7z"]
assert len(rows) == 13
assert first[0] == original[0] and first[1] != original[1]
assert first[2] == original[2]
assert cutover[0] != first[0] and cutover[2] != first[2]
assert cutover[1] == first[1]
for archive in archives[1:-1]:
    version = tuple(map(int, archive.stem.rsplit("_v", 1)[1].split(".")))
    assert rows[archive.name] == (first if version < (1, 5, 0) else cutover)
assert rows[archives[-1].name] == cutover
print("Verified three routine histories across 13 archives.")
```

The 369-byte span at `00479500..00479671` matches the supplied original in every retained release through 1.4.0. Every retained release from 1.5.0 through 1.6.1 differs from the original only at `0047954f`, the byte that reduces the offset multiplier to 3.5. Reproduce by comparing 369 file-backed bytes at PE RVA `0x79500` in each extracted executable. The [asset comparison](setup-normalizer-gameplay-domain.md#local-horizon-assets-match-the-backup) separately found identical installed and backup horizon files and no loose horizon files in the patch archives. This isolates the verified offset change to executable code. It leaves attribution of the visible Wide edge fix conditional on a controlled rendering comparison.

The full 396-byte strip projector at `00479370..004794fc` matches the original in all twelve retained Modern builds. The separate 536-byte environment-grid quad builder at `0047b850..0047ba68` differs in every Modern build only at the renderer-mask byte `0047b8fa`, so its `0x40`→`0x50` change was already present in 1.0.0. Compare the byte ranges at PE RVAs `0x79370` and `0x7b850` in the extracted executables. This separates the early renderer admission change in the grid builder from the 1.5.0 geometry offset. The projector can still receive different vertices or clip bounds.

The grid dispatcher’s admission rewrite also lands in 1.5.0. The 88-byte dispatcher at `0047a190..0047a1e8` matches the original through 1.4.0, then matches final in every retained release from 1.5.0 onward. The 31-byte span at `0047b380` follows the same boundary, with the final helper appearing there in 1.5.0. This dates the rear-view-detail exception separately from the earlier 1.0.0 renderer-mask widening. Reproduce by comparing the two spans at PE RVAs `0x7a190` and `0x7b380` in each extracted EXE. The shared date with the strip-offset change establishes chronology. Whether the two edits affect the same visible artifact remains open.

The grid dispatcher receives the same viewport context used by the [night-lighting pass](original-modern-night-lighting.md#context-producer-optional-mirror-setting-gated-pass). The viewport wrapper writes its pass tag to the first DWORD at `007a3d14`. Both scene branches pass that address in EAX to `004782e0` at `004bc1c7` or `004bc1de`. The call at `004782ef` forwards it to `0047a880`, which saves it in ESI and passes it to the grid dispatcher at `0047a926`. The original and final match in the four local forwarding spans `004bc1bd..004bc1e3`, `004782e0..004782f4`, `0047a880..0047a88e` and `0047a924..0047a92b`. Thus the optional mirror-setting-gated pass supplies tag 1 on this route. The 1.5.0 rule can admit it when the grid-disable field and rear-view-detail ordinal are both zero. Actual draw commands still depend on the subsequent grid and renderer checks.

The Horizon Detail descriptor at `0055671c..00556730` and its choice list at `0055624a..00556252` match in the original and 1.6.1. The list contains IDs 187, 185 and 229 in that order, followed by zero. The final English resource maps them to High, Low and Off, respectively. For those ordinals, the original dispatcher rejects Low (1) and a mirror tag of 1. An incoming Off (2) on the nonmirror path passes this local test. The 1.5.0 rule rejects both Low and Off, and allows the mirror exception only with Horizon Detail High. This describes admission at the inspected dispatcher. Whether an Off setting reaches it in ordinary play depends on upstream gates. [Descriptor and label evidence](original-modern-resolution-defaults.md#named-graphics-defaults-and-the-limits-of-automatic-high-settings)

On the traced scene path, Horizon Detail Off is intercepted upstream. At `0047a8fe`, a value of 2 takes the jump at `0047a90a` to `0047a954`, bypassing the grid dispatcher at `0047a926` as well as the three strip calls in that block. The 68-byte span `0047a8fe..0047a942` matches the original in all twelve retained Modern EXEs. Thus Off already bypasses these calls in the original scene path, despite the inner predicate accepting value 2 in isolation. The new High rear-view exception affects the branch that actually reaches the grid dispatcher. Indirect callers and the effects of the remaining scene stages remain outside this check.

The Off jump still reaches `00479100` from `0047a954`. The helper requests a 16-byte command slot and, when the allocation succeeds, writes WORD type 5 at offset `0x04`, DWORD 4 at `0x08`, and the value from `007a3a60` at `0x0c`. Both the 22-byte exit at `0047a954..0047a96a` and the 92-byte helper at `00479100..0047915c` match in the supplied original and final executable. The branch therefore bypasses the strip and grid calls while retaining this command path. The runtime command consumer and visual effect were not measured.

The type-5 command joins the ordinary scene command chain. After a successful allocation, `004bbf80` publishes the command as head if `007a3d0c` is empty, or links it from the previous tail otherwise. It then stores the command as the new tail at `007a3d08`. The export helper `004bbfc0` clears the tail link when present and copies the head/tail pair to the caller’s buffer. Both bodies match the original through their returns at `004bbfb9` and `004bbff0`. This verifies how the Off branch’s remaining command enters the scene chain. Its backend effect still requires identifying the type-5 consumer.

The command walker dispatches type 5 through slot `005f0794` at `00434979`. The initializer at `00434870` sets that slot to `00434850` on each of its three renderer branches. The handler loads selector and payload from offsets `0x08` and `0x0c`, calls the cached renderer setter at `00431900`, then returns the next link. The Horizon Detail Off command therefore requests selector 4 with the value captured from `007a3a60`. On a cache miss, the setter updates `00554e64` and calls the renderer export at `004319fe`. The initializer, handler and selector-4 arm match between the original and final EXEs. The driver-specific effect and whether a given call misses the cache remain separate.

In the hosted reference and final DX5 drivers, selector 4 takes the same branch at `60002f8c`. Payload zero requests device states `0x0e=0`, `0x07=0` and `0x17=8`. A nonzero payload branches to `60003141` and requests `0x0e=1`, `0x07=1` and `0x17=4`. Both issue the three requests through `60004f64` and return their local success value without testing each request result. This resolves the DX5 device-state requests behind the retained Horizon Off command when the executable forwards it. Device acceptance and other backends remain outside this check. [Paired DX5 dispatcher disassembly](evidence/audits/dx5-reference-final.json)

Both selector-4 arms and the state adapter match the hosted reference in all twelve retained DX5 drivers. Verify bytes at RVAs `0x2f81..0x2fc6`, `0x3141..0x3173` and `0x4f64..0x4fb4` in the archived DX5 members. The legacy Direct3D declarations identify the requested state IDs as depth writes (14), depth buffering (7) and depth comparison function (23). The verified command therefore reaches the same depth-state request code throughout the retained DX5 history. [Microsoft legacy Direct3D declarations](https://github.com/microsoft/win32metadata/blob/main/generation/WinSDK/RecompiledIdlHeaders/um/d3dtypes.h)

### DX7 depth-state requests in 1.6.0 and 1.6.1

In both retained DX7 drivers, `_THRASH_setstate@8` masks the selector to its low WORD, maps 4 to index 4 via the byte table at `60006aec`, and dispatches through `60006a44` to `60005092`. A zero DWORD at `6005aaf4` causes an immediate zero return. Otherwise the payload controls the ordered requests below. The comparison value **C** is the DWORD read from `600170d4`.

| Payload | Ordered Direct3D state requests through `60008a10` | Handler return |
|---|---|---|
| 0 | Depth writes 0, depth buffering 0 unless `[60058d78] == 13`, depth comparison 8 | 1 |
| 1 | Depth writes 1, depth buffering 1, depth comparison C | 1 |
| 2, `[6005ab08] != 0` | Depth buffering 1, depth writes 1, depth comparison C, depth buffering 2 | 1 |
| 2, `[6005ab08] == 0` | Depth writes 1, depth buffering 1, depth comparison C | 0 |
| Other | None | 0 |

The DX7 payload-2 fallback still issues three state requests before returning zero. The handler ignores individual adapter results. The return-1 paths also call `60001e70` with the original selector and payload before returning. The DX5 handler above treats the payload as zero versus nonzero, while DX7 distinguishes 0, 1 and 2 and applies additional guards.

Reproduce by comparing the two [hash-pinned DX7 package members](original-modern-state14.md#coupled-state21-fog-mode-and-enable-policy-in-dx7) at PE RVA ranges `3ca0..3d64`, `5092..518c`, `5dcf..5ddf`, `6a14..6a33`, `6a44..6a48`, `6af0..6af1` and `8a10..8a47` (hex, end exclusive). All seven spans match byte for byte. This establishes identical dispatch and request code over this release boundary. Live device acceptance, the payload selected by an actual Horizon Off frame, and whether that request bypasses the game-side cache remain unverified.

### Where the Horizon Off payload comes from

The retained type-5 command copies a renderer-state DWORD, so Horizon Detail Off does not itself select depth payload 0. The decoded direct stores to `007a3a60` have these inputs:

| Source | Hosted original | Modern 1.6.1 |
|---|---|---|
| Renderer setup clears the DWORD | `004b5a7d` | `004b5a99` |
| Renderer setup writes 1 | `004b5bc5`, `004b5c45`, `004b5d34` | `004b5b19`, `004b5b82` |
| Renderer setup writes 2 | `004b5db4`, after a direct selector-4 request with payload 2 | No decoded direct literal-2 store |
| Shared state refresh at `00431b40` | Copies `007a3a68` when `006fbc34` is nonzero, otherwise writes 0 | Same instruction bytes and rule |

A display-mode path also changes the refresh source `007a3a68`. The original at `004bf085..004bf0b1` normalizes the local at `[ebp-4]` to 0 or 1, stores it there and forwards that result to the selector-4 setter. Modern 1.6.1 computes a 0/1 local with signed `2 <= [esi+0x18]` at `004bef02..004bef10`. After a successful display call at `004bef24`, it publishes the local to `007a3a68` and forwards it to the same setter at `004bef42`.

Reproduce with `objdump -d -Mintel` on the hosted original and packaged 1.6.1 EXEs. Filter decoded operands for `0x7a3a60` and `0x7a3a68`, then inspect each store's incoming value. This establishes a startup producer for payload 2 in the hosted original that the final setup lacks. The direct-store census cannot rule out indirect writes, and the observed payload still depends on the renderer branch and the last refresh before command allocation.

The startup change first appears in **Modern Patch 1.4.0**. The original's setup jump table at `004b5994` sends renderer indices 7 and 8 (both `powervra.dll`) to `004b5d65`. That path requests selector 4 with payload 2 at `004b5d9c` and writes 2 to both renderer-state DWORDs at `004b5dae` and `004b5db4`. The same request and stores remain at those addresses in all five retained Modern releases from 1.0.0 through 1.3.1. In 1.4.0, the [renderer-type dispatcher](original-modern-renderer-lifecycle.md#version-140-renderer-type-setup-after-display-selection) replaces the old index-specific setup. Its startup stores to `007a3a60` are 0 at `004b5c04` and 1 at `004b5cbc` and `004b5d1b`. The inspected setup stores still use only 0 and 1 in the seven retained releases from 1.4.0 through 1.6.1. Reproduce by extracting `nfs3.exe` from each of the 13 baseline archives and inspecting writes to `007a3a60` in VA range `004b5800..004b6000`. This dates removal of the PowerVR-specific startup producer. It does not establish removal of payload-2 support in renderer DLLs or elsewhere in the game. [Original renderer slots](original-modern-renderer-initialization.md)

The PowerVR names disappear earlier than the setup instructions. The hosted original and 1.0.0 each contain the NUL-terminated ASCII strings `powervra.dll`, `NEC PowerVR PCX1` and `NEC PowerVR PCX2`. A case-insensitive byte search finds none of those three in any retained EXE from 1.1.0 through 1.6.1. The old filename-table span at RVA `0x15fd68` is also all zeros on disk in 1.1.0, 1.2.0 and 1.3.1, even though the payload-2 instructions survive. Across the same 13 archives, `7z l -slt` finds no member path containing `powervr`, including in the hosted original archive. This package inventory covers the retained downloads. It leaves retail media contents and compatibility with a separately supplied DLL open. [Early renderer filename selection](original-modern-renderer-loading.md)

In 1.1.0 through 1.3.1, the retained PowerVR setup arm is outside the ordinary startup selector's output range. The caller at `004b60d1` loads `007a3a54` and passes it to the index dispatcher at `004b59c0`. The only direct store found to that cell comes from the normalized renderer-name classifier. It maps initial `d` to 6, `v` to 4, `s` to 1 and other names to 0. The store is at `004b5842` in 1.1.0, `004b5809` in 1.2.0 and 1.3.0, and `004b5802` in 1.3.1. Jump-table entries 7 and 8 at `004b59b0..004b59b8` still target `004b5d65` in all four. Thus the ordinary name-based route stops selecting the old arm in 1.1.0, and its instructions are replaced in 1.4.0. This does not rule out other entry paths or show how a separately supplied driver behaves under a different setup arm.
