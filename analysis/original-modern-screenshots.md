# Original versus official Modern Patch: screenshots

## Scope and artifacts

This is a static comparison of the supplied original nfs3_org.exe and the official Modern Patch executable captured from the archive. It traces the original key path through its capture/save routine, then compares that with Modern's hook, request processing and worker launch. It does not claim that a screenshot was taken in either build.

| Artifact | SHA-256 |
|---|---|
| Supplied original nfs3_org.exe | b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b |
| Official archive nfs3.exe | 240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6 |

The official archive README matches the installed README byte-for-byte (SHA-256 02bf4684dce1073b4fe7c00c747f020b43508b0cf1407b5dc3f3b864ea46d81d). Its historical screenshot notes say the original used Alt+P and TGA, while Modern uses Print Screen and supports BMP/PNG/JPG. The binary paths below independently support a concrete portion of that change.

## Original: Alt+P enters a direct TGA capture path

Original 00451810 checks two keyboard scan-code values using helper 004eb1c0: 0x38, then 0x19. Only when both checks succeed does it call 00452410 at 0045182f; that wrapper immediately calls 004c4490 at 00452413. The scan-code pair is the Alt+P chord documented in the release notes. The same capture routine also has a direct call from the race loop at 004c547b.

004c4490 constructs a numbered path and performs the capture/save inline:

1. It calls 004b6520, which opens HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders and queries Desktop; the returned directory is copied to a local path buffer.
2. It formats "%s\nfs3_%02d.tga" using that Desktop directory and counter 005600f8, then uses 004e0e60 to skip a name that already exists.
3. It requests a capture buffer through 004ef190, calls the driver capture slot [009ef920] with current width/height, then calls 004eb160 directly with the generated filename. 004eb160 invokes the TGA writer at 004eafc0 and the file-write path before returning to 004c4490.

This establishes the old artifact/path behavior from code: a synchronous TGA save named nfs3_<number>.tga under the user's Desktop folder. It does not establish that every old build used identical shortcut handling or that file creation always succeeded.

## Official Modern: Print Screen queues capture for a worker

The official Modern keyboard hook callback at 004ccb84 handles configured keyboard events. For screenshot handling it checks nonzero setting 00561288, compares the virtual-key code to 0x2c (VK_SNAPSHOT), and passes the key-down state to 004cdc50. Hook initialization at 004ccc40 installs callback 004ccb84 with hook type 0x0d, with a fallback installation using type 0x02. This is a different input chord/path from the original Alt+P check.

004cdc50 updates screenshot repeat state and sets pending request latch 007a2778; its held-key path gates repeat requests by elapsed ticks. The frontend, loading-progress, and race-loop callers process that request at 004c4480 (direct calls at 00451969, 00495274, and 004c5481). Processing normalizes the selected format, prepares the screenshots directory/index, captures pixels, and launches a thread.

The capture launcher at 004c452c allocates a per-capture record and invokes CreateThread with entry 004e3078 (entry pointer pushed at 004c459a; API call at 004c45a3). The handle is closed immediately after successful creation; the worker owns and releases the capture record. The worker formats nfs3_%04d.%s using the prefix .\\screenshots\\ (data at 0053f7f4; format string at 0053f804) and writes BMP or GDI+ PNG/JPEG output. The configured default string is png (constant at 0053f6cc, passed by LoadGameIniSettings at 004b568c..004b5691); unrecognized/unsupported format is normalized to BMP. The prefix is relative to the process working directory. The later [startup-path audit](original-modern-startup-paths.md) establishes the ordinary executable-directory attempt, whose API result is ignored; this capture alone does not establish effective or permanent CWD. The asynchronous handoff and relative output prefix are proven by the code path; completion or success of a particular file write is not.

The detailed Modern-side ownership and format evidence is in [screenshot worker admission audit](screenshot-worker-admission-audit.md) and [screenshot lifecycle contract](screenshot-lifecycle-contract.md). Those documents concern the locally installed Modern-derived target; the addresses and instructions summarized here were rechecked against the official package executable fingerprint above.

## Retained instruction witnesses

