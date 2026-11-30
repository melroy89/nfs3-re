# Original versus Modern: renderer state14 setter policy

## Evidence boundary

Paired setter **`00470ad0`**, original ending at exclusive`00470b1e`, Modern at`00470afa`; retained helpers **`00470b20..00470b6a`** and **`00470b90..00470bb8`**. Reproduce with `python3 analysis/scripts/audit_state14_difference.py`; the [manifest](evidence/audits/original-modern-state14.json) binds both executable identities, complete bodies and helper equality. See the [baseline](original-modern-differences.md). No target instructions, driver calls or Ghidra writes.

## The intermediate gate in 1.5.0 through 1.6.0

In 1.5.0 through 1.6.0, `00470ad4` calls the gate at `00472158..00472171`. With `007a3a64` enabled, it preserves incoming EAX. The caller returns on zero, so an enabled input of zero produces no cache write or state request. With the flag disabled, the gate ignores incoming EAX and returns zero if cache `00678b40` is already −1. Otherwise it returns −1, which the caller caches before requesting state 14 with value 500. This path leaves `00678b44` untouched. In 1.6.1, enabled zero reaches the scaled helper and requests 500, while disabled stale state calls `00470b90` to clear `00678b44` and request value zero.

This intermediate form starts in 1.5.0. The complete 78-byte setter and 25-byte gate match byte for byte in all five retained releases from 1.5.0 through 1.6.0. The preceding 1.4.0 setter instead tests bit 0 of `007a3a54` at `00470ad4`. The [historical inputs](scripts/audit_vehicle_detail_history.py) pin the adjacent 1.4.0 and 1.5.0 executable identities.

Disassemble `00470ad0..00470b20` and `00472158..00472171` in both executables to reproduce. A direct-call search finds the old gate’s sole direct call at `00470ad4` in 1.6.0 and none in 1.6.1, where the complete gate span is NOPs. Backend state effects remain untested.

## Enabled input zero changes meaning

Both use DWORD **`007a3a64`** as an admission flag and cache the incoming EAX at **`00678b40`** when enabled. Original treats input0 specially: it passes EDX0 with EAX14 to state setter `00431900`. For nonzero input it forms signed32-bit `100-input`, clamps that signed result to1..100 and multiplies by5 before passing it in EDX.

Modern delegates to the existing scaled helper **`00470b20`**, setting incoming EDX=1. That helper performs the same complement/clamp/multiply policy but has **no input-zero exception**. Thus ordinary examples are:

| Input EAX | Original state14 value | Modern state14 value |
|---:|---:|---:|
| 0 | 0 | 500 |
| 1 | 495 | 495 |
| 50 | 250 | 250 |
| 100 | 5 | 5 |
| 101 | 5 | 5 |
| −1 | 500 | 500 |

These are instruction-derived examples, not executed probes. Arbitrary values require the actual wrapping SUB and signed comparisons; an unbounded mathematical clamp is not a complete C contract. The scaled helper additionally multiplies by its caller-supplied factor modulo32 bits, but this Modern wrapper supplies exactly1.

The scaled helper had its own historical gate. In 1.0.0–1.1.0, `00470b26` tests the same driver-class mask `[007a3a58] & 0x50` as the setter. From 1.2.0 it tests DWORD `007a3a64` for nonzero, matching the supplied original. The rest of the complete 74-byte helper matches across all twelve retained Modern releases, including its scale calculation and state-dispatch call. The separate 40-byte reset helper is identical throughout. Thus from 1.2.0 the scaler and setter have distinct checks, even when 1.6.1 routes the enabled setter through the scaler. Reproduce by comparing `00470b20..00470b6a` and `00470b90..00470bb8` in the [retained releases](captures/modern-differences/upstream/history/).

## Neighboring state 15 gate

The complete 33-byte setter at `00470aa0..00470ac1` uses `[007a3a58] & 0x50` in Modern 1.0.0–1.1.0. From 1.2.0 through 1.6.1, it matches the supplied original byte for byte and checks DWORD `007a3a64` for nonzero. The seven-byte gate at `00470aa4` is the only change. On admission every checked build caches incoming EAX at `00678b44` and calls `00431900` with EAX=15 and EDX equal to the input. The disabled branch skips both. This verifies the state request and ties the cache cleared by the state 14 reset helper to the state 15 setter. Backend behavior and visible effects remain untested.

## Disabled path can now clear stale cached state

Original returns without a state call or cache reset when `007a3a64==0`. Modern instead checks **`00678b40`**: if it is−1, return; otherwise call reset helper **`00470b90`**. That helper is byte-identical in this pair: it writes−1 to `00678b40`, zero to **`00678b44`**, and invokes `00431900` with EAX14/EDX0.

The change therefore combines removal of a zero-input exception with conditional cleanup on disabled admission. It does not prove the feature’s high-level name, the backend interpretation of value500 versus0, or that every driver accepts this state. The [renderer initialization comparison](original-modern-renderer-initialization.md) already warns that enable/global roles and initialization stores can differ across versions; this local flag use must not be mistaken for equivalent whole-game initialization.

Original saves/restores EDX/EBP directly. Modern explicitly saves EDX around its enabled helper call; the reset helper saves ECX/EDX/EBP. Full transitive ABI, state-cache behavior inside `00431900`, all callers and enable-flag writers remain follow-up work. No normalized EAX status return is assigned to this setter.

## Retained setter cache qualifies driver dispatch

The expanded audit verifies complete **`00431900..00431a99`** is byte-identical in both baselines. For selector14 it compares incoming EDX with cache **`00554e68`** at `004319b0`. Equal values skip the renderer callback and return the initially selected EAX result1. Unequal values update that cache **before** calling slot **`009ef96c`** with stack pair `(14,value)`. Existing [renderer export binding](original-modern-renderer-loading.md) identifies that slot as `_THRASH_setstate@8`; this is a proven binding, not a name found only in strings.

