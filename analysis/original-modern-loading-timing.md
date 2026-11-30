# Original versus official Modern: loading timing

## Scope and binaries

This is a bounded static comparison of Modern loading-clock helpers `004a354c` and `004a3558`, their loading-sequence callers, and the `LoadingSplashTime` setting. It does not establish a visible minimum splash duration or the behavior of the timer worker.

- Original `nfs3_org.exe`: SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`.
- Official archive `nfs3.exe`: SHA-256 `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`.

The paired function inventory lists Modern helpers `004a354c` (11 bytes) and `004a3558` (77 bytes) as changed same-VA ranges, with the original entry not identified by autoanalysis. Disassembly confirms these addresses are not corresponding original helper functions: in original they fall inside a different routine's loading/presentation sequence.

## Modern reset and remaining-time calculation

Modern `004a354c` calls shared clock helper `004f2790` and stores its EAX result in `007a27a0` (`004a354c–3556`). The loading-sequence caller invokes it at `004a3417`, before the loading artwork and related setup work. The [clock-source comparison](original-modern-clock-source.md) establishes that this wrapper returns timeGetTime milliseconds in Modern.

Modern `004a3558` is called later at `004a347d`. Its observed arithmetic is:

1. Read current clock `now` through `004f2790`.
2. Compute elapsed as `now - [007a27a0]`.
3. Set `007a27a0` and `007a27a4` to `now`; clear accumulator `007a27a8`.
4. Compute low-32-bit `LoadingSplashTime * 1000 - elapsed` from `[007a27b0]`, interpret that result with signed comparisons and clamp it to `0..10000`, and store it at `007a27ac` (`004a3558–35a4`).

The settings loader reads `LoadingSplashTime` with code fallback `5` and writes the returned integer to `007a27b0` (`004b5624–5633`). This gives the timing helper a millisecond-scaled target and an explicit ten-second ceiling. No unit conversion is applied in the settings loader itself; the multiplication by 1000 is in `004a3558`.

After resetting this state, the Modern caller invokes `00495230` with zero at `004a3484`, followed by `0040fefc`. Other presentation steps pass fixed floating-point values to `00495230` (`004a349b–3527`). Within `00495230`, the timing path checks `0079f288`, invokes `004955a0`, then calls `00490134` with its caller-supplied value; a negative result exits that presentation step (`00495242–266`). `004955a0` can clear `007a27ac` after a nonzero input-poll result from `00451960` (`004955a0–5c3`). These links show the configured remaining-time state is consumed by the loading presentation path, with millisecond clock units; actual input state, scheduling and visible duration remain untested.

## Consumer and input cancellation

`00490134` reads the same clock at `0049013c`. Except for incoming float-bit value 100.0, it returns integer `-1` when no more than 50 ms has elapsed since the prior update (`00490143..00490159`). Otherwise it compares time since `007a27a0` with the remaining target at `007a27ac`, computes a percentage while inside that interval, and limits later stored progress through its prior-value-plus-5 path. The state is stored at `007a27a8` and last-update time at `007a27a4`. This is progress-estimate throttling; the helper contains no blocking sleep that by itself establishes a five-second screen duration.

`004955a0` calls input routine `00451960` with EAX=1 when the remaining target is nonzero. A nonzero result clears that target; it is not a worker-readiness test. It then calls `004a33d0`, which retains an existing abort latch or tests scan-code 1 through `004eb1c0` and sets `0055e88c` on success. This supports input-based skipping and the Escape abort route in the inspected path, without proving all input devices or presentation states.

For ordinary fitting settings, the configured multiplication represents seconds converted to milliseconds. With arbitrary large/negative INI integers, wrapping IMUL/SUB occur before the signed clamp; do not translate the formula into unbounded mathematical arithmetic and assume identical results.

## Original path at the corresponding addresses

The original bytes at `004a354c` are not a reset helper. At that address the loading sequence calls `004283d0`, tests its return, and may return early (`004a354c–3560`). The surrounding original caller includes fixed float arguments to `00495230`, including `5.0` at `004a3477–3481` and later values at `004a34a3–35bd`; it also uses `004f0240` after the initial presentation call (`004a3481`). Original contains no direct call to `004a354c` or `004a3558` as separate helpers in the inspected loading sequence, and does not use Modern's `007a27a0..007a27ac` state there.

The direct sequence comparison is therefore:

| Stage | Original | Official Modern |
|---|---|---|
| Establish timing baseline | No corresponding helper call in the loading sequence | `004a3417 -> 004a354c`, save clock at `007a27a0` |
| Refresh timing state | Fixed presentation arguments; no `004a3558` call | `004a347d -> 004a3558`, compute remaining configured time into `007a27ac` |
| First subsequent presentation argument | `5.0` (`004a3477–3481`) | `0` (`004a3484`) |
| Time configuration | No corresponding setting use in this sequence | `007a27b0` default 5 seconds; remaining target bounded to 0–10,000 ms |

This establishes a code-path change from fixed arguments and a distinct polling call to Modern's configured remaining-time state. It does not show that `LoadingSplashTime=5` means the screen remains visible for exactly five real seconds: earlier work contributes to elapsed time, the shared clock can wrap, and the worker/renderer synchronization has not been fully traced here.

## Retained evidence

Run `python3 analysis/scripts/audit_clock_source_difference.py` (Python `pefile`, GNU `objdump`). The [clock/loading manifest](evidence/audits/original-modern-clock-source.json) retains original loading sequence `004a3400..004a35ca`, Modern sequence/helpers and direct timing/input consumer spans. Raw captures stay ignored under `analysis/captures/modern-differences/clock-source/`.

## Limits

Static evidence comes from the two hash-pinned executables and the paired function inventory at `analysis/evidence/audits/original-modern-function-diff.json`; raw disassemblies are retained as ignored captures. The shared clock helper `004f2790`, Modern timer worker and broader timer API changes are intentionally not re-audited here. No game, probe, test or Ghidra operation was performed; no executable was modified.

## Original polling call is an input drain, not a timed delay

The expanded clock audit asserts original CALL `004a3481 ->004f0240` and the complete10-byte helper `004f0240..004f024a`, identical in both executables. It repeatedly calls `004cc970`, tests the full EAX result and loops while nonzero. On ordinary exit EAX is zero. There is no timer read or sleep in this wrapper. Existing [queued-input contracts](detailed-analysis-notes.md#queued-input-result-wrappers-004f00d0-004f0240) establish its dequeue source; source locking/translation and concurrent producers remain separate concerns, so this is not an atomic flush guarantee.

Consequently removing this call from a loading sequence must not be described as removing a fixed sleep or establishing the “super quick gameplay loading” claim MP140-060. Its cost depends on queued input and source behavior. The already documented clock/progress restructuring, removed descriptor queries and display timing are concrete code differences, but no end-to-end loading benchmark has established that release-note claim. It remains vendor-only in the catalog. This clarification prevents a plausible timing label from replacing the actual instructions; no input or game code was executed.

## Paired progress-entry admission before renderer preparation

The clock audit now retains paired entry prefixes: original `00495230..0049527f`, Modern `00495230..00495279`. Both first call `004e7630` with EAX0 and require active DWORD `0079f288` nonzero. Original then immediately calls renderer slots `009ef948` with stack argument0 and `009ef938` with2, executes FINIT/FLDCW from `0079f3f4`, and begins float progress work. These callbacks and FPU changes precede that original prefix's percentage calculation; no equivalent early time-admission test appears in the captured original prefix.

Modern instead calls input/abort helper `004955a0`, rejects a nonzero abort latch, then calls timing estimator `00490134` with the incoming float bits. A signed-negative EAX result takes `00495268`, sets EAX0 and jumps to the exit at `00495594`, before preparation calls `00434b20`/`004c4480` at `0049526f/74`. The estimator's previously established <=50-ms sentinel can therefore suppress entry into that preparation/rendering continuation. It does not suppress the earlier common `004e7630` call or input/abort handling.

This adds a concrete caller consequence to the timer formula: Modern can skip a progress-update continuation before renderer preparation, whereas original's inspected prefix proceeds directly to renderer callbacks once active. The evidence is bounded to these prefixes and linked estimator; it does not prove the entire original body has no later throttle, characterize all callback side effects, or measure faster asset loading. Neither successful frames nor the broad MP140-060 claim are established. No renderer callback or floating-point instruction was executed.

## Complete progress envelopes expose an additional return contract

The retained captures now cover both complete progress routines: original `00495230..004955fb`, Modern `00495230..0049559f` (exclusive ends after RET4). This expands the prior prefix evidence; it does not by itself qualify every drawing helper or indirect renderer callback. No whole-program absence of blocking work is claimed.

Modern's admitted tail at `00495589..00495594` clears EAX, loads the estimator result bits from local`-10h`, compares that DWORD with incoming stack DWORD`+1ch`, and SETE writes AL. It returns1 for **exact bit equality**, otherwise0. Earlier inactive/abort/negative-estimator gates return0. Treating this as floating numeric equality would change such cases as positive versus negative zero and NaN bit patterns. Those cases are interface consequences of integer CMP, not tested estimator outputs.

Original's tail instead performs FINIT, saves/changes the x87 control word through `0079f3ec/0079f3f4`, then restores its saved general registers and returns with RET4. It has no corresponding local SETE normalization. Its operation-dependent EAX must not be assigned Modern's completion-Boolean interface without checking callers. The original's control-state sequence is also part of its behavior; removing it as apparently redundant is not a bit-equivalent reconstruction.

The earlier throttle finding therefore has a second caller-visible difference: Modern reports whether its estimated output exactly matches the requested bits. Callers' dependence on that return, the purpose of the100%-specific repeated submission near `0049556f`, complete transitive timing and renderer effects remain separate questions. These are the appropriate next checks before attributing the whole loading-speed claim or proposing a replacement function.

## Terminal caller uses the new completion Boolean

The new return is consumed in the main loading sequence. Original `004a35b8` pushes100.0, calls progress at `004a35bd` once, then clears EAX and returns. Modern instead checks abort latch `0055e88c` at `004a3514`, pushes100.0 at `004a351d`, calls progress at `004a3522`, and repeats from the abort check when EAX is zero (`004a3527/29`). Thus this interface delta has a verified control-flow consumer, not merely an incidental changed return register. The audit asserts both call/return-use sequences.

For exact input bits100.0, estimator `00490143` bypasses the ordinary50-ms admission gate. It still applies the remaining-target and progress-smoothing calculation. The terminal loop can therefore keep requesting updates until the estimated float bits equal100.0 or the abort route wins. Earlier presentation calls with other percentages must not be assigned this same retry policy merely because they call the same function.

There is no explicit sleep, retry cap or independent timeout in this local loop. That does not establish a hang or a CPU-usage measurement: clock/input/renderer callees and state changes determine actual behavior. Likewise, a configured remaining target does not prove an exact wall-clock splash duration. Reachability with active flag0 or failed renderer preparation, transitive waits, cadence and visible completion remain runtime/interface follow-up questions. The bounded code difference is original's one-shot final update versus Modern's abort-aware completion retry.

## The inner100% resubmission is distinct from the outer retry

The audit now asserts Modern `0049556f..00495589` in full. When the estimated output bits equal100.0 and ESI is nonzero, this branch clears ESI, calls renderer slot `009ef948` with0, then jumps from `00495587` to `0049551d`. That target repeats the optional state changes, quad submission `004c12e0` and renderer-slot calls `009ef950/009ef940`. It does not repeat the timing estimator, input polling or preceding geometry construction. Original's tail has no corresponding backedge before its x87-control sequence.

This is separate from the outer `004a3529 ->004a3514` completion retry, which invokes the whole progress routine again. Locally, clearing ESI makes the inner tail repeat at most once **provided the intervening callees preserve ESI**; callback conformance remains an explicit interface requirement, not a proven property of every supplied driver. The earlier geometry stage uses ESI as a nonzero record pointer, rather than declaring an independent C Boolean loop variable. Calling this a guaranteed double-buffer refresh or exactly two displayed frames would infer a renderer purpose that has not been established. Preserve the two loop levels and register contract separately in reconstruction. No draw callback was executed.

Both loop levels already appear in retained 1.4.0. Its inner path checks the estimate at `00495572` and jumps back to `0049551d` at `00495587`. Its outer caller pushes exact 100.0 at `004a3546`, invokes the progress routine at `004a354b` and takes the zero-result backedge at `004a3552` to recheck the abort latch. The 1.3.1 caller still makes its one-shot final request at `004a35bd`. The inner check and backedge retain their addresses through 1.6.1, even as the result normalization and outer-loop addresses move. This dates both retry mechanisms to the loading rewrite in 1.4.0.

## Smoothing is branch-specific, not a monotonic five-point invariant

**Verified estimator control flow; examples are derived, not runtime observations.** The [estimator-contract audit](evidence/audits/loading-estimator-contract.json), reproduced with `python3 analysis/scripts/audit_loading_estimator_contract.py`, retains complete143-byte Modern helper`00490134..004901c3`. It complements the paired original/final progress bodies, clock/reset state and caller evidence above; original bytes at this new helper's address are not treated as a corresponding original implementation.

For ordinary finite requested progress R and valid reset state, the ordered behavior is:

1. Except for **exact bits100.0**, reject when unsigned wrapped`now-last_update<=50`, returning integer`ffffffffh` without the final progress/timestamp stores.
2. Let E be unsigned wrapped`now-start` and T the remaining target. If E<T, form percentage P through low32`E*100`, signed FILD and signed FIDIV by T. When P<=R, return/store the binary32 percentage **without applying prior+5**.
3. Otherwise use the other branch: compare prior+5 with R. For ordinary ordered values this selects the smaller, then stores its selected bits and the current timestamp.

The first floating comparison is made before the candidate's binary32 store, with FNSTSW followed by FSTP and SAHF. The second has the same ordering. Extended intermediates, ambient precision/rounding, store exceptions and comparison flags are therefore part of the contract; the ordinary real-expression guide is not a portable C equivalence claim. Unordered values take their encoded branches and must not be silently normalized through a generic min function.

| Hypothetical admitted state, all times ms | Instruction-derived result | What it demonstrates |
|---|---|---|
|R50, E1000, T4000, prior0;100 since last update |25 |Time branch can jump by more than5 |
|R100, E1000, T4000, prior80;1 since last update |25 |Exact100 bypasses throttle; local code does not enforce monotonicity |
|R10, E1000, T4000, prior30;100 since last update |10 |Fallback can select a lower request |
|R50; exactly50 since last update |Integer−1; progress/timestamp not stored here |Boundary is unsigned`<=50`, not`<50` |
|R100, T0, prior0;0 since last update |5 |Terminal request can advance fallback without waiting50ms |

These states illustrate the local interface, **not proof that all are reached by the real loading lifecycle**. The reset target's ordinary0..10000 bound ensures the E<T numerator fits signed32 before FILD; arbitrary corrupted/negative target state has different unsigned/signed interactions. Zero T skips division via the unsigned E>=T branch.

**MP100-036 advances to partial support:** final Modern has a time-based estimator, admission throttle, branch-specific five-point fallback and caller-consumed completion result. This supplies a concrete smoothing mechanism without proving a fixed animation rate, universal monotonicity, visual smoothness, actual loading improvement or1.0.0 introduction. In particular, the existing outer100%-retry loop bypasses this helper's ordinary throttle; a blanket20-updates-per-second claim would be false for that local route. Renderer callbacks, active state, actual timestamps, scheduler/input and lifecycle reachability remain separate. No game, timer API, floating instructions, new probes or Ghidra writes were executed.

## Preliminary setup elapsed time enters the budget in150

**Verified historical timing placement and arithmetic; network duration/visible progress untested.** The [synchronization-budget audit](evidence/audits/loading-sync-budget-history.json), reproduced with `python3 analysis/scripts/audit_loading_sync_budget_history.py`, pins author-hosted1.4.0/1.5.0 and official final EXEs. It reuses the original/final loading comparison above rather than assigning the new helper addresses false original counterparts.

| Stage |1.4.0 |1.5.0 |Final |
|---|---|---|---|
|Earlier baseline capture |No separate baseline in captured loading prefix |`004a345e→004a356c` |`004a3417→004a354c` |
|Input/network setup call |`004a347c→00477f60` |`004a3481→00477f60` |`004a346b→00477f60` |
|Progress-clock refresh |`004a3493→004a3568` |`004a3498→004a3578` |`004a347d→004a3558` |
|Clock interface |GetTickCount |GetTickCount |timeGetTime |

Version1.4.0 refresh calls its clock only after the setup wrapper, writes now to`007a27a0/007a27a4`, clears progress`007a27a8`, clamps the configured seconds`007a27b0` to0..10, multiplies by1000, and publishes the full result to`007a27ac`. Time already spent preparing the session is not subtracted in that helper.

Version1.5.0 first records a clock baseline at`007a27a0`, before loading-artwork/other preparation and the setup wrapper. Its later refresh computes elapsed=now−baseline, resets the same timing/progress state, computes the low32 product seconds×1000, subtracts elapsed modulo2^32, interprets the result signed and clamps to0..10000 milliseconds. Thus time spent in admitted network preparation is included in elapsed, **along with other work in that interval**. This is not a network-only duration measurement. Final retains the same refresh suffix after its relocated clock call; its baseline is earlier in its repacked sequence and must not be described as an identical historical timing window.

The intervening releases retain the elapsed-time arithmetic. In every
retained 1.5.x build, the refresh call at `004a3498` targets
`004a3578`. The call and helper move to `004a347d` and `004a3558`
in 1.6.0 and remain there in 1.6.1. Across all six retained builds
from 1.5.0 through 1.6.1, the 70 bytes after the initial clock call
match exactly. To reproduce, read 77 bytes from the corresponding
helper entry in each PE and compare bytes 7–76, which cover the
post-clock body through RET. This verifies continuity of the budget
calculation while leaving baseline placement and clock source as
separate comparisons.

The clock transition occurred one release before the helper relocation.
In 1.5.2, both the baseline call at `004a356c` and the refresh call at
`004a357a` target `004f1ea0`, which calls GetTickCount via `00534568`.
In 1.5.3, both sites target `004f2790`, which calls timeGetTime via
`00534664`. Decode both relative calls and resolve the corresponding
import slots to reproduce the comparison. The arithmetic after the
refresh call is unchanged at this boundary. See the
[clock-source comparison](original-modern-clock-source.md) for the
broader API migration.

The 1.6.0 caller also starts measuring earlier relative to viewport
setup. In 1.5.3, the baseline capture at `004a345e` follows calls to
`004be5e0`, `004beb80` and `004352d0`. In 1.6.0 it occurs at
`004a3417`, ahead of all three call sites, which now appear at
`004a3428`, `004a3439` and `004a3448`. On paths that execute
those calls and reach the refresh, their work falls inside the measured
interval in 1.6.0. The first target is the
[viewport geometry initializer](original-modern-viewport-geometry.md).
Compare the direct calls in `004a33d0..004a349f` in the retained
1.5.3 and 1.6.0 builds. This locates a change in the measurement
window without assigning a duration to the added work.

| Ordinary derived setting/elapsed |1.4.0 remaining budget |1.5.0/final formula |
|---|---:|---:|
|5 seconds;2,000 ms elapsed |5,000 ms |3,000 ms |
|5 seconds;6,000 ms elapsed |5,000 ms |0 ms |
|20 seconds;15,000 ms elapsed |10,000 ms |5,000 ms |

These are non-wrapping scalar examples, not original-instruction probes or measured loading/network intervals. The20-second row exposes the changed clamp order: clamping seconds before multiplication is not equivalent to subtracting elapsed before a millisecond clamp. Arbitrary INI values and clock wrap additionally require the actual low32 IMUL/SUB and signed comparison contract. A wide-integer C formula may change the original behaviour.

The complete98-byte wrapper`00477f60..00477fc2` is byte-identical across these three builds. The [existing setup lifecycle audit](multiplayer-setup-abort-lifecycle-audit.md) qualifies its session/playback/abort gates before network setup`004c5e80`. Equal wrapper bytes do not prove equal transitive protocol handling, successful synchronization or equal elapsed duration. The new audit independently resolves each historical clock IAT operand to **KERNEL32.GetTickCount** and final's operand to **WINMM.timeGetTime**; both APIs expose milliseconds, but their state/resolution/scheduling are not asserted equivalent.

**MP150-031 advances to partial static support:** the claimed140→150 boundary moves timing capture before the checked setup interval and subtracts that interval from the later animation budget. This establishes a concrete accounting change, not a promise of smooth animation, synchronization completion, a fixed splash duration or full original/Modern compatibility. Original's fixed-argument route, estimator throttling and nonmonotonic/smoothing boundaries remain as documented above. No game, clock API, network, instruction probe, compiler or Ghidra write was used.

## Historical130 removes a nonpositive-counter termination at race entry

The [race-entry history audit](evidence/audits/race-entry-termination-history.json), reproduced with `python3 analysis/scripts/audit_race_entry_termination_history.py`, pins120/130 EXEs and the complete53-byte entry prefix004c4e40..004c4e75. Exactly17 byte positions differ. This is a race-entry termination-policy change, distinct from the later progress estimator/screenshot work above.

|Condition after common004e7630 call |120 |130 |
|---|---|---|
|Signed DWORD005efdf8>0 |Continue at004c4e75 |Continue at004c4e75 |
|Zero or signed-negative value |Call termination thunk004f2a7d at004c4e70 |Continue at004c4e75 |

120 loads that DWORD into ECX, stores EDX to local−8, tests ECX and uses signed JG to bypass termination.130 moves the local EDX store to004c4e63, jumps directly to004c4e75 and NOP-fills the removed read/test/call. The earlier read of the same field plus10000 remains; this is not removal of every use or a conversion to an unsigned field.

The seven-byte termination thunk is identical120/130: EAX0 then call004dfd04. Reuse the [verified terminal chain](original-modern-startup-requirements.md#shared-termination-chain-reaches-exitprocess), with its callback/cleanup qualifications, rather than treating this as a guessed crash instruction or normal error return.

The audit also retains byte-identical registered callback0042dc60..0042dcaf and initializer0042dcb0..0042dcf7. The callback increments005efdf8 when bit0 of005efdf4 is clear. The initializer supplies that callback to0048ee30 and later stores EDX into the counter. The [registrar follow-up below](#callback-registrar-preserves-the-zero-reset-value) now proves EDX preservation and hence a real zero reset on this initialization branch. The field is still described as an observed counter, without inventing its units or claiming an actual zero/timing race at entry.

Selected loading spans00495230..004955fb and004a33d0..004a35cb are also byte-identical120/130. This rules out instruction changes in those bounded spans as the new mechanism, not every change in the entire loading flow or its data/callees.

**MP130-002 advances vendor-only→partial candidate:** the exact historical pair removes an explicit termination route at the race-loop boundary, consistent with the reported unexpected termination after loading. Whether that guard caused the advertised failure, what produced the problematic counter state, whether other fixes contributed and actual successful startup remain unverified. Later152 fog setup reuses part of this cleared entry region; it is a different change, not the date of this guard removal. No target/API/instruction execution or executable/Ghidra change occurred.

### Callback registrar preserves the zero-reset value

The expanded [race-entry audit](evidence/audits/race-entry-termination-history.json) retains the complete83-byte registrar0048ee30..0048ee83 and verifies it identical120/130. It saves/restores EBX,ECX,EDX,EBP, leaves ESI/EDI untouched and contains no nested calls. Its ordinary EDX-preservation contract is therefore established locally, not inferred from a generic C calling convention.

Initializer0042dcb0 clears EDX before the call, so its later store at0042dce1 **does reset005efdf8 to zero**. This occurs on the first-registration branch when005537a4 was zero; the already-initialized branch skips registration/reset. The flag is set before invoking the registrar. Zero initialization is now verified; the later value at race entry remains unobserved and can change through the callback or other state writes.

The registrar scans eight DWORD callback slots at0079c130, avoids adding a duplicate and uses the first empty slot if available. With all slots occupied by other pointers it adds nothing; the initializer does not test a separate success result. The returned EAX is incidental search/index state, not a proved Boolean registration-success interface. This eight-slot registry is separate from the termination callback facility discussed in the exit-chain report.

After the verified zero reset, the traced callback must subsequently increment the counter, or another writer must change it, before120's signed-positive entry guard can pass. Full-registry or delayed-callback cases are possible instruction-level scenarios, not observed diagnoses. Removing the guard in130 avoids this one explicit termination request; it does not prove every later loop makes progress without the counter. Complete callback scheduling, lifetime, all writers/aliases, active flags and a controlled reproduction are still required to establish the root cause. No callback, API or target instructions execute.

### Packaged loading setting and separate title delay

All five retained packages from 1.0.0 through 1.3.1 omit
`LoadingSplashTime` from `nfs3.ini`. All seven retained packages from
1.4.0 through 1.6.1 ship `LoadingSplashTime=5`. To reproduce, extract
the archive member with `7z x -so <archive> nfs3.ini` and check the
setting in each package. This records the shipped default. The consumer
and budget arithmetic are documented separately above. Its executable computes the loading budget from
that setting as described above.

The separately configured
`IntroSplashTime` appears in 1.5.0 and has its own consumer at
`00472fc0`. Both settings are present in the 1.5.0 package.
The title delay and the race loading budget can therefore be
configured independently. See the
[title delay comparison](original-modern-title-delay.md#packaged-title-delay-release-boundary).

### Executable fallback for a missing setting

In 1.6.1, the settings loader supplies section `NFS3`, key
`LoadingSplashTime` and default 5 to `004fb6f0`. The scenario where the
INI key is absent has one additional input. The wrapper calls
`004fb734`, which joins the section and key with an underscore and
passes the uppercase name `NFS3_LOADINGSPLASHTIME` to the
[environment lookup](ini-environment-contract.md#environment-key-construction-by-release).
If a value pointer is returned, the wrapper parses it at `004f0430`
and uses the result in place of 5 as the default argument to
`GetPrivateProfileIntA`. The API call at `004fb70a` still receives the
section, key and INI filename buffer `007a263c`. The executable writes
the API return value to the budget setting cell `007a27b0`.

This separates the shipped INI value, the literal caller default and
the environment-derived API fallback. The environment value changes the
fallback supplied to the profile API. Actual handling of missing or
malformed entries in Windows or Wine was not exercised.

The fallback branch already existed when the setting shipped in 1.4.0.
All seven retained executables with the setting pass default 5, call the
same wrapper entry and store its return at `007a27b0`.

| Release | Start of key/default/call/store sequence |
|---|---|
| 1.4.0 | `004b561a` |
| 1.5.0–1.6.0 | `004b560c` |
| 1.6.1 | `004b5624` |

To reproduce, disassemble 20 bytes from the listed address in each
retained executable, resolve the key pointer, then check the branch and
import slot in `004fb6f0..004fb713`. The older builder uppercases the assembled name through
`004f93dc` before lookup. In 1.4.0 that routine calls `004eede0`,
which subtracts `0x20` from ASCII bytes `a` through `z` and leaves
other bytes alone. The executable therefore constructs the same
uppercase lookup name in 1.4.0 and 1.6.1. This establishes the spelling
passed to the comparator. Runtime locale and environment behaviour
remain outside this check.
Modern 1.3.1 already has the shared wrapper, but the inspected settings
loader window `004b5500..004b5800` lacks this caller sequence.

### Zero loading budget still runs the progress path

With `LoadingSplashTime=0`, 1.4.0 publishes a zero budget. In
1.5.0 and final, the signed clamp also publishes zero when preliminary
elapsed time is within the ordinary signed 32-bit millisecond range.
The latter result follows from subtracting elapsed from zero before the
clamp. Extreme clock deltas can change the signed interpretation of
the wrapped subtraction.

In final, a zero target skips the estimator's elapsed-time division.
An exact 100% request also bypasses the 50 ms admission check, but
still uses the prior-progress-plus-five fallback. Starting at zero
progress, the first admitted completion request therefore returns 5%
under ordinary floating-point state. The caller can retry until the
result reaches 100% or the abort path wins. A zero setting removes the
configured time budget. Progress updates, input handling and renderer
work can still take time. This is derived from the audited instructions.
Visible splash duration with a zero setting remains unmeasured.

### Explicit progress values in the race-loading caller

Scanning `004a33d0..004a3690` in all thirteen retained executable baselines gives three sequences of immediate binary32 arguments pushed directly before calls to `00495230`. The values below are rounded for display and listed in instruction-address order.

| Build | Direct call sites in the window | Progress arguments |
|---|---:|---|
| Hosted original | 10 | 5, 10, 35, 40, 70, 75, 90, 93, 95, 100 |
| Modern 1.0.0–1.3.1 | 10 | 0, 0, 10, 12.5, 95.7, 96, 99.7, 99.8, 99.9, 100 |
| Modern 1.4.0–1.6.1 | 8 | 0, 10, 12.5, 95.7, 96, 99.8, 99.9, 100 |

Reproduce with `objdump -d -Mintel` over the window and decode the immediate PUSH preceding each direct call as binary32. These are static call sites, not a sequence observed in one loading session. The [scene initializer comparison](original-modern-viewport-pose.md#direct-callers-of-the-snapshot-producing-routines) identifies the two submissions around scene setup. The helper's separate throttling, retry and presentation logic still governs what appears on screen.

At the 1.3.1 → 1.4.0 boundary, the neighbouring calls distinguish the two early zero submissions. The zero call at `004a347c`, between calls to `00477a50` and `004f0240`, is removed. The zero call immediately before `00477fd0` survives, moving from `004a34a8` to `004a349a`. In 1.4.0 the timing helper at `004a3568` runs immediately before this surviving submission on the path that passes the abort check.

The late call at `004a3566` with immediate bits `0x42c76666` (about 99.7%) also disappears. The call to `00422cf0` remains, but moves from immediately before the 99.8% submission in 1.3.1 to immediately after it in 1.4.0 (`004a3524` submits progress and `004a3529` calls `00422cf0`). Thus 1.4.0 both removes a submission and changes which side of the remaining submission that work runs on. The visible progress and timing impact remain unmeasured.

For this two-build comparison, extract `nfs3.exe` from the retained 1.3.1 and 1.4.0 archives. Their executable SHA-256 values are respectively `199aa49dc76e7a2549949760b3d00d9118340a288cc77d4642c4a4d37c9a4664` and `7cfecaac5e78dcbd8de059ea4e25bee1922c37df867e4d794c9b05960984d80d`. Use the disassembly window above to compare neighbouring call targets as well as the immediate progress arguments.

### The estimator formula is retained from 1.4.0

Across the seven retained releases from 1.4.0 through 1.6.1, the 143-byte estimator at `00490134..004901c3` differs only in the relative displacement of its clock call at `0049013c`. That call targets `004b56d0` in 1.4.0, `004f1ea0` in 1.5.0–1.5.2 and `004f2790` in 1.5.3–1.6.1. The last group is identical over all 143 bytes. Reproduce by extracting each `nfs3.exe` and reading PE RVA `0x90134` for 143 bytes. This dates the final estimator’s arithmetic and branches to 1.4.0. Clock implementation and incoming x87 state can still affect the result.

The 1.4.0 baseline initializer at `004a3568` calls the same `004b56d0` wrapper as the estimator before storing its result at `007a27a0`. That wrapper invokes `GetTickCount` through `00534568`, the same import used by the shorter 1.5.0–1.5.2 wrapper. From 1.5.3, the estimator changes to `timeGetTime` through `00534664`, alongside the previously traced baseline and budget callers. In all three checked wrapper forms the clock result returns unchanged in EAX. This distinguishes the 1.5.0 wrapper rewrite from the 1.5.3 time-source change. Actual timer granularity and elapsed loading time remain unmeasured.

### The five timing cells start in uninitialized storage

All seven retained builds from 1.4.0 onward place `007a27a0..007a27b4` in the uninitialized section at RVA `0x16e000`. The section records size `0x4b1000` and raw pointer zero, so the five DWORDs have no file-backed initial values. In final, a linear scan of explicit operands finds the settings write at `004b5633`, the baseline and refresh writes at `004a3551`, `004a3569`, `004a356e`, `004a3575` and `004a359d`, the estimator updates at `004901ae` and `004901b4`, and the input-driven budget clear at `004955b9`. The fallback of five seconds comes from the settings read. The runtime state starts at zero before those writes. Reproduce with the PE section headers and `objdump -d -Mintel` over the final EXE. The direct operand scan leaves aliases and indirect writes open.

The first 0% request in the rewritten loading sequence is itself subject to the throttle. In 1.4.0, 1.5.0 and final, the calls to refresh timing at `004a3493`, `004a3498` and `004a347d`, respectively, are immediately followed by `PUSH 0` and a progress call. The refresh has just set the last-update cell `007a27a4` to the sampled time. If the active and abort checks admit the call and the next clock sample is no more than 50 ms later, the estimator returns its negative sentinel before the quad path. The caller proceeds without testing that first progress return. Thus the static 0% milestone can be skipped while loading continues. Clock timing and the first visible progress frame remain unmeasured.

### Final executable return consumers

A linear `objdump -d -Mintel` scan of the final EXE finds 17 direct calls to `00495230`: eight in the race-loading sequence and nine elsewhere. The terminal call at `004a3522` is the only one with a decoded continuation that tests the progress result. The other sites continue into loading work, replace EAX or use the separate abort latch. At `004a34e8`, for example, the nearby EAX test follows a call to `004283d0` and observes that call's result. At `0041db98`, continuation instead checks the global abort latch at `0041dba0`. This accounts for the progress return within the scanned direct calls. It leaves indirect callers, transitive register dependencies and runtime outcomes open.

The archive-wide direct-call scan finds 21 sites in 1.0.0–1.3.1, 19 in 1.4.0–1.5.3 and 17 in 1.6.0–1.6.1. The first drop is entirely within the race-loading sequence described above. The second is in the setup sequence around `004dbc00`. In 1.5.3 that sequence requests 12.5, 14, 95, 95.5 and approximately 95.7 percent. In 1.6.0 the 14, 95 and 95.5 calls move to `004dbc06`, `004dbc1e` and `004dbc36`, and the 12.5 and approximately 95.7 calls disappear from that sequence. The three remaining calls persist in 1.6.1. Reproduce by scanning the retained EXEs for direct calls to `00495230` and decoding the preceding immediate pushes. These counts describe submission sites and leave visible update counts unmeasured.

The surrounding track-scene setup retains the same five non-progress calls in order from 1.5.3 to 1.6.0: `0041dbc0`, `00478340`, `0041d960`, `004bc870` and `00478bb0`. Each is followed by a call to the abort helper `004a33d0`. The 1.6.0 wrapper tests that helper’s EAX directly for the first four checkpoints and returns its result directly after the fifth. The 1.5.3 wrapper reads the abort latch after the calls and supplies explicit 0 or 1 returns. This local comparison attributes the missing milestones to the wrapper rewrite while showing that the associated setup calls survive. Callee internals and live cancellation timing remain separate.

Before 1.6.0 the poll result describes the current key check. A previously latched abort can therefore coexist with an EAX result of zero when that key check returns zero. The 1.6.0 replacement first reads the latch and returns any existing nonzero value without polling again. This makes the return usable as the track-scene wrapper’s abort result. The 32-byte replacement matches in 1.6.1, and a newly detected abort still returns 1. The [paired abort-presentation audit](original-modern-pending-overlay.md) records where the overlay moved.

The active setup wrapper enters at `004dbbf0` through 1.5.3. The five-byte original stub at `004dbbe0` survives at that address until 1.6.0, when the active wrapper moves over it. Across 1.0.0–1.5.2 the earlier 198-byte body at `004dbbf0..004dbcb6` is identical. In 1.5.3 its only changed instruction redirects the stage after the 95.5% submission from `004782c0` to `00478bb0`. The replacement 103-byte body at `004dbbe0..004dbc47` matches in 1.6.0 and 1.6.1. The [1.5.3 code-page comparison](original-modern-startup-requirements.md) identifies the change as removal of two one-call wrappers. In 1.5.2, `004782c0` calls `00478c70`, which calls `00478bb0`. Version 1.5.3 calls `00478bb0` directly. Its full 179-byte body at `00478bb0..00478c63` matches between those two releases. This establishes the retained setup body and the removed frame/return overhead. Timing and transitive behavior remain unmeasured.

The supplied original, 1.5.3, 1.6.0 and 1.6.1 also match over that 179-byte setup body. The three local calls to the abort poller at `00478bbb`, `00478c20` and `00478c3f` have no branch on its result within this body. The outer track-setup wrapper checks for abort after the call returns. Therefore the 1.6.0 poller’s new latch-first behavior applies inside this routine as well, while the routine’s own arithmetic and loop structure remain unchanged. Its x87 divide at `00478c4e` has no local control-word load, so byte identity alone leaves numeric equivalence under different incoming x87 state open. Reproduce by comparing 179 file-backed bytes at PE RVA `0x78bb0`.

The retained setup body feeds projected environment-strip geometry. The original and final reader spans at `00479c58..00479c78` and `00479e79..00479e83` match byte for byte. The first passes a normalized scalar from `007001e8` indexed by EDI to `004e0050`. The second copies the selected descriptor pointer from the `006ff95c` table to command offset `0x18`. The descriptor WORD reader `00478320..00478340` and pointer-table setup span `00478b70..00478bb0` also match in the two EXEs. These witnesses tie the unchanged setup arithmetic to its rendering consumer. They leave the source texture extents and actual command output conditional on upstream loading and renderer state. [Descriptor and projected-strip analysis](setup-normalizer-gameplay-domain.md#observed-consumer-and-capacity-relevance)
