# Original versus Modern: pending localized overlay

## Evidence and retained path

**Static paired comparison; no UI/game/instruction execution.** Both versions enter at `00494bd0`, gate work on `0079f288 != 0`, clear that pending flag before drawing, select scale `00791b54`, use packed text color `ffe0e000`, localize ID `ebh`, format a temporary string, draw through `004d1000`, then call `004d1340` and driver slots `009ef950` / `009ef940`.

Run `python3 analysis/scripts/audit_pending_overlay_difference.py`. The [manifest](evidence/audits/original-modern-pending-overlay.json) retains both baseline fingerprints, complete overlay bodies (original exclusive end `00494ca6`, Modern `00494c5a`), selected producer spans and exact format strings. The producer witnesses are not complete-function comparisons.

## Changed formatting and coordinates

| Aspect | Original | Modern |
|---|---|---|
| Format at `0053bdc8` | `" ... %s"` | `" %s"` |
| Draw-time layout setup | Calls `004beb20` with descriptor `007cdac0` and local output pointers; derives a float local using constant `0053bdd0` | Removes that query/conversion setup from this function |
| Horizontal input | Loads `0079f280` with FLD, converts through `004dfd56` / FISTP | Loads raw DWORD `0079f280` into EDX |
| Vertical input | Computes from the local float and `0053bdd4`, converts through `004dfd56` / FISTP | Loads raw DWORD `0079f284` into EBX |
| General registers | Explicitly saves EBX/ECX/EDX/EBP | PUSHAD/POPAD preserves all general registers |

This is a changed data contract, not safe evidence for interpreting both versions' globals as the same C types. In particular, original `0079f284` is used as floating scratch by the inspected producer, rather than the Modern renderer's direct vertical coordinate.

Modern producer witness `00494ec0..00494f12` computes a vertical coordinate through FMUL/FISTP plus an integer local offset and stores it to `0079f284`. It computes the horizontal draw position, calls `004d1000`, combines that call's x87 advance with scaled/integer layout inputs, and stores FIST to `0079f280` while retaining ST0 for a separate binary32 store. Thus integer coordinate publication happens upstream, under current x87 rounding. A C cast that truncates or a premature binary32 rounding could change the result.

Original witness `00494f42..00494f79` instead writes `0079f284` with FSTP and uses it in floating additions, then writes/uses `0079f280` as a float. This establishes distinct storage operations at selected producers; complete upstream layout correspondence and every alias/write remain unresolved. Constants at reused addresses must not be transferred across versions by address alone.

## State and failure boundaries

Both use an `118h`-byte local frame containing the format destination and other locals, and the formatting call has no destination-size argument. Actual ID-ebh strings and maximum expansion are not bounded here. Clearing the pending flag before draw/driver calls means a later failure does not locally restore it. Neither routine establishes synchronization around shared pending/coordinate/text state or restores previous scale/color state locally.

The retained driver calls are pointers, not proof of successful display, frame presentation or identical backend behavior. The removed ellipsis is statically visible, but its exact user-facing message and historical release association require localized text and caller admission evidence.

**Verified:** paired pending/draw flow, changed format, draw-time integer inputs, selected producer storage changes and register preservation. **Unresolved:** complete message identity, coordinate units/producer equivalence, every writer, localized length admission, transitive helpers and rendered output. No precision, replay or multiplayer compatibility conclusion follows from this overlay rewrite.

## Loading-abort context and installed message identity

The Modern caller witness `004a3500..004a3544` connects this overlay to the loading-presentation loop. When `0055e88c` is zero, it repeats progress helper `00495230` until that helper returns nonzero, then calls `004c62a0`. When `0055e88c` is nonzero at the loop gate, it instead calls `00494bd0` at `004a3532`, calls `004df8e0` with EAX=200 and sets EAX=1 on that path. The wait-adapter follow-up below resolves this to an alertable200 ms request, while actual presentation duration remains unmeasured.

Artwork initializer `00494cb0` sets pending global `0079f288=1` at `00494cec` (EDX was loaded with 1 at `00494cde`). Thus the overlay's clear-and-draw gate is armed as part of loading artwork setup. See the existing [loading artwork](original-modern-loading-artwork.md) and [loading timing/cancellation](original-modern-loading-timing.md) comparisons for the broader input-poll path. This is a static chain, not a captured abort interaction or a universal explanation of every write to `0055e88c`.

The [installed overlay label inventory](evidence/inventories/installed-overlay-labels.json) hash-identifies all 18 installed/local backup language files and validates ID **ebh (235)** offset and NUL termination within each. The inspected installed English and uppercase backup English payloads both contain **“Aborted”**. Exact bytes for each translation are retained; the JSON's Latin-1 text is a byte-preserving display, not an independently established code page. Backup naming does not authenticate retail provenance or prove which file loads at runtime.

The 42 language tables shipped in 1.4.0–1.6.1 also retain the same bytes at ID 235 within each language: English `Aborted`, French `Abandon`, German `Abgebrochen`, Italian `Annullato`, Spanish `Cancelado` and Swedish `Avbrutet`. Follow the little-endian offset at `235 * 4` in each archived table. In particular, the 1.6.0 abort-presentation change leaves these six localized strings intact. This check covers the shipped tables and the string bytes, while the presentation timing depends on the executable path below.