After the state14 callback, it saves that result in EBX and reads **`00554e5c`**. If that value is signed nonnegative, it calls the same slot again with `(21,cachedValue)`. It ultimately returns the first callback’s result rather than the reapplication result. A signed-negative cache skips the second call. Complete meaning and writers of state21’s cache remain outside this finding.

Consequently the earlier0-versus500 difference is a **requested state-value** difference. Whether a driver call occurs also depends on prior cached state. The cache update is not rolled back on a failing callback in this local body; a later equal request can take the return1 fast path without retrying. No actual renderer failure is asserted, and the callback’s complete status conventions remain unresolved.

Disabled-state cleanup likewise requests state14 value0 through this cache, so it need not invoke the driver when0 is already cached. Separate local cells `00678b40/44` are still reset by `00470b90`. This distinction matters for reconstruction: local cached-input cleanup, state-cache equality and renderer acceptance are three different events.

## Official DX7 interpretation: small integers become reciprocals

The audit extracts **`drivers/dx7/dx7a.dll`** from the hash-pinned official archive, verifies it equals the retained package member and records its hash. Export **`_THRASH_setstate@8`** is **`60003ca0`**. Its selector dispatch uses WORD selector14, byte table `60006aec[14]` and jump table `60006a34`, reaching **`60004df4`**. The retained dispatch prefix establishes this route; it is not an assertion that every renderer uses the same translation.

The case handles the second stack argument as follows:

- Values **1..4095**: convert the signed DWORD to x87, compute **binary32 `1/value`** using constant `60015448=1.0`, store at **`600170e8`**, then pass its bit pattern with downstream selector **38 (`0x26`)** to `60008a10`.
- Zero, or any value with bits in mask **`0xfffff000`** set: store and forward the input DWORD unchanged with selector38. This permits raw floating-point bit patterns as well as the zero case; negative integer interpretation is not uniformly appropriate.

The helper **`60008a10..60008a47`** performs setup/flush checks and dispatches `(object,selector,value)` through vtable offset`0x50`. Exact interface identity and the semantic name of downstream state38 remain outside this bounded audit. The state14 case itself sets its local result to1 without testing this helper’s return, so case admission is not proof of backend success.

For this driver, the game’s changed zero-input policy therefore changes the translated payload from **zero bits** to the binary32 reciprocal of500, approximately **0.002**. This is a driver-specific numerical consequence, not merely an integer-cache difference. It does not establish a visible fog/lighting effect, runtime driver selection, original-driver behavior or equal behavior across DX6/DX8/OpenGL backends. Ambient x87 rounding and exceptions apply to the reciprocal conversion; no driver was loaded or invoked.

## SDK cross-check: downstream state38 is fog density

