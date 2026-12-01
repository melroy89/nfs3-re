# Original versus Modern: startup resource and desktop requirements

## Counterpart evidence

Original **`004b5f10..004b5fee`** corresponds to Modern **`004b5748..004b57c1`** by shared resource-check operations and subsystem callers, not by address. Original setup calls it at `004b6092`; Modern setup calls its counterpart at `004b5c0c`. Reproduce with `python3 analysis/scripts/audit_startup_requirement_difference.py`; the [manifest](evidence/audits/original-modern-startup-requirements.json) retains both complete bodies, caller witnesses, diagnostic helpers, imports and final messages. See [baseline](original-modern-differences.md). No API, dialog, game or instruction execution; no Ghidra edits.

## Memory arithmetic changes before the threshold

Both initialize DWORD+0 of global block `007a3ac0` to32 and pass its address to imported **GlobalMemoryStatus**, then read DWORDs at block+0ch and+14h. The report retains offsets rather than assuming a complete reconstructed structure declaration.

| Policy | Original | Modern |
|---|---|---|
| Arithmetic | Add two byte-valued DWORDs modulo2^32 | Logical-shift each DWORD right20, then add |
| Admission | Unsigned byte sum >=`01000000h` (16 MiB) | Unsigned sum of truncated MiB >=16 |
| Extra operation | Logs the shifted wrapped sum through `0042d500` | No corresponding local logging call |
| Low-resource message | Selects from six-entry tables using incoming EAX index | Fixed English text: “Your RAM resources are too low.” |

Modern’s shifted sum cannot overflow32 bits for these two32-bit inputs. Original’s byte sum can wrap: two hypothetical2-GiB fields sum to0 modulo2^32 and take the warning path, while Modern computes2048+2048. These are arithmetic examples, not injected API returns.

The change also discards fractional MiB separately. Hypothetical8.75-MiB and7.5-MiB fields total16.25MiB and pass the original threshold, but Modern floors them to8+7 and warns. Thus this is not universally equivalent admission with only overflow fixed. Preserve the demonstrated arithmetic instead of silently summing in64 bits as a reconstruction “improvement.” API errors and platform-specific field population are not tested.

## Shared disk-check request and changed diagnostics

Both pass **EAX=1 MiB** to helper `004516a0`, testing its result and entering a warning branch on zero. The Modern message explicitly says the hard drive has less than1MB free. The follow-up below now traces the free-byte arithmetic and geometry wrapper. Directory selection/failure and actual free space remain untested.

Original low-memory and disk warnings call MessageBoxA with flags31h and select text/caption pointers through the incoming index. Return2 leads to `004f2a7d`. Modern routes both through **`004b5728`**, which uses flags51031h and a shared caption, calls the same termination helper for return2, otherwise returns. The desktop-depth failure uses separate **`004b570c`**, flags51010h, followed by `004f2a7d` regardless of dialog result. The terminal ExitProcess boundary is verified in the follow-up below; pre-exit callback completion/nonlocal behavior remains unverified.

## Desktop-depth check moves into common startup

After the resource checks, Modern calls **GetDesktopWindow**, **GetWindowDC** and **GetDeviceCaps** with literal index12, then uses signed comparison against8. A result below8 invokes the fatal-diagnostic path with **“Cannot run if desktop bitdepth is less than 8.”** The manifest identifies the imported APIs at the actual IAT operands. The original resource-check routine returns after the disk warning. The equivalent depth test lives in the original renderer selector instead.

This branch checks the returned capability directly; it does not multiply by a second planes capability, verify a renderer-supported game mode, or prove movie decoding compatibility. The local routine contains no ReleaseDC call; ownership, other cleanup or actual resource leakage is not established by that bounded observation.

## Register and reconstruction boundaries

Modern uses PUSHAD/POPAD, preserving the incoming general registers including EAX when its ordinary path returns. It does not provide an ordinary Boolean success result. Original saves EBX/ECX/EDX/ESI/EDI/EBP, consumes incoming EAX as its diagnostic table index and leaves an operation-dependent EAX result. The two should not receive one guessed C success-return signature.

Verified changes include memory-sum order/units, warning selection and flags, removed local logging and the added desktop check. Historical attribution, full localization fallback, resource API failures, directory selection, pre-exit hook completion and observed startup acceptance remain unresolved. This is an independently documented code delta, not a claim that every system-requirement path in either executable has been compared.

## Disk-space follow-up: signed wrapping product becomes overflow-aware admission

The expanded audit retains complete disk check **`004516a0`** (original end `004516fa`, Modern `004516f4`) and verifies equality of geometry wrapper **`004f07d0..004f083e`**. The earlier disk-helper unknown is now narrowed to these verified local operations and the remaining directory/API boundaries.