Combining that label with the paired format constants gives original English `" ... Aborted"` versus Modern `" Aborted"` for these payloads. This supports identification of the path as a loading-abort overlay while preserving the separate questions of rendering success, active language and precise trigger cause. No game was aborted for this investigation.

Reproduce the label evidence with `python3 analysis/scripts/inventory_overlay_labels.py --game-dir '<installed game directory>'`. The static audit script retains the arming and caller spans alongside the renderer evidence. Remaining work: full flag-writer provenance, complete coordinate-producer correspondence, message-expansion bounds and actual rendered output.

## Abort presentation requests an alertable 200 ms wait

The expanded overlay audit verifies complete helper `004df8e0..004df8ef` (15 bytes) is identical in original and Modern and resolves IAT `00534604` to `SleepEx`. It preserves ECX/EDX, pushes literal1 followed by incoming EAX, calls the API and returns its result. This reuses the same adapter already identified in the [asynchronous-wait comparison](original-modern-async-wait.md).

Modern's abort-presentation branch loads EAX=200 at `004a3537` and calls that helper at `004a353c`, immediately after calling the overlay routine at `004a3532`. It then returns1 through the caller's existing unwind. The overlay itself is conditional on its pending flag, so a wait request does not prove that a new message was drawn on every visit.

Microsoft's [SleepEx contract](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-sleepex) defines the first argument in milliseconds and the second as alertability. Accordingly, this is a verified **200 ms alertable wait request**. An I/O completion/APC can end an alertable wait early, and scheduling can delay resumption after timeout. Neither the wrapper nor this abort branch measures elapsed time and retries the remainder. Thus the instructions do not prove a display duration of exactly200 ms.

**MP160-011 has partial static support:** final Modern adds the explicit wait on this inspected abort path. Its wording about an `Aborted` message and an original duration around500 ms still requires a complete original presentation/timing trace and actual language/render evidence. The already captured original session-loading path does not supply that proof. No500→200 runtime measurement, universal abort coverage or historical introduction is claimed. No game or instruction probe was executed.

## Historical v1.6.0 change: defer presentation until loading exit

The [historical audit](scripts/audit_abort_presentation_history.py), run with `python3 analysis/scripts/audit_abort_presentation_history.py`, pins author-hosted1.5.3/1.6.0 EXEs through existing archive baselines and writes [its manifest](evidence/audits/abort-presentation-153-160.json). It retains complete input-poll helpers, selected loading-exit branches, the138-byte overlay body and15-byte SleepEx adapter. Both latter bodies are identical between these releases. This resolves the release-attribution gap above for the selected mechanism, not the original500 ms duration claim.

| Path | v1.5.3 | v1.6.0 |
|---|---|---|
| Input poll `004a33d0` | Queries `004eb1c0` with EAX1 each invocation; on nonzero writes abort flag1 and calls overlay at `004a33eb`, then returns1 | First reads abort flag; skips the input query when already nonzero. Otherwise queries and sets flag1 on nonzero; no local overlay call |
| Loading exit after final progress loop | Abort flag branches to `004a3560`, returns1; successful completion calls `004c62a0` | Abort flag branches to `004a3532`, draws overlay, loads EAX200 and calls wait adapter `004df8e0`, then returns1; successful completion still calls `004c62a0` |
| Overlay gate/content | Pending-flag-gated draw, complete body `00494bd0..00494c5a` | Same138 bytes |

The only executable-section direct E8 candidate to the overlay changes from the poller call `004a33eb` to the loading-exit call `004a3532`; this scan does not exclude indirect invocation. The route therefore moves the presentation request out of repeated input polling and into this terminal loading branch. It is not merely an immediate500-to200 substitution inside an unchanged wait call. The original poll helper's explicit0/1 return also should not be blindly imposed on the newer raw early-return paths; the inspected loading loop checks the shared abort flag.

The newer branch requests SleepEx(200,TRUE) through the retained adapter. Conditional overlay gating, asynchronous completion/APCs, scheduling, renderer calls and broader loading/cleanup order still prevent equating that request with exactly200 ms of visible text. No corresponding500 ms wait is established in these inspected older bodies. The vendor's earlier-duration statement remains unresolved, rather than inferred from unrelated500 ms waits elsewhere in the image.

MP160-011 remains **partial**, now with verified1.5.3→1.6.0 presentation routing and wait-request introduction. Required follow-up for the full timing claim is a complete older presentation/cleanup timeline or a separately scoped observed display-duration comparison. No game abort, target execution or timing measurement was performed.

### Abort state at the frontend boundary

