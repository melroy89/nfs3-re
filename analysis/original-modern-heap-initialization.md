# Original versus official Modern: RAM pool size configuration

## Scope and artifacts

Static comparison of the supplied original executable with the official archive Modern executable, limited to the startup RAM pool backing allocation and its size source. It does not measure process memory use or establish that allocation/pool creation succeeds at runtime.

- Original `nfs3_org.exe`: SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`.
- Official archive `nfs3.exe`: SHA-256 `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`.

## Modern size source and clamp

`LoadGameIniSettings` at `004b5580` reads integer setting key `OwnHeapLimitMb` from the constant at `0053f63c`, with caller default 32 (`EDX=0x20`) through `004fb6f0` (`004b55e6–004b55f5`). It clamps values below 16 to 16 (`004b55f5–004b55ff`) and values at or above 512 to 512 (`004b55ff–004b560b`), shifts the result left 20 bits, and stores the byte count at `007a2760` (`004b560b–004b560e`). The resulting configured range is 16–512 MiB, default 32 MiB. The existing configuration audit documents the INI/environment/caller-default precedence for this reader; here the evidence establishes the key's caller default and the resulting clamp.

Modern startup calls `InitializeRamPoolFromConfiguredByteCount` at `004f92d0` from `InitializeGameSubsystems` at `004b5c11`. The entry loads `007a2760` (`004f92d1`), clears EDX, and forwards the byte count to `004f92b0` (`004f92d6–004f92dd`). That adapter calls `AllocateRuntimeHeapBytes` at `004f7900`, publishes the returned pointer at `005644fc`, preserves the original count in EDX, and calls `InitializeRamMemoryPoolWithCallback` at `004f9270` (`004f92b0–004f92c5`). The pool initializer calls `CreateMemoryPool` at `004e1230` with EAX=0, EBX=buffer pointer, ECX=byte count, EDX=literal `RAM`, and stack arguments 8, 32, 16, 1, 1, 1, 1, and callback `004f9260` (`004f9270–004f92a3`). The meanings of these pool parameters beyond their passed values remain outside this comparison.

## Original fixed-size path

The original has the same allocation adapter at `004f92b0` and pool initializer at `004f9270`; the initializer passes literal name `RAM` from a different data address. But original entry `004f92d0` does not load a setting: it puts immediate `0x01000000` in EAX (16 MiB), clears EDX, and calls `004f92b0` (`004f92d0–004f92de`). The original caller at `004f8939..004f8945` tests backing pointer `005644fc` for zero and jumps to the allocation call at `004f8a73` when it is null; afterward it jumps back to `004f8946`. The nearby `00564364` checks control a different branch and must not be mistaken for the allocation guard. Modern's caller is instead `004b5c11` in `InitializeGameSubsystems`, after the resource/display check call at `004b5c0c`; the earlier application settings-loader call is `004a3e4e`.

The original also requests a fixed 16 MiB on the direct startup path at `004b6097`, before calling `004f92b0` at `004b609c`. In retained 1.0.0 and 1.1.0, the same instruction address instead loads the configured byte count from `007a3a24`. The call target and publication of the pool result to `007a1a78` remain in place. This establishes the startup input change independently of the conditional renderer-side allocation entry.

Thus this path changes from a conditional fixed 16 MiB request in the original to the Modern INI/environment-derived, clamped 16–512 MiB request (32 MiB default). This identifies the local null-pointer guard, without proving every initialization/reinitialization sequence.

## Retained evidence and reproduction

Run `python3 analysis/scripts/audit_startup_policy_difference.py` (Python `pefile`, GNU `objdump`). The [startup/heap manifest](evidence/audits/original-modern-startup-policy.json) records input hashes, original caller and pool/allocator instruction spans, Modern configuration and startup callsites. Raw assembly remains under ignored `analysis/captures/modern-differences/startup-policy/`. Allocator body `004f7900..004f79ec` is compared byte-for-byte; unchanged instructions alone do not establish unchanged indirect callback targets.

## Allocator comparison and limits

The instruction sequence for `004f92b0` is the same in both inspected files: request a block from `004f7900`, save its pointer at `005644fc`, then pass pointer and byte count to `004f9270`. The body at `004f7900` is byte/instruction-identical across these baselines in the inspected range and uses the same indirect allocator callback slots; their stored targets and allocator state are not proven equivalent. Both then call the same `CreateMemoryPool` routine at `004e1230`. No direct allocator API substitution is visible in this RAM pool path; broader import-table changes are not attributed here to this allocation without a caller-level link.

The allocator adapter does not locally test the returned pointer before publishing it or initializing the pool. This report does not infer success, pool capacity, later RAM-pool use, practical safe maxima, or memory pressure from the configured range. No executable or Ghidra project was modified; no game or probe was run.

## Separate render scratch arena grows to8 MiB

The [arena audit](evidence/audits/render-arena-difference.json), reproduced by `python3 analysis/scripts/audit_render_arena_difference.py`, compares complete initializer **original`004bbd80..004bbdbc`**, **Modern`004bbd80..004bbda4`**, and free counterparts **original`004bbdc0..004bbdd9`**, **Modern`004bbda4..004bbdb6`**. This is a separate render arena from the RAM pool discussed above.

Original helper`004b56e0` writes requested size **`0c3400h` (799,744 bytes)** through its output pointer and calls pool allocator`004e1620`. The initializer publishes base`0055fe34`, rounds base+31 down to a32-byte boundary for cursor`0055fe38`, and subtracts100 from capacity`007a3d04`.

Modern requests **`800000h` (8,388,608 bytes /8 MiB)** through`004f1efc`, whose imported target is **HeapAlloc**, flags0 and heap handle from`009f3d40`. It publishes the same base/cursor cells, uses equivalent low-five-bit alignment, and explicitly sets capacity **`7fff9ch`**, i.e.8 MiB−100. The request is fixed here; it is not the configurable `OwnHeapLimitMb` RAM-pool size. No null-result guard precedes publication/alignment/capacity setup in either inspected initializer.

Original free conditionally calls`004e1890` through`004b5700`, then clears the base cell. Modern uses XCHG to set the base cell to0 first, tests the extracted pointer and calls the **HeapFree** adapter`004f1f30` when nonzero. That adapter uses flags0 and the same heap-handle cell. The XCHG changes clear/free ordering; it does not synchronize outstanding arena consumers or establish safe concurrent teardown.

The existing [scratch consumer analysis](original-modern-night-lighting.md#scratch-sizing-and-preserved-allocation-limitation) documents the retained bump helper and its update-before-failure limitation. This backing-size evidence narrows its former capacity unknown, without proving every caller's request fits or allocation succeeds. The retained reset`004bbd70` copies raw base to cursor, whereas initialization writes the aligned cursor; preserve that observed distinction instead of silently adding alignment to reset. Live allocator alignment, lifetime/reset ordering and actual utilization remain unverified. No allocator, arena reset or game code was executed.

## Named render diagnostic is directly tied to this arena

The expanded arena audit verifies complete bump helper `004bbde0..004bbe3a` (**90 bytes**) is byte-identical in both versions. It reads cursor `0055fe38`, publishes the old cursor through the incoming output pointer, adds requested bytes from EDX, aligns the updated cursor to32 bytes, then compares the low32-bit cursor-minus-base distance with capacity `007a3d04`. These are exactly the cells populated by the paired arena initializers above.

At `004bbe1a..004bbe1e`, signed JLE admits the request when that calculated distance is no greater than capacity. Otherwise it pushes pointer `00540148` and calls `00401010` at `004bbe23`. The file-backed string is identical in both executables and is exactly `Render_GetTm() raM out of raN` followed by newline. If the called handler returns, this local path returns EAX=0; the admitted path returns1. Handler termination policy is not inferred here.

This establishes the previously missing direct link between the enlarged arena and the named diagnostic. The full source bullet for **MP150-010** explicitly includes both the high-poly-car error claim and a corresponding buffer increase from0.8 MiB to8 MiB; the catalog's condensed wording previously omitted that second part. Original's exact799,744-byte request is approximately0.763 MiB, while Modern's request is exactly8 MiB. The associated capacities after100-byte headroom are799,644 and8,388,508 bytes.

**Catalog support: partial static evidence.** The larger backing and threshold mechanism are verified and connected to the named message. The diagnostic/failure branch itself remains in Modern. For normal positive requests, fitting arithmetic and successful allocation, greater capacity permits a larger aggregate arena demand before that threshold is exceeded; this is not a guarantee that every high-poly car fits. Signed/wrapping pointer arithmetic, cursor publication before failure, reset/alignment differences, allocation failure, all request sizes and runtime utilization retain their earlier limits. No failing car or original/Modern runtime result was tested, and the final pair cannot date the change's introduction.

## Process-heap producer and six register adapters

The [instance/handle audit](scripts/audit_instance_recovery_difference.py), reproduced by `python3 analysis/scripts/audit_instance_recovery_difference.py`, now retains the complete Modern adapter region `004f1ef4..004f1f58` and asserts its import targets and machine bytes. Its [manifest](evidence/audits/instance-recovery-difference.json) also establishes startup `GetProcessHeap` → `009f3d40`. The [original mutex comparison](original-modern-startup-requirements.md#separate-original-mutextitle-recovery-and-repurposed-handle-storage) explains why the same global address has a different original role. These are Modern adapter contracts, not same-address original counterparts.

| Entry | Incoming register arguments | Imported operation | Flags passed | Raw EAX output |
|---|---|---|---:|---|
| `004f1ef4` | EAX=byte count | HeapAlloc | 8 | API return |
| `004f1efc` | EAX=byte count | HeapAlloc | 0 | API return |
| `004f1f10` | EAX=old pointer, ECX=new byte count | HeapReAlloc | 8 | API return |
| `004f1f18` | EAX=old pointer, ECX=new byte count | HeapReAlloc | 0 | API return |
| `004f1f30` | EAX=pointer | HeapFree | 0 | API return |
| `004f1f44` | EAX=pointer | HeapSize | 0 | API return |

All six push the heap handle from `009f3d40`, save/restore ECX and EDX, and return the API's EAX without local error handling or normalization. Allocation's two entries share tail `004f1f01`; reallocation's entries share tail `004f1f1e`. For reallocation, the extra pushed ECX is the size argument, distinct from the saved ECX later restored. The remaining four wrappers consume pointer/size arguments directly from the named registers. Sizes and pointers are 32-bit on these inspected paths. Flag values are stated literally; caller intent and every flag-dependent outcome are not independently tested here.

Reconstruction must model a process-owned heap dependency established by startup, preserve raw failure returns, and avoid treating these routines as ordinary stack-argument C calls when invoking retained instructions. ECX/EDX preservation is explicit; no condition-code output contract is promised because the API supplies the intervening flags. The wrappers do not locally validate the heap handle or enforce allocation lifetime. The render-arena call chain above is a confirmed consumer; complete caller ownership, allocation-failure behavior and thread/lifetime qualification remain pending. This does not change the separate RAM-pool finding into a proven direct Windows-heap substitution.

## Removed wrappers relocate arena lifetime and shorten race shutdown

The [wrapper audit](scripts/audit_removed_render_lifecycle_wrappers.py) retains
[paired bytes and asserted call targets](evidence/audits/removed-render-lifecycle-wrappers.json).
It classifies all79 changed bytes in outside-body interval
`004bc947..004bc9a0`. The first nine alignment bytes are unchanged; Modern
NOP-fills `004bc950..004bc9a0` (80 bytes, one already NOP in original), covering
three original wrappers and their alignment.

| Original wrapper | Original sequence | Verified Modern route |
|---|---|---|
| `004bc980..004bc98f` | `00434b00`, then arena initializer `004bbd80` | Setup directly calls `00434870` at `004b5d73`, then `004bbd80` at `004b5d78` |
| `004bc990..004bc99f` | Arena free `004bbdc0`, then `00434b10` | Teardown directly calls mapped free `004bbda4` at `004b5d89` |
| `004bc950..004bc978` | Seven-call shutdown sequence | Three of those calls appear directly at the shown race-shutdown site |

Original `00434b00` itself calls `004eb3c0` and `00434870`. Both calls survive in the same order immediately before arena allocation in 1.6.1, at `004b5d6e` and `004b5d73`. Original `00434af0` and
`00434b10` are each exactly five-byte frame/no-op bodies. No full replacement
claim is made for every transitive setup operation.

The removed setup/free wrappers had direct callers `004a3398` and `004a33a3`
inside original outer wrappers `004a3390..004a339f` and
`004a33a0..004a33af`. Modern NOP-fills those outer bodies too. The independently
mapped [subsystem setup](original-modern-resolution-defaults.md#modern-default-path)
and [shutdown](original-modern-input-worker.md) comparisons establish their
broader context; removing these old wrapper addresses does not establish
removal of arena allocation/free or universal lifecycle equivalence.

At original race shutdown call site `004a365b`, wrapper `004bc950` calls,
in order: `00434af0`, `004d5730`, `004c7150`, `004dbbe0`, `00484220`,
`004cb730`, `004c7b20`. Modern instead directly calls `004c7150`, `00484220`,
`004cb730` at `004a3657`, `004a365c`, `004a3661`, retaining their order there.
The surrounding [race envelope](original-modern-music-selection.md#outer-session-comparison-removed-style-toggle-and-excluded-rollback-state)
has other differences. The remaining four old targets are absent from this
local replacement sequence, not proven absent from the entire game.

**Status:** done for three wrapper bodies, outside-interval partition and the
shown relocated call routes; verified static evidence. Complete lifecycle
ordering, all caller/alias domains, actual
allocation/teardown remain unverified. The omitted no-op paths are resolved below. No game, heap API or instruction probe
was executed; executable and saved database bytes were preserved.

### Omitted race-shutdown targets are original no-op paths

The expanded [same evidence manifest](evidence/audits/removed-render-lifecycle-wrappers.json)
now closes the four-target question above. Complete original bodies establish:

| Omitted target | Verified original body |
|---|---|
| `00434af0..00434af5` | PUSH EBP; MOV EBP,ESP; POP EBP; RET |
| `004d5730..004d573a` | Same frame envelope around one call to `004d56b0` |
| `004d56b0..004d56b5` (nested) | Five-byte frame/return stub |
| `004dbbe0..004dbbe5` | Five-byte frame/return stub |
| `004c7b20..004c7b25` | Five-byte frame/return stub |

Thus the original seven-call wrapper contains **three substantive delegated
calls and four no-op call paths**, one with a nested no-op. Modern's local
replacement retains those three substantive call targets in their original
order. The omitted paths perform temporary stack/frame operations, but no
resource release, global write, renderer request or arithmetic on incoming
data. This is a stronger local conclusion than merely observing missing calls.

Do not identify original `004dbbe0` from Modern's saved label
`LoadTrackSceneWithAbortCheckpoints`: Modern reuses that address for the real
loader whose original counterpart starts at `004dbbf0`. The five original
stub bytes and Modern's first instructions differ in the capture. Numeric
address equality does not establish corresponding function identity.

**Status:** done for all four omitted paths under ordinary valid-stack return.
This is not whole race-shutdown equivalence: caller register preservation,
other envelope changes, stack-memory writes, exceptions/unwinding, interrupt
observations and the transitive behaviour of the three retained callees remain
outside this local result. No shutdown routine or instruction probe was run.

### Process-heap adapters appear at the 1.4.0 boundary

The retained 1.3.1 executable has no decoded push of DWORD `009f3d40`. The 1.4.0 archive member has four: `004f1ead`, `004f1eca`, `004f1ee1` and `004f1ef5`. Each immediately precedes a call through one of the four IAT slots `00534644`, `00534518`, `00534648` and `00534528`, which the 1.4.0 PE binds to HeapAlloc, HeapReAlloc, HeapFree and HeapSize respectively. This ties the new consumers to the [startup heap-handle producer](original-modern-startup-requirements.md#the-mutex-slot-becomes-the-process-heap-slot-in-140) at the same release boundary. In 1.5.0 the four pushes move to `004f1f0d`, `004f1f2a`, `004f1f41` and `004f1f55`, then move again in 1.6.1 to the adapters described above. This direct-instruction comparison leaves indirect accesses and migration of individual allocation callers open.

### The render arena migrates in 1.5.0

The 1.4.0 archive member retains the same initializer at `004bbd80..004bbdbb` as 1.3.1. Its helper at `004b56e0` still requests 799,744 bytes through pool allocator `004e1620`, even though 1.4.0 already has process-heap adapters. The retained 1.5.0 initializer passes 8 MiB from `004bbd80` to adapter `004f1f08` via the call at `004bbd85`. That adapter calls HeapAlloc through `00534644` with flags zero and the process heap from `009f3d40`. The initializer stores 8 MiB minus 100 bytes at `004bbd99`. This establishes the allocator and capacity changes for MP150-010 at the 1.4.0 → 1.5.0 boundary. Actual allocation success and the range of cars that fit remain untested.

The paired release path changed at the same boundary. In 1.4.0, `004bbdc0` calls `004b5700` to free a nonnull base through pool helper `004e1890`, then clears `0055fe34` at `004bbdd0`. In 1.5.0, the new entry `004bbda4` exchanges zero into that slot first. A nonnull previous value goes through `004f1f3c` to HeapFree via `00534648`, with flags zero and the process heap at `009f3d40`. The earlier clear is observable in the instruction order. It leaves synchronization with outstanding arena users unverified.

Across the supplied original, retained 1.4.0 and 1.5.0, and installed 1.6.1, both the 16-byte reset span `004bbd70..004bbd7f` and the full 90-byte bump allocator `004bbde0..004bbe39` are byte-identical. The 1.5.0 capacity change therefore raises the threshold used by the same signed comparison. The allocator still publishes the old cursor and advances the stored cursor before the limit check, and it still calls the diagnostic when that check fails. For reconstruction, preserve the raw-base reset and update-before-check order when matching either executable.

### Race lifecycle callers change in two steps

Decoded direct calls show that 1.4.0 and 1.5.0–1.5.3 all allocate through `004a3398 → 004bc980`, then `004bc988 → 004bbd80`. Teardown changes in 1.5.0. The call at `004a33a3` goes straight to the new free entry `004bbda4`, replacing the 1.4.0 route through `004bc990` and its call at `004bc993` to the old pool-free entry `004bbdc0`. The direct teardown route persists through 1.5.3.

By retained 1.6.0, calls at `004b5cea` and `004b5cfd` directly allocate and free the arena. Installed 1.6.1 retains that structure at the shifted sites listed above. Thus the allocator changes in 1.5.0 and the allocation wrapper disappears at the 1.5.3 → 1.6.0 boundary. This is a direct-call inventory of the named entries. It leaves indirect callers and runtime lifetime ordering open.

The retained 1.5.3 wrapper calls `00434b00` immediately before allocation. Its two calls, to `004eb3c0` and `00434870`, move directly into the 1.6.0 setup tail at `004b5ce0` and `004b5ce5`. Thus all three named operations retain their local order across the wrapper removal. This does not establish equivalence of the preceding setup or the bodies of those callees.

The separate race-shutdown wrapper was simplified at the same 1.5.3 → 1.6.0 boundary. In 1.5.3, the call at `004a3657` reaches `004bc950`. Its seven-call body and all five inspected stub spans in the table above are byte-identical to the original. In 1.6.0, the old wrapper span is NOP-filled and `004a3657`, `004a365c` and `004a3661` directly invoke the same three substantive targets in the same order, matching the corresponding 1.6.1 call sites. The byte comparison covers the wrapper and the omitted stubs. Behavior inside the retained targets is a separate question.

The three retained shutdown routines also match byte for byte in the original, 1.5.3, 1.6.0 and installed 1.6.1. The complete local spans are `004c7150..004c7171`, which conditionally frees the pointer at `00560110` through `004e1890` and clears the slot, `00484220..0048422e`, which clears the HUD refresh gate at `0055d440`, and `004cb730..004cb745`, which calls `004e070c` with EAX=`007ddfd0` and EDX=`00012c00`. This verifies the local bodies across the wrapper change. The two delegated targets and their effects require their own comparison.

For the fixed shutdown call from `004cb730`, the zero-fill wrapper and executed core span `004e070c..004e0770` match byte for byte in the original, 1.5.3, 1.6.0 and installed 1.6.1. With an eight-byte-aligned destination and a length of `0x12c00` divisible by 32, the core writes 2,400 blocks of 32 zero bytes to `[007ddfd0, 007f0bd0)` on a normal return. It uses one x87 load of positive zero, four QWORD stores per block, and one pop at the end. Reconstruction can compare the resulting range byte for byte. Instruction-level x87 status equivalence would require a separate check. The [race setup comparison](original-modern-race-initialization.md) records the same buffer clear on entry alongside a separate adjacent range.

The other delegated shutdown call still releases a game-pool block. The complete `004e1890..004e198e` local body matches in the original, 1.5.3, 1.6.0 and installed 1.6.1 (span SHA-256 `1a18189411539a1478c94cc7b50b4e2180c9bf3ddd30ec9271d0707e09dedbe3`). It consumes the pointer in EAX, locates the block header 16 bytes before it, reads the pool index from the low nibble at pointer minus 14, and checks header marker `0x424d`. The valid-header branch adjusts neighboring blocks and calls the pool helper at `004e1973`. In particular, shutdown's pointer at `00560110` still goes to this routine in 1.6.1, while the separate render arena at `0055fe34` goes to HeapFree. The local comparison establishes separate deallocation contracts. Full allocator behavior and ownership under exceptional paths remain unverified.

The matching producer at `004c70f0..004c7129` is also byte-identical in those four builds. It requests `0xd000` bytes (52 KiB) from the game pool at `004c7101` and stores the result at `00560110` at `004c7108`. It then writes zero to the returned block at offset `+0x0c` without a local null check. Together with the release path at `004c7150`, this establishes the paired pool contract for the inspected allocation. The move to HeapAlloc and HeapFree applies to the separate render arena.

The two allocations meet in the retained consumer. At `004c6e2e..004c6e68`, the producer derives a record base from `00560110 + index * 0x340`, clears the DWORD at record offset `+0x0c` on the new-record branch, and copies three DWORDs when that count is zero. At `004c6f35..004c6f83`, a consumer uses the same stride, tests the record through `00496f20`, and, for an admitted nonzero count at `+0x0c`, asks the separate render arena for `count * 128` bytes using 32-bit shifts. Both spans are byte-identical in the original, 1.5.3, 1.6.0 and installed 1.6.1. The pool allocation has room for 64 strides. The arithmetic and storage relationship are verified locally. Record semantics and validation of every index and count remain open.

The append path at `004c6e69..004c6ee8` uses that count to address three areas within the record: 48-byte entries at `+0x10`, one byte per entry at `+0x310`, and two bytes per entry at `+0x320`. It increments the count after writing the entry. All three areas fit 16 entries exactly in a `0x340`-byte record. The search code at `004c6d43` also explicitly checks for a count of 16. This establishes the observed layout and one fullness test. Full caller admission and field meanings remain open.

The 251-byte span `004c6df6..004c6ef0`, covering new-record selection through append, is byte-identical in the original, 1.4.0, 1.5.0 and installed 1.6.1. The new-record path checks the signed record count at `007d5758` against 64. Below 64 it selects the count as the new index and increments it. At or above 64 it advances the current index at `007d5754`, wrapping to zero when that index is at least 63. It clears the chosen record's entry count before appending. Starting from the initialized zero counts, this gives a 64-record reuse cycle in all four builds. The 1.5.0 arena migration therefore leaves this local record admission and reuse logic intact. Other writers and exceptional state remain outside this comparison.

The preceding selection span `004c6d2d..004c6df5` also matches byte for byte across those four builds. The equality test at `004c6d43` sends a candidate with exactly 16 entries straight to the new-record path, bypassing the spatial comparisons. A count that differs from 16 reaches those comparisons, which can select the existing record for append at `004c6e58`. With the observed initialization and increment sequence, this keeps each record to 16 entries before choosing another. The instruction checks equality, so it alone does not validate a pre-existing count greater than 16.

The spatial test uses the same file-backed binary32 threshold in all four builds: `0054021c` contains `0x4a800000` (4,194,304). The candidate path computes differences for the three DWORD fields at offsets 0, 4 and 8, stores each difference as binary32, and compares its magnitude against that threshold. For ordinary finite values, equality or a larger magnitude selects a new record. This is a per-component test in the executable's coordinate units. The static comparison preserves the binary32 store boundaries and does not establish physical units or unordered x87 behavior under every exception mask.

### The constructor survives changes to its backing-size input

The full 632-byte pool constructor at `004e1230..004e14a8` (end exclusive, including the complete `RET 0x20`) is byte-identical in the supplied original and all twelve retained Modern releases from 1.0.0 through 1.6.1 (span SHA-256 `318f2198002552d9fa9d490c3dedbfdd7a8e65487d4aba2387b850ffe503f7a2`). At entry `004f92d0`, the original supplies a fixed 16 MiB request. The same entry in retained Modern loads the size from `007a3a24` in 1.0.0–1.1.0, `007a2770` in 1.2.0–1.3.1, and `007a2760` from 1.4.0 through 1.6.1. These operands establish the source used by this entry in each build. They do not establish that every startup path calls the entry or that each early global has the final INI producer. For the constructor's return value, see the [startup pool minimum](original-modern-startup-requirements.md#pool-initialization-has-a-separate-minimum).

The early size globals also come from `OwnHeapLimitMb`. In 1.0.0, the settings routine called at `004a3a5a` reads the key at `004b6360` with fallback 32 through the GetPrivateProfileIntA wrapper `004fb6f0`. It clamps to 16–512 MiB and stores bytes to `007a3a24` at `004b637e`. Both the direct startup request at `004b6097` and the conditional renderer-side entry at `004f92d0` read that global in 1.0.0. The conditional call remains at `004f8a73`, reached through the original null-backing-pointer check. In 1.1.0 the settings call at `004b62fb` supplies that key and fallback 32 to `004fb6f0`, clamps the result to 16–512, shifts left by 20, and stores it at `004b6319` to `007a3a24`. In 1.2.0 and 1.3.0 the call and store move to `004b6300` and `004b631e`, and the destination changes to `007a2770`. In 1.3.1 the call and store move back to the 1.1.0 instruction addresses while keeping the new destination. The direct startup load at `004b6097` in the inspected 1.1.0, 1.2.0 and 1.3.1 executables reads the matching global before calling `004f92b0`. This ties the early setting to the startup allocation request independently of the alternate entry at `004f92d0`. Actual setting precedence and allocation outcomes in those builds remain untested.

Every retained archive from 1.1.0 through 1.6.1 ships a root `nfs3.ini` with exactly one active `OwnHeapLimitMb=32` assignment. This matches the executable fallback verified in the early builds and 1.6.1. Reproduce by streaming the root INI with `7z x -so <archive> nfs3.ini` for the ten historical archives and the final `nfs3_modern_patch.7z`. The package values establish the shipped setting across the address changes. Effective user settings and allocation outcomes remain outside this static comparison.

The startup caller switches entries at 1.3.1 → 1.4.0. Retained 1.3.1 loads the byte count directly at `004b6097`, calls `004f92b0` and stores the pool result in `007a1a78` before testing it. The 1.4.0 sequence calls the common resource guard at `004b6062`, invokes `004f92d0` at `004b6067` to load and forward the configured size, and compares EAX against the same `0xfce000` minimum immediately upon return. The local store to `007a1a78` is absent. The renderer-side direct call at `004f8a73` is present in the original and every retained Modern build through 1.3.1. In 1.4.0, NOPs occupy the old null-pointer guard at `004f8939..004f8946`, and `004f8a73` now calls `005089d0`. A linear disassembly of each retained 1.4.0–1.6.1 build finds one direct call to `004f92d0`, on the startup path. This identifies the local startup routing change. Indirect callers and complete pool lifetime remain outside the comparison.

The 1.4.0 writer at `004b55dc..004b5608` passes `OwnHeapLimitMb` and fallback 32 to the integer reader, applies the same signed clamp from 16 to 512 MiB, and shifts by 20 before storing to `007a2760`. The matching read is at `004f92d1`. In 1.6.0, the writer starts at `004b55ce` and retains the same fallback, clamp, shift and destination. The 1.4.0 startup rewrite therefore changed the storage address and call route while preserving the size policy visible to the caller.

A check of all eleven archived executables confirms that the shipped INI value also matches the code fallback in every inspected release. Each executable has one matching instruction sequence that passes `OwnHeapLimitMb` and 32 to `004fb6f0`, clamps the signed result to 16–512, shifts it left by 20 and stores the resulting byte count. The 1.5.0–1.6.0 sequences all start at `004b55ce`; the final archive starts at `004b55e6`. Both store to `007a2760`. This closes the executable coverage gap between the previously checked endpoints. The comparison does not establish which source wins when multiple overrides are present.

The [integer reader comparison](ini-environment-contract.md#integer-reader-history) dates the environment fallback for this settings call to 1.2.0. It passes a parsed environment value as the INI API's default when the environment key is present. The 1.1.0 reader instead passes the caller's literal default directly.