Run `python3 analysis/scripts/audit_screenshot_difference.py` from the repository root (Python `pefile`, GNU `objdump`). The [manifest](evidence/audits/original-modern-screenshots.json) hash-checks both baselines and records half-open instruction spans for the original key/wrapper/capture/Desktop/TGA paths and Modern hook/request/capture/worker/default paths. It also records the exact filename/path strings from both images. Raw assembly stays under ignored `analysis/captures/modern-differences/screenshots/`. This is static capture, not screenshot or instruction execution.

## Concrete before/after behavior

For the inspected original, Alt+P drives a direct call that captures and writes a numbered TGA file into the Desktop directory. In the official Modern build, Print Screen drives a pending request; the capture is handed to a worker thread and is written beneath the relative screenshots directory. The Modern default format constant is PNG, subject to the configured format and fallback logic. This is a binary-supported output and scheduling change, not merely a README comparison.

The [repeat/numbering/sound comparison](original-modern-screenshot-feedback.md) follows the 1,000 ms request gate, atomic filename counter and embedded shutter sound, with runtime and cross-launch persistence limits.

The [pixel comparison](original-modern-screenshot-pixels.md) traces original depth-16 conversion versus Modern masked RGB565 copying and the four-to-three-byte output path, without claiming measured image fidelity or compression.

## Limits

- Conclusions are tied to these two fingerprints. The original artifact's exact retail provenance is not authenticated by this review.
- The original Alt+P sequence is supported by scan-code checks 0x38 and 0x19, the call through 00452410 to 004c4490, and the matching historical README note. No keyboard was used.
- CreateThread proves the Modern launcher requests asynchronous execution; it does not prove worker scheduling relative to later captures, shutdown overlap, or successful encoding.
- The Modern worker's shared format/encoder state and teardown risks are documented separately; this comparison does not claim an observed race.
- The original registry query establishes the configured Desktop path lookup, not every possible Windows shell-folder redirect or write permission outcome.

No executable, runtime configuration or Ghidra project was changed. No game, test, or runtime probe was run.

The [movie-stop input comparison](original-modern-movie-screenshots.md) now traces the screenshot consumer through movie polling and bounds the claim that screenshots no longer stop intro playback.

## Directory contents and numbering initialization

Modern helper **`004f9184..004f91e9`** is a Boolean non-dot-entry test, not a count of screenshot files. The [directory audit manifest](evidence/audits/modern-screenshot-directory.json), reproduced by `python3 analysis/scripts/audit_screenshot_directory.py`, retains its complete body, preparation caller and copy helper against the official Modern executable hash. This extends the Modern mechanism above; original code at the same address is unrelated and is not a semantic counterpart.

It copies incoming EAX’s NUL-terminated path to a stack buffer through **`004f93b8`**, replaces the terminal NUL with `*` followed by NUL, and enumerates using `FindFirstFileA`/`FindNextFileA`. Exact names `.` and `..` are skipped. Any other entry returns1, including a subdirectory or an unrelated file; there is no local extension, attribute or `nfs3_` filename filter. It closes a successfully obtained search handle through `FindClose`, ignores that result, and restores general registers through PUSHAD/POPAD except for the saved EAX result slot. Flags are not preserved by that mechanism.

`FindFirstFileA` failure returns0, as does enumeration ending after only dot entries. A failed `FindNextFileA` is likewise treated as the end of enumeration without examining an error code. Thus zero does not prove the directory is empty or readable. The copy helper has no explicit capacity argument or bound; the enumeration helper reserves a260-byte path area followed by its find-data area. Its known caller supplies the short constant **`.\\screenshots\\`** at `0053f7f4`, so the generic unbounded interface is not proof of an overflow on that normal call.

Preparation **`004c44e8..004c452c`** first uses cached state `007a277c` and a directory-existence check. Its slower path calls `004f9214` to ensure the directory, then performs the non-dot test. If directory preparation succeeds and the test returns0, it clears screenshot numbering state **`006fd1e0`** and sets cached state to1. A nonempty directory leaves the numbering cell unchanged; it does not discover the largest existing screenshot suffix in this path. Preparation failure stores0 in the cache. Subsequent file-name generation and write success remain separate from this initialization policy.

No directory or screenshot operation was executed. Remaining questions include concurrent captures, filename collision handling, later numbering writes and error propagation. The static evidence explains why arbitrary directory contents and enumeration errors can influence numbering initialization; it does not establish an observed overwrite or data-loss event.

## Worker filename collision search