The original and final loading wrapper clear `0055e88c` at `004a36b9` with EDX zeroed at `004a36b2`. They later publish the signed 16-bit loading result at `004a36fe` after CWDE. The frontend takes a separate route. In retained 1.4.0, `00473138` tests the existing abort value and skips the subsequent movie-start calls if it is nonzero. In 1.5.0–1.6.1 the checked frontend sequence writes EBX to `0055e88c` at `00473126` and uses a movie-availability bit before the movie-start calls, with no corresponding local abort test. The newer sequence zeroes EBX before the intervening `0043b390` call. The frontend write is distinct from the loading wrapper’s verified zero store. In final 1.6.1, the path where `00438af0` returns no list entry and the first resource lookup inside `0043bcf0` returns null preserves EBX through that call: `004386b0` saves/restores it on both returns, and the last helper `00439d90` saves it and restores it at its return sites `0043a27c` and `0043a4c0`. Thus the frontend store clears the latch on that returning path. The resource-present branches in 1.6.1 also preserve EBX on ordinary return. The list helpers at `00438af0`, `00438b10` and `00438b70` leave it untouched. The deletion helper at `00439bb0` reaches `004e1890` only through `00439bf0`, and that allocator helper saves/restores EBX. The remaining resource loop calls either save/restore EBX (`004389d0`, `004387e0`) or delegate to the leaf path helper `004529a0` without changing it (`00438340`). Thus the frontend store clears the abort latch on ordinary return from resource setup. In every retained 1.5.0–1.6.1 EXE, the setup/write window `004730f9..0047312c` and the inspected EBX-preservation instruction ranges in those callees match 1.6.1 byte for byte. The same register trace therefore applies from 1.5.0, when that frontend write first appears. Live reentry timing remains untested.

### Older 500 ms claim: precise remaining boundary

The supplied original and every retained release through 1.5.3 share the 43-byte poll body at `004a33d0..004a33fb` (end exclusive, SHA-256 `b24e5625e5094e164799b82fd67865499e2d2670dfffcf68cf0b541f7d4c21f0`). It polls the key on each invocation and returns an explicit 0 or 1 for that poll. In 1.6.0 and 1.6.1, the 32-byte replacement through `004a33f0` matches (SHA-256 `e7871e9a46645051607b0dc488f53cc8d435e2b45522da94cc788d8237855094`). The new body returns any already nonzero latch verbatim before polling. This changes what a repeat invocation observes after cancellation has already latched. Through 1.5.3, a successful poll sets the abort flag and calls the overlay. In 1.6.0 and 1.6.1, a successful poll sets the flag and returns without calling the overlay. Neither poll body contains a direct fixed-delay request. The earlier original/final overlay comparison retains the full original overlay too, whose draw/present tail likewise does not establish a local500 ms hold. These bounded observations do not exclude delays inside renderer calls, cleanup or outer caller scheduling.

Accordingly, “previously500 ms” remains vendor-reported timing rather than a verified immediate or measured duration. Closing it requires a transitive older render/cleanup timeline or observed message lifetime with identified builds and timing boundaries. An unrelated500 ms SleepEx call elsewhere in the EXE is insufficient evidence. Further searching this already-inspected poller would not advance that question.

### The overlay and adjacent label formatter changed at different releases

Compare the complete `00494bd0..00494cb0` window in each retained EXE. It has three byte-identical groups: 1.0.0–1.1.0, 1.2.0–1.3.1 and 1.4.0–1.6.1. The 1.2.0 edit is in the label formatter at `00494c60`. It clears the destination first and skips formatting when localized string ID 480 is empty. The overlay body through its return at `00494c5f` stays identical through 1.3.1. In 1.4.0, the overlay switches to PUSHAD/POPAD, the formatter moves four bytes earlier to `00494c5c`, and its clear-and-skip rules remain. This dates the empty-label case independently of the overlay’s later register-save change. Visible output remains untested.

A decoded direct-call sweep in 1.0.0, 1.2.0, 1.4.0 and 1.6.1 finds one caller of the formatter in each build, at `00494ebb`. The artwork routine still passes the stack destination at `[EBP-0x102]`. The 1.4.0 change updates the call target from `00494c60` to `00494c5c` while leaving the call site in place. In all four builds, the artwork routine proceeds to coordinate calculation and calls the text routine at `00494ef0` without testing the formatted buffer for emptiness. Thus the 1.2.0 empty-string guard skips formatting locally but still passes an empty label downstream. The text routine’s visible response remains separate.

The text routine `004d1000..004d10d8` is byte-identical in 1.2.0 and 1.6.1. It can perform width measurement and coordinate adjustment before reading the first character. A NUL at `004d107e` takes the exit branch at `004d1082` to `004d10cb`, skipping the per-glyph call to `004d06f0`. Thus the empty label still enters text setup, but this routine submits no glyph for it. Other loading-screen draws remain outside that finding.

All 42 language tables shipped from 1.4.0 through 1.6.1 have a nonempty string at zero-based ID 480. Within each language the entry is byte-identical across the seven releases. English uses `Loading` and French uses `Chargement`. Reproduce by reading the little-endian DWORD at byte offset `480 * 4` in each `fedata/text/text.*` member and following it to the NUL-terminated string. Releases 1.0.0–1.3.1 ship no such members, so the retained patch archives leave open which installed table or condition motivated the guard.