Microsoft’s maintained legacy SDK header [d3dtypes.h](https://github.com/microsoft/win32metadata/blob/main/generation/WinSDK/RecompiledIdlHeaders/um/d3dtypes.h) declares **`D3DRENDERSTATE_FOGDENSITY=38`** for Direct3D7. Its [d3d.h interface declaration](https://github.com/microsoft/win32metadata/blob/main/generation/WinSDK/RecompiledIdlHeaders/um/d3d.h) places `IDirect3DDevice7::SetRenderState` at zero-based vtable slot20, or **`0x50`** with32-bit pointers. The observed driver call passes object, selector38 and value at that slot. These SDK facts resolve the state’s standard semantic name and match the inspected call shape; they do not by themselves prove the complete provenance of the driver object stored at `60058d9c`.

The driver-specific interpretation is therefore **fog-density translation**, supported by the enum value, method layout and reciprocal/raw-bit handling together. The game’s changed zero-input path requests approximately0.002 instead of0 on that route. Fog enable state, selected formula, vertex/pixel mode, actual accepted device state and visible output remain separate. Microsoft’s [render-state documentation](https://learn.microsoft.com/en-us/windows/win32/direct3d9/d3drenderstatetype) describes fog density as a floating-point value used by exponential fog modes; that newer API description is contextual support, while the legacy headers establish the actual Direct3D7 constants/layout used for this comparison.

These external declarations were inspected during this audit. They supplement the hash-bound binary evidence rather than replacing it. No SDK or toolchain was installed, no driver interface was invoked, and no universal meaning is assigned to game state14 across other renderers. Follow-up should bind `60058d9c` to its creation route and trace fog-enable/mode state before promoting a specific visual-fix claim.

## Device creation linkage strengthens the interface identification

The expanded driver audit retains **`600096e5..600096ff`**: it passes output address **`60058d98`** and GUID at **`60015bf8`** through the source object’s vtable slot0. The GUID decodes as **`f5049e77-4861-11d2-a407-00a0c90629a8`**, `IID_IDirect3D7` in the Microsoft legacy [interface declarations](https://github.com/microsoft/win32metadata/blob/main/generation/WinSDK/RecompiledIdlHeaders/um/d3d.h). This identifies the queried parent interface, rather than relying solely on the DLL filename.

Retained creation paths at **`60009f8a..60009fb0`** and **`60009fd9..6000a0c9`** use that parent pointer’s vtable offset`0x10` with device-class GUID, surface pointer and output address **`60058d9c`**. That call shape matches `IDirect3D7::CreateDevice`, slot4. The decoded class GUIDs include **`84e63de0-46aa-11cf-816f-0000c020156e`** (HAL) and **`f5049e78-4861-11d2-a407-00a0c90629a8`** (T&L HAL). Other branches and fallback details exist; this is not an assertion that either class is selected successfully on the host.

The same output cell is read by the state helper before its offset`0x50` call. Parent-interface GUID, creation ABI, output ownership and consumer method layout together establish a coherent Direct3D7 device route. Successful runtime creation, all teardown/replacement writes and actual device acceptance remain unverified. This strengthens the fog-density interpretation while preserving the distinction between static interface linkage and a graphics test.

## Modern scene entry recomputes fog admission

Modern helper **`00431c1c..00431c33`** computes exactly **`[007a3a54] & [006fd1d4] & [00559234]`** and stores the DWORD result to **`007a3a64`**, the setter’s admission cell. This is bitwise AND, not a normalized Boolean conjunction: nonzero inputs with no common set bit can still produce0. The helper uses EAX and does not return a separately normalized status.

The official Modern20-byte descriptor **`00556924`** binds literal **`fog`** at `0053a87c` and selector storage **`006fd1d4`**, with list pointer `005561be`. The audit retains the exact descriptor words. Existing [graphics-menu transition research](original-modern-graphics-menu-transition.md) documents save/clear/restore writes to that live setting; its value is not immutable merely because it has an option descriptor. The support flag `007a3a54` and scene-state `00559234` still require complete writer/lifecycle analysis.

Paired scene-render prefix **`004bc160..004bc176`** establishes a changed producer: Modern calls the new recomputation helper unconditionally at **`004bc16d`**, after saving incoming EAX in EBX. Original instead tests incoming EAX and, only when zero, calls **`00431c30`** at `004bc171`. The retained original helper is only `PUSH EBP; MOV EBP,ESP; POP EBP; RET`. Thus this is an added admission-state recomputation on the inspected scene route, not a rename of an original equivalent helper.

Together with disabled-state cleanup, this connects the setter policy to a concrete changing admission producer. It does not prove every caller first runs this producer or that the three inputs are normalized0/1 in all modes. No runtime scene, menu option or renderer state was changed.

### The scene-state restore sequence stays intact

The complete 116-byte routine at `00431b40..00431bb4` matches the supplied original in all twelve retained Modern EXEs from 1.0.0 through 1.6.1. It calls `004c7a60` and resets the state cache at `00431b65`. It then requests, in order, selector 4 with the value at `007a3a60`, selector 13 with 1, selector 21 with `007a3a64`, selector 104 with 0, and selector 2 with 0. The branch at `00431b4c` supplies `007a3a60` with zero if `006fbc34` is zero, otherwise with the value at `007a3a68`. The routine continues to selectors 104 and 2 regardless of the fog-request return. The unchanged sequence can therefore send different values to different providers across releases as the admission producer and the drivers change.

Reproduce with `objdump -d -Mintel --start-address=0x431b40 --stop-address=0x431bb4` on the original and each retained `nfs3.exe`. The checked span covers the restore routine itself. The helper at `004c7a60`, indirect driver responses and runtime ordering outside the routine are separate.

## Frontend transition also refreshes admission

The other decoded direct call to Modern recomputation is **`0044b346`**, in the frontend transition loop. Paired span **`0044b316..0044b360`** is retained in the audit. It invokes active descriptor initialization **`0044ab40`**, optionally invokes **`0044a0c0`**, normalizes a nonzero local result to3, then Modern refreshes fog admission before issuing the existing sound request. The [slideshow transition investigation](original-modern-slideshow-navigation.md) documents how this path is reached and why active/pending descriptors matter.

Original’s same span has no recomputation call. At `0044b346` it instead loads ECX1, followed by EDX127 at `0044b34b`; Modern inserts the5-byte call at the first address and moves ECX1 into the second slot. Both then load sound identifier4 into EAX and call **`004181d0`** at `0044b35b`. The removed volume setup belongs to the separately changed [frontend-sound interface](original-modern-frontend-sound.md); it must not be treated as arbitrary dead-code removal or as a new caller-supplied EDX contract for Modern.

This places recomputation after the inspected descriptor initialization/transition work, as well as at scene-render entry. The two observed routes can refresh the cached admission value at different points in the menu/race lifecycle. Complete transition coverage, indirect calls and every writer of the three source globals remain unresolved. No menu transition or sound was executed.

Both call sites first share the contextual calculation in 1.5.0. In 1.5.0 and 1.5.1, `0044b346` and `004bc16d` call `00431c20`, which converts a nonzero intersection to mode value 4. Both calls move together to `00431c1c` in 1.5.2. The new 23-byte helper stores the raw intersection, and its instructions and the two call targets match in 1.5.2, 1.5.3, 1.6.0 and 1.6.1. This dates the change from a mode request to an enable value for both call paths. Reproduce with `objdump -d -Mintel` on the retained EXEs at the addresses above. The later startup trial changes one of the inputs to this calculation. [Separate mode and enable requests in 1.5.2](original-modern-renderer-loading.md#fog-formula-setup-separates-from-ordinary-enable-state-in152)

## Coupled state21: fog mode and enable policy in DX7

The audit now resolves selector21 through the same driver dispatch tables to **`60004c44`**, retaining its case through exclusive`60004df4`. This identifies the state reapplied by the game’s cached setter after state14 changes.

| Game state21 value | Observed DX7 requests through `60008a10` |
|---:|---|
| 4 | State35=1, state140=0, then cached state34 colour and state38 density |
| 8 | State35=2, state140=0, then cached state34 colour and state38 density |
| 2 | State35=3, state140=0, cached colour/density, then state36/start and state37/end |
| 0 | State28=0; clear local mode-enable bookkeeping |
| 1 | Conditional state28=1; further capability/previous-mode tests apply |

Microsoft’s legacy [render-state declarations](https://github.com/microsoft/win32metadata/blob/main/generation/WinSDK/RecompiledIdlHeaders/um/d3dtypes.h) identify35 as fog table mode,140 as vertex fog mode,34 as fog colour,38 as fog density and28 as fog enable. The mode-value4/8/2 branches also test capability cell **`6005ab0c`** before their listed requests; unsupported paths branch elsewhere. The value1 path has additional handling for previous mode`0x10`. The table is a scoped mapping, not a complete success matrix or proof that all input values are valid.

The density cache reapplied here is exactly **`600170e8`**, the cell written by state14’s reciprocal/raw-bit route. Thus the game’s retained state21 reapplication has a concrete backend coupling to density and fog mode. Each case can mark its local result successful after issuing helper calls without validating every helper result; the game’s own cache also stores requests before dispatch. Accepted GPU state remains a separate question.

This resolves the previously unnamed coupling for the official DX7 backend. It does not prove fog is enabled in any particular scene, establish equivalent original-driver behavior, or explain all game callers’ state21 choices. No fog mode was set at runtime.

## Support producer: configuration opt-in followed by mode trial

Modern **`004b597b..004b599e`** reads `GetPrivateProfileIntA("THRASH","FogSupport",0,path)` with path pointer **`007a382c`**, normalizes any nonzero result to1 and stores **`007a3a54`**. The official DX7 `thrash.ini` contains **`FogSupport=1`**; the audit extracts that exact archive member and retains its SHA-256. A setting of0 bypasses the following trial, so this cell is not a pure hardware-capability result.

The already compared [renderer-initialization route](original-modern-renderer-initialization.md) reaches **`004b5bb0..004b5bd6`** in its software/d/v common path. When the cell is nonzero, it directly invokes `_THRASH_setstate@8` with **`(21,4)`**. Return0 clears the cell; nonzero retains it. It then issues **`(21,0)`** regardless of the flag. The generic initializer route described in that report skips this common block, so no universal “all renderer paths query support” claim is made.

The newly decoded DX7 case above identifies value4 as a fog-table-mode route and value0 as fog disable. The game therefore uses an opt-in plus a mode-setting trial and its return, rather than a separate dedicated capability API. Driver capability gates and its local return conventions qualify that result; later lower-level device-call failure is not necessarily reflected. Configuration path construction, all alternative initialization paths and actual hardware acceptance remain separate evidence.

**The common-path trial appears at the 1.6.0 → 1.6.1 boundary (MP161-010).** In 1.6.0, the reader at `004b58f8..004b591b` already reads `FogSupport` with fallback zero and stores the normalized result at `007a3a54`. Its comparable common initializer submits `(2,0)` at `004b5b48` and proceeds to the descriptor callback at `004b5b4e`. In 1.6.1, immediately after the equivalent `(2,0)` call at `004b5baa`, the initializer adds the conditional `(21,4)` test, clears the flag on rejection, and submits `(21,0)`. This dates the change in the compared startup path. Both packaged DX5 INIs omit `FogSupport`, so this reader defaults to zero in either build. An explicit nonzero setting in 1.6.1 reaches the new test on the common path, where the [updated DX5 driver rejects it](original-modern-dx5-reference-pair.md#exe-fog-trial-connects-to-the-rejected-dx5-selector).

The 1.6.0 EXE extracted from the retained archive has SHA-256 `9fd80c4cdc9827f190698f28aa93f1182218d7c557898fb2653abfc4148c7a72`. Reproduce with `7z x -so` on each archive for `nfs3.exe` and `drivers/dx5/thrash.ini`, then compare the addresses above with `objdump -d -Mintel`.

Both archives ship `FogSupport=1` in `drivers/dx7/thrash.ini`. The packaged DX7 DLL hashes differ, but disassembly of the selector 21 body at `60004c44..60004df4` and failure epilogue at `60005dcf..60005ddf` shows identical instruction bytes. For payload 4, the capability check at `60004c50` can already return zero through that epilogue in 1.6.0. The 1.6.1 executable newly uses this existing rejection to clear the flag during the common startup path. The archive members `drivers/dx7/dx7a.dll` hash to `8f3ed9676611d65f40b5dde537aab5813d2e2a854c08fdf3b08b7d19a7a25d5e` and `2a3d4bc54471ed351d39d3f10e655ba15162939a850dff6c310ab22d56e4258c`, respectively. Actual API acceptance and visible fog remain untested.

Across all eight packaged renderer profiles, DX8 is the only one whose fog opt-in changes at this boundary. Both versions set `FogSupport=1` for dgVoodoo, DX6, DX7, Glide3x and nGlide. Both omit it for DX5 and SoftTri. DX8 switches from 0 to 1. With the bundled DX8 profile and the common startup path, 1.6.1 therefore requests payload 4 and uses the DX8 driver’s return to determine whether to keep the flag. The driver can reject the request at its capability guard before applying the mode. On acceptance it issues render-state calls whose individual results do not control the exported success value. This connects the package default, startup trial and driver guard without assuming the device accepted the requested state. [Profile changes](original-modern-renderer-loading.md#all-eight-configured-161-renderers-export-the-required-interface) · [DX8 driver routing](original-modern-renderer-texel-alignment.md#exported-state-dispatch-selected-fog-routes)

The startup test and the follow-up disable request have different return handling. In 1.6.1, the conditional call at `004b5bbd` can clear `007a3a54`. The unconditional disable call at `004b5bd0` falls through to the descriptor load at `004b5bd6` without testing its result. The graphics-menu entry helper at `004377c4..00437801` matches byte for byte in 1.6.0 and 1.6.1. It saves the current fog choice from `006fd1d4` to `00664684`, then clears the live choice at `004377e5` if the support flag is zero. Thus startup rejection can reach an existing menu path that temporarily clears the live fog choice after saving it. The later restore helper begins at `0043778c`. This is a static path and does not establish an observed menu or device outcome.

The restore helper `0043778c..004377c1` also matches across 1.6.0 and 1.6.1. A matching Cancel token restores both saved settings. A different token still restores the saved fog choice if the support flag is zero. Restoring that choice leaves the support flag untouched. The scene admission helper at `00431c1c..00431c33` also matches across the pair and ANDs both values together with the scene gate. Consequently, even after a menu transition restores a nonzero fog choice, the next call to this helper still writes zero admission if the startup rejection is still in effect. [Menu restore and control flags](original-modern-graphics-menu-transition.md#fog-gating-and-saved-setting-shadow-pair)

## Distinct follow-ups: removed no-op call and fog-gated state helper

[The legacy-render audit](scripts/audit_legacy_render_call.py) verifies complete original/Modern batch envelope `004c6f00..004c70eb` (491 bytes), original no-op target and a separate Modern state helper. [Its manifest](evidence/audits/legacy-render-call.json) records pinned executable hashes, full-span hashes and disassembly locations. No renderer or instruction probes were executed.

In `ProjectAndQueueNearbySpatialQuadBatches`, the sole changed region is `004c6fbc..004c6fc8`. Original sets EDX=5, copies EDI to EAX and calls `00431c20`. That original target's complete body is exactly `PUSH EBP; MOV EBP,ESP; POP EBP; RET`: it has no renderer call, data write or lasting general-register update under normal return. Modern replaces the twelve-byte caller region with a jump over ten NOPs. All other bytes in the complete batch function are identical, including preceding call `004bf4c0` and the subsequent loop decrement.

Consequently this removal does **not** establish a removed renderer operation or changed quad formula. The omitted argument assignments still change incidental EAX/EDX values at the next instruction, so whole machine-state or caller equivalence is not proven by the target being a no-op. Modern's saved 481-byte union excludes the ten NOP bytes and reports only two changed in-body bytes; complete comparison includes all removed instructions.

Separately, Modern `00431c34..00431c4d` (25 bytes) checks DWORD `007a3a54`. If zero, it returns. Otherwise it sets EAX=`15h` (decimal 21), EDX=4, and calls retained state wrapper `00431900`. The [fog-support producer](#support-producer-configuration-opt-in-followed-by-mode-trial) and renderer-loading research qualify that global; it is not an immutable hardware-only capability.

The saved label `SetRenderState15ToFourWhenFlagSet` must be read with hexadecimal `15h`, not decimal state 15. The exact verified request is state **21**, value **4**. Its full contextual/driver meaning and all callers remain separate. Original byte `00431c34` is a RET at the end of another stub; numeric address equality does not establish a corresponding original state-helper body. This helper is **not asserted to replace** the no-op at `00431c20`, and the batch function's removed call does not reach it.

**Bounded status: done for batch byte differences, no-op target and Modern helper contract; original helper counterpart mapping pending. Confidence: verified static code.** Follow up on register dependencies, full helper callers and driver effects before claiming a visual change. Executable bytes, Ghidra state and maintained C remain unchanged.

## DX5 rejection provides a backend-specific trial result

The [reference/final DX5 audit](original-modern-dx5-reference-pair.md#exe-fog-trial-connects-to-the-rejected-dx5-selector) now connects the same official EXE trial to the final DX5 export. Its bundled INI lacks FogSupport, so the captured reader requests default0. If a nonzero flag reaches the common trial route with that DLL bound, its selector15h/decimal21 rejection returns0 and clears the flag. The captured recomputation then writes zero admission while support remains zero.

This is distinct from the DX7 accepted-mode/capability path above. It verifies a backend-specific negative result, not live API behaviour, all initialization routes or blanket absence of rendered fog. Later writers and actual selected INI/DLL remain unobserved. No new renderer or target instructions were executed.

## Historical LightBeams key controls this setter's admission

The [historical capability audit](scripts/audit_lightbeams_history.py) now
retains all three complete setter bodies in its
[evidence manifest](evidence/audits/lightbeams-history.json#setter_evolution).
This connects the [historical configuration reader](original-modern-renderer-loading.md#historical-lightbeams-reader-and-capability-defaults)
to the original/final comparison, without treating an INI label as a proven
rendering feature name.

| Artifact | Admission at setter entry | Enabled body |
|---|---|---|
| Supplied original | `00470ad4 CMP DWORD[007a3a64],0` | Original zero exception and inline complement/clamp/scaling |
| Modern 1.0.0–1.1.0 | `00470ad4 TEST BYTE[007a3a58],0x50` (either bit suffices) | Inline zero exception and scaling |
| Modern 1.2.0–1.3.1 | `00470ad4 TEST BYTE[007a392c],1` | Byte-identical remainder of original setter |
| Modern 1.4.0 | `00470ad4 TEST BYTE[007a3a54],1` | Inline zero exception and scaling |
| Modern 1.5.0–1.6.0 | `00470ad4 CALL 00472158` | Gate can replace the input prior to the inline scaling |
| Final Modern1.6.1 | `00470ad0 CMP DWORD[007a3a64],0` | Delegates to scaled helper; disabled cache-reset branch |

In the supplied original, the [numeric renderer jump table](original-modern-renderer-initialization.md#original-numeric-selection-before-loading) sends both index 3 (Voodoo candidate) and index 4 (Voodoo2 candidate) to `004b5ab8`. On the branch’s normal continuation, `004b5bd0` loads literal 4 and `004b5be1` stores it to `007a3a64`, satisfying the original setter’s nonzero test. Since both indices use that store, the gate alone does not support the release note’s Voodoo2-only wording. The original D3D selector (index 6) instead enters at `004b5c76`. Its normal completion clears ESI at `004b5d49`, calls the bound set-state callback through `009ef96c`, then stores ESI to the gate at `004b5d51`. For the original reference archive’s `d3da.dll` (SHA-256 `ae676272438d93fd7a8da7a19250d6e8b664d8570824ab8042e2b20b38395a02`), the `_THRASH_setstate@8` export at RVA `0x2b58` saves ESI. The passed selector/value pair (2, 0) reaches VA `60003096`, which calls `60004f64` and restores ESI before `RET 8`. On ordinary return with this driver bound, the game therefore stores zero to the gate. The checked Modern mask admits the D3D class at the corresponding setter. Actual DLL selection can differ through the environment override, and renderer output is a separate question.

In 1.0.0 and 1.1.0, the shared startup sequence at `004b6074..004b608b` calls the [early driver classifier](original-modern-renderer-loading.md), reads its result from `007a3a54`, and stores `1 << (class & 31)` at `007a3a58`. For the classified basename prefixes d/v/s/other (6/4/1/0), the generated masks are `0x40/0x10/0x02/0x01`. The setter’s `0x50` test therefore admits the d and v classes on this initialization path. From 1.2.0 the setter instead consults the normalized LightBeams setting. These are static admission rules. Driver output remains untested.

The 1.0.0 archive contains a different `d3da.dll` (SHA-256 `e6cd04d30fe2a835b6746625024eb91679aa751a65499868cab41111f3c1c180`), but its selector-14 branch matches the original reference DLL at RVA `0x2f0c..0x2f2b`. Both load the signed payload with FILD, compute its reciprocal on x87, store binary32 at `60010f0c` and return success. The direct reader at RVA `0x341c` also matches through the call that consumes the value at `60002994`. For these spans, the executable’s changed admission enables requests to an existing driver implementation. The reader is the selector-21 (hex `0x15`), value-4 arm of the same export. It regenerates a 64-byte table with `60002994` and calls the 256-entry expander at `60002a50`. The reference original and 1.0.0 DLLs match over the arm at RVA `0x341c..0x3446` and the generator and expander at `0x2994..0x2a4d` and `0x2a50..0x2af8` (end exclusive). Thus the state-14 value is an input to table generation when that separate command runs. The [final DX5 comparison](original-modern-dx5-reference-pair.md#removed-numeric-state-selector15h-route) shows that the later DLL removes this command path. This table relationship does not establish a visible beam effect. The original and 1.0.0 EXEs share the scene-state restore instructions at `00431b89..00431b99`, which submit selector 21 with payload from `007a3a64` through the cached setter. The 1.0.0 Direct3D startup store at `004b5d51` and the relevant selector-2/value-0 ESI save/restore path in its DLL match the original. Thus, with that startup result still in place, this scene restore requests selector 21 with value zero. It would need value 4 to reach the table generator through the checked DLL arm. The separate 1.0.0 state-14 admission mask does not itself change this scene-restore payload. In both DLLs the reciprocal cell is file-backed binary32 0.5 (bytes 00 00 00 3f at RVA 0x10f0c). The generator writes 64 bytes at 600129b0. The expander reads them and writes 256 bytes to 600128b0. Both arrays lie in the uninitialized section with raw pointer zero and are loader-zeroed before runtime generation.

Both DLLs also accept selector 105 (0x69) at `60002c08..60002c11` and `60002d4f`, where the second unsigned branch reuses the same comparison flags to select equality. Its matching body at `60003498..600034af` passes the caller payload in EAX as the source pointer and `600128b0` in EDX as the destination to the same expander. The expander returns without writing if the source is null. The two decoded direct callsites to the expander are `60003436` (generated input) and `6000349f` (caller input). A linear `objdump -d -Mintel` scan found only the two explicit references to the destination base, at `60003427` and `60003498`, both loading it for the write paths. No draw-time reader is established by this scan. Computed addresses and indirect consumers remain possible.

The original and1.2.0 complete78-byte bodies `00470ad0..00470b1e` differ
only within the seven-byte gate instruction. The historical reader normalizes
`[THRASH] LightBeams` to0/1 at `007a392c`, so its configured result controls
whether this setter updates input cache `00678b40` and requests state14.
A false gate returns without that cache update or request. Other callers can
still reach the retained scaled/reset helpers independently; this is not a
whole-feature disable proof.

The final global at the same setter has the separately documented recomputed
admission contract. Neither numeric-address reuse nor the old key establishes
that it still means LightBeams. The final key's absence therefore does not
establish removal of this setter: a changed implementation remains present.
The DX7 state14 route documented above couples to fog density, which further
warns against naming the setter's entire effect from the historical key.

**Status:** done for the three pinned entry bodies and historical reader-to-gate
link; verified static evidence. Complete historical downstream effects,
intermediate removal date and rendered outcomes remain unresolved. No target,
API or instruction probes were executed, and no database or executable changed.

## Menu fog admission becomes contextual at150

**Verified historical support/effective split and selected context writers; taillight-specific attribution unresolved.** The [menu-context audit](evidence/audits/menu-fog-context-history.json), reproduced with `python3 analysis/scripts/audit_menu_fog_context_history.py`, pins author-hosted1.4.0/1.5.0 EXEs and their DX6 members. It supplies a concrete earlier boundary for the final scene-admission contract above and complements the later [152 mode/enable split](original-modern-renderer-loading.md#fog-formula-setup-separates-from-ordinary-enable-state-in152).

| Contract |1.4.0 |1.5.0 |
|---|---|---|
|FogSupport reader |`004b5b0b..004b5b2f`: fallback0; nonzero→4; store directly to`007a3a64` |`004b58c4..004b58e7`: fallback0; nonzero→1; store support at`007a3a54` |
|Effective gate helper |`00431c20` is a five-byte balanced-frame no-op |32-byte`00431c20..00431c40`: support AND option`006fd1d4` AND context`00559234`; nonzero→4; store`007a3a64` |
|Menu loop at`0044b346` |No gate refresh call at that site |CALL`00431c20` |
|Scene entry at`004bc16d` |Conditional call to retained no-op`00431c30` when incoming EAX is zero |Unconditional CALL`00431c20`; branch over two NOPs |

The checked context producers are byte-identical in both versions:

- Main frontend route`0044b271..0044b27e` clears EDI and stores0 to`00559234`.
- Pause initializer prefix`0044b958..0044b96a` supplies EDX1 and stores1 to that cell.
- In-race initializer prefix`0044ba38..0044ba4d` also supplies/stores1.

These are selected writer routes, not a complete write census or a universal “menu/race Boolean” type declaration. With context0, the new bitwise recomputation necessarily publishes effective0 regardless of support/option values. With ordinary support/option/context1 it publishes4 in150. The later152 helper keeps raw intersection1 instead, as the linked report explains. Do not transplant the final normalized-looking mask contract into150.

Complete116-byte scene-state restore`00431b40..00431bb4` remains identical in140/150. It passes effective`007a3a64` as payload to cached selector15h at`00431b89..00431b99`. This gives the changed admission a concrete downstream state consumer while preserving cache/provider and all-caller limits. Actual fog output and the policy of every menu/scene transition remain untested.

### DX6 has a separate small code edit at the same boundary

**Later follow-up:** the [descriptor/insertion comparison](original-modern-display-modes.md#dx6-public-mode-count-gains-its-leading-slot-in150) now resolves this cell as the public mode count; the counter-meaning limitation below records the earlier checkpoint. Lighting attribution remains unverified.

The paired `drivers/dx6/dx6a.dll` members are94,208 bytes with SHA-256`d32ee0f11361977ecaa01402b33a0a1ea4f4732b118355a5b98696768f8d25cb` (140) and`6c4a300fd55ed5e6c3c85983d43903717543d1b69146275856322da61a76b152` (150). Their complete equal-sized`.text` sections differ at exactly **eight bytes**, `60001c7f..60001c87`.

At the end of initializer`60001c50`,150 inserts `INC DWORD[6003bd3c]` before POP EDI/RET, moving that epilogue six bytes later. The retained prefix zeroes the cell, supplies callback`60001cd0` and performs an indirect call through object`60014988` vtable+20. The added increment is unconditional after that call; it is not guarded by a local result test. It preserves EAX but changes arithmetic flags. The counter's exact purpose and full producer/consumer lifetime are not established here, so this edit is **not labelled a fog or lighting fix**.

Section differences are `.text`8, `.rdata`0, `.data`0, `.reloc`44 and`.rsrc`24 bytes. Relocation/resource and PE-header semantics are not closed by these counts; code-byte localization is not complete driver equivalence. Exact initializer captures and section hashes are retained in the audit.

**MP150-033 remains vendor-only:** contextual fog suppression is a real EXE change at the advertised boundary, and the selected DX6 code edit is localized, but neither alone identifies the taillight draw/light-colour path or proves its visible repair. Follow the actual menu lighting submission and effective state before attributing this release-note claim. The broader fog-option/context mechanism can be reconstructed independently without resolving that visual investigation. No menu, game, DLL/API, instruction probe, compiler or Ghidra modification occurred.


### Frontend callback identity does not establish taillight submission

A focused read of the hash-pinned official final EXE's existing [loader witness](scripts/audit_thrash_loader_difference.py) resolves export-table row `004f8490`: slot `009ef938` binds `_THRASH_window@4`. Row `004f8398` binds slot `009ef970` to `_THRASH_clearwindow@0`. These are statically requested export names, not observed successful DLL calls.

The saved analysis describes `004d9120` calling `009ef938(2)` and, when driver flag mask2 is clear, calling `004d5c90`. The latter sets cached state4, calls `009ef970`, then clears state4 ([existing wrapper evidence](detailed-analysis-notes.md)). Thus this lead identifies window/clear setup, not a car-specific light callback. Export names alone establish neither a lamp draw nor the meaning of every state argument. Historical140/150 wrapper identity and the actual menu-car/effect submission remain separate follow-up work. MP150-033 remains vendor-only; no new runtime evidence or Ghidra change was made.


## Selected vehicle-effect bodies remain unchanged

**Verified byte identity, not rendered equivalence.** The [four-build audit](evidence/audits/vehicle-effect-body-history.json), reproduced with `python3 analysis/scripts/audit_vehicle_effect_body_history.py`, compares the supplied original, author-hosted1.4.0/1.5.0 EXEs and official final EXE. Archive and executable hashes are checked before comparison. Eight selected ranges total **5,567 bytes**, identical across all four baselines. Each exclusive end below follows the terminal RET; this does not independently prove CFG completeness.

| Routine | Start | Exclusive end |
|---|---|---|
|Tagged vehicle effects |`004b8740` |`004b90dc` |
|FCE part11 |`004ba960` |`004baa44` |
|FCE part10 |`004baa50` |`004bab69` |
|Masked body/wheels |`004bab70` |`004badf5` |
|Unmasked body/wheels |`004bae00` |`004bb10f` |
|FCE part5 |`004bb110` |`004bb1ff` |
|Parts0 through4 |`004bb200` |`004bb495` |
|Variant dispatch |`004bb4c0` |`004bb5ce` |

Full-range decoding confirms direct calls to `004b8740` at `004baa37`, `004bab51`, `004badd9`, `004bb0f3`, `004bb1e7` and `004bb479`. This is a census within the selected bodies, not all incoming calls or indirect targets. Existing [vehicle/FCE research](detailed-analysis-notes.md) supplies their qualified names and tag/layout interpretation; no tag is newly declared to be a taillight from spelling alone.

This rules out an instruction edit **inside these ranges** as the140→150 repair. It does not rule out changed inputs, global state, assets, pointed-to data, downstream functions or FPU state. In particular, the independently verified contextual fog change can affect unchanged draw code. The menu-car entry chain, taillight-specific submission and visible colour outcome remain unresolved; MP150-033 stays vendor-only. The next useful comparison is the effective renderer state at the actual menu-effect submission, rather than another comparison of these unchanged bodies. No target execution, compilation or Ghidra change occurred.


## DX6 provider distinguishes the menu gate payloads

**Verified selected EXE/provider mechanism; no visible taillight repair established.** The [DX6 selector audit](evidence/audits/dx6-fog-selector-history.json), reproduced with `python3 analysis/scripts/audit_dx6_fog_selector_history.py`, reuses the hash-pinned140/150 drivers from the contextual-fog audit. Both export `_THRASH_setstate@8` at RVA3310. The dispatcher loads its selector into EDI, zeroes EBP, and uses table `60003f0c`; entry15h at `60003f60` targets `6000373e`. The selected dispatcher, payload branches and raw-state wrapper are byte-identical across the pair.

| Selector15h payload | Selected provider action |
|---|---|
|4 |Store4 at `6003bcb4`, clear `60014b5c`; request raw state1Ch=1,23h=1, then22h/26h/24h/25h from four global parameter cells |
|0 |Request raw state1Ch=0; clear `60014b5c` |
|1 |Request raw state1Ch=1; store1 at `60014b5c` |

Raw-state wrapper `60006950..60006991` may run setup/flush helpers, then passes state/value to object `600150a0` through vtable offset58h. Its NEG/SBB/INC tail returns1 for callback result0, otherwise0. These selected selector branches do not test each wrapper return before setting their own success register. This is evidence of requests, not successful device changes. The complete external object/API identity, helper side effects and lifetime remain outside this bounded audit; raw numeric IDs are retained rather than assuming an authoritative API specification.

Combined with the preceding EXE evidence, main-menu context0 in150 produces effective0 where140's enabled support path produced4. The retained scene-state route can therefore select the0 branch instead of4 when the cached setter forwards the request. This advances the driver-side linkage beyond the earlier independent mode-count edit. It does **not** identify a taillight draw, prove the relevant scene route is reached for that menu asset, or observe repaired colour. MP150-033 remains vendor-only pending that final linkage and visible validation. No target, API or instruction probe was executed; executable and Ghidra bytes were not edited.


## DX6 quad attribute copying is not switched by payload4 versus0

The [quad-path audit](evidence/audits/dx6-quad-fog-flag-history.json), reproduced with `python3 analysis/scripts/audit_dx6_quad_fog_flag_history.py`, checks the same hash-pinned140/150 drivers. `_THRASH_drawquad@16` at `60001570..600015c5` conditionally calls `60005f90` after an orientation/sign test. Its selected quad-copy/index body `60005f90..6000623f` is byte-identical across both releases.

Four checks at `60005ffb`, `60006089`, `60006117` and `600061a6` read `60014b5c`. With the flag zero they copy the source vertex DWORD at+14h unchanged to destination+14h. With it nonzero they evaluate a floating-point expression, convert through `60007e00`, use the result for a byte lookup and store that byte shifted24 into destination+14h. This audit retains raw offsets rather than claiming a complete external vertex schema or validating the lookup domain.

Crucially, the preceding selector audit shows **both payload4 and payload0 clear this flag**. Under the premise that no intervening call/write changes it, both use the same attribute-copy branch. Consequently, the verified menu4→0 change must not be described as newly disabling this CPU-side attribute rewrite: the selected rewrite was already bypassed for4. The provider's raw state1Ch requests still differ (1 versus0), and identical vertex data can be consumed under different device state. This is a distinction in the established mechanism, not proof of the visual explanation.

Actual menu-car/taillight primitive selection, vertex values, intervening state lifetime, other primitive paths and device colour output remain unverified. MP150-033 stays vendor-only. No target, DLL/API or instruction probe was executed, and no Ghidra or executable edit occurred.

## Scene paths skip original placeholder calls

The original and official Modern 1.6.1 executables in the [baseline comparison](original-modern-differences.md) differ at two equivalent points in the scene routine. The branch at `004bc23e` selects the path according to DWORD `007a3a60`.

| Scene path | Original | Modern |
|---|---|---|
| DWORD is zero | `004bc24a` tests EBX. When EBX is zero, `004bc253` calls `00431c40` with EAX=1, then `004bc25d` calls `00431c30` with EAX=2. | An unconditional jump at `004bc24a` reaches `004bc262`. The intervening 22 bytes are NOPs. |
| DWORD is nonzero | `004bc2c5` tests EBX. When EBX is zero, `004bc2ce` calls `00431c40` with EAX=1, then `004bc2d8` calls `00431c30` with EAX=2. | An unconditional jump at `004bc2c5` reaches `004bc2dd`. The intervening 22 bytes are NOPs. |

Both original callees consist of the five bytes `55 89 e5 5d c3` (save EBP, set up a frame, restore EBP, return). In both versions the join immediately replaces EAX with `007a3d14` before the next call to `004c6f00`. The original EBX tests still differed in their effects on FLAGS, and the original calls wrote temporary stack slots. Full machine-state equivalence remains unverified.

Reproduce with `objdump -d --start-address=0x4bc240 --stop-address=0x4bc2ea` on both executables and `objdump -d --start-address=0x431c30 --stop-address=0x431c45` on the original.

Both complete 24-byte sites match the original in every retained release from 1.1.0 through 1.4.0. They switch together in **1.5.0**, the first retained release with `EB 16` followed by 22 NOPs at both addresses. The new spans persist through the retained 1.6.0 archive and final 1.6.1 baseline. The timing coincides with the contextual fog gate above. It does not by itself establish a shared design purpose.

Extract each historical member with `7z x -so <archive> nfs3.exe`. The transition inputs have these SHA-256 values:

| Release | Archive | Extracted executable |
|---|---|---|
| 1.4.0 | `8181722b8aadd9b7a0a5de6f9d16a6db4034c71ef755aec21d4d64b76e933aa9` | `7cfecaac5e78dcbd8de059ea4e25bee1922c37df867e4d794c9b05960984d80d` |
| 1.5.0 | `de6cbbbce4b77765f96472aaf8c12a4e245e2abceaf26dd9b84215442b1f4a0f` | `d9db8ead63a9697c4c6c3933e720cd93565f67bd4b264e8bbc0d98d03c236dae` |

A third site, `004bc1f7..004bc20c`, changes at the same retained release boundary. Original tests EBX and, if zero, calls `00431c40` with EAX=0 at `004bc1fd` and `00431c30` with EAX=1 at `004bc207`. Modern jumps straight to `004bc20c` (`EB 13`, then 19 NOPs). The complete 21-byte site matches the original in the retained 1.1.0–1.4.0 builds and matches final Modern in every retained build from 1.5.0 onward. The same archive hashes and disassembly procedure apply, using this site's address range.