The directory initialization above is followed by a separate collision loop in the asynchronous worker, **`004e31b8..004e31ef`**. The expanded directory audit retains this route, the complete later save/cleanup tail through `004e3248`, and the attribute predicate. It copies `.\\screenshots\\` into its local filename buffer, then uses **`LOCK XADD [006fd1e0],EAX`** with increment1 and adds1 to the returned old value. A zero counter therefore produces candidate1. Formatting appends **`nfs3_%04d.%s`** at `0053f804`, using the candidate and extension string at **`007a2780`**.

The worker calls **`004f91ec`**, which returns1 only when `GetFileAttributesA` succeeds and directory attribute bit`0x10` is clear. Existing non-directory files cause another atomic increment and retry; directories and attribute-query failures return0 and end the search. Thus resetting the counter when the directory test returns0 does **not** alone imply overwriting an existing screenshot: the worker separately skips candidates recognized as existing files. A subdirectory named like a candidate is not skipped by this predicate, and an inaccessible existing path can be indistinguishable from a missing one at this boundary.

The atomic counter gives concurrent workers distinct increment results until wrap or another reset, but the check does not atomically reserve a path. Another process may create a candidate between the query and save. No local iteration cap or explicit32-bit wrap check is present. `%04d` is a signed decimal formatting conversion with minimum width4, not a four-digit range limit; high counter values can produce longer names or negative signed representations.

After finding a candidate, the worker reads the **shared** extension setting again: PNG/JPG dispatch to `004e3014`, otherwise the BMP-buffer write route calls `004eeae0`. This capture does not prove the setting remains stable across formatting and dispatch, nor does it establish every downstream writer’s replacement/open flags; the BMP follow-up below resolves that branch. Those helpers’ return values are not checked before the worker frees its buffers and returns0. Consequently this is a collision-avoidance attempt, not an exclusive-create or successful-save guarantee. File-system errors, races and actual overwrite behaviour remain untested.

## BMP write policy: the probe is not exclusive creation