The check keeps incoming EAX as its requested byte threshold in ECX. It calls current-directory helper `004f0730` with a stack buffer and limit250, reads the first buffer byte, subtracts64, and supplies the result as a drive number to `004f07d0`. That wrapper converts nonzero drive numbers into a three-character root such as `C:\`, otherwise passes a null root pointer, then calls imported **GetDiskFreeSpaceA** through IAT `00534514`. The related current-directory API is **GetCurrentDirectoryA**, IAT `00534500`; a full directory-helper contract is not claimed here.

The wrapper outputs four DWORDs in this order: **total clusters, free clusters, sectors per cluster, bytes per sector**. The startup check multiplies **free clusters × bytes per sector × sectors per cluster**, testing the wrapper’s return first. Nonzero wrapper return produces check result0. This ties the1-MiB request to a free-byte calculation, rather than treating the warning text as proof of the calculation.

| Case | Original | Modern |
|---|---|---|
| Product fits below2 GiB | Low32-bit IMUL product, signed threshold comparison | Unsigned MUL product, unsigned threshold comparison |
| Nonoverflowing product has bit31 set | Negative signed interpretation can reject ordinary positive threshold | Compared as unsigned bytes |
| Either multiplication exceeds32 bits | High product discarded; wrapped result compared signed | Carry/high-product indication immediately returns1 |

For a normal positive geometry product of2 GiB and the startup1-MiB threshold, original’s signed comparison rejects while Modern accepts. At exactly4 GiB the old low32 bits are0; Modern detects multiplication overflow and accepts. These are derived arithmetic examples, not injected API responses or filesystem probes.

The overflow shortcut is sound for the intended positive geometry factors and a32-bit byte threshold: a true product exceeding32 bits is larger than any such threshold. It is not a general malformed-input contract. In particular, an overflowing first product followed by a zero final factor would be accepted early by Modern; valid positive sector geometry is therefore a material assumption, not an opportunity to silently rewrite behavior.

Both routines preserve ECX/EDX and return explicit EAX0/1. The first current-directory helper’s return is not locally checked before reading its buffer, so directory failure and non-drive-prefixed paths remain unresolved. The retained wrapper’s API error conversion is delegated to `00500ff4`; error-specific behavior, actual drive selection under Wine/Linux mappings and observed large-volume acceptance are untested. This is another verified arithmetic change independent of any uniquely matched release-note bullet.

## Directory and error paths qualify the false free-space warning fix

**Confidence: verified static arithmetic, retained helper bodies and normal-return paths. Work status: done for this local linkage, partial for MP100-029’s observed bug-fix claim.** The expanded [startup audit](scripts/audit_startup_requirement_difference.py) and [manifest](evidence/audits/original-modern-startup-requirements.json) now retain four additional complete bodies and assert their original/final equality:

| Retained body | Bytes | Role on the disk-check path |
|---|---:|---|
|`004f0730..004f07cc` |156 | Current-directory adapter |
|`00500ff4..00501005` |17 | GetLastError plus runtime error conversion |
|`00500f8c..00500ff1` |101 | Error conversion; ordinary returns EAX=`ffffffff` |
|`00502880..0050288e` |14 | Store requested error value through an indirect runtime-state getter |

The disk check calls the directory adapter with **nonnull destination EAX=`EBP−10ch` and EDX=250**. The adapter supplies a separate260-byte local buffer to imported GetCurrentDirectoryA, then follows this used branch:

| Normal-return condition | Adapter result and caller-buffer effect |
|---|---|
| API returns0 | Calls error converter; explicitly returns0; no copy to caller buffer |
| Nonzero unsigned returned length>250 | Requests runtime error value14; returns0; no copy to caller buffer |
| Nonzero returned length<=250 | Copies length+1 bytes including terminator from local buffer; returns caller-buffer pointer |

The helper also has an allocation path for a null input destination, but that branch is not used by this disk check and is not newly qualified here. With an ordinary admitted250-character path,251 bytes are copied. Caller geometry storage begins252 bytes after the destination start, so this local success bound does not overlap that record. These are frame-layout/instruction observations, not a general path-parser or allocation-safety claim.

At`004516bd`, the disk caller clears EAX immediately after the directory call and reads the destination’s first byte at`004516bf`. **It does not test the returned pointer.** On either described failure path, the adapter has not copied a fresh directory into that destination. The code can therefore consume a prior/uninitialized byte unless another precondition supplies it; no actual failure or resulting drive query is observed here.

The caller subtracts64 from that first byte to form a drive number. The retained geometry wrapper adds64 back to the low byte and forms a three-character root with colon/backslash. It does not locally validate a drive-letter prefix or recognize a complete UNC path. This is not proof that arbitrary Wine/Linux path mappings select the intended volume.

When GetDiskFreeSpaceA returns zero, the geometry wrapper calls`00500ff4`, whose imported GetLastError result reaches`00500f8c`. All inspected ordinary converter exits request runtime error state and return`ffffffff`; the geometry wrapper propagates that nonzero result, and the outer check returns0. The runtime-state setter’s indirect callback and exceptional/nonlocal behaviour remain unqualified. Specific errno meanings and actual OS/Wine failures are not assigned from the numbers alone.

**MP100-029 conclusion:** the directly verified change is the preceding free-byte arithmetic: signed low32-bit products/comparison become unsigned products with overflow-to-success and an unsigned threshold. This explains conditional false warnings for ordinary large positive geometry, including the2-GiB and4-GiB examples above. The directory, geometry and error helpers remain, so Modern does not simply remove the free-space check or guarantee success on every failed query. Actual warning occurrence and directory/API outcomes remain unverified. No disk query, dialog or target instructions were executed.

### Modern 1.0.0 already uses the overflow-aware check

The complete 84-byte Modern disk-check body at `004516a0..004516f4`
matches between retained 1.0.0 and official 1.6.1
(SHA-256 `11a3aec02d8fca7c783036ff38d51793fde2b5ca4f69991a20bf0666e0e8e71e`).
The hosted original differs over that window. The complete directory and
geometry adapters listed above match across all three binaries. To reproduce,
extract `nfs3.exe` from the [retained 1.0.0 archive](original-modern-dll-candidates.md#recovered-100-package-separates-code-changes-from-renames)
and compare the file-backed bytes at these virtual addresses with the paired
audit. This dates the local arithmetic change to the first retained Modern
release. Actual disk warnings remain untested.

For reconstruction, keep the chosen version’s arithmetic separate from the retained directory/error preconditions. Adding a checked directory result or silently replacing an API failure with guessed free space would be a deliberate behaviour change, not an observed part of this patch.

## Removed original corruption diagnostic in the large NOP span

The expanded startup audit captures original `004b5e50..004b5e9a` and proves all74 same-address bytes are NOPs in Modern. This classifies one complete original helper within the [largest outside-function NOP replacement](original-modern-outside-function-index.md). It does not imply that all corruption detection or diagnostics disappeared.

The helper consumes incoming **EAX as an unchecked index**, copies two six-DWORD tables from `004b55c8` and `004b55e0` into local storage, and uses the indexed pointers as MessageBoxA text and caption. It passes null owner and flags31h through IAT `00534764`. The first table selects the English reinstallation/corruption warning at indices0,3,4,5, German at1 and French at2. The second has six different warning-caption strings. Full pointer/text entries are retained in the [evidence manifest](evidence/audits/original-modern-startup-requirements.json); the encoded strings are decoded with Latin-1 for byte-preserving display, not a proven Windows code-page contract.

After the dialog, the return value is **not tested**: execution calls `004f2a7d` unconditionally. That seven-byte thunk clears EAX and calls `004dfd04`. The captured downstream body invokes indirect hooks and routes through `004dfd30` toward `004ff38c`. The follow-up below verifies the final ExitProcess boundary using existing research and identical original/Modern bytes. The routine has no supported ordinary returning success/failure contract; pre-exit callback behavior remains separate.

On any ordinary return from the helper, ECX, EDX, ESI, EDI and EBP are restored. EAX is call-dependent; EBX is not saved by this helper, and its preservation would require callee contracts. No index bounds check precedes either stack-table access, so a maintained interface must establish index0..5 at callers rather than treating arbitrary integers as a supported input domain.

The [registry selector](original-modern-registry.md) and [language selector](original-modern-language-table.md) already identify calls to this entry when their searches fail; [renderer initialization](original-modern-renderer-initialization.md) identifies another diagnostic route. Those call sites explain why a corruption message can reflect selector/configuration failure; its wording alone is not proof that executable or asset hashes were checked. This audit does not establish all caller reachability, a Modern counterpart for every call, or historical removal date. No dialog, API, game or instruction probe was executed.

## Removed original texture-resource log

Adjacent original helper **`004b5ea0..004b5f0b`** is another complete removed body: the audit asserts that all107 same-address Modern bytes are NOPs. The matched [subsystem setup captures](original-modern-resolution-defaults.md#menu-startup-depth-fixed-original-request-versus-optional-modern-32-bit) show original `004b60e0..004b60f8` loading selector `007a3a54`, skipping this helper when selector=1, otherwise supplying EAX=selector and EDX=`007a3a50` at CALL `004b60f3`. Modern setup `004b5c00..004b5d83` has no corresponding call. This is removal from the matched startup path, not proof no other Modern diagnostic reports low resources.

The helper saves incoming EAX/EDX in ESI/EBX, calls driver about slot `009ef980`, and reads returned descriptor DWORD `+70h`. Only when incoming selector equals6 does it add descriptor `+74h`, wrapping modulo2^32. It then compares the result **signed** against `00200000h` (2,097,152). Greater-or-equal returns without formatting; smaller values select the log path. A result with bit31 set therefore takes the log path despite being numerically large when unsigned. Descriptor units are not established solely by the threshold or warning text; do not silently rename this value available VRAM or rewrite the comparison as unsigned.

On that path, two six-entry tables at `004b55f8` and `004b5610` supply message/caption through the unchecked incoming EDX index. The fixed format at `0053fde0` is `%s: At %ld %s\n\n`; arguments are caption, the descriptor-derived value and the selected warning text. Output object is `00566f72`, passed to adapter `004f4b80`. The adapter's33 bytes are identical between the two EXEs, and its [existing formatter research](detailed-analysis-notes.md#variadic-buffered-file-formatting-adapter) establishes stack arguments stream/format/values and forwarding to `004ff014`. Thus this is a formatted-stream diagnostic, **not a MessageBox or a local startup rejection**. The destination file/console and actual write result are not established by this helper.

The helper restores EBX, ECX, ESI, EDI and EBP. EAX/EDX are operation-dependent; no Boolean success result is established. There is no local descriptor-null check or language-index bounds check, so reconstruction requires caller/driver preconditions rather than invented safe defaults. Full tables, pointer identities, original/Modern body hashes and the formatter-equality assertion are retained in the [startup manifest](evidence/audits/original-modern-startup-requirements.json).

The startup call at `004b60f3..004b60f8` is NOP-filled in all twelve retained Modern releases. The original 107-byte body is already entirely NOP-filled in 1.0.0 and 1.1.0. In 1.2.0–1.3.1 the first 13 bytes of its former range overlap the tail of the [renderer initialization failure dialog](original-modern-renderer-loading.md#renderer-initialization-failure-dialog-introduced-in-120), whose entry is `004b5e98` and return is `004b5eac`. From 1.4.0 onward the full former body range is NOP-filled again. Compare these two file-backed windows in the retained EXEs and decode the temporary reuse from the dialog entry. This dates removal of the original formatted-stream diagnostic to 1.0.0 and distinguishes it from later reuse of the same address range. No log was generated in a live session.

The original message and caption tables occupy 48 bytes at `004b55f8..004b5628`. Neither table survives at its original address in any of the twelve retained Modern releases. That window already contains replacement instruction bytes in 1.0.0 and 1.1.0. In 1.2.0 and 1.3.0 it overlaps the DirectDraw compatibility helper at `004b55d8`. In final, it contains the `OwnHeapLimitMb` clamp to 16–512 and the start of the `PreventMinimize` setting reads. The heap store at `004b560e` receives the clamped value shifted left by 20. This is a separate INI-controlled heap limit from the original renderer-reported threshold used for logging. Reproduce by comparing 48 bytes at RVA `0xb55f8` across the archives and decoding the final settings code from `004b55e6`. The six original message pointers resolve to strings at `0053f174`, `0053f200`, `0053f2cc`, `0053f38c`, `0053f444` and `0053f4d8`. The captions start at `0053f134`, `0053f13c`, `0053f144`, `0053f154`, `0053f160` and `0053f16c`. Both original variants use those same pointer values. A raw byte search finds none of the twelve complete NUL-terminated strings from the hosted original in any retained Modern executable, including 1.0.0. This rules out reuse of those exact byte sequences anywhere in the scanned EXEs. It leaves revised wording, resource assets and dynamically supplied text outside the check. [DirectDraw compatibility helper](original-modern-renderer-loading.md)

## Removed DirectDraw capability probe and DirectX 5 gate

Original **`004b6590..004b67ac`** is a540-byte capability probe; the audit verifies that its entire same-address Modern region is NOPs. It captures the complete original body, its caller witness `004b5860..004b58bb`, imports, queried identifiers and six localized warning strings. The [original setup chain](original-modern-registry.md#original-selector-precedence-and-call-chain) already connects `004b5860` to subsystem startup. These are original call relationships; same-address Modern code is not assigned the original caller's role.

The probe initializes a148-byte local version-query block and calls imported **GetVersionExA**. Failure returns0. It also returns0 when block field `+10h` equals2 and unsigned field `+4` is below5. These are literal field/constant checks; interpreting every OS compatibility mode or Wine response remains outside this audit.

It then loads literal `ddraw.dll`, resolves **DirectDrawCreate**, and invokes the result with null first/third arguments and a local output pointer. Thus this dependency is established by resolver dataflow, rather than the retained name alone. Library, export or signed-negative creation failure returns0; appropriate post-load failure paths call FreeLibrary.

| Probe stage | Branch result in EAX |
|---|---:|
| First created object's slot0 call with identifier `b3a6f3e0-2b43-11cf-a2de-00aa00b93356` fails (signed-negative) | 1 |
| Subsequent original-object slot50h call fails | 0 |
| Subsequent original-object slot18h call fails | 0 |
| Created surface object's slot0 call with identifier `da044e00-69b2-11d0-a1d5-00aa00b8dfbb` fails | 3 |
| Final queried interface is obtained; success cleanup returns | 5 |

Slot0 calls have the COM query-interface argument shape, and slot8 calls have the one-object release shape. The identifiers are decoded from exact16-byte constants at `0056b928` / `0056b938`; named interface versions and complete vtable/header layouts are not inferred solely from familiar GUIDs. The method calls use signed HRESULT-style success tests. Outputs are capability-path tags, **not a complete numerical installed DirectX version**.

The helper releases intermediate queried interfaces through slot8 and unloads the library along the captured branches. It creates a108-byte local descriptor before the slot18h request. Full object ownership, implicit surface teardown and failure-side provider behavior remain unverified; visible release calls alone do not prove complete leak-free cleanup. It preserves EBX, ECX, EDX, ESI, EDI and EBP on its ordinary returns and reports the tag in EAX.

Caller `004b5872` compares the result signed against5. A lower result formats one of six language-indexed messages explicitly requiring Microsoft DirectX 5, displays MessageBoxA with flags30h, then requests termination through `004f2a7d`. Hence a method failure returning0 can trigger an installation warning even though loading DirectDraw succeeded. The diagnostic wording does not prove absence of DirectX. The complete termination-route limitation documented above still applies.

Modern removes this particular probe body and changes the setup/renderer-loading sequence documented elsewhere. That does not establish that every Modern driver is independent of DirectDraw, nor prove startup success on any OS. Intermediate-release dating, live provider results and exhaustive Modern replacement checks remain separate. No target/API execution, Ghidra change or executable modification occurred.

## Removed installation and media admission helpers

The audit now captures original **`004b62a0..004b6311`** (113 bytes) and **`004b6320..004b6400`** (224 bytes), verifies both complete regions are NOPs in Modern, and records their literal data and message tables. Original startup directly calls the admission helper at `004a3d67`, before subsystem wrapper `004a3390`. The original helper's removal is established; exhaustive replacement or media-policy coverage across Modern is not.

The small helper copies six bytes `65 58 60 62 67 58` from `0055fdc0`, adds13 to each byte modulo256 and compares the result against `007a26b4` with a length limit6. The decoded bytes are `remote`. Captured comparator `004eb390..004eb3bf` compares bytes case-sensitively and returns0 when the six-byte limit is exhausted; the caller maps that equality to EAX1, otherwise0. This is a **prefix test**, not a proved exact full-string test or a documented external user option. Inputs and later global writes remain separate contracts.

The larger helper's observed sequence is:

1. It copies the11-byte template `C:NFS3.EXE` (including its terminator), calls path helper `004f9390` with literal `install.win`, extracts a drive index through `004f93f0`, then calls drive probe `004f9410`. The CWD-based construction and its capacity limitation are traced in the follow-up below; API-failure handling remains unresolved.
2. The drive probe constructs a drive-root string, calls imported **GetDriveTypeA** via IAT `00534518`, and accepts only literal return5. If the first installation-path drive is accepted, the admission helper displays a language-indexed message saying the game must first be installed, then calls `004dfd04` with EAX0. Message tables have six entries; the global index is not locally bounds-checked.
3. If the `remote` prefix helper returns nonzero, it takes the ordinary return without scanning further drives.
4. Otherwise it scans drive indices0..25. For each accepted drive type it changes the template's first byte to `A + index` and passes it to enumeration helper `004f0330` (traced below). A nonzero result exits the scan successfully. The string is **drive-relative** (`C:NFS3.EXE`), not `C:\NFS3.EXE`; reconstructing it as a root-absolute path would change semantics.
5. Exhaustion displays the second six-entry table's message requiring the game CD in the CD-ROM drive, then calls `004dfd04` with EAX0. The terminal API is nonreturning under its ordinary contract; pre-exit callback completion remains unverified.

The drive-type wrapper is statically tied to its actual import; the diagnostic wording and scan establish an installation/media admission role. They do **not** establish what every path/resource helper verifies, authentic media identity, successful asset access or the complete original protection mechanism. The helper preserves its six saved non-EAX registers on an ordinary return, but does not provide a defined success Boolean to startup.

This closes classification of these two original entries inside the large removed startup span. The later follow-ups establish ordinary path construction and enumeration; API-failure behavior, global-source ownership, other callers and Modern replacement policy remain follow-up work. No drive was scanned and no file, CD or game API was invoked by this audit; executable bytes and saved Ghidra state remain unchanged.

## Admission path builder uses CWD and checks capacity after retrieval

The follow-up captures complete original path builder **`004f9390..004f93f0`** and directory wrapper **`004e33a0..004e3401`**. The97-byte directory wrapper is identical in original and official Modern. This does **not** pair the two EXEs' `004f9390` entries: Modern's same address is an unrelated integer-to-float adapter. The [existing directory-wrapper contract](detailed-analysis-notes.md#native-directory-and-deletion-adapters) is reused and checked against the supplied original bytes.

Original path builder takes EAX=destination, EDX=filename and EBX=capacity. It first calls `004e33a0` on the destination; that wrapper clears last error and calls **GetCurrentDirectoryA** with fixed size511. It then measures filename and destination lengths, computes `wrap32(capacity-filename_length-1)`, and returns0 if the unsigned destination length exceeds that result. Otherwise it copies the filename, including NUL, directly over the destination's existing NUL and returns1. **No separator is inserted.** For ordinary valid strings and fitting arithmetic, the later check bounds the concatenated result; subtraction underflow or retrieval failure is not repaired by that description.

Thus the admission caller forms CWD concatenated with literal `install.win`; it does not establish an executable-relative path or open that constructed file. The immediate caller uses the result only to extract a drive index before its drive-type check. This explains why missing separator insertion is not, by itself, proof that this branch fails to open an installation file: no such open occurs in the inspected path.

The capacity boundary is materially narrower than a safe generic path interface:

- Admission supplies EBX256 and destination `EBP-13ch` after reserving13ch (316) local bytes.
- The nested CWD wrapper passes511 to the API **before** the256-byte concatenation admission check. The original caller does not inspect the path builder's Boolean result before reading its drive prefix.
- A provider writing a long CWD can therefore exceed the supplied256-byte limit, and a directory string of316 or more bytes plus its terminator would extend beyond that316-byte frame-local extent if written there. This is a conditional instruction/size consequence, not a reproduced overwrite, crash or exploit claim.
- The directory wrapper's literal success test admits unsigned results1..511; other results enter its diagnostic route. If that diagnostic returns, buffer validity and returned EAX residue remain unresolved. Accepting511 in code is not proof of successful retrieval at that boundary.

Required follow-up is the actual startup CWD bounds/ownership and diagnostic failure contract if reconstructing this path. Do not silently turn its fixed511 request into a safe256 request while claiming exact original behavior. Modern removes the surrounding installation/media helper, but retains the directory wrapper for other consumers; this evidence does not establish all remaining uses are safe or equivalent. No directory API, file operation, game or new instruction probe was run.

## Media candidate test reuses retained shared file enumeration

The old admission scan's call at `004b63ab` targets **`004f0330..004f042b`**, not a dedicated disc-authentication routine. The startup audit now verifies this complete251-byte body and its **170-byte continuation `004f0280..004f032a` are byte-identical** in both EXEs. It separately asserts the IAT names **FindFirstFileA**, **FindNextFileA**, **FindClose** and **GetFileAttributesA** in both baselines. Thus removal of the media-admission caller must not be described as removal of these general file helpers.

The first helper receives the pattern pointer in EAX, closes an existing shared search handle when cell `005651d4` is not−1, copies the new pattern into shared buffer `009f09c4` and records its path-prefix length in `009f09c0`. It calls FindFirstFileA into a local result block. Invalid handle returns0; otherwise it constructs a candidate pathname in shared output buffer `009f0ac9`, combining the saved prefix with returned bytes beginning at result offset2ch.

Both the first-result and continuation paths call GetFileAttributesA on that candidate. A result of `ffffffffh`, or attribute bit10h set, skips the candidate. A retained candidate returns **EAX=`009f0ac9`**; it is not a new allocation or a Boolean1. The continuation loops with FindNextFileA and, on exhaustion, closes the handle, stores−1 to `005651d4` and returns0. The file-backed initial value of that handle cell is−1 in both baselines. Close results and error-specific filesystem behavior are not validated by these local branches.

The old admission caller only tests EAX for zero/nonzero. With its drive-relative `X:NFS3.EXE` pattern and drive-type gate, the inspected boundary therefore establishes **availability of an enumerated non-directory candidate**, not content hashing, an executable signature check, authentic media identity or completeness of game assets. Filesystem/provider semantics and any protection elsewhere remain outside this claim. A diagnostic requiring the game CD cannot strengthen this local predicate into authentication evidence.

Shared handle, pattern, prefix and output buffers make these helpers stateful: starting a new search can close the previous search, and later enumeration can overwrite the returned pathname. A C reconstruction must model that lifetime/aliasing or explicitly document a changed API. These bodies establish no local synchronization or caller-owned enumeration state; concurrent or nested use requires separate ownership analysis. Equal code and initial handle values do not prove equal directory contents, timing or runtime results.

This resolves the formerly anonymous `004f0330` boundary for the removed media scan. Remaining work concerns actual path/provider results, other callers and the broader Modern startup policy. No enumeration, file lookup, CD access, game execution or Ghidra edit was performed.

## Shared termination chain reaches ExitProcess

This follow-up reuses the established [zero-status exit-boundary research](detailed-analysis-notes.md#copy-descriptor-slots-and-zero-status-exit-boundary) and verifies it against **both** pinned EXEs. Earlier wording in this chapter left the final exit routine unresolved; that was broader than the available evidence. The audit now checks154 identical instruction bytes across these three ranges:

| Range, end exclusive | Role |
|---|---|
| `004f2a7d..004f2a84` | Clear EAX, call `004dfd04`; the meaningful zero-status entry sequence |
| `004dfd04..004dfd55` | Finalizer and downstream wrapper, with mutable hooks and conditional cleanup before tail-jumping to `004ff38c` |
| `004ff38c..004ff3ce` | Mode-dependent cleanup paths join at `004ff3c6`; push EBX and call imported ExitProcess at `004ff3c7` |

The audit asserts both binaries' IAT `005344c0` resolves to **ExitProcess**, and the final PUSH/CALL instruction bytes match. Under that API's ordinary contract the final call does not return. Provided preceding cleanup calls return normally, the inspected branch paths converge on that call; a visible epilogue after an earlier exit request is not evidence of a supported ordinary Boolean/working-value return.

This does not prove every invocation reaches the API promptly. Mutable cleanup hooks may block, terminate earlier or transfer control, and complete hook ownership/reentrancy is not validated here. The final argument is the value in EBX at the API call; preserving intended zero-status semantics through arbitrary modified callbacks requires their register/state contracts. Those limits concern pre-exit execution and status provenance, **not an unidentified final termination target**.

The seven-byte thunk range deliberately stops after its call. Existing research records that saved analysis extends the function through padding and copy-kernel jump-table data; those bytes must not be treated as executable continuation or a returning ABI. No Ghidra boundary was changed in this pass. The retained chain is shared, so the original/Modern diagnostic differences concern their admission/reporting/call sites rather than a newly introduced ExitProcess import or rewritten final exit primitive. No finalizer, callback, dialog or process-exit API was executed.

## Corruption-diagnostic callers supply zero or a language value

The audit now searches decoded direct-call instructions in the pinned original, checks all eight located targets against their raw relative CALL bytes, and asserts nine input-source instruction witnesses. This is a bounded decoded direct-call inventory, not proof that indirect calls or alternate instruction entry points do not exist.

| Callsite to `004b5e50` | Diagnostic EAX index on the inspected route |
|---|---|
| `004a3a69`, `004a3aa3` | 0: reached by TEST EAX / JNE fall-through |
| `004a3d62` | Explicit XOR EAX,EAX |
| `004a6f42` | Explicit0 after language-search exhaustion |
| `004b577c` | Explicit0 after renderer-name-search exhaustion |
| `004b5e38` | Saved incoming EDX (copied to EBX at renderer-initializer entry), then MOV EAX,EBX |
| `004b61be`, `004b61d1` | DWORD language global `007a3a50` |

Therefore the exhausted language index6 and renderer-search index11 are **not** passed directly into the six-entry diagnostic tables. Those failure routes explicitly choose0. The earlier local unchecked-index finding still matters for the three language-dependent routes, but it must not be presented as an inevitable out-of-range access just because the caller's search failed.

The [original language selector](original-modern-language-table.md#upstream-language-selection-installwin-becomes-ini-setting) compares six candidates and writes its successful index0..5 into the language global. Its exhausted route calls the verified exit chain with diagnostic index0 before the later apparent store. Under the established ordinary nonreturning exit contract, it does not proceed normally to publish6. Open failure and other writes to the global remain separate; this bounded producer does not prove the global always stays in range over the entire process.

Similarly, the original registry selector's exhausted search requests exit with index0 before the apparent store of its search result. Do not model either exit request as a normally returning diagnostic and then infer an invalid subsequent store as ordinary behavior. Pre-exit nonlocal callback behavior, all global aliases and indirect callers remain unverified. No caller or termination path was executed.

## Removed existing-window warning and embedded table

The expanded audit captures original helper **`004a38c0..004a38e2`**,34 bytes, and startup branch **`004a3a26..004a3a56`**,48 bytes. The helper passes class pointer`[005612a0]` and null window-title pointer to **FindWindowA**, resolved from original IAT`00534734`. A zero API result remains0; a nonzero result is normalized to1. The class pointer’s producer/lifetime and actual window matches are not established here.

Original startup tests that result. On nonzero it copies six DWORD pointers from **`004a3050`** into a local array, but then loads **only entry0** from`EBP-38h`. It passes that pointer, caption`0053ce54`, flags`30h` and owner value in EBX to **MessageBoxA**, resolved at`00534764`, then jumps to application tail`004a3f6c`. Entry0 reads **“Need For Speed is already running.”** The table also contains German/French existing-instance strings and three DirectX-related strings, all retained mechanically in the manifest; copying six pointers does not prove those other five strings are selected by this branch. No language index is used in the inspected selection.

Modern replaces this particular old-address48-byte startup branch with NOPs, but retains the check at a relocated caller as established below. This is replacement of the inline warning path, **not** removal of existing-window detection or permission to run multiple live instances. OS state and complete cleanup remain separate evidence.

The associated outside-body interval **`004a2ffc..004a3070`** is116 Modern NOP bytes. In original it comprises84 zero bytes, the24-byte six-pointer warning table, then eight alignment bytes. It is therefore misleading to call all116 bytes removed instructions: most were zero/data before patching. The audit asserts this partition and retains table pointers and strings. No window search, dialog, target code, Ghidra write or new instruction probe was executed.

### Modern counterpart retains detection and uses the common fatal helper

The complete34-byte FindWindow helper`004a38c0..004a38e2` is **byte-identical** in Modern. Its relocated startup call is`004a3e0c`; TEST/JZ bypasses the failure path on zero. Nonzero loads Modern text **`The game is already running.`** at`0053d02c` and calls common helper **`004b570c`**, then has a syntactic jump to application tail`004a3f6c`.

The25-byte helper`004b570c..004b5725` calls MessageBoxA with flags **`00051010h`**, caption`0053ce2c`, supplied text and owner0, then calls`004f2a7d`. The earlier retained-exit analysis establishes that target’s ordinary nonreturning path to ExitProcess; its pre-exit hooks remain unqualified. The syntactic caller jump therefore is not an ordinary continuation after that fatal helper. Original instead issues the inline MessageBox with flags30h and branches to its application tail. Message text, flag word and termination route change while the detector is retained.

The audit asserts helper equality and retains the relocated caller, text and fatal-helper bytes. This supersedes any inference that removing the old warning table or old-address branch removed duplicate-window admission. No OS detection, dialog or exit was executed; actual class-pointer state and complete shutdown remain unresolved.

## Separate original mutex/title recovery and repurposed handle storage

The [instance-recovery audit](scripts/audit_instance_recovery_difference.py), run with `python3 analysis/scripts/audit_instance_recovery_difference.py`, pins original complete helper `004f91d0..004f925f`, its caller witness `004b603b..004b605d`, and Modern producer `004a3df2..004a3dfd`. The [manifest](evidence/audits/instance-recovery-difference.json) retains bytes, hashes and verified PE import bindings. This is a separate route from the retained class-based detector above.

Original startup supplies EAX pointing to **`Need For Speed III`** at `0053fe08`, then calls `004f91d0` at `004b6058`. The helper initializes name slot `005612a4` from a nonnull supplied name if the slot is empty; when both are empty it reads a fallback pointer through `[009f38c8]`. If a name slot already exists, a nonnull supplied EAX can still name the mutex while the later window search uses the saved slot. Those pointer lifetimes are not validated here.

The helper calls **CreateMutexA(NULL, 1, name)** and stores its return at `009f3d40`. It immediately calls GetLastError and compares with `b7h` (183). On inequality it returns EAX=0. On equality it calls **FindWindowA(NULL, [005612a4])**: the saved string is the **window title**, not the class argument on this route. If a window is found, it requests ShowWindow(HWND,9), then SetForegroundWindow(HWND). Their results are ignored. Regardless of whether the window was found, nonzero policy DWORD `00567188` calls the previously verified exit chain `004f2a7d`; otherwise the helper returns 1. The inspected startup caller does not test that return before its next setup operation.

The CreateMutexA return is not locally checked before interpreting GetLastError; neither a nonnull stored handle nor successful window restoration is established by the instructions alone. Complete mutex ownership/release and the policy DWORD's producers remain outside this comparison. A named-mutex duplicate branch must not be conflated with the earlier FindWindow class check or described as unconditional successful focus recovery.

In official Modern, **the same address `009f3d40` has a different established producer**: `004a3df2` calls imported **GetProcessHeap**, and `004a3df8` stores EAX there. Original IAT `0053448c` names CompareFileTime; Modern IAT `0053448c` names GetProcessHeap. The original mutex helper and Modern startup producer are not equivalent functions, and matching global/IAT addresses cannot carry their old meanings into reconstruction. Modern still imports CreateMutexA; this witness does not prove all mutex use was removed. The retained class-based detection/fatal-message route remains the paired final-instance check documented above. No API, target instruction or Ghidra mutation was performed.

## Historical130 to131 lowers the DirectX probe OS gate

The [historical version-gate audit](evidence/audits/win9x-version-gate-history.json), reproduced with `python3 analysis/scripts/audit_win9x_version_gate_history.py`, pins130/131 author-hosted archives and EXEs. Their complete540-byte probe `004b6590..004b67ac` differs in **exactly one byte**, at004b65ab: the immediate in `CMP AL,5` becomes4. Call004b65a4 resolves through IAT00534574 to imported GetVersion; unsigned JAE004b65e9 follows that comparison.

|Returned major byte |130 local gate |131 local gate |
|---:|---|---|
|Below4 |Return0 through004b679f |Same |
|4 |Return0 through004b679f |Continue to existing DirectDraw checks |
|5 or greater |Continue |Continue |

These are static branch consequences for a supplied byte, not API-return injection or observed OS behavior. Microsoft's [GetVersion contract](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getversion) identifies the low byte as major version and separately cautions that newer Windows manifest policy affects returned versions. This gate tests neither minor byte nor platform bits; the byte alone does not identify Windows98/Me uniquely.

At the retained continuation, the probe loads `DDRAW.DLL`, resolves `DirectDrawCreate` and performs object/interface/capability checks. Admitting major4 does not guarantee those operations succeed or the probe returns5. Retained caller004b5726 tests its result against5 using signed JGE; below5 calls diagnostic004b5e98 with “The DirectX 5 drivers must be installed to run.” The diagnostic invokes MessageBoxA and the existing termination helper004f2a7d. Caller bytes are identical130/131. Actual dialogs, API results and termination remain unobserved.

The normalized normal-import sets and selected PE OS/subsystem versions/flags are also unchanged. This selected mechanism is therefore a runtime admission-constant change, not a lowered PE header requirement or newly removed static dependency. Delay/dynamic/transitive dependencies and all other compatibility paths remain outside that conclusion.

**MP131-003 advances vendor-only→partial:** the advertised Windows98/Me restoration has a concrete one-byte mechanism consistent with allowing major4 past a previously rejecting DirectX gate. Full Windows98/Me loading, driver acceptance and gameplay are not verified. This is not the separate generic MP153-014 startup-fix claim.

Keep historical endpoints distinct: the original probe described above uses GetVersionExA and a platform-dependent policy; these130/131 bodies use GetVersion's byte; the final Modern same-address region is removed/NOP-filled. No single guessed C body or OS policy represents all three stages. No target/API/instruction execution or executable/Ghidra modification occurred.

Retained 1.1.0 replaces the original startup call at `004a3d67` and both original drive-type calls at `004b635b` and `004b63bc` with five NOPs apiece. Its PE import table also lacks `GetDriveTypeA`. The former helper entry itself holds another routine's epilogue in that build, so the removal is established by the original call sites and import table. This supplies partial static support for MP100-039. Retained 1.0.0 already lacks the `GetDriveTypeA` import and has five NOPs at both `004a3d67` and `004b63bc`. The old admission entry `004b6320` lies inside a different instruction in 1.0.0. Startup instead calls the settings routine at `004b6318` from `004a3a5a`. Within that routine, the bytes at the old drive-call address `004b635b` now set the fallback of 32 MiB for `OwnHeapLimitMb`. The reader at `004b6360` calls `004fb6f0`, clamps the value to 16–512, shifts left by 20 and publishes bytes to `007a3a24` at `004b637e`. The [heap initialization comparison](original-modern-heap-initialization.md) traces the later versions of this producer. Actual startup with no CD present remains unverified.

### The mutex slot becomes the process-heap slot in 1.4.0

In retained 1.3.1 the startup call at `004b6058` still reaches the mutex helper, with its handle store at `004f91fd`. In the retained 1.4.0 archive member, the instruction at `004a3a33` calls through `0053448c`. The PE import thunk at that slot points to the hint/name entry for GetProcessHeap. The next instruction at `004a3a39` stores EAX to the same `009f3d40` slot. The old direct call is absent, as documented in the [foreground-call comparison](original-modern-window-handling.md#direct-foreground-requests-across-builds). The store remains at `004a3a39` in the checked 1.5.0–1.6.0 executables and appears at `004a3df8` in 1.6.1. This dates the change in the startup producer to 1.3.1 → 1.4.0. The presence of a GetProcessHeap import in 1.3.1 alone does not establish what populates this slot.

### The DirectX 5 startup gate disappears in 1.5.0

In the retained 1.4.0 archive member, startup still calls the capability probe at `004b57df`, compares EAX against 5 using a signed comparison, and sends lower results to the shared fatal helper at `004b57ee`. The 1.5.0 executable fills the entire 540-byte probe span `004b6590..004b67ab` with NOPs. A decoded direct-call sweep finds the 1.4.0 caller and no direct call to that address in 1.5.0. This establishes the removal of the legacy startup gate at 1.4.0 → 1.5.0. Renderer-specific DirectDraw dependencies can still exist.

The desktop-depth check is independent of that removal. Retained 1.0.0 already calls the GetDeviceCaps slot with index 12 at `004b5c88`, compares the result signed against 8, and dispatches the desktop-depth diagnostic below that threshold. The same local gate appears at `004b57ca` in 1.4.0, `004b576e` in 1.5.0, and `004b57a2` in 1.6.0, and survives in installed 1.6.1 as described above. The hosted original and retained 1.0.0 match in the 29-byte window at PE RVA `b5c76h`, and both resolve IAT slot `00534458` to `GDI32.GetDeviceCaps`. Therefore keeping the desktop-depth gate is consistent with the removal of the separate DirectDraw capability probe. The location of the check in the early renderer dispatch and the later common guard is compared below. Actual OS-reported values remain unverified.

The 39-byte desktop-depth tail is byte-identical in 1.5.0 at `004b575e..004b5784` and 1.6.0 at `004b5792..004b57b8`. Installed 1.6.1 moves it to `004b579a..004b57c0`. Only the message pointer and fatal-call displacement differ. All three use the same three import slots, pass capability index 12, branch on signed EAX ≥ 8, and go directly to POPAD/RET on admission. The preserved tail has no release of the acquired desktop DC on that path. Effective handle lifetime beyond this code remains unverified.

The 1.1.0 check at `004b5c76` forwards each API return to the next call without an intervening null test, just as the later startup guard does. A GetDeviceCaps return of zero takes the same fatal branch as any reported depth below eight. On admission, 1.1.0 loads the driver-name pointer at `004b5ca3` and jumps to the switch-wrapper call at `004b5cc7`. The 1.5.0 and final guards instead return to their callers once the depth passes. This distinguishes where the check is placed from what it tests. The static paths do not establish what any API returns on a particular Windows or Wine installation.

The original, 1.0.0, 1.1.0 and 1.2.0 dispatch tables at `004b5994` are byte-identical. Selector 6 reaches the desktop-depth check at `004b5c76` in all four, while the other selector entries target different branches. In 1.1.0 the admitted branch proceeds to its driver switch call. In 1.2.0 it jumps directly to callback setup at `004b5ccc` after the earlier load consolidation. By 1.4.0 the depth check is in the common startup guard alongside the DirectX 5 probe. The change therefore broadens the placement of an existing check. Retained 1.3.0 and 1.3.1 still map selector 6 to `004b5c76` and use the same depth-test instructions and success jump as 1.2.0, with a relocated diagnostic string. This pins the relocation to 1.3.1 → 1.4.0. In 1.4.0 the depth check at `004b57ba` follows the common memory checks and precedes the separate DirectX probe at `004b57df`. See the [original renderer dispatch](original-modern-renderer-initialization.md#original-numeric-selection-before-loading).

A whole-code `objdump -d -Mintel` sweep confirms the relocation at the import-call level. The only decoded call through the GetDeviceCaps slot `00534458` in retained 1.3.1 is at `004b5c88`, inside selector 6. In the 1.4.0 archive member, the sole decoded call through that slot is at `004b57ca`, inside common startup. This rules out a second direct check through that import slot in the inspected executable. Calls through aliases, dynamically resolved pointers, or renderer DLLs fall outside the sweep.

The retained 1.4.0 DirectX probe is byte-identical to 1.3.1 across all 540 bytes at `004b6590..004b67ab` (span SHA-256 `72438a2d346590ee6af559c2b9d1b485f49affb8f77e71f7b92e508e4379ce86`). Thus 1.4.0 retains the lowered major-version threshold of 4 and the downstream capability probe while placing the desktop-depth check ahead of it in common startup. The next retained release, 1.5.0, drops this probe body entirely. This bounds the lifetime of the 1.3.1 compatibility mechanism in startup code. It leaves actual Windows 98/Me compatibility open.

The earliest retained Modern build already rewrites the OS gate. The original calls GetVersionExA at `004b65c4`, rejects a failed query, and applies the major-version-5 minimum only when the reported platform field equals 2. In 1.1.0 the call at `004b65a4` instead uses GetVersion (verified through import slot `00534574`), compares the low byte against 5 and returns zero below that threshold regardless of the other version bits. Startup at `004b5726` still requires probe result 5 or greater. The post-admission probe span `004b65e9..004b67ab` matches the original, 1.1.0, 1.2.0 and 1.3.1 byte for byte. This isolates the early change to the OS-query gate and explains why lowering the threshold in 1.3.1 changes admission without replacing the downstream probe. The version of first introduction and actual OS results remain unverified.

The failure message also has a release boundary. The original selects a localized warning from a six-entry table. In the retained 1.1.0–1.3.1 builds, the failure call at `004b573a` receives the fixed English body “The DirectX 5 drivers must be installed to run.” In 1.4.0 the failure call moves to `004b57ee` and uses “The DirectX 5 must be installed to run.” The signed result check still requires 5. Thus the text change in 1.4.0 accompanies relocation of the check without changing its acceptance criterion. The probe can report a failing capability path even when the DirectDraw DLL loads.

The original DirectX warning selects English, German, French, Spanish, Italian or Swedish at indices 0–5, in that order. The exact strings and pointers are in the [startup requirements manifest](evidence/audits/original-modern-startup-requirements.json). Startup loads the language index from `007a3a50` into EDX at `004b60bb` and calls `004b5860` at `004b60c6`. The capability probe preserves EDX. On failure, the caller copies the six pointers from `004b5580` and uses EDX for the lookup at `004b588b`, with no local clamp. The fixed English Modern message removes that language-index dependency from this particular diagnostic.

The surrounding dialog arguments change along with the text. The original DirectX failure call at `004b58af` passes owner zero, an empty caption at `0053ec28`, and flags `0x30`. In 1.1.0, the helper at `004b5e88` passes owner zero, the caption “Need For Speed III” from `0053ce54`, and flags `0x51010`. Both paths call the same MessageBoxA import and then `004f2a7d` without testing the dialog result. This confirms a presentation change and preserves the local termination sequence. The inspection does not establish how the window manager presents the dialog.

The memory arithmetic changes at 1.3.1 → 1.4.0. In 1.3.1 the startup call at `004b6074` reaches the DirectX gate before the call at `004b6092` reaches the resource check. The latter adds the byte counts at `004b5f40`, logs the shifted sum, and compares the byte sum against 16 MiB at `004b5f55`. In 1.4.0, the common guard at `004b5768` instead shifts each field before adding at `004b5791` and compares against 16 at `004b5793`. It performs the resource check before the desktop-depth and DirectX tests. This dates both the arithmetic change and the changed order of the inspected startup checks.

The low-memory diagnostic switches to fixed English earlier than the arithmetic changes. In the retained 1.0.0–1.3.1 builds, the warning at `004b5f67` pushes a literal pointer to “Your RAM resources may be too low.” rather than selecting from the original language table. These versions still compare the summed bytes against 16 MiB at `004b5f55` and request termination only when MessageBoxA returns 2. In 1.4.0, the new common guard retains “Your RAM resources may be too low.” at `0053ca80` on the below-threshold path. The archived 1.0.0 EXE resolves the immediate at `004b5f67` to the same fixed English string as 1.1.0.

The final wording changes at the 1.6.0 → 1.6.1 boundary. The below-threshold call at `004b5775` in 1.6.0 supplies “Your RAM resources may be too low.” from `0053d1fd`. Its counterpart at `004b577d` in 1.6.1 supplies “Your RAM resources are too low.” from `0053d27a`. The shared warning helpers at `004b5714` and `004b5728` still pass the same flags and request termination only on dialog result 2. The wording change does not turn the advisory branch into an unconditional fatal error.
The complete 121-byte common guard moves from `004b5740..004b57b9` to `004b5748..004b57c1`. All nine unequal bytes fall in message pointers or call displacements. The desktop-depth warning text is byte-identical and the relocated fatal helper still terminates regardless of dialog result. The warning calls and disk check resolve to their corresponding targets after the move. Thus the common guard retains its three checks and their order across this release boundary.
An aligned byte comparison of `004b5740..004b5792` in 1.6.0 and `004b5748..004b579a` in 1.6.1 finds six unequal bytes, all in message addresses or call displacements. Both versions separately truncate the two available-memory counts to MiB before adding them and comparing with 16. Both then call the same disk check at `004516a0` with `0x100000` and use the same disk warning text when it returns zero. The changed RAM wording is the only text change in this pair of branches. Actual dialog and OS outcomes remain untested.

The disk-space warning also uses fixed English in retained 1.0.0. Its text pointer at `004b5fb2` resolves to `0053ca90`. Its zero-result branch at `004b5fa8` pushes flags `0x51031`, the game title, and “Your hard drive has less than 1MB free space.” The dialog at `004b5fd4` continues at `004b5fe5` on any result other than 2 and calls the termination helper on result 2. Retained 1.3.1 still uses the same message and branch addresses, with a relocated message pointer. In 1.6.0 and 1.6.1 the text is identical and the shared warning helper preserves the same result check. This separates the original-to-Modern localization change from the retained 1 MiB request and cancel behavior.

For MP100-029, the complete 84-byte free-space helper `004516a0..004516f3` is byte-identical across every retained Modern release from 1.0.0 through installed 1.6.1 (span SHA-256 `11a3aec02d8fca7c783036ff38d51793fde2b5ca4f69991a20bf0666e0e8e71e`). The unsigned multiplication and overflow-to-success path are already present in the retained 1.0.0 EXE. The later warning consolidation preserves the helper body. Actual drive and API outcomes remain unverified.

The current-directory and drive-geometry code at `004f0730..004f083d` also matches byte for byte across the original and the eleven inspected Modern executables. The PE import entries are also stable across all twelve executables: `00534500` names GetCurrentDirectoryA, `00534514` names GetDiskFreeSpaceA, and the error helper uses `00534534` for GetLastError. The same drive-root construction and API call therefore survive across these releases. This supports attributing the observed large-drive difference to the arithmetic in `004516a0`, within the inspected path.

The three error-path spans in the [helper comparison](#directory-and-error-paths-qualify-the-false-free-space-warning-fix) also match byte for byte in the original and all eleven inspected Modern executables: `00500ff4..00501004` obtains the last error, `00500f8c..00500ff0` converts it, and `00502880..0050288d` requests a runtime error-state write. On the inspected normal-return path, a failed geometry query still produces a zero result from the outer disk-space helper, which can trigger the same warning as genuinely low free space. The arithmetic change acts only after a successful geometry query. The span comparison leaves the indirect runtime-state callback and actual OS error behavior outside its scope.

### Pool initialization has a separate minimum

The original and all twelve retained Modern builds compare the pool initializer's signed return against `0xfce000` and branch past the failure path on signed greater-or-equal, so equality passes. The compare is at `004b60a6` in the original and 1.0.0–1.3.1. After the [startup allocation route changes](original-modern-heap-initialization.md), it is at `004b606c` in 1.4.0, `004b5b3c` in 1.5.0, `004b5b87` in 1.5.1, `004b5b97` in 1.5.2–1.5.3, `004b5b88` in 1.6.0 and `004b5c16` in 1.6.1. The original invokes diagnostic helper `00401010` at `004b60b3` with the returned size and format `Out of memory! %d`. That handler also normally proceeds to termination after showing its own dialog. It can return early if its recursion guard at `005521a8` is already set (`0040102e`), or if the optional callback at `00564414` returns zero (`004010a3..004010b7`). The callback slot is zero in the original file image. The immediate caller continues at `004b60bb` if the handler returns. No live observation establishes that either bypass is active at startup. See the [shared abort handler notes](physics-parser-defaults.md#missing-entry-abort-versus-continuation). By 1.0.0, the below-threshold branch calls the fatal dialog helper `004b5e88` at `004b60b7` with the fixed message “Cannot allocate at least 16MiB of memory.” The helper calls MessageBoxA with flags `0x51010` and then calls the termination helper `004f2a7d` without checking the dialog result. The 1.1.0 and 1.3.1 call sites retain the same fatal helper target. All twelve retained Modern builds pass the same fixed message on the below-threshold branch. Its pointer moves from `0053cabe` in 1.0.0 to `0053d2c8` in 1.6.1. This was verified by following the immediate loads after the signed branch and reading the NUL-terminated message at each target. The quoted 16 MiB refers to the allocation, while the compared payload minimum is 16,572,416 bytes, or 200 KiB below 16 MiB. This gate consumes the pool initialization result, while the advisory resource warning consumes two memory-status fields and allows continuation. For the backing-size configuration, see the [RAM pool comparison](original-modern-heap-initialization.md).

On the inspected successful pool-creation path, `004e1230` returns the initialized free block's payload length, rather than the backing allocation pointer or requested size. The setup calls `004e1080` at `004e1481` to insert the free block. That helper computes the difference between the next block address and the current header minus 16 bytes and stores it at header offset `+4` at `004e10b0`. The epilogue at `004e1492..004e14a7` loads that field into EAX. The compared return and size-publication instruction spans match in the original, 1.3.1, 1.6.0 and installed 1.6.1. This explains why the startup check can compare a payload length against a value below the backing request. Full pool layout and exceptional allocation outcomes remain separate.

### The original has separate record-reader and media-path literals

In the hosted original, the standalone filename at `0053dc40`
goes to the record reader's open wrapper at `004a6e3f`.
The second standalone filename at `0053fe30` is loaded into
EDX at `004b633b` and passed to the startup media path builder
at `004b634b`. The third ASCII match is inside the
[Rendition dialog](original-modern-language-table.md#modern-140-removes-the-remaining-installer-filename-literal).

The retained 1.0.0 and 1.1.0 EXEs have a NOP at the
original startup call site `004a3d67`. A linear
`objdump -d -Mintel` scan finds no direct call to the old
`004b6320` entry in either EXE, and the old media-path
literal at `0053fe30` is overwritten. This confirms removal
of the original direct startup edge by 1.0.0. Complete
replacement policy and execution without the installer
file remain outside the static check.

The shifted-sum check introduced in 1.4.0 stays byte-identical
across all seven retained releases through 1.6.1. Read 19 bytes
at the listed VA in each archived EXE. The sequence is
`c1ea148b0dd43a7a00c1e91401ca83fa10730a`. It shifts EDX,
loads and shifts ECX, adds the results and branches on an
unsigned comparison with 16.

| Release | Start of shifted-sum check |
|---|---|
| 1.4.0 | `004b5785` |
| 1.5.0 | `004b5729` |
| 1.5.1 | `004b574d` |
| 1.5.2–1.6.0 | `004b575d` |
| 1.6.1 | `004b5765` |

The hosted original and 1.0.0–1.3.1 instead compare the
sum of bytes with 16 MiB at `004b5f55`. Their nearby
right shift feeds logging. This comparison covers the local
admission instructions and leaves actual API values untested.

The original desktop-depth branch passes the result of
`GetWindowDC` directly to `GetDeviceCaps` with index 12.
The 1.4.0 common guard and final guard keep that sequence.
In final it is at `004b579a..004b57b3`. These local paths
have no intervening null-handle test and no matching
`ReleaseDC` call before the check returns or takes its
diagnostic branch. The hosted original, retained 1.4.0 and
final EXEs also lack a named `ReleaseDC` PE import. This
records the checked handle-use sequence. Indirect resolution,
OS handling and runtime resource impact remain unverified.

### The 1.5.3 startup-fix claim and the PE entry path

For MP153-014, the retained 1.5.2 and 1.5.3 executables have
the same PE entry RVA `0xf7fa0`, GUI subsystem (2), OS and
subsystem versions (4.0), DLL characteristics (0) and absent
TLS directory. At the entry point both contain `e9 fb d8 01 00`,
which transfers to `005158a0`. The following 81-byte window
at that target has the same SHA-256 in both builds:
`1339b4d5414f3df822dafec145982809393a9bc820c019360afebcd4bbc76841`.

Reproduce from the retained archive members with a PE parser and
read the five entry bytes and 81 bytes at RVA `0x1158a0`.
These checks narrow the search for the claimed startup fix.
The entry stub and initial runtime code are unchanged in the
captured range. Imported targets, called routines, and actual
startup on the affected systems remain separate questions.
MP153-014 remains vendor-claimed.

### First observed change on the 1.5.3 startup path

The four direct call targets from `005158a0` have matching
instruction bytes in the checked windows in 1.5.2 and 1.5.3:
`004ff41c..004ff490`, `004e0640..004e0680`,
`004ff338..004ff390` and `00524290..00524310` (exclusive
ends). The last window includes the call at `005242de` to
the application entry `004a39f0`.

At application VA `004a3a3e`, 1.5.3 inserts two direct calls.
`004f2790` returns the clock value from the timeGetTime import.
`00517784` stores EAX to the RNG state at `007a32b4`.
The two existing calls to `004f1c70` and `004a38c0` follow
at `004a3a48` and `004a3a4d`, ten bytes later than before.
Disassemble the four windows above and the application prefix
`004a39f0..004a3a65` in both retained executables to reproduce.

This dates the startup RNG seed call pair to 1.5.3 and links it
to the [final RNG analysis](original-modern-music-selection.md).
It does not attribute MP153-014 to the insertion. The observed
pair seeds a value without a local failure test.

### Existing-window rejection survives the 1.5.3 startup edit

The complete 34-byte helper at `004a38c0..004a38e2` is
byte-identical in 1.5.2 and 1.5.3. In both builds, slot
`00534734` resolves to USER32.FindWindowA, and the file-backed
pointer at `005612a0` names the class `NFS3CLASS` at
`0054045c`. The helper passes that class and a null window
title, and returns 1 when the API returns a nonzero handle.

Both application callers retain the same conditional exit.
After the helper, 1.5.2 tests EAX at `004a3a48` and 1.5.3
at `004a3a52`. A nonzero value reaches the same message
helper at `004b56f8`, then branches to `004a3f6c`.
This excludes a local change in the inspected existing-window
rejection branch as the explanation for MP153-014. The API was
not called and the live window state remains untested.

### Command-line gate and affinity resolver at the same boundary

The command-line parser's 965-byte window from PE RVA
`0xa5080` matches between 1.5.2 and 1.5.3 (SHA-256
`a78dae89c5d6bb9accdd9b078c5439636dcee881a31733fa96daaa250943f554`).
The application still branches to `004a3f6c` on a zero result.

In the checked settings window `004b5580..004b56e0`, the
only disassembly change is the call at `004b55a0`: the
affinity export resolver moves from `004f1ec8` to `004f1ebc`.
The two 22-byte resolver bodies are identical at their
respective addresses, including their relative calls to the
module lookup helper and their dispatch through `00534558`.
Thus the changed operand is evidence of a relocated resolver.
A startup failure caused by settings, API results or deeper
callees remains unverified. See the
[startup policy trace](original-modern-startup-policy.md).

The relocated module helper is identical as well. Compare the
27 bytes at `004f1eac` in 1.5.2 and `004f1ea0` in 1.5.3
through RET. In both builds, it calls KERNEL32.GetModuleHandleA
through `0053454c` and calls LoadLibraryA through `0053458c`
only on a null result. The export resolver then uses the same
GetProcAddress import at `00534558`. The matching code and
import names establish continuity for the local lookup sequence.
The returned handles and affinity call result depend on runtime.

### Error-policy setup retains its downstream code in 1.5.3

After command-line admission, the application retains the same
ordered calls to `004a2f90`, `004a393c` and `004b5734`.
Their sites move ten bytes later, from `004a3a87`,
`004a3a8c` and `004a3a95` in 1.5.2. The lookup of
`[NFS3] NoErrorReporting` also moves ten bytes, from
`004a3aac` to `004a3ab6`. Both versions use the same file-backed
section and key strings and branch to `004a3ad9` on a nonzero
result. The zero branch still rejoins at `004a3b3d`.

The downstream range `004a3ad9..004a3e48` matches byte for
byte in both files (SHA-256
`235260008f034d398f518231875f84d1bc7a4079dc6846b1377b3ea30329a477`).
The two import operands in the error-policy block also keep
their bindings to SetErrorMode and UnhandledExceptionFilter.
This identifies which application instructions survived the
insertion. It leaves called routine behavior, effective INI
values and the cause of MP153-014 open.

### Music initialization and cleanup relocation in 1.5.3

The application calls the same wrapper at `004a3d6c` in
both builds. Its 15-byte body at `004a3390` calls
`004b5b86` and then `004bc980`. In 1.5.3 the first callee
adds calls at `004b5cb1` and `004b5cb6` to seed the
menu track cursor and the race track/style state, respectively.
The [music comparison](original-modern-music-selection.md)
traces the two helpers and their RNG inputs.

The adjacent 45-byte cleanup routine moves from `004b5cf0`
to `004b5cfc`. Its caller at `004a33a8` follows the move.
The six relative CALLs in the moved body still resolve to their
original targets, and the indirect renderer call remains through
`009ef97c`. Every other byte in the two cleanup bodies matches.
To reproduce, disassemble the startup wrapper, the initializer
around `004b5cb1`, and the paired cleanup ranges. These changes
explain a startup and shutdown code delta without identifying
the affected systems or verifying the reported startup fix.

The moved routine still calls the 28-byte audio shutdown gate at
`0040feb0..0040fecc`. Its bytes match in both releases (SHA-256
`8866f9a2fa55c5269d9ddbe641a17290df08845f5cdd1b7bfc1904e4754fa74d`).
The gate calls `004e26b4` if either `0055290c` or `00552910` is nonzero.
When both are zero it returns without that call. This establishes the
retained local admission rule.

The backend entry and out-of-line branch at `004e26b4..004e2754`
also match across the pair (160 bytes, SHA-256
`b98e06e6323e47ebf2fd97e8bb896c9be83de7e94a4f079409554066e598e17d`).
A zero byte at `00a09af4` returns EAX = −10 without a call. Otherwise
the routine invokes the nonnull callback slots in order:
`00a09b34`, `00a09b38`, `00a09b2c`, `00a09b30`, `00a09b28`.
It then calls `004e9010`, invokes `00a09b24` if nonnull with EAX = −1,
and calls `004e253c`. It clears the admission byte before calling
`004eb360` with EAX loaded from `00a09b04`. The callback targets selected
at runtime and the resulting device state remain unverified.

### Packaged defaults at the 1.5.3 boundary

The 1.5.2 and 1.5.3 archives contain identical `nfs3.ini`
bytes (SHA-256
`a700df1b45d789159978cb514f6580c5720ec1a9401f02a853e473f3493ca2f1`).
A comparison of the 84 CRC-bearing archive members by exact
path, size and CRC reports the same paths and 19 changed members:
the game EXE, five renderer DLLs, `eacsnd.dll`, four menus, six
language files and two readmes. The changed renderer members
are the dgVoodoo, Glide3x and nGlide copies of `voodoo2a.dll`,
plus `dx5a.dll` and `softtria.dll`.

Reproduce with `7z l -slt` on the retained archives and
`7z x -so <archive> nfs3.ini` for the byte comparison.
This excludes a change to the bundled INI bytes at this
boundary. The archive inventory identifies DLL changes worth
checking against the startup claim, without establishing which
DLL loaded or which change addresses MP153-014.

### Changed DLLs retain executable bytes but revise import directory metadata

All six DLLs flagged by the archive inventory retain their code, import
section, initialized data, exports and base relocation section bytes
across 1.5.2 → 1.5.3. This includes `eacsnd.dll`, whose `AUTO` and
`DGROUP` sections become `.code` and `.data` and which gains a resource
section. The DX5 and SoftTri resources also differ. The `.bss` sections
have zero raw pointers in both releases and supply no file-backed bytes
for this comparison.

All six change the import directory size and add an explicit Import
Address Table directory. The import directory RVA stays fixed.

| DLL | Import size before → after (hex) | New IAT RVA |
|---|---|---|
| All three `voodoo2a.dll` copies | `6e4 → 3c` | `e174` |
| `dx5a.dll` | `761 → 50` | `f168` |
| `softtria.dll` | `76f → 50` | `3d168` |
| `eacsnd.dll` | `574 → 50` | `911c` |

Reproduce by extracting the six exact members listed above, comparing
their corresponding raw sections, and reading optional-header data
directories 1 and 12. This establishes a concrete loader-facing change
even though the DLL instructions match. Whether it explains MP153-014
requires evidence from the affected loader or system.

The game executable receives the same kind of PE directory update.
In 1.5.3 the import directory at RVA `0x134000` shrinks from
`0x14bd` to `0xdc` bytes. The new size covers ten 20-byte import
descriptors and the null terminator. The new IAT directory covers
`0x134458..0x1347c0` (end exclusive), from the first import thunk
through the last thunk-list terminator. The executable also adds
the `timeGetTime` import already traced above, so its import
content changes as well as its directory metadata.

In the checked 1.5.3 DX5, SoftTri and sound DLLs, the new directory
sizes likewise match the descriptor count plus terminator, and each
IAT range ends at the last thunk-list terminator. In all three
`voodoo2a.dll` copies, the IAT directory starts at the first thunk.
Its exclusive end is RVA `0xe270`, four bytes past the final
thunk-list terminator. The extra DWORD at `0xe26c` is zero in
each copy. Their 60-byte import directory covers both 20-byte
descriptors and the null descriptor. Reproduce using
PE directory entries 1 and 12 and each descriptor's FirstThunk
plus four bytes per import and terminator. These details establish
a common packaging change. Startup causality remains unverified.

Exact extraction confirms that the other five bundled DLLs match
byte for byte: the dgVoodoo and nGlide `glide3x.dll` wrappers,
`dx6a.dll`, `dx7a.dll` and `dx8a.dll`. This bounds the shared
header edit to the six changed DLLs and the executable within
this archive pair. It also leaves the source of the reported
startup fix unresolved.

### The 1.5.3 sound DLL also changes PE version and allocation fields

Comparing scalar COFF and PE optional-header fields in the seven changed executable members shared by the 1.5.2 and 1.5.3 archives identifies `eacsnd.dll` as the only one with changes beyond timestamp and checksum. Its OS version fields change from 1.11 to 4.0, subsystem version from 3.10 to 4.0, stack reserve from 64 KiB to 1 MiB, heap reserve from 8 KiB to 1 MiB, heap commit from 4 KiB to 64 KiB, and image size from 60 KiB to 64 KiB. Its COFF section count also increases for the resource described below. Entry-point RVA stays zero.

This comparison excludes data directories and section headers from the scalar field test. The shared import-directory edit is documented separately above. The other six members retain their scalar OS, subsystem and allocation fields. These differences narrow the sound DLL's packaging changes without identifying which system failed to start or which change resolved it. MP153-014 remains vendor-claimed.

This is the only complete-file transition for root `eacsnd.dll` across the hosted original and twelve retained Modern archives. The original and 1.0.0–1.5.2 members share SHA-256 `30288653eb2e0b59a3173530433a4adb8ea0dc66cdbc46aadf742dc53ab62b46`. Versions 1.5.3–1.6.1 share SHA-256 `63f3d1bff4e6526753524423be47146e82416d1b170cd7b2e0133699587b01b3`. Extracting the exact root member from each archive and comparing its bytes reproduces both groups. This dates the metadata changes to 1.5.3 and confirms their retention through the final release.

### Import directory history through 1.6.1

Across the hosted original and all twelve retained Modern executables,
1.5.3 is the first build with a populated IAT data-directory entry.

| Executable | Import directory size | IAT directory RVA and size |
|---|---:|---|
| Hosted original | `0x14f7` | Zero |
| Modern 1.0.0–1.3.1 | `0x14e2` | Zero |
| Modern 1.4.0 | `0x14db` | Zero |
| Modern 1.5.0–1.5.2 | `0x14bd` | Zero |
| Modern 1.5.3–1.6.1 | `0xdc` | `0x134458`, `0x368` |

All six updated DLL members also retain their 1.5.3 import directory
sizes and IAT RVAs and sizes in 1.6.0 and 1.6.1. To reproduce, extract
each exact archive member and compare optional-header data directories
1 and 12. A zero IAT directory in the older headers leaves the
descriptor-referenced thunk lists in place. This comparison establishes
when the explicit directory appears and how long it persists. Actual
loader behavior on the systems mentioned in MP153-014 remains unknown.

The 1.5.3 executable adds one static import, WINMM.timeGetTime,
and removes none. Comparing each imported DLL and symbol (or
ordinal) gives four existing imports whose thunk VA changes:

| Import | 1.5.2 | 1.5.3 |
|---|---|---|
| WINMM.PlaySoundA | `00534664` | `00534668` |
| KERNEL32.GetPrivateProfileIntA | `0053466c` | `00534670` |
| KERNEL32.GetPrivateProfileStringA | `00534670` | `00534674` |
| KERNEL32.GetPrivateProfileSectionA | `00534674` | `00534678` |

The new clock import takes `00534664`. To reproduce, compare
the PE import descriptors and their named or ordinal entries,
including each entry's IAT address. The integer profile reader
[tracks the relocated slot](ini-environment-contract.md#integer-reader-history).
The import comparison identifies the slot changes. A complete
audit of the instructions that reference those slots remains open.

A linear disassembly of the executable sections finds nine absolute
indirect CALL/JMP instructions in 1.5.2 targeting those four imports.
All nine still resolve to the same symbols in 1.5.3. Seven profile
reader sites stay at their original addresses and use the new slots.
The PlaySoundA call moves from `004f1fcc` to `004f1fc0`, and its
jump thunk stays at `00533e80`. Both use the new `00534668` slot.

| Import | Decoded 1.5.3 sites |
|---|---|
| GetPrivateProfileIntA | `004b5909`, `004b592c`, `004fb70a` |
| GetPrivateProfileStringA | `004b58c1`, `004b599f`, `004fb72b` |
| GetPrivateProfileSectionA | `004b594f` |
| PlaySoundA | `004f1fc0`, `00533e80` |

Reproduce with `objdump -d -Mintel` on each archived EXE, filtering
absolute indirect CALL/JMP operands for the old and new slot addresses
and resolving each operand against that build's import table. Slot
`00534664` resolves to sixteen decoded clock calls in 1.5.3. The
scan covers decoded instruction operands. Loaded function pointers
and computed references remain outside its scope.

The base-relocation directory independently corroborates those
decoded references. For each PE `HIGHLOW` relocation, read the
file-backed DWORD at its RVA and compare it with the affected slot
addresses. In 1.5.2 there are nine matching operands. In 1.5.3
there are 25: the nine updated operands and sixteen operands for
the new clock slot. All matches correspond to the decoded CALL/JMP
sites above. No additional relocated data pointer to those slots
appears in either build. This check covers absolute operands
registered for rebasing. It leaves references calculated at
runtime outside the search.

The new `eacsnd.dll` resource is a version record (type 16,
ID 1). It identifies the DLL as `EacSnd (API v100003)`, gives
file version `2016.05.02.0259` and product version `1.5.3`.
The final 1.6.1 package still ships a sound DLL marked 1.5.3.
The hosted original, 1.5.2, 1.5.3 and final sound DLLs all
have PE entry-point RVA zero. Thus the resource addition does
not add a DLL entry-point routine. Reproduce by inspecting the
resource tree, version strings and optional header of the exact
`eacsnd.dll` members. Loading and exported API calls were not
exercised.

The hosted original sound DLL is carried byte-for-byte through
Modern 1.5.2, and the 1.5.3 member is then carried unchanged
through 1.6.1. Both identities share the same 29,696-byte
raw code section (SHA-256
`4409d32d183500b49691037224802e7f86a33219b9aa740bafa2bc6cd153066c`).
All 16 export records match by name, ordinal, RVA and forwarder
status between the hosted original and final. Reproduce by
extracting `eacsnd.dll` from each archive, hashing the whole
member and its first raw section, and comparing the PE exports.
This bounds the sound DLL change to evidence outside its code
and export records. Actual backend behavior remains untested.

At the 1.5.2 → 1.5.3 boundary, the other existing file-backed sections also match byte for byte: `.idata` at RVA `0x9000`, initialized data at `0xa000`, `.edata` at `0xd000` and `.reloc` at `0xe000`. The six existing section headers match field by field except for the code and initialized-data names (`AUTO` → `.code`, `DGROUP` → `.data`). The `.bss` section has raw pointer zero in both versions and contributes no file-backed payload. The new 1,536-byte `.rsrc` at RVA `0xf000` accounts for the entire file-size increase from 42,496 to 44,032 bytes. Compare only sections with a nonzero raw pointer when reproducing the payload check. This rules out changed code, initialized data or import/relocation payloads in this DLL while leaving the effects of its changed headers unresolved.

A raw comparison of the whole shared 42,496-byte prefix finds exactly 47 unequal byte positions, all in the PE/COFF headers between file offsets `0x86` and `0x290` (exclusive end). The DOS header and stub match. Beyond the scalar and section-header changes above, the differing data directories are Import (same RVA `0x9000`, size `0x574 → 0x50`), Resource (added RVA `0xf000`, size `0x600`) and IAT (added RVA `0x911c`, size `0xcc`). The appended 1,536 bytes are exactly the new resource section. This accounts for all byte differences in the two archived files, while the startup effect of those metadata changes remains unresolved.

The game-side sound loader also retains its code at this boundary.
The 870-byte window from `004e1dec` has SHA-256
`45ed0852a4b5b767078e5e660c39870a2b6a3844880f4f823879582b6aedc67e`
in both 1.5.2 and 1.5.3. At `004e1df1` it calls LoadLibraryA
with the bare filename `eacsnd.dll`. It then resolves
`_iSNDdllversion@0`, calls it and compares EAX with
`0x100003` at `004e1e1e` before resolving
`_iSNDdirectsetfunctions@32`. Both EXEs resolve the same three
file-backed strings at `00549c60`, `00549cd8` and `00549d68`.

Reproduce by comparing PE RVA `0xe1dec` for `0x366` bytes,
disassembling the load and export checks and resolving their
import slots. The API version gate uses an exported function
return. The new PE version resource is outside that check.
DLL search results and actual loader acceptance remain untested.

The hosted original, 1.5.3 and final sound DLLs export
`_iSNDdllversion@0` as ordinal 1 at DLL RVA `0x13c4`.
The identical 17-byte routine returns `0x100003` in EAX and
writes `0xffffffff` to DLL VA `0040a8fc` at the preferred base.
The game therefore receives its expected version from either
checked DLL if loading and symbol lookup succeed. The call
also initializes a DLL state cell, which matters for any
future reconstruction of the interface. Reproduce by resolving
the named export in each DLL and disassembling its 17 bytes.
The [sound DLL analysis](original-modern-sound-reference-pair.md#the-api-version-call-invalidates-the-capability-cache)
identifies that cell as the cached capability result. Live loading
and device results remain untested.

The changed DX5 and SoftTri resource sections each contain a
single version resource (type 16, ID 1) in both releases. Both
product versions move from 1.5.1 to 1.5.3. The file version
changes from `2016.03.25.0233` (DX5) or `2016.03.25.0234`
(SoftTri) to `2016.05.02.0259` in both. The file descriptions
continue to identify Thrash API v104, and SoftTri reformats its
source build date from `26/08/1998` to `1998/08/26`.
Reproduce by extracting the two DLLs from both archives and
reading their PE resource trees and version string tables.
These are resource metadata changes alongside the import-header
updates. The resource comparison supplies no startup outcome.

A whole-file comparison accounts for all unequal byte positions in the five changed renderer DLLs. The paired files have equal lengths and the first raw section begins at offset `0x400` in each. DX5 has 12 changed header bytes and 23 changed resource bytes. SoftTri has 13 changed header bytes and 33 changed resource bytes. The three `voodoo2a.dll` pairs (dgVoodoo, Glide3x and nGlide) each have seven changed bytes, all before `0x400`. Extract the matching archive paths, compare by file offset, and map offsets at or above `0x400` through the raw section ranges to reproduce. Together with the unchanged DLLs and the sound comparison above, this accounts for every bundled DLL byte change at this release boundary. It leaves the executable changes and runtime startup behavior as separate evidence.

### File layout changes alongside the import update

At the 1.5.2 → 1.5.3 boundary, the executable keeps all six
section RVAs, virtual sizes and flags. The raw relocation
section shrinks from `0x17800` to `0x17200` bytes. The resource
section moves on disk from file offset `0x183800` to `0x183200`
and shrinks from `0x1b400` to `0x1b200`. Both keep their original
virtual addresses. In the inspected DX5, nGlide and SoftTri
DLLs, corresponding section addresses, sizes and flags match.
The existing sound DLL sections also retain those geometry
fields, while the version resource adds a section.

Reproduce by comparing the raw pointer, raw size, RVA, virtual
size and characteristics for each section in the paired PE
headers. The executable's file layout changed without moving
its mapped section addresses. This comparison leaves open
the loader's behavior on the affected systems.

The first `0x400` file bytes differ at 18 positions. Three encode the COFF timestamp, two the PE checksum, ten the import/resource/relocation/IAT directory fields, and three the relocation and resource section headers. Recomputing the PE checksum yields the stored value in both releases (`0x1a07c5` and `0x1acaae`). The file-backed sections follow the headers contiguously and end exactly at EOF in each release. Exclude `.bss` from that check because its raw pointer is zero. This accounts for the header differences and the file coverage alongside the section inventory below.

Comparing the raw payload of each matching file-backed section at equal offsets within that section gives the following inventory.

| Section | 1.5.2 bytes | 1.5.3 bytes | Unequal paired bytes |
|---|---:|---:|---:|
| `.code` | 1,257,472 | 1,257,472 | 4,561 |
| `.idata` | 5,632 | 5,632 | 1,025 |
| `.data` | 226,816 | 226,816 | 407 |
| `.reloc` | 96,256 | 94,720 | 90,607 |
| `.rsrc` | 111,616 | 111,104 | 48,842 |

The two shorter sections also lose 1,536 and 512 raw bytes respectively. Equal-offset counts include downstream shifts when a table or resource record changes length. The semantic relocation and resource comparisons below identify the actual changed records. The 4,561 unequal code-section bytes establish that the EXE changed beyond its loader metadata.

The `.idata` comparison counts 1,025 unequal bytes at fixed VAs. Two lie in the import descriptors, 65 in the lookup thunk span `005340f0..00534458`, 65 in the IAT span `00534458..005347c0`, and 893 from `005347c0` to the end of the raw section. Parsing the import descriptors gives 206 entries in 1.5.2 and 207 in 1.5.3. Of the 181 retained named entries, 126 keep the same hint/name RVA and 55 move forward 14 bytes, the size of the inserted `timeGetTime` hint/name record including its terminator. This explains how one new binding and four moved IAT slots can produce a much larger raw diff across the thunk and string storage.

A byte-aligned check accounts for the entire tail `005347c0..00535600`. The bytes before `005350e8` match. At that address, 1.5.3 inserts the 14-byte record consisting of little-endian hint `0x0095` and NUL-terminated `timeGetTime`. The rest matches after shifting by 14 bytes and dropping 14 trailing zero bytes from the old span. Of the ten nonnull descriptors, only the second KERNEL32 descriptor changes: both its original thunk and first thunk RVAs advance four bytes to accommodate the additional WINMM entry. The old and new executable imports therefore support the same nine other descriptor positions and all prior symbols, with the new clock binding as the sole addition.

### Where the 1.5.3 data bytes changed

All 407 unequal `.data` bytes fall in these end-exclusive ranges. Reproduce by mapping both raw sections to VAs and comparing bytes at equal addresses.

| Range | Unequal bytes | Observed change |
|---|---:|---|
| `00536898..005368bc` | 18 | Clears the old `rock.mus` and `tech.mus` names and the old copy-progress multiplier at `005368b4`. Only its upper two bytes differ. |
| `005376f0..00537704` | 20 | Clears the old 20-byte menu-music choice table. |
| `0053ae7c..0053ae84` | 8 | Clears the two [slider rounding bias constants](original-modern-slider-percentage.md). |
| `0053d294..0053d3d9` | 285 | Expands the [embedded localization fallback table](original-modern-language-table.md#historical-fallback-regression-v150-through-v153). |
| `0053d6b9..0053d6fd` | 20 | Updates the embedded version banner and changes its dates to year/month/day format. |
| `005525d0..005525ec` | 6 | Clears the nonzero entries in the [circuit volume adjustment table](original-modern-music-start.md). |
| `0055630e..0055634e` | 47 | Rewrites sound and music label lists. |
| `00556bd0..00556bf9` | 3 | Changes the low bytes of three descriptor pointers to those lists. |

The multiplier at `005368b4` is binary64 10.0 in 1.5.2 and zero in 1.5.3. The supplied original EXE (SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`) multiplies the running copy count by this constant at `004102c8`, then divides by the total loaded from EDI and adds a separate constant before passing a binary32 value to `00495230`. The [copy-loop history](original-modern-music-selection.md) shows that Modern bypassed this loop before 1.5.3. The constant's former role explains the cleared data beside the old filenames. No direct operand for the multiplier appears in the 1.5.2 code scan, and indirect accesses remain outside the check.

