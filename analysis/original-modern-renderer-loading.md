# Original versus Modern: renderer loading and validation

## Scope and evidence

**Verified static comparison; runtime acceptance not tested.** This compares the supplied original/backup SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b` with the official Modern Patch v1.6.1 SHA-256 `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`. Their provenance and authentication limits are in the [baseline report](original-modern-differences.md).

The [retained audit](evidence/audits/original-modern-thrash-loader.json) records hash-pinned instruction spans and all 34 original/Modern export bindings. Reproduce with `python3 analysis/scripts/audit_thrash_loader_difference.py` from the repository root; requires Python `pefile` and GNU `objdump`. Assembly captures remain under ignored `analysis/captures/modern-differences/thrash-loader/`. Neither executable nor the maintained Ghidra database is changed. No game or extracted instructions are executed.

## 1. Loader correspondence and retained interface

| Operation | Original | Official Modern |
|---|---|---|
| Loader entry | `004f8390` | `004f84a8` |
| LoadLibraryA call | `004f839e` | `004f84aa` |
| GetProcAddress | 34 explicit call sequences, beginning `004f83c9` | Loop call at `004f84c8` |
| Module handle | `00564a6c` | `00564a6c` |
| Export mapping | Immediate name operands and explicit pointer stores | Name/slot pairs at `004f8390..004f849f`; zero terminator at `004f84a0` |
| Export count | 34 | 34 |

Every name-to-slot pair matches, including `_THRASH_about@0 → 009ef980`, `_THRASH_setstate@8 → 009ef96c`, `_THRASH_drawpointmesh@12 → 009ef900` and `_THRASH_drawpointstrip@8 → 009ef904`. The point-mesh/strip lookup order changes, but their destination bindings do not. This is retained export binding, not a claim that renderer implementations or all ABI behavior are identical. Decorated names encode stack-byte counts but do not independently prove each DLL implementation's calling convention.

All eleven retained Modern executables from 1.0.0 through 1.6.0 retain the original 811-byte explicit binding span `004f83c2..004f86ed` and the 728-byte export-name bank `0054d3a4..0054d67c` byte for byte. Their shared lookup slot `00534558` resolves to `GetProcAddress`. This dates the table-driven binding rewrite to 1.6.1 within the retained releases. The adapter changes discussed below are changes to which DLL function each name resolves to, while the EXE preserves the destination slot.

The final 1.6.1 lookup table contains 34 distinct pointers into the original export-name bank at `0054d3a4..0054d67c` (end exclusive). The complete 728-byte bank, including inter-string padding, matches the original (SHA-256 `7c3cf89a2e44e08130a0095c94de418316d561a9aea01773e467e3f3c1dd9391`). The new pairs reuse the existing strings at their original addresses. The changed behavior comes from the lookup loop and its mandatory-export checks. The 1.6.1 PE relocation directory marks all 68 pointer DWORDs in `004f8390..004f84a0` as HIGHLOW and leaves both zero terminator DWORDs at `004f84a0..004f84a8` without fixups. Reproduce with `objdump -p` and compare the HIGHLOW RVAs to the 4-byte stride from `0x0f8390` through `0x0f849c`. For reconstruction, each row holds a pointer to an export-name string and a pointer to the writable destination slot. The destination slot holds the resolved function pointer only after binding. Sorting the 34 slot addresses yields all consecutive DWORDs from `009ef900` through `009ef984`. They lie in zero-filled `.bss` in both the original and 1.6.1. The module handle at `00564a6c` instead has a file-backed zero in both images. The final cached descriptor cell at `007a3a5c` also lies in zero-filled `.bss`, outside the export slot array. These are image-load initial values. Repeated load and cleanup follow the separate paths below.

Modern reuses the original loader's former entry region as **data**. Disassembling Modern at `004f8390` produces misleading instruction text from pointer pairs. Conversely, current Modern function addresses cannot be assigned to original code merely because the addresses match.

## 2. Mandatory export checks

Original loads the module, performs the explicit lookups, then sets success register EBX to 1 at `004f86dc`. It does not test each lookup result. At `004f86fa..004f874b`, a non-null set-state pointer triggers selector `0x1f`, value `0x68`. A non-null about pointer triggers descriptor inspection. If either pointer is absent, that call is skipped; the shown paths can still return success. Other missing exports are also not rejected individually in this loader.

Modern iterates each pair: `LODSD`, null-name termination test, `GetProcAddress`, `TEST EAX,EAX`, then pointer store (`004f84c1..004f84d7`). **Any missing export branches immediately from `004f84d0` to cleanup `004f8506`.** Only after all 34 bindings succeed does it call set-state with the same `0x1f/0x68` arguments and call about (`004f84d9..004f84e3`). It therefore requires all 34 entries, rather than just resolving and retaining whatever the DLL supplies.
The 1.6.1 call order distinguishes three checks. A missing export prevents both driver calls. If all exports resolve, the loader calls set-state with `(0x1f, 0x68)` and immediately calls about, with no test of the set-state result between them. It then rejects a null descriptor or a descriptor whose DWORD at `+8` differs from `0x68`. Only an accepted descriptor is stored at `007a3a5c`. A failure during export resolution therefore cannot reach this publication, while a descriptor failure occurs after the set-state call. These are distinct effects when tracing failed driver startup.

## 3. Descriptor checks differ

Original at `004f8753..004f8791`:

- Null about result skips validation and retains the loader's current success value.
- Descriptor DWORD `+0` equal to `0x33444658` sets `00564410` to 1; other signatures do not immediately fail.
- Descriptor DWORD `+8` must equal `0x68` when a non-null descriptor is returned. Otherwise a diagnostic path clears success.

Modern at `004f84e9..004f84f5`:

- A null descriptor fails loading.
- DWORD `+8` must equal `0x68`; mismatch fails loading.
- Stores the accepted descriptor pointer at `007a3a5c`.
- This loader contains no equivalent DWORD `+0` signature classification. Do not describe it as stricter on every possible property: the new checks strengthen mandatory exports/null handling, while the old signature side effect is absent here.

The meaning of the signature flag and all downstream descriptor fields is outside this bounded comparison. `0x68` is the literal checked field/value; equating it with an entire structure size or API version needs independent layout evidence.

### Glide internal failure is a separate layer

The [paired Glide follow-up](original-modern-glide-reference-identity.md#internal-provider-failure-is-not-a-null-about-result) now traces a concrete cold-about branch: final driver internal provider-loader return0 still yields its prepared nonnull descriptor with+8=68h and zero mode count. That result passes this EXE's local descriptor gate; mode count is not checked here. The separate complete mode enumerator skips eligibility/callback calls when count is zero. This is conditional static control flow, not a successfully observed driver load or a proof of later initialization/fallback behaviour.

## 4. Failure cleanup, return and fallback

Modern stores the module handle before export resolution. Missing export/null descriptor/mismatched `+8` all call `004f8514`. Cleanup exchanges `00564a6c` with zero (`004f8517`). A previous zero handle skips both FreeLibrary and the slot-clear loop. For a nonzero previous handle, it calls FreeLibrary (`004f8522`), then clears every destination slot through the same table (`004f8528..004f8537`). Loader clears EBX after failure, writes EBX to saved EAX at `[ESP+0x1c]`, and restores registers with POPAD (`004f850b..004f8512`): EAX returns zero or the loaded module handle. A successful load also attempts cleanup registration via `004f7c20` at `004f84ff`; the [shared callback registry](original-modern-shell-open.md#startup-registers-the-callback-it-does-not-directly-open-the-url) now establishes the registration facility, with the failure boundary below.

Original returns its EBX success flag through EAX at `004f870c`; this is a different success representation. On initial LoadLibrary failure, it formats `"%sa"` using the requested name (`004f871a..004f872a`) and retries LoadLibrary (`004f8730`), before returning to the binding path. Modern's shown loader has no corresponding suffix retry: initial load failure jumps to its zero-return path. The initial failure also differs in its writes. The original stores each LoadLibraryA result, including zero, to `00564a6c` at `004f83a7` and `004f8737`. In 1.6.1, the zero-result branch at `004f84b4` skips both the handle store and cleanup and returns zero. It leaves any preexisting handle, export slots and cached descriptor untouched by this routine. This is distinct from a failure after a module has loaded, which enters the cleanup described above. Preexisting state at an actual failed call remains unverified.

## 5. Driver-specific configuration before loading

Modern `004b5844` implements a configuration-driven path absent as a corresponding routine at that same original entry. Static inspected sequence:

| Modern address | Observed behavior |
|---|---|
| `004b5845..004b5874` | If bit 0 of `0055eb2c` is clear, read `NFS3/ThrashDriver`, default `dx7`, into 56-byte stack storage and pass it to `004b57f4`. |
| `004b5877..004b58ba` | Get executable path, walk backward to its last backslash, append `\\drivers\\` and selected driver; call optional DLL-directory wrapper `004f1ed4`. |
| `004b58bf..004b592b` | Form driver-directory `thrash.ini`, require its existence, read `THRASH/File`, append it to the directory, require the resulting file. Missing config/file or empty File returns zero at `004b5a38`. |
| `004b5931..004b5978` | Read `THRASH/Type`, lowercase its first byte: d→`0x40`, v→`0x10`, s→`2`, other→`1`, stored at `007a3a58`. |
| `004b597b..004b5999` | Read `THRASH/FogSupport`, default zero; normalize nonzero to 1 at `007a3a54`. |
| `004b599e..004b59e4` | Read `DDRAW/DisableMaxWindowedMode` and `DDRAW/NoDwmOffForPrimaryLock`, each default zero; true sets bits 12/1 of `007a2790`. False does not clear those bits locally. |
| `004b59e4..004b5a2d` | Read an 8192-byte `ENV` section into stack storage, split each entry at its first `=`, then call SetEnvironmentVariableA on name/value. Entries without `=` are skipped. API return values are not checked locally. |

The 1.6.0 and 1.6.1 constructors both supply the same fallback address, `0053f62c`, to the profile string reader at `004fb714`. The bytes there change from `dx6` to `dx7`. Both constructors skip the read when command-line bit 0 of `0055eb2c` is set. Both upstream archives ship `ThrashDriver=nglide` in their root `nfs3.ini`, so the changed executable fallback does not specify the renderer selected by an untouched shipped configuration. Verify the calls at `004b584c` and `004b5868` and extract each archive’s INI member.

API identities follow the binaries' import tables, not string inference. The path walk assumes an appropriate backslash exists; this inspection does not establish robust handling of every truncated/API-failure input. The parser `004b57f4` lowercases ASCII, converts `/` to `\\`, splits an `@` suffix and stores a decimal numeric suffix at `007a3a70`; its 55-byte copying/termination limitations are already documented in [detailed notes](detailed-analysis-notes.md#renderer-driver-path-and-numeric-suffix-004b57f4). An absent/invalid numeric suffix retains the previous value. The [command-line follow-up](original-modern-command-line.md#duplicate-driver-options-name-and-suffix-are-separate-state) traces how reverse argument iteration can combine a name and retained suffix from different options, and how an empty driver option still suppresses the INI read.

The 1.6.0 setter at `004b57dc` additionally sets EDX to the
start of the output and updates it after every normalized
backslash. It still stores the entire normalized path in
`007a3a74`. The 1.6.1 setter wraps its body in PUSHAD/POPAD
and drops that EDX tracking. In both inspected INI startup
paths, the following directory construction reads the entire
buffer and makes no use of the earlier EDX value. The 1.6.0
INI caller lowercases its buffer before calling the setter,
while 1.6.1 delegates that work to the setter. This comparison
covers the local path assembly and ABI. It does not establish
every consumer of the old EDX value or runtime file resolution.


This verifies the Modern-side mechanism and a changed loader, not a complete map of original driver selection. Original `004f87e0` separately handles `THRASH_DRIVERNAME` and a leading `!`; callers and historical selection tables still need mapping before a complete precedence comparison is claimed.

## 6. Original environment override and selection wrapper

The [selection/compatibility manifest](evidence/audits/original-modern-renderer-selection.json), reproduced by `python3 analysis/scripts/audit_renderer_selection_difference.py`, retains additional hash-pinned spans. Original wrapper `004f87e0..004f882d` takes a candidate name in EAX and explicitly preserves EDX:

- If the candidate begins with `!`, advance past it and skip environment lookup.
- Otherwise call `0050ead0` with file-backed key `THRASH_DRIVERNAME` at `0054d700`. A non-null result replaces the candidate; a null result leaves it unchanged. There is no nonempty-value test in this wrapper.
- Set `00564a68` to 1 if it was zero. If module handle `00564a6c` is already nonzero, call `004f87a0` before invoking loader `004f8390`; otherwise invoke the loader directly.

The inspected environment reader walks the pointer array at `00a0b154`, compares a name prefix and requires the following byte to be `=`, then returns the value pointer (`0050ead0..0050eb29`). This is stronger evidence than the key string alone, but the comparator’s full case/locale semantics and environment-array initialization are outside this scope.

Original selector entry `004b59c0` accepts an index in EAX, rejects unsigned indices above 10, and dispatches through a jump table. Its first inspected branch obtains a candidate from table `0055fd68` and calls the wrapper at `004b59f9`. The 11 table strings, in index order, are `nulla.dll`, `softtria.dll`, `softlina.dll`, `voodooa.dll`, `voodoo2a.dll`, `ragea.dll`, `d3da.dll`, `powervra.dll`, `powervra.dll`, empty, empty. These are candidate names, not 11 proven successful drivers or a complete account of every selector branch. Modern’s INI/driver-directory path is already traced above; no general claim is made that environment overrides disappeared everywhere in Modern.

## 7. Modern DirectDraw compatibility dispatch

After configuration succeeds, `004b5a6c` loads mask `007a2790`; if nonzero it invokes `004b57c4` **before** renderer loading at `004b5a7f`. The compatibility helper resolves the file-backed pair `DDRAW.DLL` / `SetAppCompatData` through `004f1ebc`. Its underlying module helper first calls GetModuleHandleA, then LoadLibraryA only when no module handle is returned (`004f1ea0..004f1eba`); GetProcAddress resolves the export. Missing module/export makes the compatibility helper return without calls.

For a resolved export, the helper scans the least-significant set bit using BSF, clears it in its private ESI copy with BTR, and calls the export after pushing **0 then the bit index** (`004b57df..004b57ec`). Thus mask bits 1 and 12 produce calls with index 1 then index 12 and a second stack argument of zero; it does not pass the mask or its powers-of-two values to the export. The loop stops when its local copy becomes zero, leaving the global mask unchanged. ECX, EDX, ESI and EDI are explicitly saved; API return values are not tested.

This connects `NoDwmOffForPrimaryLock` and `DisableMaxWindowedMode` from their configuration writes to actual optional-interface calls. No export implementation was executed or inspected here. The undocumented operation meanings, supported Windows/Wine versions, module lifetime and actual performance/DWM behavior remain unresolved. A successful lookup or an unchecked call is not evidence that the requested OS behavior took effect.

## Release-note traceability and remaining work

- **MP161-006**, stricter driver validity: statically supported by the mandatory-export and non-null descriptor checks above. The retained 1.6.0 comparison below dates both checks to 1.6.1.
- **MP140-040**, renderer initialization refactor: loader table loop, shared cleanup and changed return/fallback behavior are confirmed examples, not exhaustive coverage of initialization.
- **MP140-042**, ENV settings from selected thrash.ini: the Modern path is confirmed. Replacing every previous hard-coded environment write is not established.
- **MP161-008/009**, compatibility options: current key reads/defaults/bit writes confirmed. Historical rename from DirectDrawLagFix and the downstream OS effect require separate evidence.
- **MP150-044**, driver-directory wrappers: existing [optional DLL-directory wrapper analysis](detailed-analysis-notes.md#optional-dll-directory-export-wrapper-004f1ed4) and its caller support a search-directory mechanism. Wrapper loading on each supported OS/DLL is untested.

The [initialization comparison](original-modern-renderer-initialization.md) now maps all original selector targets and Modern type branches. Next: trace selector producers/callers and remaining descriptor consumers; inspect the actual renderer DLLs for changes attributed to those components. Static acceptance checks do not establish that any particular third-party renderer loads or renders correctly.

## Removed original renderer snapshot bank

The [snapshot audit](evidence/audits/renderer-context-snapshots.json), reproduced by `python3 analysis/scripts/audit_renderer_context_snapshots.py`, classifies the large NOP region **`00517170..00517580`**. Original complete bodies **`00517170..00517362`** and **`00517370..0051755e`** restore/save a renderer snapshot. Both bodies and original cleanup wrapper **`004f87a0..004f87d9`** are entirely NOPs at their old addresses in official Modern.

Each snapshot is **35 DWORDs /140 bytes** at`00564a70 + 140*index`: module handle plus the34 THRASH pointer slots already mapped above. Both functions accept signed EAX indices0..7; out-of-range values are replaced with0 and processing continues. They do not return a checked invalid-index error. Restore additionally writes active index`00564a68`; save does not establish the same active-index update. EDX is saved/restored; EAX is working state rather than a verified Boolean return.

Original cleanup wrapper reads current module/index, conditionally calls FreeLibrary, clears module handle`00564a6c`, calls restore with index0, then saves into the previous index. Thus the bank participates in the observed cleanup sequence, not merely an unused table inferred from data. Slot0 contents, all bank producers and runtime switching admission remain unresolved; do not infer complete lifetime safety from this local path.

Modern's table-driven unload-and-slot-clear routine is documented earlier in this chapter. The change is removal of these original snapshot-bank bodies/cleanup path in favor of the inspected Modern mechanism, **not proof that multiple rendering APIs or drivers disappeared**. The existing loader comparison already distinguishes static DirectDraw removal from dynamic renderer support. No DLL, snapshot helper or cleanup routine was executed.

## Release-note reconciliation: directory layout, type fallback and reporting

The loader audit now asserts the final parser literals and exact instructions behind three additional catalog links. This is final-pair/static evidence, not proof of when each change first appeared.

- **MP120-004, directory/configuration structure:** the executable-relative driver directory, per-driver `thrash.ini`, File checks and type dispatch are established above. The final game-setting key is literal **`ThrashDriver`**, not the historical source bullet's `VideoDriver`. Moreover Type is read with a null default argument at `004b593e`; only its returned first byte is lowercased and inspected. Returned `d/v/s` select64/16/2, while any other byte, including0, takes `MOV AL,1` at `004b5965`. An empty returned Type therefore selects the generic mask in this local code; it is not a locally rejected missing required field. The File/existence gates must not be conflated with Type validation. Provider/string-reader failure behavior remains untested.
- **MP120-005, configurable capabilities:** `THRASH/FogSupport` and its default0/nonzero-to1 store are verified, and the initializer's state-query gate can clear it again. This supports the fog-override mechanism, not guaranteed visible fog or the entire bundled claim. The final parser does not establish the named `LightBeams` capability; its [historical reader and packaged settings are now verified](#historical-lightbeams-reader-and-capability-defaults), with rendered effects unresolved.
- **MP120-007, failure reporting:** the Modern initializer routes inspected configuration/load/init failures through the MessageBox-based diagnostic helper `004b570c`, documented in the startup requirements comparison. This supports explicit failure reporting in the final path. The original already has diagnostic paths: for example `004f8830` tests the about pointer and, when absent, supplies diagnostic metadata and calls `00401010` at `004f88a9`. Thus the source bullet's broad absence-of-original-reporting assertion is not established. The [shared terminal ExitProcess boundary](original-modern-startup-requirements.md#shared-termination-chain-reaches-exitprocess) is now verified for paths reaching the exit wrapper; other diagnostic sinks, pre-exit hooks, all failure paths and actual dialogs remain unverified.

**MP120-006 has partial historical support in the follow-up below; its whole-lifetime wording remains unverified.** The final low-level loader `004f84a8` starts with a LoadLibraryA request; it has no initial nonzero-handle guard that by itself proves one load for the entire process. Cached descriptor use in enumeration and removal of the original snapshot-bank paths do not establish how often all higher-level initialization/recovery callers run. Establish caller lifetime and unload/reload ownership before upgrading that claim. The separate Voodoo wrapper's cached `glide3x.dll` handle is a different module/dependency and must not be substituted for the EXE's THRASH-driver lifetime.

The [catalog](modern-patch-change-catalog.md) therefore labels the three supported claims partial and retains the lifetime claim as vendor-only. The evidence manifest records final key/type/fog contracts; earlier original callback-installation captures remain linked through the selection/lifecycle reports. No configuration API, driver or game was executed.

## Final package capability-key inventory

Run [the packaged configuration inventory](scripts/inventory_packaged_driver_configuration.py). Its [manifest](evidence/audits/packaged-driver-configuration.json) pins the official archive, all22 selected EXE/DLL/INI members (two EXEs,11 DLLs, nine INIs), the parsed settings and exact literal file offsets. It reads archive members without loading code or replacing installed configuration.

| Packaged driver directory | THRASH/File | THRASH/Type | THRASH/FogSupport |
|---|---|---|---|
| `dgvoodoo` | `voodoo2a.dll` | `voodoo` | 1 |
| `dx5` | `dx5a.dll` | `d3d` | Absent |
| `dx6` | `dx6a.dll` | `d3d` | 1 |
| `dx7` | `dx7a.dll` | `d3d` | 1 |
| `dx8` | `dx8a.dll` | `d3d` | 1 |
| `glide3x` | `voodoo2a.dll` | `voodoo` | 1 |
| `nglide` | `voodoo2a.dll` | `voodoo` | 1 |
| `softtri` | `softtria.dll` | `software` | Absent |

These are **packaged defaults**, not effective settings on this machine. Six of the eight driver INIs explicitly supply FogSupport; the inspected EXE parser supplies fallback0 when it gets no configured value. The packaged game INI uses `ThrashDriver=nglide`. That does not override user-edited INIs, command-line selection or earlier initialization state in this analysis.

A case-insensitive byte search finds **no `LightBeams` or `VideoDriver` literal** in the22 selected members, under either ASCII or UTF-16LE encoding. The same pinned README contains `LightBeams` at line403 in the v1.2.0 capability-settings bullet. This is a historical/final-package mismatch in available evidence, not proof that the old feature never existed or all beam rendering was removed. Raw searches omit compressed/encoded or dynamically constructed strings, external components and other encodings; packed provider contents are not unpacked here. The result does not qualify game or provider behavior.

For **MP120-005**, the FogSupport parser/configuration portion is supported; the [LightBeams historical reader/configuration pair is now verified](#historical-lightbeams-reader-and-capability-defaults); final control mechanism and visible effects remain unresolved. For **MP120-004**, the final ThrashDriver spelling is independently confirmed by both EXE literal and packaged INI. Keep those distinctions when choosing a reconstruction interface: a historical README spelling must not silently become a final-binary option name. No historical introduction date or runtime rendering success is inferred.

## Compatibility mask persistence and adapter return contract

The expanded [selection audit](scripts/audit_renderer_selection_difference.py) now asserts the exact BSF/BTR/PUSH/CALL loop, both configuration BTS instructions and the actual module/procedure IAT names. Its [manifest](evidence/audits/original-modern-renderer-selection.json) records the bounded state/register contract in addition to the complete existing captures.

Within the two-setting block `004b599e..004b59e4`, nonzero reads set global mask `007a2790` bit12 (`DisableMaxWindowedMode`) or bit1 (`NoDwmOffForPrimaryLock`); zero reads branch around BTS. Thus, absent other writes, the local update is:

`after = before | (disable != 0 ? 0x1000 : 0) | (no_dwm != 0 ? 0x2 : 0)`

This is an accumulating set operation, **not assignment of the complete mask from current Boolean settings**. False/default0 does not locally clear a prior bit. Reconfiguration lifetime, initial global ownership and concurrent writes still need caller analysis before inferring an observed stale-setting bug.

Adapter `004b57c4` copies incoming EAX into ESI, obtains optional `DDRAW.DLL!SetAppCompatData`, and iterates its private copy in ascending set-bit order. Input`00001002h` produces `(1,0)` then `(12,0)` stack-argument calls. BTR modifies ESI only; it does not clear the published global mask. A repeated adapter call can therefore reissue those requests. The selected provider's signature, callee stack cleanup and interpretation of indices remain external ABI requirements, not implementation proof from the name alone.

The adapter saves/restores ECX, EDX, ESI and EDI. It returns without a provider call if lookup fails, leaving EAX0. With a resolved export and zero input mask, BSF sets ZF and the loop exits with EAX still containing the resolved pointer. With a nonzero mask, EAX is whatever the last provider call left; that result is not tested or normalized. Therefore it must not be reconstructed as a reliable Boolean success API merely because a decompiler gives it a scalar return. Its ordinary loader caller also does not establish OS success by checking that return.

Underlying `004f1ea0` first uses GetModuleHandleA and requests LoadLibraryA only on a null result. `004f1ebc` resolves the export afterward. These local bodies do not track whether a module handle is borrowed or a newly acquired load reference, and show no corresponding FreeLibrary; whole-process module lifetime/cleanup remains unverified. The evidence establishes optional requests and local state handling, not a DirectDraw/Wine compatibility effect, reduced lag, supported OS range or historical default. No DLL/API execution, compatibility toggle or timing test occurred.

## Optional driver-directory export: caller-to-wrapper evidence

The loader audit now includes the complete31-byte wrapper `004f1ed4..004f1ef3` and asserts its strings and caller, extending the earlier [annotation](detailed-analysis-notes.md#optional-dll-directory-export-wrapper-004f1ed4). Final Modern settings construction prepares the driver-directory buffer at `007a3930`; at `004b58b5` it loads that address into EAX and calls `004f1ed4` at `004b58ba`. The next instructions continue path/configuration construction without testing EAX.

The wrapper saves EBX/ECX/EDX, retains the supplied directory pointer in EBX, and resolves **KERNEL32.DLL / SetDllDirectoryA** through `004f1ebc`. If resolution returns zero it skips the call and returns zero. Otherwise it pushes the original pointer, invokes the resolved function and forwards its raw EAX result. There is no per-wrapper lookup cache, local path validation, module release, automatic restoration of the prior directory or error translation. Reusing the common resolver means a previously loaded module can be reused; absence of a lookup cache must not be described as loading a new module on every call.

This is a proven dynamically resolved interface and a concrete directory-search request preceding renderer loading, supporting **part of MP150-044**. The stronger claim that *all* renderers can use *any* wrapper from their directories on Windows XP SP1+ is not established: successful export lookup/call, each dependency's actual resolution, supported OS behavior and DLL lifetimes have not been tested. The final binary pair cannot establish the introduction release. The catalog therefore marks this mechanism partial, rather than upgrading the whole compatibility claim. No DLL search state was changed during this audit.

## Missing-driver diagnostic correspondence

MP161-007's missing-driver subclaim maps to `004b5a58..004b5a6c`. The caller invokes configuration constructor `004b5844`, tests EAX and, on zero, supplies message `0053d1a4` (“The thrash driver is not found.”) to fatal diagnostic helper `004b570c` at `004b5a67`. The loader audit asserts this complete20-byte sequence and exact message. The configuration constructor's missing INI, empty File and absent target-file returns described above therefore share this diagnostic; its wording does not establish that only an absent DLL can cause it.

The following load attempt is distinct: `004b5a7f` calls `004f84a8`; its zero return selects `0053d1c4` (“Cannot load the thrash driver.”) at `004b5a88`, then calls the diagnostic helper at `004b5a8d`. Both strings are pinned by the audit. Together with the [root-path diagnostic](original-modern-startup-paths.md#release-note-correspondence-root-path-diagnostic), this maps both named final-build mechanisms in MP161-007. Actual dialogs, all error causes, absence of analogous original diagnostics and the release-specific introduction date remain unverified. This is static branch/string evidence, not a reproduced startup failure.
The 1.6.0 caller at `004b5a15` branches on the global about slot `009ef980` after loading. Its zero case reports an invalid driver. It then calls `004f8a50` and checks the global video-ready value `00564364`. In 1.6.1, the corresponding load branch tests the loader’s EAX result at `004b5a84`. This connects the new missing-export and descriptor rejection paths to the startup diagnostic. The old slot-based check observes whether the about function pointer exists, while the new check observes the result of the full loader validation. See the [video initialization comparison](original-modern-renderer-lifecycle.md) for the next stage.

## Deferred cleanup registration and zero-handle boundary

The expanded loader audit asserts `004f84fa..004f850d`: it supplies callback `004f8514`, calls the shared registrar and ignores its EAX result before publishing the loaded module handle as success. The shared registrar can return−1 when its signed count is at least32. That local failure therefore does not turn this loader path into failure or trigger immediate cleanup. This is a conditional lifetime limitation; actual registry saturation, resource leakage or missing shutdown cleanup was not observed. Other explicit cleanup calls and process-level module teardown remain separate.

The cleanup callback itself uses PUSHAD/POPAD, preserving EDX on ordinary return as required by the inspected callback-dispatch loop. Its zero-handle branch at `004f851d/1f` jumps straight to POPAD, so it does **not** unconditionally sanitize all export slots. When the exchanged old handle is nonzero, it calls FreeLibrary and then clears slots regardless of the API result, which is not tested locally. A reconstruction must preserve these version-specific conditions rather than turn cleanup into a stronger always-clear guarantee. No callback, loader or DLL API was executed.

## Cached descriptor is separate from cleared export slots

Modern cleanup `004f8514..004f853b` has no literal operand for cached descriptor cell `007a3a5c`, and that cell is not a destination in the34-entry export table. Consequently the inspected cleanup does not explicitly reset the cache as part of its slot-clearing loop. The expanded audit pins this distinction, the complete refresh helper `004f853c..004f8548`, and all ten literal address occurrences in the official executable. Eight are known consumer operands; the two direct publications are loader store `004f84f5` and refresh store `004f8542`. Computed/alias writes and external mutation remain unexcluded.

The refresh helper calls about slot `009ef980` and immediately stores returned EAX, without a local null check. The [renderer lifecycle comparison](original-modern-renderer-lifecycle.md) establishes a refresh call during mode application; the [texture comparison](original-modern-texture-loading-followup.md) establishes consumers replacing fresh queries with cached reads. These observations define a required ordering/ownership contract: those reads require a valid current descriptor, and clearing export slots alone does not establish that condition or invalidate every cached reference.

This is not proof of a reachable stale-pointer fault. Descriptor storage could have other ownership, consumers may be gated away after unloading, or other code may reset the cache through aliases. Required follow-up is that lifecycle/admission contract and the driver's descriptor allocation lifetime, not an assumption that FreeLibrary necessarily leaves a dangling pointer. A deliberate reconstruction can strengthen invalidation only as an explicit behavior change; it must not silently attribute that stronger policy to this executable. No DLL or target code was run.

## Historical DirectDrawLagFix configuration relocation: 1.3.0 to 1.3.1

**Verified statically; work done for this configuration-source question.** The
[reproducible audit](scripts/audit_directdraw_config_release_boundary.py) and
[retained bytes, disassembly, imports and archive/member hashes](evidence/audits/directdraw-config-release-boundary.json)
compare the adjacent author-hosted packages. This establishes MP131-001's
mechanism, rather than inferring it from packaged INI contents.

| Detail | 1.3.0 | 1.3.1 |
|---|---|---|
| Filename producer | `004a6e8d..004a6eaa`: GetModuleFileNameA into `007a263c`, replace final four bytes with `.ini` | `004b5775..004b57bd`: module directory, `drivers\`, selected driver name from `007a3a74`, then `\thrash.ini`, into `007a3930` |
| Section/key | `[NFS3] DirectDrawLagFix` | `[THRASH] DirectDrawLagFix` |
| Reader | Helper `004b55d8` calls integer reader `004fb6f0`; API call `004fb70a` uses filename `007a263c` | Direct GetPrivateProfileIntA call `004b5862` uses filename `007a3930` |
| Default supplied | Caller supplies1; reader's existing override lookup can replace the fallback before the INI API | Literal0 |
| Application | Zero skips optional compatibility call | Zero skips call to helper `004b55dc` at `004b586c` |

Under the shipped executable basename, the old filename is `nfs3.ini`; it is
actually derived from the module filename, so renaming the executable changes
that name. The new driver name is obtained from `[NFS3] VideoDriver` on the
ordinary configuration branch (`004b5748..004b5772`); its parser
`004b561c..004b5668` normalizes slash characters and separates an optional `@`
suffix. The nonzero preselected-driver branch reuses existing name storage.
The string-copy helper `004f93a8..004f93ba` leaves EDI at the copied terminator,
which explains how the successive path components are concatenated.

The optional compatibility tail is **57 byte-identical bytes**:
old `004b55f2..004b562b`, new `004b55e0..004b5619`. It tries
GetModuleHandleA/LoadLibraryA for `DDRAW.DLL`, then GetProcAddress for
`SetAppCompatData`; a successful lookup reaches `PUSH0; PUSH0ch; CALL EAX`.
The INI guard was removed from inside the helper and placed in the selected
driver configuration loader. Neither API availability nor its effects were
observed. The later final-version bitmask dispatch documented above is a
separate implementation; this historical evidence does not verify the 1.6.1
key rename.

**Limits and follow-up:** configuration routing and supplied-default changes
are verified. Actual settings with overrides, driver selection, API effects,
Windows performance and displayed results require controlled runtime evidence.
Path interpretation assumes successful normal module-path retrieval, a
backslash, sufficient capacity and DF0 for string operations; no robustness
claim is made. No target/provider/API execution, executable edits or saved
Ghidra changes were performed.

## Historical compatibility rename and section change: 1.6.0 to 1.6.1

The [read-only release-boundary audit](scripts/audit_directdraw_rename_boundary.py)
retains [pinned complete setting/adapter spans](evidence/audits/directdraw-rename-boundary.json).
It verifies the historical portion of MP161-008 while leaving OS effects
unverified. This is more than a string rename:

| Contract | 1.6.0 | 1.6.1 |
|---|---|---|
| Section/key | `[THRASH] DirectDrawLagFix` | `[DDRAW] DisableMaxWindowedMode` |
| Integer API/default | GetPrivateProfileIntA,0 | GetPrivateProfileIntA,0 |
| Local state update | `004b5932` assigns the returned integer to `007a2790` | `004b59b9` sets bit12 only for nonzero input; zero skips the write |
| Additional option | Neither named key present | `[DDRAW] NoDwmOffForPrimaryLock` independently sets bit1 at `004b59dc` |
| Dispatch | `004b5a02..004b5a10` tests nonzero; helper `004b57bc..004b57da` requests index12 | Helper `004b57c4..004b57f3` scans set bits and requests each index |

Both resolve `DDRAW.DLL!SetAppCompatData`. The old helper pushes0 and12;
with only bit12 set, the new helper requests the same pair of stack arguments.
Thus a nonzero old option corresponds locally to a nonzero new option's
request12, **not** to interpreting the old integer itself as a bitmask. This
does not establish whole-state equivalence: old settings overwrite the state,
whereas new nonzero options accumulate bits and false options do not clear
previous bits. Bit1 is an additional request with separate configuration.
The new section literal at `0053f730` is **DDRAW**, not THRASH; copying the old
section while merely renaming the key would not match this parser.

The final dispatcher ABI, return-value and lifetime limits in the preceding
sections still apply. Historical key/section/default and local dispatch
mechanisms are verified; Windows/Wine effects, timing, all initialization
writers and reconfiguration outcomes require separate evidence. No executable,
DLL, API or instruction probe was run, and no saved database was modified.

## Historical LightBeams reader and capability defaults

**Verified static historical reader; rendered effects unresolved.** The
[audit](scripts/audit_lightbeams_history.py) retains
[EXE identities, instruction bytes and all six1.2.0 driver INIs](evidence/audits/lightbeams-history.json).
This closes the missing historical reader/configuration evidence for
MP120-005. The final-package negative search above remains valid, but cannot
be used to dismiss the historical setting.

In1.2.0, `004b57e3..004b581a` derives defaults from the first lowercased Type
character. `004b581d..004b5844` reads `[THRASH] LightBeams` using the selected
driver configuration filename buffer `007a3930`; its fallback is the existing
DWORD `007a392c`. Any nonzero API result becomes1, then stores to that DWORD.
The separate instruction at `00470ad4` tests bit0 of the same global and
branches to `00470b1b` when zero. The [three-version setter comparison](original-modern-state14.md#historical-lightbeams-key-controls-this-setters-admission) identifies this as the state14 setter: its historical name is not proof of beam-render identity. This establishes a real local consumer gate,
not complete beam rendering or physical capability.

| Type prefix |1.2.0 LightBeams fallback |1.2.0 FogSupport fallback |
|---|---:|---:|
| d |1 |0 |
| v |1 |1 |
| s or other |0 |0 |

The adjacent FogSupport reader `004b5844..004b586c` uses global `007a3a64`
as its fallback and stores **0 or4**, not0 or1. Do not transfer the final
version's different destination/normalization contract into this historical
build. In1.3.1, `004b580a..004b5851` instead supplies literal0 to both reads,
retaining the LightBeams0/1 and FogSupport0/4 normalizations and destinations.
Thus the fallback change is distinct from the configured values.

The pinned1.2.0 archive explicitly supplies both keys in all six driver INIs:
LightBeams1 for dgvoodoo/nglide/dx5/dx6/dx8,0 for softtri; FogSupport1 for
dgvoodoo/nglide/dx6 and0 for softtri/dx5/dx8. These are packaged defaults,
not observed effective configuration or proof of successful fog/beam support.

**Still unknown:** full downstream effects, compatibility with borrowed
renderers, visible results and the exact key-removal boundary. The final
pinned1.6.1 EXE lacks the case-insensitive ASCII literal; this does not prove
beam rendering was removed, or exclude another control mechanism. No target,
API, driver or instruction probe was executed; executable/database bytes
were preserved.

### 1.5.0 replaces the LightBeams setting with a contextual fog gate

The retained 1.4.0 EXE reads `[THRASH] LightBeams` with default 0 at `004b5ae8..004b5b0b`, normalizes the result to 0 or 1, and stores it at `007a3a54`. The state-14 setter tests bit 0 of that byte at `00470ad4`. At the same setter address, 1.5.0 instead calls `00472158`, which checks the effective fog gate `007a3a64`. With that gate disabled, the helper maps the input to −1 unless the cache at `00678b40` already contains −1, in which case it returns zero and the setter exits. With the gate enabled, it returns the incoming EAX. The producer at `004b58c4..004b58e7` now reads `[THRASH] FogSupport`, still with default 0, and stores the normalized result at the reused address `007a3a54`. Both import slots resolve to `GetPrivateProfileIntA`. See the [contextual gate comparison](original-modern-state14.md#menu-fog-admission-becomes-contextual-at150) for the new fog inputs.

All seven retained 1.4.0 driver INIs contain `LightBeams`; none of the eight shipped 1.5.0 driver INIs contains it. In DX5 the sole file change is deletion of `LightBeams=1`. `File=dx5a.dll`, `Type=d3d` and `DirectDrawLagFix=1` remain identical, and neither DX5 INI requests `FogSupport`. Thus using identical INI text alone would not equalize these versions' state-14 handling. Actual emitted renderer requests and the visible horizon remain untested.

Reproduce from the pinned [1.4.0 and 1.5.0 nfs3.exe identities](original-modern-projection.md#the-150-wide-angle-edge-glitch-remains-unattributed) and `drivers/*/thrash.ini` archive members. Resolve the key/section arguments as PE strings. DX5 INI SHA-256 values are `efd7a2492380b31abc45c9884d71e95f091239751b08ae1d712376bae08ef4bb` and `77cdb61083d6563cc34109996b957a54dd3254c30dab7e0f1398eb0cae066a5f`, respectively.

## Removed legacy DirectDraw enumeration wrapper and register adapter

The [read-only audit](scripts/audit_removed_ddraw_enumerator.py) retains
[complete bytes, imports, disassembly and bounded reference searches](evidence/audits/removed-ddraw-enumerator.json).
It explains all64 changed bytes in outside-function interval
`004ed904..004edbc0`: preceding636 bytes `004ed904..004edb80` are identical;
only adapter `004edb80..004edbb7` (55 bytes) and nine alignment bytes are
replaced by Modern NOPs. Adjacent COM helpers are not therefore classified as
rewritten or removed.

Original wrapper `004ebae0..004ebaf0` (16 bytes) saves ECX/EDX, pushes incoming
EAX as the enumeration context, pushes callback `004edb80`, and calls thunk
`00533e80`, which jumps through imported `DirectDrawEnumerateA` at `0053466c`.
Modern NOP-fills the wrapper as well and lacks that named static import.

The original adapter receives four stack arguments and forwards them to the
context-supplied callback using the game's register convention:

| Incoming callback argument | Forwarded register/behaviour |
|---|---|
| GUID pointer | EAX; if null, substitute a pointer to a local16-byte zero copy |
| Description pointer | EDX |
| Driver-name pointer | EBX |
| Enumeration context | ECX, invoked with `CALL ECX` |

The zero template is file-backed at `004eb420`. Four MOVSD instructions copy
it to the stack, assuming DF0. The substituted pointer is temporary; a
reconstruction must not expose it as permanently owned GUID storage. The
adapter saves/restores EBX/ESI/EDI, discards the callback return, sets EAX1,
and returns with `RET10h` (16 stack bytes). It does not locally promise
ECX/EDX/flags preservation or validate the callback pointer. Under normal
callback return, the adapter's return remains1 regardless of callback result.

**Reachability unresolved:** both executable code-section scans have zero
relative-E8 candidates targeting wrapper `004ebae0`, and whole-file searches
have zero literal pointers to that wrapper. The adapter has one original
literal pointer (the wrapper operand), none in Modern. These are bounded
encoding searches, not proof that the original path was dead: computed or
indirect entries and external callers remain possible. Static import removal
also does not exclude another dynamically resolved enumeration mechanism.
Required follow-up is a verified caller/registration or runtime trace before
claiming a changed device list or startup behaviour.

**Status:** done for these removed implementations and interval partition;
verified static evidence. No DirectDraw API, DLL, game or instruction probe
was run, and executable/saved database bytes were preserved.

## Historical nGlide configuration precedes provider loading

**Verified static mechanism; provider effects untested.** The [historical audit](evidence/audits/nglide-config-history.json), reproduced with `python3 analysis/scripts/audit_nglide_config_history.py`, pins the author-hosted1.2.0 archive and its `drivers/nglide/nglide.dll`, paired `drivers/dgvoodoo/voodoo2.dll` and nGlide `thrash.ini`. These are bundled adapter counterparts, not authenticated retail-original drivers. No archive member is executed.

| Step | Historical nGlide address | Observed instructions |
|---|---|---|
| Cached handle gate | `60001028..60001035` | Nonzero provider handle skips configuration/loading and reaches success. |
| Adapter-directory setup | `60001049..6000106b` | GetModuleFileNameA on the stored module handle; walk backward to the last backslash and leave destination immediately after it. |
| Added configuration call | `6000106b` | Calls complete helper `6000d8a0..6000d916`; the paired dgVoodoo loader instead begins copying the provider filename here. |
| Section read | `6000d8a8..6000d8ca` | Append `thrash.ini` using retained copy helper `600012c0..600012ca`; read `[NGLIDE]` into8192 bytes through GetPrivateProfileSectionA. |
| Name/value loop | `6000d8d0..6000d90d` | Build `NGLIDE_` plus ASCII-uppercased key in a256-byte temporary buffer; split on the first `=` and pass the unchanged value to SetEnvironmentVariableA at`6000d900`. Skip entries without `=`. |
| Provider request | `60001070..6000109c` | Overwrite the filename suffix with `glide3x.dll`; first attempt full adapter-relative path at`6000107f`, then bare name at`60001090` if loading fails. |

The complete118-byte configuration helper and217/212-byte loader bodies are retained with hashes, bytes and disassembly. The uppercase helper `60009850..6000985e` changes only ASCII a–z. Packaged settings translate as follows; these are requested strings, not verified nGlide enum semantics:

| Packaged key/value | Requested environment variable/value |
|---|---|
| Resolution=0 | NGLIDE_RESOLUTION=0 |
| Aspect=0 | NGLIDE_ASPECT=0 |
| Refresh=0 | NGLIDE_REFRESH=0 |
| Vsync=1 | NGLIDE_VSYNC=1 |
| Gamma=5 | NGLIDE_GAMMA=5 |
| Splash=0 | NGLIDE_SPLASH=0 |

**Release-note qualification:** MP120-025 has partial support for a concrete special adapter mechanism, without an exhaustive adapter difference map. MP120-026 has bounded static support: the writes precede both provider-load attempts on the cold-handle path. MP120-027 has partial support: an empty returned section exits without writes, but this helper does **not** clear inherited or earlier environment values. Removing the section therefore cannot by itself guarantee use of global nGlide settings; provider precedence, registry access and effective settings remain unverified. Reloading with an already cached provider also skips this helper.

Profile-section return, environment-write results and filename API failure are unchecked locally. Name construction has no local256-byte bound check. Missing sections, truncation and malformed input are not runtime-tested; ordinary well-formed packaged entries are the established interpretation. The helper preserves ESI/EDI but consumes incoming EDI as the filename-suffix destination; it is not an ordinary parameterless portable C routine. Its stack scratch storage does not establish safety of shared filename/environment/provider state or concurrent calls.

This is the historical special `[NGLIDE]` implementation in a DLL. The final EXE's generic `[ENV]` mechanism above is a separate, later configuration route. Neither static mechanism proves successful provider loading, visible rendering or original/Modern race compatibility.

## Early filename and device suffix interface, then driver-key rename

**Verified static parser/settings history; no DLL or INI execution.** The [driver-option audit](evidence/audits/driver-option-history.json), reproduced with `python3 analysis/scripts/audit_driver_option_history.py`, pins author-hosted1.1.0,1.3.1 and1.4.0 EXEs. It connects early filename/device parsing with the adjacent key-rename boundary, without claiming access to the1.0.0 predefined-alias implementation.

| Version | Captured INI key/default | Selected read branch |
|---|---|---|
|1.1.0 |`VideoDriver=dx5` fallback |`004b5748..004b5775`,48-byte buffer |
|1.2.0–1.3.1 |`VideoDriver=dx6` fallback |Same address range; selected-driver directory mechanism already documented above |
|1.4.0 |`ThrashDriver=dx6` fallback |`004b5a23..004b5a50`,56-byte buffer |

The DX6 fallback persists through 1.6.0, including all four 1.5.x releases. Version 1.2.0 is the first checked release with DX6 instead of DX5, preceding the 1.4.0 key rename. In 1.2.0 and 1.3.0, the reader at `004b5761` supplies the fallback at `0053ee54`. To reproduce the later checks, find calls to `004fb714` whose EBX points to `ThrashDriver`, then resolve their EDX string in the same executable. Version 1.6.1 changes the fallback to DX7 as described above.

The shipped root INIs follow a different sequence. Extract `nfs3.ini` from each of the twelve [upstream releases](captures/modern-differences/upstream/history/) to reproduce the active assignments.

| Release | Shipped setting | Executable fallback |
|---|---|---|
| 1.0.0 | `VideoDriver=Voodoo2` | `d3d` |
| 1.1.0 | `VideoDriver=Voodoo2` | `dx5` |
| 1.2.0 | `VideoDriver=dx6` | `dx6` |
| 1.3.0–1.3.1 | `VideoDriver=nglide` | `dx6` |
| 1.4.0–1.6.0 | `ThrashDriver=nglide` | `dx6` |
| 1.6.1 | `ThrashDriver=nglide` | `dx7` |

The `nglide` directory already ships in 1.2.0. Comparing its three members with 1.3.0 shows that `thrash.ini` and the configured `nglide.dll` adapter are byte-identical. Only the companion `glide3x.dll` changes, retaining its 1,409,024-byte size. The shipped 1.3.0 selection therefore activates an existing driver layout while also shipping a changed Glide provider. To reproduce, hash the three `drivers/nglide/` members in the two archives. Successful runtime selection remains untested.
The replacement provider identifies itself as nGlide 1.04.3 in the version resource, up from 1.04.2. All 129 PE exports retain their name, ordinal, RVA and forwarding status. The DLL’s section sizes match, but 624,952 paired byte positions in `.text` differ. These measurements establish a provider build change with a stable export table. They leave individual implementation changes and runtime compatibility open.

These are code-supplied fallbacks, not observed user settings or guaranteed loaded drivers. They establish **MP140-045's live1.3.1→1.4.0 key rename**, rather than relying on README text or a changed string alone. Captured branches have no alternate-key retry; computed/other caller aliases remain outside this inspection. The final directory/configuration mechanism is separately mapped earlier in this chapter.

Early1.1.0's complete151-byte parser`004b57d4..004b586b` accepts ESI pointing to a byte string. For ordinary nonempty inputs it writes path buffer`007a3a74`, prepending`.\` unless the input begins`.\` or`./`, converts`/` to`\` during copying, and terminates the copied filename when it consumes`@`. It appends`.dll` unless the copied path already ends in those four bytes. The preceding settings branch passes through an input-normalization helper; full locale/exception semantics are not requalified here. LoadLibraryA receives this buffer at`004b5775..004b5780`.

If the consumed delimiter was`@` and the following byte is ASCII0..9, the parser supplies format`%d` and destination`0055fdbc` to`004f0548`. No suffix/invalid-leading-byte path clears that device field locally. The scan return is not checked here; complete overflow, trailing-input and destination-state semantics remain dependencies. Thus filename and device setting can have separate retained lifetimes, as in the later [duplicate-option analysis](original-modern-command-line.md#duplicate-driver-options-name-and-suffix-are-separate-state), but their early storage is different.

For well-formed lowercase inputs, derived requests include`dx5`→`.\dx5.dll` without a local device write, and`dx5@2`→`.\dx5.dll` plus an attempted integer2 write. These are string/instruction deductions, not parser executions or successful device selection. Empty input returns before local path/class/device updates. The decrementing copy counter and extension look-behind are not a general safe-string contract for malformed or unusually short inputs; do not silently replace their access footprint during faithful reconstruction.

Early basename first-byte classification writes d→6, v→4, s→1, other→0 at`007a3a54`. **That address is not a stable cross-version semantic field:** final uses`007a3a54` for FogSupport and type mask`007a3a58`, while its numeric suffix goes to`007a3a70`, not early`0055fdbc`. A port must map contracts by version/producer/consumer, not reuse a final Ghidra label at an early address.

**MP110-001/002 advance to partial historical support:** the early retained EXE has a filename-based loader request and an integrated`@device` parser. The [recovered 1.0.0 comparison below](#version-100-reads-a-separate-device-key) now establishes the predecessor’s table match and separate device read. **MP140-045 advances to bounded static support** for the adjacent live key rename only. DLL availability/export checks, actual selected hardware, full parser domains, user configurations and rendered results remain unverified. No DLL, parser, game, API, instruction probe or saved Ghidra database was executed or changed.

## DX7 fog opt-in changes in152 while its driver bytes remain identical

**Follow-up:** the [mode/enable comparison below](#fog-formula-setup-separates-from-ordinary-enable-state-in152) now supplies the EXE-side mechanism left unresolved at this configuration checkpoint.

**Verified package configuration and selected historical reader/state boundaries; API107 compatibility mechanism remains unresolved.** The [DX7 opt-in audit](evidence/audits/dx7-fog-optin-history.json), reproduced with `python3 analysis/scripts/audit_dx7_fog_optin_history.py`, pins author-hosted1.5.1/1.5.2 archives and both EXEs. It extracts the named DX7 members without loading them.

| Artifact/property |1.5.1 |1.5.2 |
|---|---|---|
|`drivers/dx7/dx7a.dll` |110,592 bytes; SHA-256`8f3ed9676611d65f40b5dde537aab5813d2e2a854c08fdf3b08b7d19a7a25d5e` |Whole file byte-identical |
|`THRASH/FogSupport` in DX7`thrash.ini` |0 |1 |
|Other parsed THRASH values |File=`dx7a.dll`, Type=`d3d`, DirectDrawLagFix=`1` |Same |
|EXE FogSupport reader |`004b58e8..004b590b` |`004b58f8..004b591b` |

Each35-byte reader span pushes filename buffer`007a3930`, fallback0, the version-specific `FogSupport`/`THRASH` string pointers, and calls IAT`0053466c`, independently bound to KERNEL32.GetPrivateProfileIntA. Both then normalize a nonzero return to1 and store support DWORD`007a3a54`. The literal pointer addresses move, but the checked read/default/normalization contract remains the same. This proves how the changed package default can publish support1 under normal successful configuration selection; it does not prove the active installed file or every later writer.

The complete409-byte state-cache dispatcher`00431900..00431a99`,33-byte environment-state15 helper`00470aa0..00470ac1` and78-byte environment-state14 helper`00470ad0..00470b1e` are byte-identical across151/152. These negative boundaries rule out attributing the claimed historical fix to an edit in those particular bodies, just as whole-DLL equality rules out a new DX7 driver implementation in this pair. Equal code can still consume different state, configuration or callers. The effective state gate at`007a3a64` is distinct from parsed support`007a3a54`; this audit does not collapse them or prove their complete producer chain.

**MP152-002 advances to partial configuration support:** the advertised151→152 boundary explicitly opts the unchanged DX7 driver into fog. The wider claim of improved Thrash API v107 compatibility, its adapter/version contract and actual visible DX7 fog remain unresolved. A whole-interface or rendered compatibility claim requires additional evidence; neither DLL equality nor the INI change settles it. Earlier original/final [capability configuration](#historical-lightbeams-reader-and-capability-defaults) and [support-trial linkage](original-modern-dx5-reference-pair.md#exe-fog-trial-connects-to-the-rejected-dx5-selector) remain separately qualified and must not be retroactively assigned to every historical version. No target, provider, profile API, instruction probe, compiler or Ghidra write was used.

## Fog formula setup separates from ordinary enable state in152

**Verified historical EXE change and selected DX7 provider branches; rendered fog and full API107 specification unverified.** The [mode/enable audit](evidence/audits/fog-mode-enable-history.json), reproduced with `python3 analysis/scripts/audit_fog_mode_enable_history.py`, follows the preceding opt-in review. It supplies the missing EXE-side mechanism, so the earlier “configuration only” assessment is superseded within this checked contract. The driver remains byte-identical; configuration and game-side state requests both change.

### Effective mask stops forcing every nonzero result to4

Version1.5.1 helper`00431c20..00431c40` computes the bitwise intersection of support`007a3a54`, option`006fd1d4` and context`00559234`, replaces a nonzero result with4, stores it at effective gate`007a3a64` and returns. Version1.5.2 moves the helper to`00431c1c..00431c33`, retains the same three input operations and store, but removes the TEST/conditional-MOV4 normalization. Its23-byte body matches final exactly.

| Support, option, context | Raw intersection |151 effective gate |152/final effective gate |
|---|---:|---:|---:|
|1,1,1 |1 |4 |1 |
|1,0,1 |0 |0 |0 |
|1,1,0 |0 |0 |0 |
|1,2,1 |0 |0 |0 |
|4,4,4 |4 |4 |4 |

These are derived bitwise values, not live settings or instruction probes. Support is normalized0/1 by the checked historical profile reader, but arbitrary inputs must not be treated as a logical AND:1 AND2 is0 even though both operands are nonzero. Producer/domain validation remains separate.

### A new setup request selects4 independently

Version1.5.2 adds helper`00431c34..00431c4d`: if support`007a3a54` is nonzero, it calls cached state setter`00431900` with selector EAX=`15h` and payload EDX=4; otherwise it returns without that request. At`004c4e64`, a former jump-over-NOP span becomes CALL to this helper followed by a jump to`004c4e75`, before the checked gameplay loop. The complete53-byte callsite prefix and25-byte helper match final exactly.

Retained scene-state restore`00431b40..00431bb4` later supplies selector15h with effective gate`007a3a64` at`00431b89..00431b99`. Its116-byte body and the409-byte cached-state dispatcher match151/152/final. Thus ordinary intersecting1 inputs change the subsequent state payload **4→1**, while an earlier supported-only setup still requests4. Off/unsupported contexts can still yield0. The cache can suppress repeated provider calls; a source request is not proof that the driver is called on every invocation.

A linear `objdump -d -Mintel` scan finds one direct call to the mode-setup helper in each retained EXE from 1.5.2 through 1.6.1, always at `004c4e64`. That caller jumps to `004c4e75` and replaces EAX without inspecting the helper result. The cached setter compares and stores the request in `00554e5c` before driver dispatch, so a rejected mode 4 can still leave 4 cached on this path. In 1.6.1 the separate startup fog trial calls the driver slot directly and reads the return before proceeding. The startup trial therefore avoids the cached setter’s repeat suppression and uses rejection to clear support. This comparison covers those two call paths and leaves indirect callers and intervening cache writes open.

The original, 1.5.2 and 1.6.1 EXEs all ship seven file-backed DWORDs initialized to `0xffffffff` at `00554e54..00554e70`, including the selector 21 cache at `00554e5c`. Their identical helper at `004318c0..004318f6` restores that sentinel to all seven cells. A direct-call scan identifies the same five sites in these builds: `00431aa4`, `00431af4`, `00431b65`, `00431bc4` and `004bc176`. The scene-state restore itself resets the cache at `00431b65` before requesting selector 21. Repeat suppression therefore only applies if the cached value still matches at dispatch. An intervening reset permits the same ordinary payload to be sent again. Reproduce with `objdump -s` for the data range and `objdump -d -Mintel` for the helper and its direct callers.

The selector 21 cache-hit branch at `00431a52` returns the setter’s initial result 1 without calling the driver. The miss branch returns the driver result and keeps the cached value even when that result is zero. For example, with a distinct initial cache value, a driver rejection of mode 4 produces return 0, while an immediate repeat produces return 1 without retrying. The all-ones reset value also participates in the ordinary equality check, so requesting payload `0xffffffff` immediately after reset would take the hit branch. This is an instruction-derived edge case. No ordinary caller has been shown requesting that payload. The compared original and final setter bodies implement the same behavior.

### The unchanged DX7 dispatcher gives those payloads different meanings

In the pinned identical DX7 DLL, export`_THRASH_setstate@8` enters`60003ca0`. Its low-selector dispatch maps15h through byte table`60006aec` index19 and DWORD table`60006a34` to`60004c44`. The retained raw provider branches distinguish:

- **Payload4:** subject to capability guard`6005ab0c`, stores mode4 at`60018850`, clears`60018854`, and sends raw state/value pairs23h/1 and8ch/0 through helper`60008a10`, followed by configured colour/parameter requests.
- **Payload0:** requests state1ch/0, clears`60018854` and reaches the success continuation.
- **Payload1:** under its guard/mode conditions requests state1ch/1; subsequent handling depends on stored mode, including a separate mode10h route. This is not the payload4 setup branch.

The audit retains the dispatcher prefix/table selection and these selected arms. Raw state IDs, conditional admission and branch destinations are direct evidence; complete device-call semantics, all mode branches, failures and rendered output are not established here. The nonzero mode-versus-enable distinction is visible in the binary contract without pretending that a version string supplies an authoritative Thrash API107 specification.

**MP152-002 remains partial, now supported beyond configuration:**151→152 separates initial mode4 selection from ordinary effective enable1/disable0 requests, and the unchanged DX7 driver distinguishes those payloads. The paired INI change simultaneously opts DX7 into support. This is a concrete mechanism consistent with the advertised compatibility fix; it does not prove successful fog on every device, all driver variants or complete API107 interoperability. No target, DLL, API, instruction probe, compiler or Ghidra write occurred.


## DX7 provider is added to the150 package

**MP150-027: verified package inclusion.** The [archive/PE audit](evidence/audits/dx7-package-introduction.json), reproduced with `python3 analysis/scripts/audit_dx7_package_introduction.py`, pins author-hosted140/150 archives. The140 listing has no members under `drivers/dx7/`;150 contains exactly `drivers/dx7/dx7a.dll` and `drivers/dx7/thrash.ini` there. Member hashes, sizes and DLL export names/RVAs are retained in the evidence.

The150 INI specifies `File=dx7a.dll`, `Type=d3d`, `FogSupport=0`, `DirectDrawLagFix=1`. The bundled DLL is an i386 PE with THRASH exports, including `_THRASH_setstate@8`. This verifies a configured provider is bundled, not merely a DLL name found in an EXE string. It does not prove which renderer an installed game selects, successful loading/device creation, or visible output. Absence is scoped to the named archive directory, not every renamed binary or earlier external distribution.

This finding does **not** establish MP150-028's Motor City Online source ancestry or MP150-029's default dithering policy. Neither follows from the DLL name, typed3d option or inclusion date. The existing151/152 comparison separately establishes the later FogSupport opt-in change; it is not retroactively assigned to150. No provider, API or target instructions were executed and no Ghidra state was changed.


## DX7 contains an explicit dithering-disable request

**MP150-029: partial instruction/API support, not a validated default-state lifetime.** The [DX7 request audit](evidence/audits/dx7-dither-requests.json), reproduced with `python3 analysis/scripts/audit_dx7_dither_requests.py`, pins the150 archive/DLL from the package-introduction audit and cached Microsoft SDK header hashes.

At `6000a6f8..6000a707`, the DLL loads object `60058d9c`, pushes value0 and state1Ah, then calls vtable+50h. The selected successful producer chain requests IID_IDirect3D7 at `600096ec` and uses CreateDevice to write that object at `60009f97..60009fb0`; the audit verifies its IID bytes and instruction witnesses. Microsoft's [IDirect3DDevice7 declaration](https://raw.githubusercontent.com/microsoft/win32metadata/main/generation/WinSDK/RecompiledIdlHeaders/um/d3d.h) places SetRenderState at slot20 (+50h for32-bit pointers), while [the state enum](https://raw.githubusercontent.com/microsoft/win32metadata/main/generation/WinSDK/RecompiledIdlHeaders/um/d3dtypes.h) identifies decimal26 as D3DRENDERSTATE_DITHERENABLE. This establishes a selected request to disable dithering, rather than guessing from an untyped numeric constant.

The same150 dispatcher maps THRASH selector5 through table index5 to `60004b6e`. That branch compares EBX with EDX, selects value1 or0, and calls wrapper `60008a10` with state1Ah. The wrapper reaches the same object's vtable+50h after optional setup/flush work. The selector branch's complete input/EDX provenance and EXE callers remain unqualified here; it demonstrates an alternative request path, not an always-disabled invariant.

The zero-request slice does not test the API result. The initializer follow-up below identifies its entry and one direct caller. Parent/export reachability, all reset routes, subsequent state overrides and actual device output remain follow-up requirements before claiming the advertised default throughout rendering. No original-driver dithering comparison or Motor City Online ancestry is established. The static audit made no DLL/API/target-instruction calls and no Ghidra changes.

Header inputs are cached under ignored `analysis/captures/modern-differences/dx7-api-headers/`; the manifest records source URLs and exact hashes. They are inspection inputs, not a newly installed SDK or toolchain.


### Disable request is on the checked initializer's normal path

The expanded [request audit](evidence/audits/dx7-dither-requests.json) identifies entry `6000a490`, directly called at `60009ec0`. Its complete aligned prefix through `6000a707` has seven local branches; each is forward and rejoins no later than `6000a6f8`, the disable-request start. There is no local early RET or indirect jump in this prefix. Consequently, **if preceding calls return normally**, entry reaches the DITHERENABLE0 request. A fault or nonreturning external/helper call is not excluded by this local argument.

The wider setup sequence includes calls through the same device object's vtable+14h near its entry and+18h at `6000aa2a`, ending with RET at `6000aa3d`; the audit retains the aligned tail. This strengthens the interpretation of a setup sequence, without declaring every intervening indirect target, capability branch or state mutation understood. The full parent routine/export admission leading to `60009ec0`, all initializer callers and later selector5 overrides remain open. MP150-029 stays partial: normal-path reachability within this initializer is verified, while permanent state and rendered dithering are not.


### Mode export contains the selected setup call chain

The expanded request audit now verifies these direct call edges, decoding each witness from its declared routine entry and recording the entry-to-call byte extent/hash:

| Routine entry | Call address | Target |
|---|---|---|
|`60003750` (`_THRASH_setvideomode@12`) |`6000383d` |`60002850` |
|`60002850` |`60002c93` |`60009680` |
|`60009680` |`60009ec0` |`6000a490` |

This connects the initializer to the exported mode interface at the **selected call-graph level**. It supersedes the earlier absence of a parent/export connection. It does not prove every enclosing branch condition is satisfiable together, every mode request takes this path, or every device/helper call succeeds. The entry-to-call intervals are decoding witnesses, not an independent complete CFG recovery; other calls, indirect branches and embedded tables need their own qualification.

The strongest current claim is therefore a verified export/setup call chain plus a normal-path disable request inside its initializer. Complete admission conditions, reset/override lifetime, selector5's effective inputs, actual driver selection and rendered default remain later work. MP150-029 remains partial; no DLL or game was run.


### Selector5 normalizes its payload against a verified zero

The expanded request audit now retains the complete `60003ca0..60003d64` dispatcher prefix. It initializes EDX to0 at `60003cb4`; the only other EDX reference in that prefix is a comparison, and there are no calls before the final table dispatch. EBX receives the payload at `60003d26`. Selector5's verified table entry reaches `60004b6e`, where EBX is compared with that zero: equal pushes0, otherwise pushes1, followed by state1Ah and the raw-state wrapper call.

Thus the ordinary entry contract is **payload0→DITHERENABLE0; payload nonzero→DITHERENABLE1**. This resolves the earlier EDX-provenance limitation for this route. It does not demonstrate that the EXE actually invokes selector5 after setup, identify its caller input lifetime, or establish API success. A focused search did not identify such a caller; it is not an alias-aware or indirect-call completeness proof and supplies no absence claim. Full post-setup dithering lifetime remains unresolved; MP150-029 stays partial. No target execution or Ghidra edit occurred.


## Historical131 to140 hardcoded Glide environment requests

The [historical audit](evidence/audits/glide-environment-history.json), reproduced with `python3 analysis/scripts/audit_glide_environment_history.py`, pins author-hosted131/140 EXEs and retains disassembly plus exact name/value loads and calls for13 selected requests in131 setup block `004f8953..004f8a51`.

|131 variable names |Value literal |Qualification |
|---|---|---|
|`SST_VIDEO_24BPP`, `FX_GLIDE_SHAMELESS_PLUG` |Empty string |Adapter can convert empty to NULL; do not call this a guaranteed value assignment |
|`FX_GLIDE_NO_SPLASH` |`1` |Request, not observed provider acceptance |
|`SST_RGAMMA`, `SST_GGAMMA`, `SST_BGAMMA`, `SST_GAMMA` |`1.0` |Four separate requests |
|`SST_DUALHEAD` |`1` |Request only |
|`SSTV2_RGAMMA`, `SSTV2_GGAMMA`, `SSTV2_BGAMMA`, `SSTV2_GAMMA` |`1.0` |Four separate requests |
|`SSTV2_DUALHEAD` |`1` |Request only |

All calls reach adapter `004f8b50`; its captured prefix binds imported SetEnvironmentVariableA at IAT `005345dc`, called at `004f8ba1`. It tests existing values/overwrite policy before that API call and has additional CRT bookkeeping outside this prefix. The first two selected calls use EBX0; the others use1. The caller's setup gates and environment contents therefore matter; a request is not an unconditional successful OS write.

All13 named ASCII literals are absent from the140 EXE. The captured140 setup prefix `004f8a50..004f8a84` retains local initialization/call work without those explicit request sequences. This is partial support for **MP140-041**, rather than proof of every legacy setup path's correspondence or an exhaustive environment-writer census. Computed names, inherited values, provider-side settings and API outcomes remain unverified. The separately documented [selected-driver ENV reader](#5-driver-specific-configuration-before-loading) establishes a configurable mechanism; do not infer it clears inherited values or replaces every old write.

This is a historical change within Modern, distinct from original EXE environment-based renderer selection. No environment variables were set and no target/API instructions, game or Ghidra writes were performed.


## Historical nGlide special driver becomes shared Voodoo configuration

The [package audit](evidence/audits/nglide-driver-config-history.json), reproduced with `python3 analysis/scripts/audit_nglide_driver_config_history.py`, compares exact author-hosted131/140 archives. In `drivers/nglide/thrash.ini`, File changes **nglide.dll→voodoo2a.dll**. Type=voodoo, FogSupport=1 and LightBeams=1 remain unchanged.140 omits `drivers/nglide/nglide.dll` and includes an i386 `voodoo2a.dll` whose complete bytes match both140 `drivers/dgvoodoo/voodoo2a.dll` and `drivers/glide3x/voodoo2a.dll`. Archive, config and DLL hashes are retained in the manifest.

|131 `[NGLIDE]` key |140 `[ENV]` key |Retained value |
|---|---|---|
|Resolution |NGLIDE_RESOLUTION |0 |
|Aspect |NGLIDE_ASPECT |0 |
|Refresh |NGLIDE_REFRESH |0 |
|Vsync |NGLIDE_VSYNC |1 |
|Gamma |NGLIDE_GAMMA |5 |
|Splash |NGLIDE_SPLASH |0 |

This is a concrete configured-driver and settings-format migration supporting **MP140-043 partially**. The earlier [special adapter analysis](#historical-nglide-configuration-precedes-provider-loading) documents a mechanism for prefixing/uppercasing NGLIDE section keys; the140 package instead authors the complete environment names. Its selected values match the six earlier values. Actual loader selection, setting precedence, inherited environment, successful API writes and provider acceptance are not established by the INI or equal sibling DLLs.

Do not infer source ancestry or full implementation equivalence from the renamed/shared file. Full131 special-adapter versus140 general-driver behavior remains a separate comparison. These package bytes explain how the advertised configurable approach is authored without claiming every old hardcoded environment path was replaced. No DLL was loaded, no environment variable was set, and no executable/database changed.


### Separate140 Glide3x configuration omits a bundled provider

The expanded [package audit](evidence/audits/nglide-driver-config-history.json) inventories every member under `drivers/glide3x/`:131 has none;140 contains exactly `thrash.ini` and `voodoo2a.dll`. The DLL is the same complete file as the140 nGlide/dgVoodoo copies above, not a separately proven hardware-specific implementation.

The new INI selects File=voodoo2a.dll, Type=voodoo, FogSupport=1 and LightBeams=1. Its ENV section contains only **FX_GLIDE_NO_SPLASH=1**. There is **no `glide3x.dll` in this directory**. This is a package fact, not proof of which installed/system provider would resolve successfully or of the full loader search order.

The 1.4.0 and 1.6.1 adapters in `drivers/glide3x` both try an adapter-relative provider first at `60001074`, then retry `glide3x.dll` by bare name at `6000108b` if loading failed. The validation is stricter than the checked 1.2.0 adapter's initial `_grQueryResolutions@8` gate. In both later adapters, the loop at `60001097..600010bf` requires each of the 56 names in the table at `60001120`, including `_grQueryResolutions@8`. The first missing export takes the cleanup path rather than publishing the handle at `600010bf`. The adapter does not retry another provider after this validation failure. This check follows the two selected archive endpoints and leaves hardware compatibility and the DLL resolved by the OS unverified.

The retained dgVoodoo adapter dates the stricter validation to 1.3.1. The 1.3.0 `drivers/dgvoodoo/voodoo2.dll` is byte-identical to the 1.2.0 copy described below. The 1.3.1 member at the same path hashes to `de501a929c31cd0d878e162c2b06b34088637bfd1871f7992d2af93f7983311a` and checks each result at `600010a9` before publishing the handle at `600010b4`. Reading name/destination pairs until the null name gives 55 required names at `60001130` in 1.3.1. The 1.4.0 Glide3x table at `60001120` retains those names and adds `_grGetProcAddress@4`. These are provider export requirements in the adapter, separate from the game EXE's checks on THRASH exports.

The shipped providers satisfy the name checks in the five inspected adapter/provider pairs. For `drivers/dgvoodoo` in 1.3.1, the adjacent `glide3x.dll` exports all 55 names. For `drivers/dgvoodoo` and `drivers/nglide` in both 1.4.0 and 1.6.1, each adjacent DLL exports all 56 names requested by its paired adapter. To reproduce, extract the two DLLs from each directory, decode name pointers from the adapter table and subtract the provider's PE named-export set. The difference is empty for each pair. This confirms the packaged name compatibility and leaves export implementation, runtime loading, and the unbundled native provider open.

**MP140-044 gains partial support:** a separate named Glide3x driver configuration is added in this exact historical pair. The advertised use on real3dfx hardware, required provider installation, device/API compatibility and rendered results remain untested. “Separate driver” here means separately selectable directory/configuration; the three checked140 THRASH DLL copies are byte-identical. No DLL/provider or environment API was executed and no game/database bytes changed.


## Historical140 and150 dgVoodoo wrappers share versions but differ in bytes

The [package metadata audit](evidence/audits/dgvoodoo-251-packages.json), reproduced with `python3 analysis/scripts/audit_dgvoodoo_251_packages.py`, pins both author-hosted archives and their `drivers/dgvoodoo/glide3x.dll` members. Both are i386 PE files with ProductName=dgVoodoo, ProductVersion=2.5.1.0, FileVersion=3.10.0.0 and description “dgVoodoo 2.51 Glide Wrapper (for Glide v3.10 Napalm)”. Do not confuse the product version with the Glide-facing file version.

|Patch archive |Wrapper bytes |SHA-256 |
|---|---:|---|
|140 |81,920 |`8cfb00c6de02b8fb8eb255b7f4d8053eefea7aadf1dd2de32674cbc269ebe525` |
|150 |83,456 |`541b3b367e2fecf6b982ffc1dc300960f3f2fdeeda203186b361fe3608e757c9` |

The files are different despite identical checked version strings;150 is1,536 bytes larger. Per-section hashes/extents are retained to support a later implementation comparison. Size/hash changes alone do not identify a feature or repair.

**MP150-037 gains bounded static support** for including a wrapper identifying as dgVoodoo2.51/Napalm. **MP140-047 gains partial support:**140 contains that identifying wrapper, but its advertised **WIP16** build identity is not corroborated by the checked metadata. Neither file has a case-insensitive ASCII or UTF16LE WIP literal; this absence does not disprove the vendor's build attribution. Authentication against an upstream build, full wrapper-code changes, installation/loading and rendered compatibility remain unverified. No DLL was loaded or target instructions executed, and no game/database bytes changed.


## Historical nGlide labels and the150 same-version binary change

The [six-package audit](evidence/audits/nglide-version-packages.json), reproduced with `python3 analysis/scripts/audit_nglide_version_packages.py`, pins110/120/130/131/140/150 archives and each `drivers/nglide/glide3x.dll` member. 110 uses root `glide3x.dll`, while the later checked packages use `drivers/nglide/glide3x.dll`. All are i386 PE files; the nGlide label is carried in LegalCopyright, while FileVersion/ProductVersion retain Glide-facing3.10.00.0658.

|Patch |nGlide label |Wrapper bytes |SHA-256 |
|---|---|---:|---|
|110 |nGlide v1.04.1 |1,425,408 |`21e5b7e7f2554b876e2b9c9fa357111bde7b612e6ba8aefef70e1785795b6ed9` |
|120 |nGlide1.04.2 |1,409,024 |`e4a815c565ffd61d18974ea4d139390ee84ba6918b106c1835f861bb61872e5c` |
|130 |nGlide1.04.3 |1,409,024 |`b042e03135ba45553aed5e8c93bf0ca0d2c7056d19e52fe7eee41a98dc849f1d` |
|131 |nGlide1.04.3 |1,409,024 |`b042e03135ba45553aed5e8c93bf0ca0d2c7056d19e52fe7eee41a98dc849f1d` |
|140 |nGlide v1.05 |1,425,408 |`16865452af3bc41ae203f9f11808bd94820477070c011790b5fc66ad0e2963ad` |
|150 |nGlide v1.05 |1,425,408 |`87842a85d1bfda4217e691a9d4412915c74905eed818c5a727e2f2d6b814edb6` |

**MP130-007 gains partial historical support:**120→130 changes the packaged wrapper's self-identification from1.04.2 to1.04.3. FileVersion/ProductVersion remain3.10.00.0658 and must not be mistaken for the nGlide product label. Both files are1,409,024 bytes, with719,158 differing file-byte positions; this large raw count includes layout/build effects and is not a feature count. The130 wrapper is byte-identical to131. Archives, members, complete version strings and section hashes are pinned in the audit.

The full source bullet also promises safe minimization/restoration. Package identity does not establish that behavior: the relevant wrapper window/device loss-and-restore paths and controlled runtime observations remain required. Neither the metadata transition nor identical130/131 bytes demonstrates successful recovery on any OS/provider. No wrapper is executed or installed. This is a dated dependency change relevant to reconstruction, not a newly established EXE fix.

140/150 have equal size and labels but598,121 differing file-byte positions. That is a raw file comparison, not a count of code changes, fixes or features. Section extents/hashes and complete version strings are retained for later build/implementation comparison.
Both v1.05 files also match on all 129 export records (name, ordinal, RVA and forwarder) and all 150 imported DLL/symbol pairs. Hashing `drivers/nglide/glide3x.dll` directly from each later archive shows that the 1.5.0 replacement persists byte for byte through final 1.6.1. This establishes the packaged provider and its PE entry points across the boundary. The advertised repairs still require implementation or runtime evidence.

**MP140-046 gains partial support with a naming caveat:** the retained release note says **gGlide v1.05**, whereas the packaged directory and self-identification say **nGlide v1.05**. Their association is inferred; the source wording is preserved in the catalogue/index. No `drivers/gglide` component is invented from that wording. **MP150-036 gains partial support** for shipping changed nGlide wrapper bytes; the advertised NFS3-specific repairs are not established by metadata or file differences.

Upstream build authentication, exact wrapper-code changes, successful loading and rendered compatibility remain unverified. This is separate from the THRASH `nglide.dll→voodoo2a.dll` migration above: provider wrapper and adapter are different components. No wrapper or target code was loaded/executed and no executable/database bytes changed.


## SoftTri comparison is maintained separately

The [dedicated software-renderer report](original-modern-software-reference-pair.md) is the canonical reference/final44-byte code map. Its [historical follow-ups](original-modern-software-reference-pair.md#historical-and-debug-follow-ups) add140/150 mode-bound dating, allocation/registration linkage, normalized relocations/resources and the appended debug records. These remain static evidence with explicit provenance and runtime limits.

## Voodoo2 reference pair now has a separate inventory

The [author-reference/final Voodoo2 report](original-modern-voodoo-reference-pair.md) matches34 exports and records all3,307 changed code bytes in141 intervals, alongside import/data differences and the four-byte about-prefix publication change. Its baseline is not the earlier local legacy candidate. Reuse the [existing Glide mechanism and code-routing report](original-modern-glide-reference-identity.md#complete-code-section-cluster-routing). The separate report adds131/140 historical helper comparisons and file-backed data localization; complete data lifetimes, historical attribution and runtime outcomes remain pending.

## Historical110 to120 consolidates direct renderer load sites

The [load-site history audit](evidence/audits/renderer-load-sites-history.json), reproduced with `python3 analysis/scripts/audit_renderer_load_sites_history.py`, pins110/120 EXEs and sweeps executable file-backed sections using the same static disassembler. It retains exact section hashes, selected decoded direct-call addresses and loader/switch/cleanup instruction captures. This is a linear-sweep inventory, not a complete interprocedural graph; indirect calls, tail jumps and pointer aliases remain separate.

|Target |110 decoded direct call sites |120 decoded direct call sites |
|---|---|---|
|Old switch wrapper004f87e0 |004b59f9,004b5a32,004b5ad6,004b5c00,004b5cc7,004b5d6f |None in sweep |
|Low-level loader004f8390 |004f8807,004f8827, both inside switch wrapper |004b58aa |
|Old cleanup/snapshot wrapper004f87a0 |004f8820 |None in sweep |
|Snapshot restore00517170 |004f87bd |None in sweep |
|Snapshot save00517370 |004f87c4 |None in sweep |

120 NOP-fills complete old switch envelope004f87e0..004f882e and cleanup004f87a0..004f87d9. Its new selected call supplies path pointer007a3930 directly to004f8390 at004b58aa. This replaces the six inspected branches' switch-wrapper calls with one decoded direct load site; it does not count how often the surrounding setup runs.

Both low-level loader entries still unconditionally reach imported LoadLibraryA at004f839e after their prologue. Neither captured entry contains a preceding nonzero-handle return guard. Their export-binding/failure tails also differ and must not be inferred identical from that shared prefix. A single call site therefore does **not** prove a single load request per process, successful reuse, balanced references or correct cleanup/recovery.

The complete snapshot bodies `00517170..00517362` and `00517370..0051755e` (end exclusive) match byte for byte in the original and every retained Modern build through 1.6.0, despite losing the selected direct callers in 1.2.0. Both spans become entirely NOPs at 1.6.0 → 1.6.1. The surviving pre-1.6.1 bodies hash to `fd6d2a8ad505c5a4c2d5d2bdf2322f8f7af2214f2a7ee76a4e853c0c0b5f80b9` (restore) and `b4adc394b3bc82c0bddc9964a83da44197fe9ae8aef63447f9d68758cbbfe9ef` (save). A linear `objdump -d -Mintel` scan finds exactly one decoded direct call to each entry in the original, 1.0.0 and 1.1.0, both in the old cleanup wrapper. It finds no decoded direct CALL or JMP to either entry in any retained build from 1.2.0 onward. Do not date their physical removal to120 or equate no decoded direct caller with global unreachability.

**MP120-006 advances vendor-only→partial:** the historical pair establishes concrete consolidation of load/switch sites and removal of the inspected snapshot switch wrapper. Whole-process “loaded only once,” actual DLL mapping/unmapping, repeated initialization and every indirect/recovery path remain unverified. The Voodoo provider's separate Glide-handle cache is a different dependency. No DLL, loader, API or target instructions execute; binaries and Ghidra remain unchanged.

## Early120 package contains two configured Glide provider pairs

The expanded [nGlide package audit](evidence/audits/nglide-version-packages.json) now pins the110 root wrapper and120's two provider/adapter/INI triples. It reuses the existing120 identity and [special nGlide adapter evidence](#historical-nglide-configuration-precedes-provider-loading), rather than treating each `glide3x.dll` name as the same component.

|120 directory |INI-selected adapter |Adjacent provider |Provider self-identification |
|---|---|---|---|
|drivers/nglide |nglide.dll,69,120 bytes |glide3x.dll,1,409,024 bytes |LegalCopyright `nGlide 1.04.2` |
|drivers/dgvoodoo |voodoo2.dll,69,120 bytes |glide3x.dll,67,584 bytes |Description `dgVoodoo 2.44 Glide Wrapper (for Glide v3.10)`; ProductVersion2.4.4.0 |

Both INIs specify Type=voodoo, FogSupport=1 and LightBeams=1; the nGlide variant additionally authors six NGLIDE settings. The adapter hashes differ, consistent with the separately inspected configuration helper. Equal adapter sizes do not imply equal bytes or full ABI/behavior equivalence. The manifest records both adapter/provider hashes, complete small INIs and version strings.

110's root wrapper, SHA-256`21e5b7e7f2554b876e2b9c9fa357111bde7b612e6ba8aefef70e1785795b6ed9`, identifies as `nGlide v1.04.1`. Its API-facing FileVersion/ProductVersion remain3.10.00.0658. The120 nGlide provider instead identifies1.04.2, as already established by the later package chronology. Resource labels are build self-identification, not independent upstream authentication.

**MP120-021 gains bounded-static support for the two configured package choices.** The nGlide adapter is actually named `nglide.dll`; the dgVoodoo adapter is `voodoo2.dll`. This qualifies the condensed release note's common-driver wording. It does not prove either triple is selected/loaded successfully or works on real3dfx hardware.

**MP120-028 advances vendor-only→partial:**120 contains a wrapper identifying as1.04.2, but the projected-headlight repair needs code/visual evidence. **MP100-059 has bounded static support for bundled inclusion and the extended API.** The recovered 1.0.0 archive ships the same 1,425,408-byte root `glide3x.dll` as 1.1.0, with SHA-256 `21e5b7e7f2554b876e2b9c9fa357111bde7b612e6ba8aefef70e1785795b6ed9`. Its version resource identifies nGlide v1.04.1 and its PE export table includes a direct, non-forwarded `_grQueryResolutions@8` entry. The [1.0.0 adapter trace](original-modern-dll-candidates.md#voodoo2-query-depth-changes-at-the-rename) verifies the extended request and fallback. The 1.0.0 adapter thunk at `6000d89a` jumps through IAT entry `6000e278`, which its PE import table binds to `glide3x.dll!_grQueryResolutions@8`. This matches the root provider's filename and exact decorated export name. The provider recognizes that request in code. Its export at `1000105f` jumps to `10007470`, where the two comparisons at `10007486` and `10007492` require the same `0x7fff7fff` prefix DWORDs used by the adapter. The special branch enumerates mode candidates, filters width to 640–65,535, height to 480–65,535 and refresh to 60–65,535, and on a nonnull output writes 16-byte records at `10007549..10007569`. The first DWORD is `(height << 16) + width`, exactly the packing decoded by the adapter. The next DWORD is refresh shifted left 16, followed by colour-buffer count 2 and auxiliary-buffer count 1. This verifies the bundled provider's side of the extended request statically. For a nonnull output, the adjacent-record sort at `1000757d..10007626` compares an unsigned key made by swapping the packed dimension WORDs via `10023e82..10023e90`. This orders by width, then height. Equal dimensions are ordered by signed packed refresh, which is ascending refresh for ordinary rates below 32,768 Hz. The loop swaps complete 16-byte records and does not drop repeated dimensions. The branch returns the accepted record count times 16 at `10007650`, also for the null-output sizing call. The matching provider's `_grSstWinOpen@28` export at `1000119f` jumps to `10003570`. The worker masks the second argument with `0x7fffffff` for its comparison at `10003640..1000366e`. A result above `0xff` takes the packed-dimension branch at `100038f8`; it extracts width from the low WORD and height from the high WORD of the original argument and stores them at `1f75c448` and `1f75c4f0`. This connects the provider query's output to the adapter's open request and back into the provider's setup. The actual hardware mode list and successful mode activation remain outside this check.

The release-note hardware recipe MP120-022 has partial static support for selecting the copied adapter. On the ordinary INI route, archived 1.2.0 reads `VideoDriver` at `004b5757..004b5766` and calls its name parser at `004b576d`. The path builder at `004b5775..004b57bd` joins the executable directory, `drivers\`, the selected name and `\thrash.ini`. Thus the prescribed name selects `drivers/voodoo2/thrash.ini`. The extracted dgVoodoo INI specifies `File=voodoo2.dll` and `Type=voodoo`. The EXE reads the File key at `004b586c..004b588b` and substitutes that filename in the same directory before calling the adapter loader at `004b58aa`. There is no prebuilt `drivers/voodoo2` in the archive. The recipe creates that layout while omitting the adjacent bundled Glide wrapper. The copied adapter (SHA-256 `857f8dd4dd997006012ae233722f382068c6c41d20c2f3166ba2b5df79122cc0`) uses `GetModuleFileNameA` to find its own directory and appends `glide3x.dll`. It calls the resolved `LoadLibraryA` import at `6000107a` on that path. A zero result retries with the bare name at `6000108b`. On either successful load, `6000109d` requests `_grQueryResolutions@8` through `GetProcAddress`. Missing that export takes the cleanup and failure route, bypassing publication of the cached handle. Thus omitting the adjacent wrapper allows the bare-name fallback to run if the explicit path fails. This says nothing about which DLL Windows finds by that name or whether native Voodoo hardware accepts the provider. No provider, adapter, game, API or target instruction executes; binaries and Ghidra are unchanged.

### Initial DirectDrawLagFix route in 1.2.0

The key is absent from the retained 1.1.0 executable and shipped INI. Retained 1.2.0 ships `DirectDrawLagFix=1` and implements the `[NFS3]` setting in the helper at `004b55d8`. It supplies fallback 1 to `004fb6f0`. A zero result skips the compatibility call. Otherwise it looks up `DDRAW.DLL` and resolves `SetAppCompatData`, passing stack arguments 12 and 0 if lookup succeeds. This is the same route described above for 1.3.0, before 1.3.1 moves the option into the selected driver INI. This supplies partial static support for MP120-010. Actual OS compatibility effects and the reported performance improvement remain untested.

In 1.2.0, startup calls `004b62c4` at `004a3a5a`, after `004a6e10` and before the call to command-line processing at `004a3a65`. The wrapper calls `004b55d8` at `004b62cf` before it reads the remaining settings shown in its body. Retained 1.3.0 has the same call into the lag-fix helper at `004b62cf`. This places the early compatibility request on the startup settings path, rather than in the later per-driver loader. Successful resolution and any effect on DirectDraw remain runtime questions.

### Renderer initialization failure dialog introduced in 1.2.0

The historical EXEs pinned in the [load-site audit](evidence/audits/renderer-load-sites-history.json) match the SHA-256 hashes of the `nfs3.exe` members streamed from their respective 1.1.0 and 1.2.0 archives. Disassemble both members with `objdump -d -Mintel` and compare the calls at `004b5a11`, `004b5a4a`, `004b5aee`, `004b5c18`, `004b5cdf` and `004b5d87`. Each follows calls to `004f8830` and `004f8930` and is skipped if DWORD `00564364` is nonzero.

All six sites call the termination helper `004f2a7d` directly in 1.1.0. In 1.2.0 they instead call `004b5e88`, which supplies caption `0053ce54` (Need For Speed III) and message `0053c9c8` (Cannot init thrash video driver.) to `004b5e98`. That helper invokes MessageBoxA through IAT slot `00534764` with owner zero and flags `00051010h`, then calls the same termination helper. This dates MP120-007's explicit dialog at the six inspected gates. Earlier diagnostics, other failure paths and actual dialog display are outside this static check.

The installed original executable (SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`) matches 1.1.0 byte for byte across the 24-byte instruction sequence ending with each of those six calls. The original therefore shares the direct termination branch at these gates. The installed Modern executable (SHA-256 `2a20f80465ed53d320f1a6f41c9dde2c07de0bc5525af1f23f8e6aff3e6181fb`) has reorganized renderer initialization. Its [failure reporting](#release-note-reconciliation-directory-layout-type-fallback-and-reporting) must be traced through its own call sites.

The status gate reads shared state rather than a return value. In the original, 1.1.0 and 1.2.0, the checked code at `004f8930..004f8a72` is byte-identical. Its call at `004f8a62` enters `005089d0`, then checks `00564364` at `004f8a67` and returns early on zero. Within `005089d0..00508b1c`, a nonnull callback in `00567dc8` takes over and returns at `00508a19`. The local path clears the status at `00508a7b` when `00508390` returns zero. This is one concrete path to the outer failure gate. Other producers and callback outcomes can affect the shared state.

The installed Modern executable preserves all 333 bytes at `005089d0..00508b1c` but changes the caller span above. Its [startup comparison](original-modern-renderer-lifecycle.md#the-startup-caller-switches-from-a-state-check-to-a-return-value-check) traces the final return-value test. The preserved routine bytes do not establish that the final startup path reaches the same branch or uses the same callback target.

The original, 1.1.0 and 1.2.0 share the complete 132-byte callback installer at `004f8830..004f88b3`. The six inspected gates call it before the wrapper at `004f8930`. A nonzero about-export slot `009ef980` reaches the installer directly. The zero branch calls a diagnostic and jumps to the same installer if that call returns. The store at `004f8874` puts the internal initializer `00517610` in `00567dc8`. If that slot remains set when `005089d0` is reached, the indirect call at `00508a0f` bypasses the local zero-store branch discussed above. All three executables also share the 44-byte zero-state clearing branch at `004f88c0..004f88eb`, which clears the callback slot at `004f88e4`. The installed Modern build uses a different installer span and the direct startup route cited above.

### Original and 1.1.0 share the low-level validation code

For MP110-004, the original and retained 1.1.0 match across all 1,027 bytes of the low-level loader at `004f8390..004f8793` (end exclusive) (span SHA-256 `a89065f76a7fde509536f1d48a22113dd8b41b40868283153679903c61d07392`). In both builds, the path at `004f874d` calls the bound about export when present. A null descriptor skips the version comparison. A nonnull descriptor reaches the check of DWORD `+8` against `0x68` at `004f8764`. On mismatch, `004f876f` clears EBX before the diagnostic, and the common return at `004f870c` copies EBX to EAX. This establishes a shared local validation mechanism. Validation in other callers and the driver's own checks remain open, so the comparison cannot date the advertised improvement.

The original and 1.1.0 also share the decoded switch wrapper at `004f87e0..004f882d`. Its two branches call the same low-level loader after resolving an optional environment override and, when a driver handle is already present, running the old cleanup wrapper. A separate change is visible in 1.2.0. On a null LoadLibraryA return, the original and 1.1.0 branch at `004f83ae` to `004f871a`, format the requested name using `%sa` at `0054d3a0`, and retry LoadLibraryA at `004f8730`. Version 1.2.0 replaces that target span with NOPs and routes the failed load toward the zero-result return at `004f86ee`. The about-descriptor version comparison at `004f8764` still exists. This identifies removal of an alternate-name retry separately from the advertised 1.1.0 validation improvement.

### The descriptor check changes in 1.6.1

The 70-byte legacy about branch at `004f874d..004f8793` (end exclusive) is byte-identical across the retained 1.1.0 through 1.6.0 executables, including the `nfs3.exe` member extracted from 1.4.0. Installed 1.6.1 NOP-fills the old branch but retains the `+8 == 0x68` requirement at `004f84ed..004f84f3`. The new check rejects a null descriptor, caches an accepted descriptor at `007a3a5c`, and drops the legacy local signature side effect. This dates the observed validation rewrite to 1.6.0 → 1.6.1. Driver-specific runtime acceptance remains untested.

The 812-byte explicit binding window at `004f83c2..004f86ee` and the 34 export strings it references match in the hosted original and every retained Modern build through 1.6.0. Each old name PUSH still points to the literal used by the 1.6.1 table for that export. The final loader therefore enforces an existing 34-export interface. Its validation and lookup order change, while the name-to-slot set stays the same. Reproduce by hashing 812 bytes at PE RVA `0xf83c2` and decoding the NUL-terminated string referenced by each of the 34 name operands in the [binding manifest](evidence/audits/original-modern-thrash-loader.json).

Mandatory export binding changes at the same boundary. The complete 812-byte lookup sequence at `004f83c2..004f86ed` matches between the original and retained 1.6.0 (span SHA-256 `4f5d2dc19a1a7ee003cb440b7b2af666b428adad0dc54cb67fff6ac136c66214`). It issues 34 lookups without individually testing the results, and sets EBX to 1 before the final lookup at `004f86e1`. Installed 1.6.1 uses the table-driven path at `004f84c1`, where a zero lookup result branches to cleanup before storing that result. This dates the requirement for all 34 exports to the inspected 1.6.0 → 1.6.1 transition. It does not establish that an older build can safely use a driver missing one of those exports.

The rejection path also changes its local ownership behavior. In 1.6.0, a descriptor mismatch clears the success flag, calls the diagnostic formatter at `004df6c0`, and returns zero. The formatter passes the message to `004ff014`; the rejection branch itself has no DLL-release operation or export-slot clearing. In 1.6.1, the mismatch branches to `004f8506`, which invokes cleanup before returning zero. On a nonzero stored module handle, cleanup clears the handle via XCHG, calls FreeLibrary, then clears the export slots even if FreeLibrary reports failure. These are different local failure paths. The DLL's actual unload and any later cleanup by 1.6.0 callers remain unverified.

The startup caller also changes. In 1.6.0, `004b5a15` calls the loader, then `004b5a1a` tests the about-export slot `009ef980` instead of EAX. The zero-slot path shows “Invalid thrash video driver.” A descriptor mismatch occurs only after a call through a nonzero about slot. If the diagnostic returns and leaves that slot intact, the caller can proceed to `004f8a50` despite the loader's zero result. In 1.6.1, `004b5a84` tests the loader's returned EAX directly, and zero reaches the fatal diagnostic before video initialization at `004b5aa3`. This verifies which failure signal each startup caller consumes. Actual 1.6.0 behavior after a mismatch remains conditional on the diagnostic and initializer.

The decoded direct startup call already tests the about slot in 1.2.0, when it replaces the older switch-wrapper route. The call/test address pairs for `004f8390` and `009ef980` are `004b58aa/004b58af` in 1.2.0 and 1.3.0, `004b58af/004b58b4` in 1.3.1, `004b5c18/004b5c1d` in 1.4.0, `004b59e6/004b59eb` in 1.5.0, `004b5a0a/004b5a0f` in 1.5.1, `004b5a1a/004b5a1f` in 1.5.2 and 1.5.3, and `004b5a15/004b5a1a` in 1.6.0. The 1.2.0 zero-slot path formats a message using the driver name and calls the same MessageBox-based fatal helper at `004b5e98` as the separate initialization dialog. This establishes the about-slot gate throughout the inspected 1.2.0–1.6.0 series. It remains distinct from both the later loader-return gate and the renderer-state check.

The missing-export diagnostic becomes generic at the 1.3.1 → 1.4.0 boundary. In 1.3.1, `004b58bd..004b58e9` reserves 256 bytes on the stack, formats the driver name from `007a3a74` using the format at `0053c99c`, and passes the result to the fatal helper. In 1.4.0 the same zero-slot gate instead passes the fixed string “Invalid thrash video driver.” from `0053c985` directly to `004b5720` at `004b5c2b`. This removes the local formatting step for that failure while preserving the about-slot gate. The separate video-initialization failure reports a different condition.

The fatal helper changes its input contract at that boundary. In 1.3.1, `004b5e98` takes the caption in EAX and body in EBX. In 1.4.0, `004b5720` takes the body in EAX and supplies the caption pointer `0053ce2c` internally. Both pass owner zero and flags `0x51010` to MessageBoxA through `00534764`, then call `004f2a7d` without testing the dialog result. The 1.4.0 change therefore simplifies the caller contract while retaining the local dialog-to-termination sequence.

A decoded direct-call sweep finds eight callers of the shared fatal helper in 1.4.0, eight in 1.6.0, and twelve in installed 1.6.1. The final renderer messages distinguish driver configuration or file lookup failure (`004b5a67`), DLL load or validation failure (`004b5a8d`), and video initialization failure (`004b5ab1`). Other direct callers cover duplicate instance detection, root path length, required files, desktop depth, minimum memory, window-class registration and a missing DirectDraw import. The required-files text is supplied from three distinct call sites in 1.6.1. In 1.4.0, the shared helper also has a direct caller for the DirectX 5 requirement at `004b57ee`; the inspected 1.6.0 and 1.6.1 helpers have no equivalent direct caller. These counts describe decoded sites, with reachability and diagnostics through other helpers outside the sweep.

### Version 1.0.0 reads a separate device key

The [recovered archive and EXE hashes](original-modern-dll-candidates.md#recovered-100-package-separates-code-changes-from-renames)
pin the earlier baseline. Its `VideoDriver` reader at
`004b62c4..004b62ef` calls the string-profile wrapper with a 64-byte
buffer. The selector loop at `004b5749..004b5784` compares that buffer
against entries obtained from the original 11-slot filename table
`0055fd68`. It uses the configured string length for the comparison
and publishes the selected index. The original-style command-line
overrides follow this lookup.

The 1.0.0 INI ships `VideoDriver=Voodoo2`; the reader's fallback at `0053ee70` is `d3d`. At `004b62e4`, helper `004f93b0` lowercases ASCII A–Z in the buffer. The comparison at `004b576b` checks only the configured string length against each filename. The first matching table entries for `d3d`, `voodoo2` and `softtri` are indices 6, 4 and 1, respectively (`d3da.dll`, `voodoo2a.dll`, `softtria.dll`). This establishes all three named choices for MP100-023 before overrides. The comparison permits prefixes and does not establish successful DLL initialization. If an empty string reaches this loop, the zero-length comparison returns equality at `004eb395`, selecting table index 0 (`nulla.dll`) before command-line overrides. The 44-byte table is identical in the supplied original and 1.0.0. In table order it points to `nulla.dll`, `softtria.dll`, `softlina.dll`, `voodooa.dll`, `voodoo2a.dll`, `ragea.dll`, `d3da.dll`, two copies of the pointer to `powervra.dll`, and two pointers to an empty string. The search stops at the first match, so `soft` selects `softtria.dll` and `voodoo` selects `voodooa.dll` before the longer alternatives. A nonmatching string instead exhausts indices 0–10 and calls the diagnostic at `004b5e50` before the override checks. Whether the profile API supplies an empty string for a particular INI entry remains untested.

The 1.0.0 no-match diagnostic at `004b5e50` uses the generic required-files caption at `0053c8fc`. In 1.1.0 the new name path also accepts a filename outside the original table. It passes buffer `007a3a74` to LoadLibraryA at `004b577a`. If loading succeeds, it looks up `_THRASH_about@0` at `004b578c` and calls FreeLibrary at `004b5795` before testing the lookup result. A null module or null export reaches the error formatter at `004b57b2`, which includes the attempted filename. This check resolves the export address without invoking it. The later loader still performs its separate binding and initialization. At 1.1.0 → 1.2.0, the same post-INI entry `004b5775` instead starts building the driver configuration path with GetModuleFileNameA. A linear disassembly across all twelve retained Modern EXEs finds the extra direct push of the legacy about-name pointer `0054d3a4` only in the 1.1.0 preflight. Through 1.6.0 the ordinary binder still pushes it at `004f83c3`. Final 1.6.1 uses the separate table-driven binding described above. This dates removal of the checked preflight route. It leaves indirect or equivalent checks elsewhere outside the search.

The override block at `004b5786..004b584d` disassembles identically in the original and 1.0.0. It tests the flag word at `0055eb2c` in mask order `0x004, 0x008, 0x010, 0x020, 0x040, 0x080, 0x100, 0x200, 0x001, 0x002`. The first set bit selects table index 3, 4, 5, 6, 7, 8, 9, 10, 1 or 2 respectively. If no override bit is set, the preceding selection survives. In 1.0.0 the INI lookup changes that preceding selection while the flag priority is inherited.

Independently, setup at `004b6323..004b6339` passes section `NFS3`,
key `VideoDeviceId` and default zero to the integer-profile wrapper
at `004fb6f0` and publishes EAX to `0055fdbc`. The device setup at
`004b5ce4..004b5cf1` passes that dword through renderer export slot
`009ef944`. In 1.1.0 the inspected producer is instead the
`VideoDriver` parser's `@digit` branch, which writes to the same
device cell. This dates the separate-key to suffix transition.
Full parser edge cases and hardware device selection remain untested.


The recovered 1.0.0 EXE also matches the hosted reference and 1.1.0
across the 1,027-byte loader at `004f8390..004f8793` and the 77-byte
switch span at `004f87e0..004f882d`, with exclusive ends. The
`%sa` format at `0054d3a0` matches in all three. In particular,
1.0.0 already has both the alternate-name retry and the same local
descriptor check. The 1.0.0→1.1.0 boundary therefore preserves this
loader's validation and retry instructions. The inspected retry
is removed in 1.2.0. Other validation paths and the eventual
filename accepted by Windows remain unqualified.

On the two-null path in 1.1.0, the alternate attempt stores its
result to the handle cell `00564a6c` at `004f8737` and jumps to
`004f83b4`. A null handle there branches to `004f86ee`. In
1.2.0 the first attempt's handle store at `004f83a7` remains,
and the null branch at `004f83ae` goes directly to `004f86ee`.
Both failure routes clear descriptor signature flag `00564410`
and return EAX=0 through the same epilogue because EBX was cleared
at `004f83a5`. Neither local route reaches the export resolution
or descriptor calls. Every retained executable from 1.2.0 through
1.6.0 keeps the zero-result store and direct failure branch at
`004f83a7..004f83b4`, with matching decoded epilogue instructions
at `004f86ee..004f8712`. Thus removal of the alternate filename
retry in 1.2.0 and preservation of the prior handle on an initial
load failure in 1.6.1 are distinct release changes. This identifies the preserved failure result
and removed retry without assuming anything about export slots
left over from earlier loads or actions by the caller.

### Direct loader calls across releases

A linear `objdump -d -Mintel` scan for direct calls and jumps to `004f87e0`, `004f8390` and `004f84a8` finds the same early wrapper callers and two loader edges in the original, 1.0.0 and 1.1.0. From 1.2.0 onward the scan finds one direct startup edge per EXE, with no decoded direct edge to the old wrapper. The final build targets the rewritten binder.

| Retained releases | Direct startup call | Loader target |
|---|---|---|
| 1.2.0–1.3.0 | `004b58aa` | `004f8390` |
| 1.3.1 | `004b58af` | `004f8390` |
| 1.4.0 | `004b5c18` | `004f8390` |
| 1.5.0 | `004b59e6` | `004f8390` |
| 1.5.1 | `004b5a0a` | `004f8390` |
| 1.5.2–1.5.3 | `004b5a1a` | `004f8390` |
| 1.6.0 | `004b5a15` | `004f8390` |
| 1.6.1 | `004b5a7f` | `004f84a8` |

This census covers direct executable edges only. It does not establish the total number of runtime load attempts, which also depends on internal retries, caller reachability and indirect paths.

### Early startup checks the about export after the load

The inspected 1.1.0 setup branch calls the switch wrapper at
`004b59f9` and proceeds to `004f8830` without testing its EAX
return. That helper reads about slot `009ef980` at `004f8835`.
The branch later tests `00564364` at `004b5a08`.
In 1.2.0 the consolidated startup caller at `004b58aa` invokes the
low-level loader directly, then tests `009ef980` at `004b58af`.
A zero slot formats the selected name using the diagnostic at
`0053c9a0` and calls `004b5e98` at `004b58da`.
The format says that the named file is not a valid THRASH driver.

The 1.2.0 message is thus selected by the about slot's value,
which can also be zero after an export lookup fails. This branch
does not distinguish that case from a DLL load failure. Local
control flow does not establish how the diagnostic returns or
whether the slot could contain a pointer left by an earlier load.

The 1.2.0 invalid-driver diagnostic at `004b5e98` calls
`USER32.MessageBoxA` through `00534764`, with flags `51010h`.
It ignores the dialog result and calls the zero-status exit thunk
`004f2a7d` at `004b5ea7`. The thunk and finalizer spans
`004f2a7d..004f2a84`, `004dfd04..004dfd55` and
`004ff38c..004ff3ce` match 1.6.1 byte for byte. The 1.2.0 PE also
binds `005344c0` to `KERNEL32.ExitProcess`. Thus the selected
failure path requests process exit after the dialog, provided
the intervening cleanup calls return normally. See the
[shared exit chain](original-modern-startup-requirements.md#shared-termination-chain-reaches-exitprocess).

#### Startup failure signal across retained releases

A decoded sweep of the archived EXEs confirms that the instruction
immediately after the consolidated loader call tests
`THRASH_about` slot `009ef980` in every retained release
from 1.2.0 through 1.6.0. The address of that test moves:

| Release | About-slot test VA |
|---|---|
| 1.2.0 and 1.3.0 | `004b58af` |
| 1.3.1 | `004b58b4` |
| 1.4.0 | `004b5c1d` |
| 1.5.0 | `004b59eb` |
| 1.5.1 | `004b5a0f` |
| 1.5.2 and 1.5.3 | `004b5a1f` |
| 1.6.0 | `004b5a1a` |

At this startup site, 1.6.1 instead tests EAX at `004b5a84`
immediately after invoking the rewritten loader. Extract the root
EXEs and locate direct calls to `004f8390` or, in final,
`004f84a8` using `objdump -d -Mintel` to reproduce. The check
dates the observed failure-signal change for MP161-006. It does
not establish runtime diagnostics or the behavior of other callers.

#### Startup error text becomes generic in 1.4.0

The 1.2.0, 1.3.0 and 1.3.1 zero-about branches all format the
selected name from `007a3a74` into the same invalid-driver message.
The format moves from `0053c9a0` in 1.2.0 to `0053c99c` in both
1.3 releases. The 1.4.0 branch at `004b5c1d` instead directly
passes the fixed text at `0053c985` to the diagnostic helper.
A separate later check of `00564364` supplies “Cannot init thrash
video driver.” from `0053c9a2`. Version 1.5.0 retains those two
fixed strings at `0053d12a` and `0053d147`.

This dates the change in diagnostic detail while the about-pointer
gate remains in use. Actual dialogs and provider behavior were
not exercised.

### Renderer wrapper removal and snapshot body retention

The complete cleanup wrapper at `004f87a0..004f87d9` (57 bytes) and switch wrapper at `004f87e0..004f882e` (78 bytes) match the hosted original in 1.0.0 and 1.1.0. Both spans are all NOPs in every retained release from 1.2.0 onward. In contrast, the snapshot bank at `00517170..00517580` remains byte-identical to the original through 1.6.0 and is first padded in 1.6.1. That separates removal of the wrapper call path from removal of the snapshot bodies.

Reproduce by comparing the two wrapper spans and the snapshot range at PE RVAs `0xf87a0`, `0xf87e0` and `0x117170` in the original and retained Modern archive members. The [outside-function inventory](original-modern-outside-function-index.md) records the final padding separately. The comparison establishes physical removal and its release boundary. Indirect paths before 1.6.1 remain outside this check.

The two neighboring renderer ranges have later boundaries. The 131-byte callback-installer window `004f8830..004f88b3` matches the original through 1.4.0 and is all NOPs from 1.5.0 through 1.6.1. The 322-byte initialization window `004f8930..004f8a72` matches the original through 1.3.1. In 1.4.0 its first 288 bytes become NOPs, while a different routine begins at `004f8a50` in the last 34 bytes. That mixed window is identical through 1.6.0 and becomes entirely NOPs in 1.6.1. The latter 34 bytes are a window boundary inside the newer routine. They should not be treated as its complete body.

Reproduce by reading the two windows at PE RVAs `0xf8830` and `0xf8930` in each archived executable and disassembling the surviving entry at `004f8a50` from 1.4.0. These dates describe the old address ranges. They do not establish equivalence of the replacement initialization paths.

The hosted original and all twelve retained Modern EXEs contain no literal four-byte VA or RVA encoding for either snapshot entry (`00517170` and `00517370`). None of their PE HIGHLOW relocations resolves to any address inside `00517170..00517580`. This rules out a file-backed absolute pointer covered by those relocation tables, including pointers to an interior address. The two original direct calls use relative displacements, so their presence is consistent with these results. Reproduce by scanning the raw EXE for the two entry VAs and corresponding RVAs, then decoding the DWORD stored at each HIGHLOW relocation site. Computed targets, other relative offsets and external modules remain outside this check.

A wider linear-disassembly scan checks direct CALL, jump and loop targets anywhere in `00517170..00517580`, including interior addresses. From outside the range it finds only the two cleanup-wrapper calls in the original, 1.0.0 and 1.1.0, and no such transfers in 1.2.0–1.6.1. The preceding `JMP 00516dfa` at `00517164` and seven following zero bytes also match in all thirteen builds. The decoded predecessor therefore does not fall through into the snapshot entry. Reproduce by selecting decoded direct control transfers whose destination lies in the range and whose instruction address lies outside it, then compare the twelve bytes at PE RVA `0x117164`. These observations bound the known static entry paths. They leave computed transfers and alternate decoding outside the scan.

At the final 1.6.0 → 1.6.1 boundary, exactly 648 bytes change within `004f85c0..004f8b50`, and all become NOPs. Of these, 439 are in `004f85c0..004f879f`, covering the surviving low-level loader tail and its two LEA alignment instructions at `004f8793` and `004f8799`. The other 209 are in `004f8a50..004f8b27`, the shortened 1.6.0 startup wrapper through its return. The intervening `004f879f..004f8a50` and following `004f8b27..004f8b50` are already all NOPs in 1.6.0. These counts compare adjacent releases. The [whole-code ledger](original-modern-outside-function-index.md) compares the final build with the original and therefore reports a larger count for the same region.

### The old descriptor signature flag has only two decoded stores

The hosted original and all retained Modern builds through 1.6.0 clear DWORD `00564410` at `004f86f0` and set it to 1 at `004f8787` when the nonnull descriptor starts with `0x33444658`. Both signature outcomes still reach the same descriptor-size check at `004f8761`. The decoded direct-operand census finds no reader in those builds. A raw scan of the original and 1.6.0 for the four addresses within the DWORD finds only the two store operands, at `004f86f2` and `004f8789`. The 1.6.1 scan finds none.

The file-backed initial DWORD is zero in the original, 1.6.0 and 1.6.1. Reproduce with a scan for the four little-endian address encodings, disassembly of the two stores and a four-byte read at PE RVA `0x164410`. The signature check's removal in 1.6.1 therefore removes a pair of writes with no discovered direct reader. Computed accesses and outside modules remain unverified.

The old null-return branch at `004f8755` and success-value copy at `004f870c` match in the hosted original and all eleven retained Modern releases through 1.6.0. A null about return reaches that copy without clearing the EBX success flag set after loading the module. In 1.6.1 the corresponding null test at `004f84e9` instead branches at `004f84eb` to cleanup at `004f8506` and clears the loader return value. This verifies the null-descriptor rejection boundary across the retained releases and concerns the loader return. Later renderer initialization and actual driver responses are separate.

### All eight configured 1.6.1 renderers export the required interface

The final archive ships eight `drivers/*/thrash.ini` files. Each `File=` value names a DLL in the same directory. All eight configured DLLs are PE32 i386 and expose every one of the executable's 34 required names as direct exports, with no forwarding records for those names. The selection covers `dx5a.dll`, `dx6a.dll`, `dx7a.dll`, `dx8a.dll`, `softtria.dll` and the three packaged `voodoo2a.dll` members. The two bundled `glide3x.dll` members and `eacsnd.dll` export none of the 34 names and are outside that configured renderer set.

Reproduce by reading the eight archived INI files, extracting their named DLLs and comparing the PE export-directory names with `modern_export_table` in the [loader manifest](evidence/audits/original-modern-thrash-loader.json). This confirms the packaged names satisfy the static export gate. Successful module loading, descriptor validation and device initialization still require separate evidence.

The matching 1.6.0 package has the same eight configured DLL paths. Each of its eight DLLs already directly exports all 34 required names, although all eight DLL files change bytes in 1.6.1. The two auxiliary Glide DLLs are byte-identical across the boundary. Thus the stricter executable gate did not require the shipped renderers to add a missing export name.
Comparing the complete PE export directories by name reveals a narrower change. DX6, DX7, DX8 and SoftTri retain every name, ordinal and RVA. In DX5 and all three Glide adapters, `_THRASH_drawpointstrip@8` and `_THRASH_drawpointmesh@12` exchange ordinals 8 and 9 and exchange target RVAs. Every other named entry retains its ordinal and RVA. The executable resolves these names, so the swap changes the address obtained for each point operation. This comparison establishes the export mapping. The target bodies and effective drawing behavior require separate evidence.
The two target bodies are byte-identical across each of those four DLL pairs. In DX5, RVA `0x1578` returns with `RET 12` and RVA `0x15b0` with `RET 8`. In the three Glide adapters, the corresponding RVAs are `0x4250` and `0x42d0`. The final name bindings match those stack-pop sizes: mesh uses 12 bytes and strip uses eight. The 1.6.0 bindings were reversed. This verifies a correction to the named calling-convention contract with the same function bodies. Reachability from in-game drawing and visible effects remain untested.
The final executable contains each slot address exactly once as a little-endian DWORD, in the loader table at `004f83cc` (mesh) and `004f83d4` (strip). In the original and 1.6.0, each occurs in the export binding store and in two renderer snapshot-bank instructions. A whole-file byte scan and code disassembly therefore find no final instruction with either exact slot address as an immediate or displacement. The loader still requires and resolves both names. A draw call through an indexed slot or copied pointer remains possible and is outside this scan.

The paired `thrash.ini` files retain the same `File=` values. DX5, DX6, DX7 and SoftTri remove `DirectDrawLagFix=1` from `[THRASH]` and add `DisableMaxWindowedMode=0` and `NoDwmOffForPrimaryLock=0` under `[DDRAW]`. DX8 changes `FogSupport` from 0 to 1. The dgVoodoo, Glide3x and nGlide INI files match byte for byte. Reproduce by pairing archive members by path, comparing payload SHA-256 and parsing the INI section/key values. This verifies configuration and export names. Individual DLL implementation changes and runtime compatibility need their own evidence.

For DX8 specifically, the package change from `FogSupport=0` to `FogSupport=1` reaches the same parsed capability DWORD, `007a3a54`. The 1.6.0 reader stores its normalized result at `004b5916`; the 1.6.1 reader stores at `004b5999`. Both read the selected driver's `THRASH/FogSupport` and use zero if the key is absent. With the unchanged packaged INIs selected and successfully read, this publishes zero in 1.6.0 and one in 1.6.1. The final executable's subsequent driver trial can clear that value at `004b5bc7` if the selector-`0x15` request returns zero. The package opt-in therefore changes the input capability gate. Whether it remains enabled depends on the [DX8 driver's state handling](original-modern-renderer-texel-alignment.md#dx8-fog-related-vertex-policy-partial-historical-evidence) and later game state.

### DX8 package history

The first retained DX8 package is 1.1.0, with a root-level DLL. Every packaged DX8 profile from its introduction in 1.2.0 through 1.6.0 explicitly sets `FogSupport=0`. Version 1.6.1 is the first retained profile with `FogSupport=1`. The member name and payload history is:

| Releases | DX8 member | Member SHA-256 |
|---|---|---|
| 1.1.0 | `dx8.dll` | `c58ffb6810ca335602766d9179f2fcd8ecf9c9127c98ffa43cd76c0f8fb91e62` |
| 1.2.0–1.3.1 | `drivers/dx8/dx8.dll` | `451435c5161b934d3d95d8457a17710cd463c98e965857fcb1fb1cfe1d325348` |
| 1.4.0 | `drivers/dx8/dx8a.dll` | `09d3289f5246ec633fdf9f92f9e154a669bb3bf7a33c641c030015f7a0de2e23` |
| 1.5.0–1.6.0 | `drivers/dx8/dx8a.dll` | `92e352738012fe1098d98e125bdafae089275ceb7d40a9c1aca9c5b31423a1f7` |
| 1.6.1 | `drivers/dx8/dx8a.dll` | `ddb8a55514bc650384e349cf3830946c149f71234e90a41327f69aca793e81b8` |

Reproduce with `7z l -slt` and hash the named member extracted by `7z x -so`. Inspect `drivers/dx8/thrash.ini` when present. This dates the package defaults and identifies the DLL baselines for the separate instruction comparison. It leaves runtime fog behavior in 1.1.0 and under modified profiles open.

### Configured renderer changes by package

Following each renderer profile's `File=` value and comparing the selected payloads gives the history below for the eight renderer families in the final package. This follows the active file named by each shipped profile, so auxiliary Glide DLLs are outside the table.

| Release | Newly present profile | Existing configured DLLs whose payload changes |
|---|---|---|
| 1.4.0 | Baseline with seven profiles | Baseline |
| 1.5.0 | DX7 | dgVoodoo, DX5, DX6, DX8, Glide3x, nGlide, SoftTri |
| 1.5.1 | None | DX5, DX6, DX7, SoftTri |
| 1.5.2 | None | None |
| 1.5.3 | None | dgVoodoo, DX5, Glide3x, nGlide, SoftTri |
| 1.6.0 | None | None |
| 1.6.1 | None | All eight |

From 1.5.3 to 1.6.0 all eight selected DLLs and all eight shipped `thrash.ini` profiles match byte for byte, as does the packaged `nfs3.ini`. The nGlide dependency also matches. The auxiliary dgVoodoo `glide3x.dll` changes from 83,456 to 89,600 bytes and is then retained in 1.6.1. See the [dgVoodoo package audit](original-modern-dgvoodoo-version-history.md) for its product version and setup binary. This separates the 1.6.0 executable and dgVoodoo dependency changes from any change to the eight shipped adapter DLLs or their profiles. The comparison covers named archive members. Effective installed settings and runtime results remain outside it.

### The 1.0.0 device selector reaches all three renderer interfaces

The 1.0.0 loader resolves `_THRASH_selectdisplay@4` from the string at `0054d590` and stores the result at `009ef944` at `004f8601`. The common setup call at `004b5ceb` passes the saved `VideoDeviceId` DWORD without a local D3D-only guard. The three archived root-level DLLs export that name with these argument consumers:

| Member | Entry | Observed use of the device argument |
|---|---|---|
| `d3da.dll` | `60001654` | Loads the argument into ESI and, on its ordinary enumeration route, compares it against zero and the device count. |
| `softtria.dll` | `60002c20` | Stores the argument at `6003e094`; the enumeration callback at `60002420` compares its counter against that value. |
| `voodoo2a.dll` | `60001e60` | Queries the provider, compares the argument against the returned count on a successful query, and forwards it to provider slot `60011018` on the admitted route. |

Reproduce by extracting the three named members from the pinned 1.0.0 archive, reading their PE export tables and disassembling the listed entries. This qualifies MP100-023's D3D-only wording. The setting is forwarded through a common call, and all three implementations contain input-dependent code. Whether nonzero indices select a usable alternative on specific hardware remains untested.

The installed original and archived 1.0.0 have the same 13-byte device-selection call at `004b5ce4..004b5cf1`. The [original producer trace](original-modern-renderer-lifecycle.md#retail-uses-a-different-adapter-field-and-a-fixed-follow-up-mode) identifies the registry value `D3D Device` and the numeric `-D3D` argument as writers to `0055fdbc`. In 1.0.0, the INI reader writes that same cell at `004b6334`. Startup calls the INI setup at `004a3a5a` before it calls the argument parser at `004a3a65`. The original numeric argument store at `004a51f3` survives in 1.0.0, so a successfully parsed numeric override can replace the INI value before display selection. The patch changes the ordinary configuration source and retains the existing renderer call. This precedence is verified for the selected startup path. Device selection and alternate write paths remain untested.