Existing [BMP write research](detailed-analysis-notes.md#bmp-filename-admission-and-write-completion) already traced this path; the expanded directory audit now retains the official Modern instruction spans needed to reproduce its open-policy finding. `004eeae0` calls `004e2ae0`, which passes **EDX=`0x232`, EBX=0** to native file opener `004e3620` at `004e2b2c`.

The opener maps those flag bits to **access`0x40000000`, share0, disposition2, attributes`0x08000080`**. It calls the executable’s `CreateFileA` import at **`00534498`**, from `004e37c8`. Disposition2 is the overwrite-capable `CREATE_ALWAYS` policy; this is not `CREATE_NEW`. Share0 governs sharing once the handle is open, rather than reserving the earlier candidate name during the attribute probe. The retained span includes the bit tests, disposition branches and API argument construction; exceptional/native opener routes beyond that span are not presented as fully audited.

This resolves the BMP branch’s prior open-mode unknown. An intervening file creation or a candidate misclassified as absent can reach an overwrite-capable open attempt. It does not prove that any existing file was actually overwritten. The worker still ignores the save helper result, so normal thread return does not establish successful saving. PNG/JPEG use a distinct GDI+ route whose replacement behaviour remains outside this finding. No filesystem write or race test was performed.

The [complete GDI+ lifecycle comparison](original-modern-screenshot-gdiplus.md) now resolves initialization/shutdown bodies, required exports, encoder GUID defaults and failure cleanup. Actual encoding success and concurrency remain separate from initializer return1.

## Race-loop key latch becomes render-then-queued capture

The expanded [screenshot audit](scripts/audit_screenshot_difference.py)
retains both race-loop decision spans and complete shared key-byte getter
`004eb1c0..004eb1c8` in [the manifest](evidence/audits/original-modern-screenshots.json).
This closes the local race-loop producer-to-capture link previously represented
only by its direct capture call.

Original `004c5243..004c5276` admits the chord check when signed
`006fd3b0 < 2` **or** signed `006fd3a0 > 1`. Otherwise it bypasses the check.
On admission it reads key indices38h and19h through `004eb1c0`; the getter
simply zero-extends a byte from `00564818 + index`. These are the same Alt/P
indices established above. Both bytes nonzero set local EDI=1. The shown
poll does not detect a key-down edge, clear the bytes or apply a time limit.
Actual invocation rate and input refresh are separate.

Later, the shared test at `004c546e` requires `007d3674==0` before the
following paths:

| Original | Final Modern |
|---|---|
| EDI nonzero: call synchronous capture `004c4490`, clear EDI, bypass the ordinary frame-render call on this arm | Call frame renderer `004bc680`, then queued-request processor `004c4480` |
| EDI zero: call frame renderer `004bc680` | Same render-then-request sequence |

If `007d3674` is nonzero, both paths skip this draw/capture block. The table
states local call order, not the identity/freshness of pixels ultimately read:
other draw/buffer activity and asynchronous worker state remain dependencies.
Modern's request/time admission and worker are documented above; calling the
processor does not guarantee a pending request or successful image file.

Outside interval `004c524e..004c5281` contains51 Modern NOP bytes, all changed.
It begins inside original CMP `004c524c`, includes the rest of the chord/latch
block and the old loop-counter increment/back-edge. Modern retains that
increment and back-edge earlier at `004c5243/004c5249`. Thus the patch removes
the local chord polling, not the surrounding simulation iteration itself.

**Status:** done, verified static for the signed admission predicates, key-byte
getter, latch assignment, moved loop continuation and render/capture selection.
Complete loop/callback register contracts, physical key delivery, input reset,
frame identity, capture timing and actual screenshots remain unverified. No
keyboard, game, screenshot API or instruction probe was executed, and no
executable/database bytes were changed.

## Loading-progress screenshot service is added at140

The [historical loading audit](evidence/audits/loading-screenshot-history.json), reproduced with `python3 analysis/scripts/audit_loading_screenshot_history.py`, reuses the hash-pinned131/140 EXE archives from the screenshot-counter comparison. It retains both complete progress bodies,140's separate early-exit stub and the two versions'004c4480 entries. It does not infer a semantic counterpart from an address alone:131's004c4480 is only a five-byte return stub, whereas its synchronous capture begins004c4490.

The131 progress body `00495230..004955fb` has no decoded direct call to either004c4480 or004c4490. The140 body `00495230..004955c6` calls004c4480 at **0049526d**, immediately after preparation00434b20. This historical introduction supplements the final-build loading call00495274 already listed above; the shifted call address is not a second separate feature. The full routines' decoded direct-call lists are retained. Indirect/transitive calls and every other original loading path are outside this absence claim.

In140 the screenshot service is reached only after active cell0079f288 is nonzero, abort latch0055e88c is zero and the timing estimator's signed result is nonnegative. Early exits use stub00495229 and common epilogue004955bb. These gates explain why an invocation or a key request alone does not guarantee that loading processes a screenshot immediately.

Processor004c4480 returns immediately when pending latch007a2778 is zero. Otherwise it normalizes format, prepares the destination and conditionally launches capture; its ordinary exit clears the request, including preparation/launch failure paths. It does not retain an unsuccessful request automatically. Existing worker/format/lifetime research supplies later contracts, without implying successful writing.

**MP140-058 advances vendor-only→partial:** a screenshot service is concretely added to the loading-progress continuation at131→140. The service precedes that iteration's progress drawing, so this does not prove fresh/current-frame identity, visible loading artwork in the file, successful worker completion or actual keyboard delivery. Controlled loading captures would be required for that behavioral acceptance. No game, keyboard, screenshot API or target instructions execute; binaries and Ghidra remain unchanged.

### Original replay-specific redraw during screenshot capture

After finding an unused filename, the original synchronous capture routine reads playback selector `006fd3a0` at `004c4531`. When it equals 2, the routine temporarily stores the zero result of the filename existence test in that selector, calls the race-frame routine at `004c4541`, calls `_THRASH_flushwindow@0` through `009ef950` and then `_THRASH_pageflip@0` through `009ef940`, then restores selector 2 before continuing to capture. Other selector values skip that local redraw sequence.

The 33-byte sequence `004c4537..004c4558` matches the original in all retained releases through 1.3.1. From 1.4.0 the address range contains screenshot buffer depth checks and size arithmetic instead. This explains the original second direct caller of the [race-frame routine](og-modern-x87-precision.md#race-frame-call-moves-within-its-caller). The new queued capture path follows the ordinary race-frame call at `004c547c` on the matched race-loop route. Replay screenshot contents and runtime callback ordering remain untested.

Both slot names come from the original and Modern [renderer loader bindings](original-modern-renderer-loading.md#1-loader-correspondence-and-retained-interface). The change removes this explicit pre-capture flush and flip sequence from the screenshot routine. Other renderer calls in the ordinary race-frame path can still affect which buffer the capture sees.

Both capture paths call `_THRASH_readrect@20` through slot `009ef920`, passing origin (0, 0), width, height and the pixel destination. Original calls at `004c45a6` and proceeds to its synchronous writer without testing EAX. Final Modern calls at `004c4589` and branches on EAX at `004c458f`. A zero result frees the capture allocation and returns zero before launching a worker. A nonzero result proceeds to worker creation, which has its own failure path. The export binding is retained while caller-side failure handling changes. The DLL's choice of source surface remains outside this executable comparison.

The result check first appears in retained 1.4.0, alongside the move to queued capture. The original call at `004c45a6` and immediate handoff to the synchronous writer persist through 1.3.1. From 1.4.0 through 1.6.1, the call at `004c4589` is followed by `TEST EAX,EAX` and `JE 004c45bc`. These dates come from the full call and successor instructions in each retained executable. They establish when the zero-result guard appeared. Renderer behavior on actual capture failure remains untested.

The same ownership split is present in retained 1.4.0. The launcher frees the job at `004c45be` when capture fails or thread creation returns zero. Its free target `004f1edc` passes the job pointer and flags zero to `HeapFree` using heap cell `009f3d40`. The worker frees the converted output at `004e323b` when allocated, then loads its original job argument and frees it at `004e3243` via that same adapter. In final Modern those worker calls are at `004e3233` and `004e323b`, and the adapter moved to `004f1f30`. The caller and worker agree on who frees the job in both decoded builds. This does not establish worker completion during process shutdown.

## Format parsing in 1.6.0 and 1.6.1

Both versions read `ScreenshoterFormat` with an eight-byte buffer. In 1.6.0, the path at `004b567e` lowercases the buffer in place before copying up to three bytes to the format cell `007a2780`. In 1.6.1, the call at `004b56a2` performs bounded ASCII lowercase while copying those bytes. Both explicitly terminate the destination and skip suffix parsing if the copy stops early at a NUL.

After copying three bytes, both check for `@` followed by a digit, call the same numeric parser at `004f0430`, and store the result only when it is at most 100 unsigned. The suffix starts at the same position even though 1.6.1 no longer lowercases it. The quality destination moves from `0054d860` to `0054d7e0`, with initial value 95 in both files. Reproduce by disassembling the 1.6.0 window `004b5665..004b56c2` and the 1.6.1 window `004b567d..004b56d5`. This verifies the local parsing instructions. Effective encoder output remains untested.

The complete PNG/JPEG writer at `004e3014..004e3078` changes only three bytes between 1.6.0 and 1.6.1. The operands at `004e3041`, `004e3057` and `004e3067` follow the moved slots for bitmap creation, image saving and image disposal. Both bodies convert the filename before creating the bitmap. After successful bitmap creation, they dispose of the image even if saving fails. Both return one only when the save call returns zero, and the enclosing screenshot worker still ignores that result. Encoder success and file output remain untested.

The complete GDI+ loader and cleanup at `004e2eb0..004e2fec` account for all 17 changed bytes on page `004e2000`: 14 in the loader and three in cleanup. Each is part of an address operand following relocated data. The loader still registers cleanup after enumerating encoders and calls it on the same error paths. Cleanup still shuts down GDI+ when the token is nonzero and, when the module handle is nonzero, unloads the DLL and clears the seven resolved slots. The filename conversion wrapper at `004e3000..004e3013` is byte-identical and calls the same `MultiByteToWideChar` import. This comparison establishes the local control flow across the release boundary. DLL availability and actual API outcomes remain untested.

## Screenshot worker compaction in 1.5.0

The 1.4.0 worker returns at `004e324d` with `RET 4`. In 1.5.0, the same eight-byte epilogue starts eight bytes earlier at `004e3240`, leaving eight NOP bytes at `004e3248..004e3250`. This dates the padding inside the reused file-helper region. The complete worker also changes earlier instructions. For example, the input-depth check at `004e30b3` widens from WORD to DWORD, and the later depth local is likewise written as a DWORD. Both still request 12 extra BMP header bytes for depth 16. The widened checks should be preserved in a version-specific reconstruction. Screenshot output for these builds remains untested.