### Where the 1.5.3 code bytes changed

The 4,561 differences form 246 contiguous unequal runs across 45 aligned 4 KiB virtual-address ranges. Count unequal bytes after mapping each code-section offset to VA, then group by `VA & ~0xfff` to reproduce this inventory. The five densest ranges contain 2,395 differences.

| Range start | Unequal bytes | Existing evidence in or near the range |
|---|---:|---|
| `00410000` | 964 | [Playlist and music loading changes](original-modern-music-selection.md) |
| `00437000` | 427 | [Relocated Credits rendering arm](original-modern-frontend-page.md#153-relocates-the-type-5-rendering-arm) |
| `004f1000` | 343 | Wrapper block shifts after removal of the old timer entry |
| `004a3000` | 334 | Startup, race session, teardown and frontend x87 transitions (breakdown below) |
| `00472000` | 327 | Configuration and defaults changes, plus two timer call redirects |

The links identify verified changes within or touching those ranges. They do not account for every byte in each range. In particular, the large runs around `0040ff07..00410221` cross the old Credits arm and the music area, so counting contiguous runs cannot count distinct features or attribute a startup fix.

The densest page, `00410000..00411000`, contains 964 unequal bytes. Counting at equal VAs gives the following partition. The windows include intervening bytes that match.

| Range (end exclusive) | Unequal bytes | What changed |
|---|---:|---|
| `00410000..00410030` | 48 | Tail of the old music-selector region is replaced with padding. |
| `00410030..00410329` | 484 | The [old music loader](original-modern-music-selection.md) becomes a 761-byte NOP span. Only the bytes that were different from NOP count here. |
| `00410329..00410460` | 184 | The race music update handler at `004103a0` is rewritten. The preceding stream allocation area is byte-identical. |
| `00410460..004104f0` | 2 | The two menu music wrappers change their exceptional setting ordinal from 6 to 8. |
| `004104f0..004107c0` | 108 | The [first music-start path](original-modern-music-start.md) changes track selection and stream setup. |
| `004107c0..00411000` | 138 | All changes lie before `004109d0`, in and around the [second music-start path](original-modern-music-start.md), including the suffix decision and stream-start level. |

The 427 differences in `00437000..00438000` include 149 unequal bytes in the 150-byte destination of the relocated Credits arm (`00437820..004378b6`). Another 33 bytes change at `004378b6..004378d9`, which contains the new [Race Now or Exit Program predicate](original-modern-music-start.md). The preceding `0043774e..00437820` contains 205 differences, including the changed [menu volume conversion](original-modern-frontend-sound.md) and the resulting four-byte shift of subsequent instructions. Five differences precede those spans, and 35 follow them. The latter fall in seven five-byte call replacements, part of the [historical x87 conversion changes](og-modern-x87-precision.md). These counts are at the same VAs in both EXEs. They separate the relocated arm from its neighbors without treating every shifted byte as a new operation.

All 343 differences in `004f1000..004f2000` lie in `004f1ea0..004f1ffc`. The 1.5.2 timer entry at `004f1ea0` ends at `004f1eab`, followed by one byte before the next entry. In 1.5.3 the following wrapper block moves back 12 bytes. Aligning `004f1eac..004f1ffc` in 1.5.2 with `004f1ea0..004f1ff0` in 1.5.3 gives 335 matching bytes out of 336. The sole aligned difference changes the indirect call operand at new VA `004f1fc0` from slot `00534664` to `00534668`. The [Credits resource loader](original-modern-frontend-page.md#153-relocates-the-type-5-rendering-arm) is one unchanged wrapper inside this shifted block. Both slots resolve to WINMM.PlaySoundA in their respective executables, as shown in the import comparison above.

All 327 differences in `00472000..00473000` fall within the following spans.

| Span (end exclusive) | Unequal bytes | Observed role |
|---|---:|---|
| `00472230..004722c7` | 137 | [Audio normalizer and grouped defaults](original-modern-config-loading.md#accepted-config-audio-mode-normalization-in-153) |
| `00472561..0047262b` | 75 | [Early audio defaults removed](original-modern-config-loading.md#early-audio-defaults-are-removed-from-the-broader-initializer-in-153) |
| `00472a04..00472b48` | 110 | Configuration loading and [accepted-version audio normalization](original-modern-config-loading.md#accepted-config-audio-mode-normalization-in-153) |
| `0047242a..0047242d` and `00472fe3..00472fe5` | 5 | Relative call operands change from target `004f1ea0` to `004f2790` |

The last two instructions start at `00472429` and `00472fe2` and call the [release-specific timer](original-modern-clock-source.md). The first three rows localize the changes to configuration routines. Individual setting semantics are established only where the configuration audit traces them. This accounts for the range by code ownership without attributing it to the reported startup repair.

The 334 differences in `004a3000..004a4000` split across five non-overlapping ranges. Extract the root `nfs3.exe` from both archived releases, map the ranges through the PE section table, and count unequal bytes at paired offsets. Use `objdump -D -Mintel` with the range bounds to inspect the changed instructions.

| Range (end exclusive) | Unequal bytes | Observed change |
|---|---:|---|
| `004a3000..004a3400` | 1 | Call at `004a33a8` follows the [relocated cleanup routine](#music-initialization-and-cleanup-relocation-in-153) from `004b5cf0` to `004b5cfc`. |
| `004a3400..004a3690` | 49 | The [race music call](original-modern-music-selection.md) at `004a34a4` switches from `00477fd0` to `0040fefc`. Two timer calls retarget to `004f2790`. The tail drops the call to `00478000` and calls `00478c80` in place of `004782d0`. |
| `004a3690..004a38bc` | 27 | The [race-session setup branch](original-modern-music-selection.md) bypasses the test and boolean conversion at `004a36c6`. |
| `004a38bc..004a3e34` | 123 | The [startup RNG seed](#first-observed-change-on-the-153-startup-path) adds two calls at `004a3a3e`, shifting subsequent instructions within the range. |
| `004a3e34..004a4000` | 134 | Two frontend routes replace inline x87 state changes with calls to `004955c8` and `004955d4`. See the [historical x87 comparison](og-modern-x87-precision.md). |

The next three pages contain another 790 unequal bytes. The ranges below partition the changes on those pages at equal VAs.

| Range (end exclusive) | Unequal bytes | Evidence and interpretation |
|---|---:|---|
| `0040fed0..0040fefc` | 40 | Former Credits arm prefix. The new race selector starts at the end of this window. |
| `0040fefc..0040ff80` | 131 | The new [race track and style selector](original-modern-music-selection.md) overlaps the former Credits arm and old selector region. |
| `0040ff80..00410000` | 127 | Neighboring music initialization and old selector region. This finishes the `0040f000` page count of 298. |
| `004a4390..004a4450` | 154 | Logo resource loader region. The entry at `004a4390` remains in use through 1.5.3. |
| `004a4450..004a5000` | 129 | Logo draw region. One byte changes at `004a4521`, followed by 128 differences around the [centring conversion](original-modern-frontend-page.md#position-dependent-logo-fade-replaces-hard-admission-cutoffs) and shifted instructions through `004a45c5`. |
| `00438136..004381be` | 131 | [Audio exit callback](original-modern-music-start.md#follow-up-raceexit-suppress-an-extra-audio-exit-restart) adds the Race/Exit predicate and rearranges the surrounding path. |
| `004382ec..00438340` | 78 | [Music setting-change callback](original-modern-music-start.md#setting-change-requests-publish-the-pending-flag-earlier-and-on-both-branches) moves publication of the pending flag before the request and adds it to the second setting branch. |

The page counts locate the edited mechanisms. The detailed reports give the narrower instruction and behavior boundaries.

The next page, `0046a000..0046b000`, has 166 unequal bytes, all within `0046a52b..0046a5d3`. They belong to the [slider percentage rendering tail](original-modern-slider-percentage.md). The two early exits shorten from near to short branches as the tail shrinks. The scale operations remain, while the sign-dependent bias and explicit truncation call disappear. The direct FISTP at `0046a55b` uses the active rounding mode. The formatting and draw calls keep their targets but move earlier with the shortened tail. The return moves 36 bytes earlier, from `0046a5d2` to `0046a5ae`, leaving NOP padding. The rendered percentage still depends on the input and x87 control word at the call site.

The display-mode page `004be000..004bf000` has 143 unequal bytes, all within `004beede..004befcf`. Of those, 95 fall inside the 1.5.2 [mode-application body](original-modern-nglide-window-history.md#exe-mode-publication-changes-to-selected-dimension-centring), including 13 in the final 16 bytes that 1.5.3 reuses for the next helper. The other 48 fall at the former helper address. The helper shifts from `004bef9f..004befcf` to `004bef8f..004befbf`. Comparing those aligned spans leaves one unequal byte, in the relative call displacement. Both calls resolve to the same state-cache dispatcher `00431900`. All five indirect call operands also match after alignment. The helper retains its local operation order. Provider behavior and the cause of the reported nGlide regression remain unverified.

The frontend page `00442000..00443000` has 140 unequal bytes. The Previous-page callback, sentinel scan and reset account for 96 within `004423e0..00442448`. The relocated scan returns its last-page index in EAX in 1.5.3, replacing the old EDX result. Previous and Reset both consume the new result. Reset also stores state zero and speed 63. The initializer accounts for 34 differences within `00442865..00442888`, including a model-presence call at `00442865`. See the [frontend page comparison](original-modern-frontend-page.md) for the surrounding state and selection rules. The final ten differences replace the two [deadzone rounding calls](original-modern-deadzone-sliders.md) at `00442e03` and `00442e0d` with jumps over padding.

All 139 unequal bytes in `00418000..00419000` belong to the two [race-volume routines](original-modern-music-start.md). The level update has 58 differences in `00418636..00418670`. The toggle has 81 in `004187ec..0041883f`. Both remove the circuit-dependent subtraction and clamp on their configured-level paths and pass `006fbbf0` directly to `004e8b60`. The toggle still sends zero when switching off and publishes its enabled byte through a shared store. This accounts for the entire page by comparing the archived 1.5.2 and 1.5.3 EXEs at equal VAs. It establishes the changed backend input, with audible effects still untested.

The `00495000..00496000` page has 112 unequal bytes. The [x87 transition refactor](og-modern-x87-precision.md) accounts for 54 in `00495159..00495190` and 55 in `004955cb..0049561f`. The first range replaces inline setup with a call at `00495159` to `004955d4`. The second includes changes inside the shared helpers and the new call to `004955c8` at `00495614`. The remaining three bytes at `00495e02..00495e05` redirect the [movie parameter initialization](original-modern-movie-volume.md) to wrapper `004962c2`. It calls the old initializer, then writes the low seven bits of configured value `006fbbe8` to parameter byte +8. The wrapper sits outside this page. The byte comparison separates the precision refactor from the movie volume request, whose audible effect remains untested.

The startup page `004b5000..004b6000` has 105 unequal bytes. Of those, 97 fall in `004b5cb1..004b5d29`, covering the [two new music seed calls and cleanup relocation](#music-initialization-and-cleanup-relocation-in-153). The other eight are one-byte operand changes. Five track the relocated profile API imports at call sites `004b58c1`, `004b5909`, `004b592c`, `004b594f` and `004b599f`. Three track the 12-byte shift of the wrapper block described above: calls at `004b55a0` and `004b57c8` move from `004f1ec8` to `004f1ebc`, and the call at `004b59b4` moves from `004f1ee0` to `004f1ed4`. These eight operands continue to reach the same APIs or corresponding wrapper bodies.

The race-rendering page `004bc000..004bd000` has 96 unequal bytes. Fourteen at `004bc691..004bc69f` cover the entry's replacement of inline x87 restoration with a call to `004955c8`. The other 82 at `004bc7de..004bc830` cover the return transition to `004955d4`, an earlier epilogue and removal of the adjacent five-byte frame-and-return stub at `004bc820`. Both transitions still test `007a3a70` and skip the x87 operation when it is nonzero. The [x87 comparison](og-modern-x87-precision.md) records the helper instructions and the subsequent 1.6.0 change. The counts here localize the 1.5.3 refactor within the race renderer.

Two more pages account for 171 differences. The `004cd000` page changes 90 bytes around `004cdc55`, where the old indirect clock call becomes a call to the [shared timer reader](original-modern-clock-source.md), shifting the following instructions one byte earlier. The `00517000` page changes 81 bytes where 1.5.3 installs the [music RNG helpers](original-modern-music-selection.md), including the seed store, state advance and bounded result.

The table covers the other 304 unequal bytes across 28 pages. The table identifies each changed site or group. The localization threshold is tied to the embedded fallback table below.

| Page start | Unequal bytes | Attribution in this inventory |
|---|---:|---|
| `00478000` | 64 | No-op and wrapper removal. Sixteen bytes at `00478000`, 32 at `004782c0` and 16 at `00478c70` become NOPs. Cleanup entry `00478c80` remains. |
| `00477000` | 48 | The 48 bytes at `00477fd0..00478000` become NOPs, retiring the [race-music loading wrapper](original-modern-music-selection.md). |
| `004df000` | 39 | The [rounding helper](original-modern-slider-percentage.md) at `004dfd56` switches to loading literal control word `0x0c3f`, still runs FRNDINT and restores the saved word. The shorter body ends at `004dfd6d`. |
| `0044b000` | 26 | The [race tune assignment](original-modern-music-selection.md) at `0044bea4..0044bec1` is removed, leaving 26 differences. |
| `00496000` | 20 | The new 20-byte [movie parameter wrapper](original-modern-movie-volume.md) occupies `004962c2..004962d6`. |
| `004c4000` | 17 | Three calls follow shifted wrappers. The race loop skips the guard and call to the retired stub at `004bc820`. |
| `004f2000` | 14 | Shared timer reader switches to timeGetTime and loses its redundant segment prefix. |
| `00494000` | 12 | Frontend entry retargets its skip branch and calls the shared x87 restore helper. |
| `0048e000` | 8 | Four timer calls switch to timeGetTime. |
| `004ed000` | 8 | Four timer calls switch to timeGetTime. |
| `0048f000` | 6 | Three timer calls switch to timeGetTime. |
| `00448000` | 4 | Four calls follow the four-byte shift of frontend helpers. |
| `00473000` | 4 | Two calls switch from the old timer wrapper to `004f2790`. |
| `0049f000` | 4 | Two timer calls switch to timeGetTime. |
| `004e3000` | 4 | Three calls follow the shifted wrapper block. |
| `004f6000` | 4 | Two timer calls switch to timeGetTime. |
| `00441000` | 3 | Sixth Credits dispatch pointer changes from `0040fed0` to `00437820`. |
| `0044d000` | 3 | Two calls follow the shifted frontend helpers. |
| `004cc000` | 3 | Two calls follow the shifted wrapper block. |
| `00490000` | 2 | Call at `0049013c` switches to `004f2790`. |
| `004bb000` | 2 | Two arena calls follow the shifted wrapper block. |
| `004db000` | 2 | Call at `004dbc8c` bypasses two retired wrappers and reaches `00478bb0` directly. |
| `004fb000` | 2 | Two profile calls follow their relocated IAT slots. |
| `00445000` | 1 | Call at `00445ea4` follows the shifted wrapper block. |
| `0044a000` | 1 | Call at `0044a3a0` follows the shifted wrapper block. |
| `00460000` | 1 | Call at `004601c4` follows the relocated logo animation entry. |
| `004d1000` | 1 | The [language lookup](original-modern-language-table.md#historical-fallback-regression-v150-through-v153) raises its ordinary ID limit from 1940 to 1946. Six IDs move from dynamic lookup to the ordinary table route, and the expanded fallback covers all 19 admitted fallback IDs. |
| `00533000` | 1 | PlaySoundA thunk follows its relocated IAT slot. |

### Race teardown drops a no-op and calls the same cleanup directly

In 1.5.2, the call at `004a366a` reaches the five-byte frame-and-return stub at `00478000`. The call at `004a3674` reaches the ten-byte wrapper at `004782d0`, whose only nested call is to `00478c80`. In 1.5.3 both old entries are NOP-filled, and `004a366b` calls `00478c80` directly after `004c4830`.

The complete cleanup body `00478c80..00478cae` has SHA-256 `2c8b8f5ac7192f51b2a531a1cc8112dd48650c1b836dfa5a06b9d72b8a9cf0f9` in both archived releases. It tests pointer slot `0055d278`, calls the [pool release helper](original-modern-heap-initialization.md#race-lifecycle-callers-change-in-two-steps) if nonzero, then clears the slot. The pool helper preserves ECX in both releases, so the zero set before the call reaches the store at `00478c98` regardless of the helper’s return value. Both paths request renderer state `0x15` with value zero through `00431900`. The matching selector arm at `00431a4c..00431a6a` compares the value with cache `00554e5c`. A cache hit skips the driver call. A miss stores zero before calling [the renderer’s setstate slot](original-modern-renderer-loading.md) at `009ef96c`. The cache update precedes the driver result, so it establishes the cached request even if the driver rejects it. This preserves the cleanup entry and its order relative to `004c4830`. Register and stack effects of the removed wrapper and any connection to the reported startup issue remain unverified.

Comparing resource payloads by type, name or ID, and language
accounts for the contents of the smaller resource section.
The 13 resource keys match in 1.5.2 and 1.5.3. Eleven payloads
match byte for byte. Version resource `(16, 1, 0)` changes
while retaining its 984-byte length. The embedded `ABOUT.QFS`
resource `(10, ABOUT.QFS, 0)` shrinks from 46,315 to 45,945
bytes. No resource key is added or removed. To reproduce, walk
the PE resource tree and hash each payload using its data RVA
and size. The comparison identifies the changed payloads.
The [decoded About comparison](original-modern-frontend-page.md#decoded-about-resource-across-retained-builds)
confirms changed image data. Startup causality remains open.

Before the `ABOUT.QFS` payload at RVA `0x645ad0`, 67 bytes differ. The 19 resource-directory headers account for 57 of them. Each updates three bytes of the timestamp to match its executable's COFF timestamp. The ten other bytes lie at offsets `0x190`, `0x1c4`, `0x1cc`, `0x1f4` and `0x224` from the resource root. They encode the smaller About size and the directory or data-entry offsets for the three resources that follow it. The preceding icon payloads retain their bytes and RVAs.

The three payloads following `ABOUT.QFS` move earlier by `0x170` bytes. They are `SNAP.WAV`, the version resource, and the application manifest. Aligning `00650fe0..006522db` in 1.5.2 with the corresponding shifted 1.5.3 bytes leaves 25 differences. Two belong to the RVA in the version resource's data entry, and 23 to the version payload. The payload changes its fixed and string versions from file `2016.04.10.0241` / product `1.5.2` to file `2016.05.03.0262` / product `1.5.3`. The Comments field changes the original build-date spelling from `03/09/1998` to `1998/09/03`. The sound and manifest payloads match. That alignment separates the resource changes from the much larger fixed-offset byte count above.

The relocation directory itself shrinks by 164 bytes
(94,660 → 94,496), while the raw section shrinks by 1,536 bytes.
The remaining 1,372-byte reduction is in the raw span beyond
the declared directory. Both builds contain 332 relocation
blocks. The count of HIGHLOW entries falls from 45,847 to
45,762, entirely in `.code` by entry count. Both retain 4,617
HIGHLOW entries in `.data`. Comparing the set of target RVAs
finds 268 sites exclusive to 1.5.2 and 183 exclusive to 1.5.3.
These site counts include relocation of existing instructions.

The 332 blocks cover the same page RVAs in the same order. Only 23 blocks change their entry sequences, and only 15 change their lengths. The directory loses 85 HIGHLOW entries and gains three ABSOLUTE padding entries. At two bytes per entry and with the same number of block headers, that accounts for the full 164-byte directory reduction. The bytes beyond the declared directory are all zero in both releases, falling from 1,596 to 224. This accounts for the raw section shrink and explains why comparing unaligned record positions exaggerates the number of meaningful relocation changes.

To reproduce, read optional-header directory 5 and its section's
raw size, then enumerate each relocation block. Sum block sizes
and compare the type-3 target RVAs. The counts describe the
rebasing records, with their behavioral causes classified
separately where the referenced instructions have been traced.

All 4,617 `.data` relocation sites also retain the same RVAs.
Three of the stored pointer values change. They are choice-list
pointers in the frontend menu descriptors:

| Descriptor key | Pointer site | 1.5.2 target | 1.5.3 target |
|---|---|---|---|
| `enginesound` | `00556bd0` | `0055631a` | `0055630e` |
| `tunenames` | `00556be4` | `00556320` | `00556314` |
| `menutunes` | `00556bf8` | `0055633e` | `00556336` |

Compare both sets of `.data` HIGHLOW target RVAs and the
file-backed DWORDs at those sites. For the three changed
values, the preceding DWORD resolves to the descriptor key.
This distinguishes unchanged relocation coverage from changed
menu data. The [music selection comparison](original-modern-music-selection.md)
covers the playlist changes separately.

Reading the target lists through their terminating zero WORD
distinguishes relocation from a change in available choices.
All other DWORDs in the three descriptors match. The
`enginesound` list retains IDs 159 and 160 in the same order.
`tunenames` grows from 14 to 16 choices: its first three IDs
reorder from 463, 464, 465 to 465, 463, 464, and its final ID
172 gives way to 1943, 1941, 1942. `menutunes` grows from
eight to ten choices by replacing the first ID 466 with 1946,
1944, 1945 and retaining IDs 467–473. The
[music selection analysis](original-modern-music-selection.md)
maps the changed choices to labels and playback selection.
