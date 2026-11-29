# Original versus Modern: resource-backed frontend page

## Evidence and boundaries

**Static comparison; no rendering or decompression execution.** Paired entry `00441cb0` renders a selected 16-byte page record into an intermediate raster and uploads shape tiles. Its main body `00441cb0..0044236c` differs in exactly **one byte**, at `00441d03`: unsigned dispatch maximum 4 becomes 5. Modern's additional block `00437820..004378b6` is an out-of-line switch arm, not a separate callable function; all its exits jump to shared tail `004421b8`.

Reproduce with `python3 analysis/scripts/audit_frontend_page_difference.py`. The [manifest](evidence/audits/original-modern-frontend-page.json) retains baseline hashes, both main bodies and out-of-line regions, five retained switch targets, new sixth target and selected page-record bytes. Ends are exclusive. The original bytes at the distant region are raw comparison data, not an authenticated counterpart function.

The first five switch targets remain `{00441d11,00441d11,004421e0,004422d0,00442114}`. Modern adds target `00437820` for type 5. Original values above 4 bypass the switch and join the shared tail; original bytes after the five-entry table must not be interpreted as an admitted sixth case.

## Page record 75 changes representation

At `00555c08 = 00555758 + 75*16`:

| Version | Four DWORD fields |
|---|---|
| Supplied original | `{3, 470h, 475h, 0}` |
| Official Modern | `{5, 0053f7d4, 0053f7e0, 0}` |

Original type 3 follows the localized text-range branch. Modern's pointers resolve to **`ABOUT.QFS`** and **`cred`**. The [baseline resource inventory](original-modern-differences.md) records RCDATA `ABOUT.QFS`; the executable use site now connects that named data to a page renderer. Record index 75's actual runtime selection, navigation label and historical introduction remain separate questions.

## New type-5 mechanism

The branch reads selected record+4, calls resource helper `004f1f58`, and skips to the common tail on zero result. It passes the resulting pointer to size/query helper `004f2710`, checks for zero, allocates a temporary block through `004e1620` with EBX=16, and checks allocation. It then passes source and destination to `004f2620`. Existing analysis treats this as the unpack path; this audit does not validate arbitrary compressed payloads or infer a success result where the caller does not check one.

It looks up record+8 (`cred`) in the temporary object through `004ef1e0`, then reads unsigned shape width/height WORDs at +4/+6. There is no local null check between this shape lookup and those reads. Horizontal/vertical positions are formed as **logical right shifts of wrapped `(608-width)` and `(320-height)` by one**, then supplied with the shape to `004ef3f0`. This is not general signed division toward zero for oversized dimensions. The temporary block is released through `004e1890`, and control jumps to the common tail.

The preexisting main path creates a 608×320 intermediate raster; its allocation/setup, ordinary page arms and upload/destruction instructions remain byte-identical apart from the dispatch-bound byte. Shared tail deselects raster, uploads raster+20h using the incoming argument, destroys the raster and returns the saved result, under the previously documented destructor preservation contract. Identical instructions do not prove identical assets, helper implementations or visible output.

**Verified:** one-byte main-body delta, retained five cases, discontiguous new case, text-to-resource page-record change and resource/shape names. **Unresolved:** selected-index admission, resource/unpack/shape lifetime and failure contracts, payload geometry, actual displayed page and release attribution. No claim that every frontend text page was replaced or all resource-present paths render successfully.

Existing [detailed notes](detailed-analysis-notes.md) document the main text/shape branches. Their earlier phrase “Original table” in the discontiguous-body investigation referred to the then-current analyzed Modern program, not the supplied-original executable; the paired five-versus-six-case evidence here resolves that ambiguity.

## Resource lookup and declared allocation size

Modern resource loader `004f1f58..004f1f88` preserves ECX/EDX and accepts the resource name in EAX. It calls the baseline-resolved imports `FindResourceA` (`0053453c`) with literal type **10**, then `LoadResource` (`00534540`) and `LockResource` (`00534570`), using module handle global `009f3d48` for the first two APIs. Find/load failure returns zero; the lock result is returned directly. This is a verified API chain, not a DLL-name/string inference. Successful OS resource access is not exercised.

The manifest now retains the exact selected PE resource `10/ABOUT.QFS/0`: RVA `00645ad0`, **47,372 bytes**, SHA-256, and its first 32 bytes. Prefix `10 fb 0a 8d 28` selects the inspected size-reader branch at `004f26a0`: it accepts the type/signature bytes and extracts a three-byte big-endian length from bytes 2..4 using BSWAP/SHR. Here that value is **`0a8d28h = 691,496`**. Wrapper `004f2710` returns this nonzero result before its alternate format path. The page arm then requests that size through `004e1620` with pool selector 16.

These observations connect resource identity, raw compressed header and requested unpacked allocation. They do not validate every compressed command, verify actual produced byte count, establish the `cred` directory entry or its dimensions, or prove allocation/decompression succeeds. The size helper takes a pointer, not an explicit resource-length argument, and this path does not call SizeofResource before parsing. The actual inspected payload is long enough for these header reads; arbitrary resource safety is not inferred.

Next: inspect the unpack/shape-directory contracts or reuse a qualified offline decoder if one becomes available. No new decoder or target execution was used for this checkpoint, and payload bytes were not modified.

## Retained unpack and shape-directory machinery

The paired audit now verifies byte identity of these complete recorded bodies/ranges:

| Entry / range | Exclusive end | Role |
|---|---|---|
| `004ef1e0` | `004ef26f` | Find shape by four-byte tag |
| `004f2620` | `004f269f` | Unpack wrapper with diagnostic/failure policy |
| `004f2560` | `004f261b` | Format dispatcher |
| `005102a4` | `005102ef` | Decoder body range 1 |
| `005102f0` | `005103ff` | Decoder body range 2 |
| `00510400` | `00510416` | Decoder body range 3 |

The last three are the existing Ghidra function inventory's ranges for `DecodePackedBackreferenceData` at `005102a4`. Gaps are not silently included as function bytes. This is a comparison of retained code, not a proof of valid decoding for every input.

For inspected payload prefix `10 fb`, the format dispatcher accepts byte1=fb and masked byte0=10, then calls `005102a4` at `004f25ee`, passing source EAX and caller-supplied destination EDX. The outer wrapper returns the dispatch result unless its zero-result diagnostic policy is activated. The page arm does not test that return before proceeding to shape lookup. Diagnostic helper `00401010` is not assumed to return or terminate universally.

Shape lookup `004ef1e0` reads a directory count from object+8, compares the requested four-byte tag against eight-byte entries beginning at object+10h, and on a match returns `object + relativeOffset` from the matched entry+4. Missing-tag handling can invoke diagnostics under `0056440c`, then returns zero on a normal returning failure path. The caller reads shape dimensions without a local zero-result guard. Directory count/offset bounds are trusted in this helper; it is not a length-checked container parser.

Thus Modern's new resource-page route reuses retained unpack/shape machinery for an added payload and record representation. This narrows the code delta but does not establish allocation bounds across the decoder, actual expanded bytes, presence of `cred`, visible output or equivalent behavior under every failure policy. Remaining next evidence is offline payload validation and runtime selection/rendering within the stated scope; neither was performed here.

## Page-table scheduling and text consolidation

The paired manifest now records the last two page records, sentinel and full table-span hash. In **both** binaries, the first record whose +4 field is zero is index **76**; indices 0..75 therefore form the observed sentinel-scanned page set. This is a file-backed table observation, not an invariant against runtime mutation.

| Record | Original | Modern |
|---:|---|---|
| 74 | Type 3, localized inclusive range `46ah..46eh` (1130..1134) | Type 3, range `46ah..475h` (1130..1141) |
| 75 | Type 3, localized inclusive range `470h..475h` (1136..1141) | Type 5, `ABOUT.QFS` / `cred` |
| 76 | Zero sentinel | Zero sentinel |

Modern thus extends the preceding text page and repurposes the last page slot; it does **not** simply append a 77th page. The new inclusive record-74 range also includes ID `46fh` (1135), which was between the two original ranges. Its actual text must be inspected before describing the visual effect of that consolidation.

Helper `0044240c` scans the +4 sentinel field from index zero and returns the last nonzero-field index. Reset `00442428` calls it, stores the result into both `00555c34` and selected index `00555c28`, clears state `005f40c0`, stores literal 63 to `00555c30` and returns. With the inspected table unchanged, this computes **75** and selects Modern's resource record. This connects data layout to a selection producer; the reset caller, subsequent state machine and displayed pixels are not exercised here.

### The credits resource page is already present in 1.0.0

The archived 1.0.0 `nfs3.exe` (SHA-256 `988fbf599af256d1486bef967959893c6b26c9fa8ed21b76310bbb7798b4d9df`) already extends record 74 to text IDs `046a..0475` and replaces record 75 with `{5, 200, "cred", 0}`. The dispatch limit at `00441d03` is already 5. Its sixth switch target is `0041d7c8`, where the code reads the selected record's +4 field, calls `004b55d8`, and then uses the unpack and shape-lookup helpers `004f2620` and `004ef1e0`. The PE resource tree contains type 10, numeric ID 200, language 0, with a 49,862-byte payload (SHA-256 `078e2b0f9a4a435f8f7518bbd248480865816e9e079bb410b02ad59f57285977`). Final 1.6.1 uses the named `ABOUT.QFS` resource and a different switch target as described above.

This dates the type-5 credits-page change in MP100-047 to the first retained Modern release. Navigation, payload decoding and displayed content remain unverified.

### The resource reference becomes a name in 1.4.0

All twelve retained releases keep type 5 and shape tag `cred` in record 75. At the 1.3.1 → 1.4.0 boundary, record +4 changes from numeric resource ID 200 to a pointer to `ABOUT.QFS`, and record +8 changes from the inline four-byte tag to a pointer to the same tag. The PE resource directory switches to the named entry at the same boundary. The dispatch target moves separately.

| Releases | Sixth dispatch target | Resource key | Tag storage |
|---|---|---|---|
| 1.0.0–1.2.0 | `0041d7c8` | `200` | Inline |
| 1.3.0–1.3.1 | `0040fed0` | `200` | Inline |
| 1.4.0–1.5.2 | `0040fed0` | `ABOUT.QFS` | Pointer |
| 1.5.3–1.6.1 | `00437820` | `ABOUT.QFS` | Pointer |

The rendering arm at `0040fed0` consumes both representations directly. In 1.3.1 and 1.4.0, `0040fed8` loads record +4 into EAX. The respective wrappers at `004f1ea0` and `004f1f04` pass EAX unchanged as the identifier to `FindResourceA` with type 10, then use `LoadResource` and `LockResource`. The imports resolve to the same three slots in both executables. For shape lookup, `0040ff26` changes from LEA to MOV: 1.3.1 passes the address of record +8, where the inline tag resides, while 1.4.0 passes the pointer stored in that field. Both call `004ef1e0` with the unpacked shape object in EAX and the tag address in EDX. The call to the allocator at `0040ff06` also receives a different EAX operand, whose wider allocator context is outside this comparison.

### 1.5.3 relocates the type-5 rendering arm

The complete arm moves from `0040fed0..0040ff66` in 1.5.2 to `00437820..004378b6` in 1.5.3. Disassembly resolves ten direct calls or conditional branches and the terminal jump. The three conditional exits and the terminal jump still reach `004421b8`. Six of the seven calls retain their absolute targets, covering size lookup, allocation, unpacking, shape lookup, drawing and cleanup. The resource-loader call moves from `004f1f64` to `004f1f58`; those 48-byte wrappers are byte-identical (SHA-256 `5cbc7314ba5bccd0b50de883c5d98267abfa577ea418cdcaa4c5b93f26786018`).

The 150-byte arms match after zeroing only the four-byte relative displacements at offsets `0f, 17, 1e, 26, 37, 3f, 4a, 5f, 86, 8d, 92` (hex), giving SHA-256 `9f545db1d1ad90fe235eb80594153ba26d663a4db8b25a421266a076509b7113`. This establishes the relocation and the same local instruction sequence, including centring against the same two constants. Changes inside the other callees and the effects of the changed resource data are outside that check.

Each release has a distinct embedded payload SHA-256. At the naming boundary, the stored payload changes from 49,893 bytes (SHA-256 `8aa8e7f7627eafa5539880c351e759d4a2814c3d40fc7f356208640bac042288`) to 50,747 bytes (SHA-256 `173129df320dd8004752b848ade5f268680fafbdfc8055ea7685b6d8c8025a16`). The payloads were compared as stored, so differences in decoded artwork remain unresolved.

To reproduce, extract `nfs3.exe` from each retained archive with `7z x -so`. Read four little-endian DWORDs at VA `00555c08` and the sixth dispatch entry at `00441ca4`. Subtract the image base for RVA reads, including when resolving the name and tag pointers. Hash each referenced resource's data under PE type 10, language 0.

## Installed text range: blank separator and row positions

The [credits text inventory](evidence/inventories/installed-credits-text-range.json) reopens the six installed and twelve case-distinct local backup language files. It records full-file hashes and per-entry offsets, lengths and content hashes for IDs `46ah..475h`, validating NUL termination within each file. ID **46fh (1135) is empty in all 18 files**. This is installed-data evidence, not authenticated original/official patch provenance or actual language selection.

The paired main-body identity already covers the type-3 loop at `004422d0..0044236c`. It starts row coordinate at 20, visits the selected inclusive ID range, submits text/shadow calls, and advances by 20 per entry without a local empty-string skip. Therefore the inspected Modern record 74 describes **12 row positions, 20..240**, with the empty ID1135 at row **120**. The former second-page range IDs1136..1141 now occupies rows **140..240**. Original record74 described five rows20..100, and original record75 described six rows20..120 separately.

These positions follow from retained instructions and the changed record values. They establish a blank separator and regrouping for the inspected labels, not font metrics, clipping acceptance, actual glyph submissions or visible page appearance. Whether every text row contains other formatting/resource dependencies remains outside this length/hash inventory.

Reproduce with `python3 analysis/scripts/inventory_credits_text_range.py --game-dir '<installed game directory>'`. The script does not copy complete credit strings into the report, alter assets or execute target code. This closes the newly included ID1135-content question within the installed scope; About payload decoding and runtime page selection remain pending.

## Ordinary Credits Next/Previous: removed conditional text-page skip

The expanded audit retains complete original/Modern Next bodies `00442370..004423d3`, original Previous `004423e0..00442448`, Modern Previous `004423e0..0044240c`, and both initializer prefixes `00442850..00442908`. These counterpart relationships are established by the retained `next`/`previous` item callback assignments at `004428ea` and `00442901`, not by address proximity alone. The [conditional named-arrow dispatch](original-modern-credits-panorama.md#conditional-leftright-to-panorama-callback-chain) can reach these same ordinary buttons when its admission conditions hold.

Both versions only change page selection when state `005f40c0 == 4`; each callback returns zero even when that gate rejects input. Next increments selected index `00555c28`, wraps to zero when the candidate record's +4 field is zero, and sets state2. Previous decrements nonzero indices or wraps zero to the last sentinel-scanned page, then sets state3.

Original adds a special filter after Next's ordinary increment/wrap: call predicate `00439ce0`, and if it returns zero and the selected record's +4 DWORD equals **`046ah`**, increment the index again. Previous has the corresponding filter after decrementing a **nonzero** index: on the same predicate/field condition, decrement again. Its zero-to-last-page wrap branch does not apply that filter. These instructions concern record+4, not a generic test of a page type or every localized string.

Modern Next replaces the original filter at `004423a0..004423c3` with `JMP 004423c3` plus 33 NOP bytes, asserted by the script. Modern Previous is rewritten without that predicate/skip. Therefore final Modern navigation no longer uses this local conditional exclusion of record74, whose +4 field is `046ah`. This complements the established text consolidation: Modern record74 covers `046ah..0475h`, and record75 is the About resource.

Retained 1.0.0 already removes both navigation checks. Next has the jump and padding above, and Previous at `004423e0..0044240c` uses only the decrement or sentinel-scan wrap before storing the new page. The original predicate body `00439ce0..00439d12` remains byte-identical in 1.0.0. The [model-presence analysis](#shared-presence-consumer-background-resource-substitution) traces the predicate to a registry lookup for model key `0x25` and explains a separate caller that still uses it. The installed metadata identifies key `0x25` as the Ford Falcon GT, as shown below. The original navigation result still depends on which models are loaded.

## Initial selection differs as well

Original initializer `00442850` explicitly writes page index `00555c28=0` and cached page `00555c34=0`, clears state and stores speed63. Modern's corresponding prefix calls reset `00442428`, which scans to and selects last index75 with the inspected table. The following `next`/`previous` callback assignments remain at the same locations. Thus, with unchanged table data and ordinary admitted initialization, the initial selected record changes from page0 to Modern's About record75. This is a selection producer; later mutations, animation state, resource loading and actual displayed pixels remain unobserved.

### Credits text start depends on model presence from 1.5.3

The initializer window `00442865..00442888` in 1.5.2 calls Reset with no model check. In 1.5.3, it first calls `00439ce0` to look up key `0x25`. A failed lookup writes `0x470` to `00555bfc` before Reset. That cell is record74's text-start field at +4. Its file-backed value is `0x46a` in both builds, and its end field stays `0x475`. The write therefore skips six text indices within the same record. A successful lookup skips the write, so this branch does not restore the file-backed value on a later successful call. Final 1.6.1 retains the write and uses the two-key predicate at `00439d00` instead.

This is a text-range change. The initializer still calls Reset on either branch, and the tested write does not alter the scan's nonzero sentinel condition. Reproduce by disassembling the initializer window and reading record74 at `00555bf8` from each EXE. The displayed lines and any later restoration of the start field remain unverified.

The six installed language files match their hashes in the [Credits text inventory](evidence/inventories/installed-credits-text-range.json). Reading the skipped indices from those files identifies the content:

| Skipped IDs | Installed content |
|---|---|
| 1130–1131 | Holden Special Vehicles trademark notice in all six languages. |
| 1132 and 1135 | Blank in all six. |
| 1133–1134 | Ford Falcon GT licensing notice in English, French, Italian and Swedish. Blank in German and Spanish. |

The shortened range leaves IDs 1136–1141. The text loop starts those rows at positions 20–120 instead of 140–240. These content and position checks use the current installed files and decoded loop. The language selected during play and the visible result remain untested.

## More button: retained route, changed authored position

The expanded manifest also hash-checks official `credits.mnu` against its pinned archive and records the selected uppercase backup's More button:

| Field | Local uppercase backup | Official final asset |
|---|---|---|
| `codelink` | `More` | `More` |
| `nextmenu` | `credits1` | `credits1` |
| `text` | `kTextMore` | `kTextMore` |
| `buttontype` | `simple` | `simple` |
| `x`, `y` | 483, 411 | 510, 456 |
| `priority` | 6 | 6 |

This supplies **partial static support for MP140-023**: a concrete repositioning of the existing More control while retaining its authored panorama destination. “Noticeable” is a visual claim requiring rendering/interaction evidence; a coordinate delta alone does not prove readability, visibility or successful activation. The selected backup is not authenticated retail provenance, and introduction in v1.4.0 remains unverified.

For C reconstruction, preserve selected-index/state gating and version-specific skip/reset rules separately from renderer and asset changes. Testing only the resource renderer would miss changed page ordering and initial selection. Future comparisons should cover state4 versus other states, indices0/73/74/75, predicate0/1 in original, missing controls and table/resource failure; this audit executes none of them.

## Presence predicate follow-up: one selector becomes two

The [model-presence audit](evidence/audits/original-modern-model-presence.json), reproduced by `python3 analysis/scripts/audit_model_presence_difference.py`, resolves part of the earlier predicate dependency. Paired direct call **`00427142`** targets original **`00439ce0`**, but Modern **`00439d00`**. Original supplies fixed selector **`0x25`** to key constructor `00438ad0`, searches through `00439990`, and normalizes result−1 to0, anything else to1.

Modern factors that operation into parameterized **`00439cd4..00439cfd`**: incoming EAX becomes the selector; a16-byte local receives the constructed key; search result−1 returns0 and other results return1. Wrapper **`00439d00..00439d19`** first tests selector`0x25`; only on success does it test`0x26`. Its result therefore requires both to be present. The new parameterized predicate is distinct from the two-selector wrapper; they must not be reconstructed as interchangeable interfaces.

Complete key-constructor **`00438ad0..00438aed`** and search **`00439990..004399e4`** bodies are byte-identical in this pair. The constructor clears16 bytes and writes the selector to the first DWORD. The search iterates entries through `00438a80`/`00438aa0`, comparing all16 key bytes with entry+`0x31c`; it returns an index on equality and−1 at list exhaustion. The lower-level list accessors, loaded records and initialization invariants are not established by these local bodies. No human-readable car/resource identities are assigned to selectors`0x25/0x26` from their numbers alone.

This is a confirmed static strengthening of the shared presence policy from one key to two. It complements, but does not reverse, the earlier finding that original navigation callbacks’ predicate filters were removed. The shared caller’s complete branch effect, other Modern consumers, actual installed model presence and historical release attribution remain follow-up work. No resource lookup or game instruction was executed.

## Shared presence consumer: background resource substitution

The audit now retains the complete paired **`004270c0..00427182`**, named `UpdateCarSelectionBackgroundResources` in the saved analysis. All byte differences in that body are confined to the call operand at **`00427143..00427147`**: original calls the one-key predicate, Modern the two-key wrapper. The surrounding resource-name mutation and assignments are retained.

At **`00427126`**, both versions load the low byte of selector **`006fd4d4`**, add ASCII`0`, and store it into character3 of the writable file-backed string **`00537090`**, initially **`opp1.qfs`**. They also compare the complete selector DWORD with3. Only for exactly3 does the predicate run; a nonzero result replaces that character with ASCII`4` at **`0042714b`**. Hence that branch chooses **`opp3.qfs`** when the predicate fails and **`opp4.qfs`** when it succeeds.

The same string pointer is then published into record+`0x40` at **`00427164`** and **`00427179`**, alongside retained WORD layout/resource fields. This establishes resource-name selection, not successful loading or what the images depict. For other selector values, low-byte addition can wrap and need not produce a decimal digit; no global range guarantee is inferred from this caller.

Across all twelve retained Modern EXEs, the call at `00427142` targets the one-key predicate at `00439ce0` through 1.5.3. In 1.6.0 and 1.6.1 it targets `00439d00`, where the wrapper checks `0x25` followed by `0x26`. To repeat the release check, extract `nfs3.exe` from each archive, resolve the relative call at `00427142`, and disassemble the destination. The 1.6.0 boundary applies to the background resource choice. Both Credits navigation callbacks had already dropped their lookup in 1.0.0.

For otherwise equal registry contents containing key`0x25` but missing`0x26`, original therefore selects `opp4.qfs` while Modern selects `opp3.qfs` on the selector3 path. If both keys exist, both select `opp4.qfs`; if key`0x25` is absent, both retain `opp3.qfs`. This conditional consequence follows statically from the paired bodies. Both named files exist in the inspected installation and decode to distinct assets, as detailed below. Actual loading and rendering remain untested.

### Model keys in the installed car archives

The [hashed car inventory](evidence/inventories/installed-car-selector-categories.json) records the 16-byte identifiers at `FEDATA+0x18`. The existing [inventory parser](scripts/inventory_car_selector_categories.py) reproduces the matches from the installed archives. Each listed identifier is the indicated little-endian DWORD followed by twelve zero bytes. All six inventoried language members for each archive agree. Reading the NUL-terminated English name from the same member gives:

| Key | Archive under `GAMEDATA/CARMODEL` | Name in `fedata.eng` |
|---|---|---|
| `0x25` | `FFAL/CAR.VIV` | Ford Falcon GT at `+0xde` |
| `0x26` | `HGTS/CAR.VIV` | HSV VT GTS at `+0xda` |
| `0x1a` | `LSTM/car.viv` | Lister Storm at `+0xdc` |
| `0x1b` | `SR42/car.viv` | Spectre R42 at `+0xdb` |

This identifies the exact keys in the inspected installation. Registry admission and alternate car packs remain outside this check.

### Installed opponent-selection backgrounds

Both files exist under active `FEDATA/ART`. Each matches its corresponding file under the local `fedata_org/art` backup byte for byte. The existing [RefPack decoder](scripts/decode_logo_refpack.py) expands each file to a 684,544-byte `SHPI` container.

| File | Compressed bytes | Decoded SHA-256 |
|---|---:|---|
| `OPP3.QFS` | 172,527 | `9bb9ce8553228ccdcc84aa66121edb6d694326166fa22a0a1fc8824cb8f11b68` |
| `OPP4.QFS` | 182,276 | `adbfa56a6c9dab32fb1dfe3cfc3df81e9fdb98a6692a225b07bf1bff6a2372d5` |

Both directories name `crbg` at offset `0x20` (503×480) and `cmsk` at `0x75e70` (210×480). The 16-byte shape headers agree, but 207,257 bytes differ in the first entry's range and 8,810 in the second (through container end). These are byte counts for entry ranges. The executable's filename choice can select different decoded data even with the same installed asset set. Which pixels are ultimately displayed remains untested.

## Additional Modern consumer: logo-table model filtering

The same audit now retains complete Modern **`004a4374..004a443f`**, a separate consumer of parameterized predicate `00439cd4`. It clears output count **`007a1b90`**, returns early when BYTE `007a3a58` intersects mask6, and constructs a path from **`007a2db4`** plus literal **`logos.qfs`** at `0053cf0c`. Exact effective directory and archive loading success remain outside this local finding.

For each admitted archive entry, it obtains data through `004f24e0`, checks DWORD magic **`0x4c42544c`** (bytes `LTBL`), prepares a resource identifier through `004d6070`, reads a DWORD record count, and walks records containing a model key followed by two DWORD payloads. A zero key bypasses the presence lookup. A nonzero key is passed to **`00439cd4`**; only a nonzero result takes the ordinary output-copy route. Output at **`0066133c`** consists of the prepared identifier and the two payload DWORDs; output count increments and an unsigned comparison against30 stops further ordinary output admission.

A rejected-key route skips both payload DWORDs and executes `LOOP` at **`004a4415`**. When the decremented count remains nonzero it retries another key. **When that count becomes zero, execution falls through to `004a4417`**, the output-copy route, with the source already advanced past the rejected record. There is no intervening jump to the next archive entry. The subsequent `LOOP` at `004a442c` can then decrement zero to`0xffffffff` unless the output-count cap takes its exit. This is an observed conditional control-flow boundary, not a tested malformed-input case or an established actual asset defect. Asset record ordering, trailing storage and normal initialization must be checked before claiming a runtime failure.

The code establishes model-dependent logo admission and a30-entry stop check on the ordinary copy path. The installed metadata above identifies the four nonzero keys used by the official archive. The loader trace establishes only the consumed fields and local stop check. The original executable’s legacy logo route and Modern’s rendered animation remain separate comparisons. No release-note item is promoted solely from the archive filename or nearby manufacturer claims.

### The per-logo registry filter first appears in 1.6.0

In 1.5.2 and 1.5.3, the entry at `004a4390` first checks capability mask `0x06` at `007a3a58`. If admitted, it requests `logo.qfs` and sets its working count to 6 when that load succeeds. It publishes the final count at `007a1abc` on exit. In 1.5.2 it immediately tries `logo2.qfs`, raising the count to 8 on success. Version 1.5.3 inserts a call to the one-key predicate `00439ce0` at `004a43b1` before the second request. If key `0x25` is absent, it skips `logo2.qfs` and still publishes 6. If the key is present, the second load can still fail, also leaving 6. Both builds publish 0 if the initial gate blocks or the first load fails.

Reproduce by disassembling `004a4390..004a43ce` in 1.5.2 and `004a4390..004a43d7` in 1.5.3, and reading the strings at `0053cf28` and `0053cf34`. This establishes a new dependency on a registered model key for the optional second logo resource. The display result and installed key availability remain untested.

Across the twelve retained Modern executables, the call at `00460489` targets `004a4390` through 1.5.3 and `004a4374` starting in 1.6.0. The latter loader calls the single-key registry predicate at `004a440a` for each nonzero model key, independently of the car-selection background's two-key wrapper. Its record-loop span `004a4400..004a442e` is byte-identical in 1.6.0 and 1.6.1 (SHA-256 `17bb44e6fc520034385648d902f0f4dd6ada5dfab03202b5a7e3897f6017258a`). This includes the terminal-rejection fall-through described above.

Across the full 203-byte loader, 1.6.0 and 1.6.1 differ at only two bytes, `004a4396` and `004a43a0`. These are the displacements of the two path-copy calls, which retarget from `004f939c` to `004f93b8`. The 13-byte helper bodies at those respective addresses match. They copy the directory and then the filename through NUL, leaving the destination at the terminator between calls. The capability check, file admission, record loop and cleanup instructions are unchanged across that pair. Archive listings for 1.5.2 and 1.5.3 contain none of `logo.qfs`, `logo2.qfs` or `logos.qfs`, so those patch packages alone do not establish what was present in an installed game.

Both release packages contain the same `fedata/art/logos.qfs` (SHA-256 `af45f1f6fff4fc6a9e2681c96c87fdcde2629fb490b2f511725ea97e7cad1a30`). Reproduce by resolving the relative call in each archived executable, comparing the loop span and hashing the exact archive member. The ordinary route checks the Ford Falcon GT and HSV VT GTS records separately when their keys occur in the table. Actual slideshow output remains untested.

## Official logo asset: conditional trailing records exist

The audit now extracts `fedata/art/logos.qfs` directly from the hash-pinned official archive and decodes its `10fb` RefPack stream with maintained `decode_logo_refpack.py`. It checks the declared output length, back-reference bounds and final size, retaining packed/decoded SHA-256 hashes. Decoded output is524516 bytes with an `SHPI` header. A bounded magic scan finds two `LTBL` blocks:

| Decoded offset | Record count | Model-key sequence |
|---|---:|---|
| `0x40038` | 6 | `0,0,0,0,0,0` |
| `0x800a0` | 5 | `0,37,38,26,27` decimal (`0,25h,26h,1ah,1bh`) |

All record payload DWORDs are retained in the manifest. This is a decoded-asset scan, not a complete proof of how every archive-entry helper finds metadata; the consumer linkage through `004f24e0` still needs a separate field/layout audit. The two nonzero selectors used by the shared background predicate,37/38, also occur in the second block, and correspond to the Ford Falcon GT and HSV VT GTS in the inspected car archives.

The second block ends with conditional key 27 (Spectre R42 in the inspected metadata). Therefore the previously documented final-record rejection case is relevant to this asset’s actual ordering **if** that block reaches the loader and key27 is absent from the runtime registry. This does not establish that either condition occurs in normal play, nor that a visible failure results. It narrows the next check to metadata extraction and registry population, rather than assuming all official tables end with unconditional admission. No game/resource code was executed; decoding ran only on inert asset bytes.

## Logo metadata accessor linkage

The expanded audit retains complete Modern **`004f24e0..004f255e`**, plus indexed-entry accessor `004ea658..004ea665`. The decoded `SHPI` directory has entries `0000` at offset`0x20` and `0001` at`0x40088`. Both begin with DWORD **`0x0400107d`**: low byte type`0x7d`, upper24-bit displacement`0x40010`. The official executable’s file-backed type-validity lookup at `00566d54+0x7d` is nonzero (`0x20`).

For this positive displacement, the accessor’s `SAR8` and pointer addition lead to **`0x40030`** and **`0x80098`**, respectively. Each destination starts with type`0x6f`; that case returns destination+8, exactly **`0x40038`** / **`0x800a0`**, the two previously decoded `LTBL` locations. These exact offsets and headers are retained in the manifest. This resolves the prior uncertainty about the table locations’ correspondence to the inspected metadata accessor; they are not merely unrelated magic-string hits.

The accessor’s more general chain traversal, signed displacements and diagnostic path are not converted into a complete validated archive parser here. These two known entries have positive in-range displacements; arbitrary files may differ. Nor does this structural linkage prove the runtime path loads this archive, that the preparation helper leaves all loop registers as expected, or which model keys are registered. Those remaining conditions still separate the observed final-record fall-through from a demonstrated game failure.

## Logo preparation boundary: cursor restored, identifier not checked

The audit retains complete Modern **`004d6070..004d6109`**, previously researched as `AllocateAndUploadConvertedShape`. Its prologue saves ESI/EDI/EBP, and the shared normal epilogue restores them. The logo loader’s ESI table cursor and EDI output cursor therefore survive this helper’s normal return, subject to its callees returning with valid stack state. ECX is not generally preserved, but the loader overwrites it with the table record count immediately afterward; its subsequent loop does not require the incoming zero to survive.

The logo caller supplies a local output cell in EAX, image-entry pointer in EDX, EBX=`0x100`, ECX=0. The helper prepares a converted shape, invokes renderer slot **`009ef968`**, stores that slot’s EAX result into the supplied output cell at **`004d60e5`**, and calls slot **`009ef964`** only when the stored result is nonzero. It then frees the temporary converted buffer and returns local−`0x14` in EAX, rather than a locally normalized upload-success Boolean.

The logo loader neither tests that returned EAX nor rejects a zero identifier in its output cell before walking/copying admitted records. This closes the normal-return cursor-preservation question, while exposing a separate unchecked renderer-result boundary. Complete conversion/allocation failure contracts, renderer callback ABI and actual identifier semantics remain unresolved. No upload or allocation was executed, and no actual failure is claimed.

## Original loader counterpart: one named image becomes metadata-driven output

Paired caller span **`00460478..0046048e`** compares a widget field with literal **`texteffects`** (`0053a970`) through `004429c0`. Its conditional call at **`00460489`** targets original **`004a4390`** versus Modern **`004a4374`**. This establishes the loader correspondence by a shared consumer, rather than by assuming equal entry addresses.

Complete original loader **`004a4390..004a440d`** formats `%s%s` using base path **`007a2db4`** and original literal **`logo.qfs`** at `0053cf0c`, loads through `004956f0`, and obtains named entry **`logo`** (`0053cf20`) through `004ef1e0`. It invokes the shared conversion/upload helper `004d6070` with destination **`007a1b94`**, EBX256 and ECX3 when BYTE `007a3a58` bit1 is set, otherwise ECX0; then frees the loaded allocation. This body has no `LTBL` record scan or model-presence filter.

Modern changes the source literal at the same data address to **`logos.qfs`**, clears a list count, gates mask6, and builds per-logo12-byte records as described above. The separate count6 assignment seen in original `004a40cd` belongs to animation/update code, not this loader’s initialization, and must not be conflated with an archive record count derived here.

Thus the evidenced change is from one named uploaded image to a metadata-driven, model-filtered output list at the paired `texteffects` call site. Complete original draw selection, final Modern rendering, manufacturer identities and historical intermediate-release transitions remain unresolved. The retained strings and both complete loader bodies make this comparison reproducible without executing either game.

## Logo output consumer: packed payload fields reach draw preparation

Modern consumer span **`004a457b..004a45bf`** reads a selected index from **`007a1b38 + 4*slot`**, multiplies it by12 and adds output base **`0066133c`**. Record DWORD0 becomes EAX, the uploaded identifier. Record+4/+6/+8/+10 are each zero-extended WORDs: +4 enters ECX, while +6/+8/+10 are pushed as stack arguments. Scale comes from **`007a1b60 + 4*slot`**; a preceding integer expression forms a high-byte colour component combined with low24 bits`0xffffff`. Placement arrives through EDX/EBX before the call to **`004d7d90`** at `004a45b9`.

The audit retains the draw helper prefix **`004d7d90..004d7dc7`**. With its saved-register frame, stack offsets+`0x14`/+`0x18` correspond to record WORDs+8/+10. It loads them with signed32-bit `FILD` after the caller’s unsigned-WORD extension, multiplies them by the passed binary32 scale and retains binary32 copies. Their use is therefore consistent with horizontal/vertical extents; the first two WORDs are separate drawing inputs, not additional model keys. The manifest now decodes all four payload WORDs alongside the raw DWORDs.

This links the constructed12-byte list to draw preparation without claiming complete rendering. The selected-index producer, bounds, final texture-coordinate units, helper tail, renderer submission, scale/colour validity and actual visible manufacturers remain unresolved. Only the retained prefix is audited here; it is not presented as a complete function or a verified portable-C interface.

## Logo index producer and empty-list admission

Modern **`004a444c`** checks **`007a1b90==0`** at `004a4452` and jumps to its exit before the inspected slot initialization/update loops. Two direct calls to index producer `004a40c0` occur within those loops at **`004a4473`** and **`004a44be`**. This establishes an empty-list guard in that consumer; it does not prove the count cannot change concurrently or that no other indirect caller exists.

The ordinary producer path **`004a4337..004a4359`** zero-extends the byte at `00552938 + BYTE(0057126b)`, sign-extends EAX with CDQ, divides by DWORD **`007a1b90`**, and stores the remainder into **`007a1b38 + 4*slot`**. It increments the byte cursor with8-bit wrap. For a stable positive count and an unsigned-byte numerator, the stored remainder is in `[0,count-1]`. The producer itself has no zero-divisor guard; its observed caller supplies that admission check. Original’s corresponding ordinary path also divides by `007a1b90`, but its producer writes count6 at `004a40cd`; Modern removes that fixed-count write and uses the loader-populated count.

Slot9 follows a distinct sequence at **`004a40dc..004a40f7`**: it first stores the old DWORD **`0055e984`** directly as the selected index, then increments that value, uses signed IDIV by the count and stores the remainder back to `0055e984`. The modulo therefore constrains the **next** sequence value, not the index already published on this call. Valid initialization, prior nonnegative values and count changes matter; a universal selected-index bound is not established for that branch. Original uses fixed divisor6 there; Modern uses the current count.

These findings explain how the new dynamic logo list affects index selection and why an empty loaded list does not automatically imply a divide-by-zero in the inspected draw consumer. The count lifecycle, first slot9 seed, indirect callers and concurrent reloads remain unresolved. No division, animation or renderer call was executed.

### Both logo selection paths start using a loader-provided count in 1.5.0

The ordinary-slot path at `004a4337..004a4365` is byte-identical in the hosted original and the six Modern releases through 1.4.0. In 1.5.0–1.5.3, exactly two bytes change in that 46-byte span, at `004a434b..004a434d`, redirecting the divisor load from `007a1b90` to `007a1abc`. In 1.6.0–1.6.1, the rewritten path divides by the atlas count at `007a1b90` and stores the slot index before incrementing the shared byte cursor. The earlier path increments and stores the cursor before storing the slot index. Both compute the same remainder and advance the cursor once when supplied the same stable positive count and table byte. The ordering difference is verified statically.

In retained 1.4.0, the producer writes literal six to `007a1b90` at `004a40cd`, and slot 9 divides the incremented sequence by a separate literal six at `004a40eb..004a40f7`. Version 1.5.0 replaces the count store with NOPs and, in the slot 9 branch, loads the divisor from `007a1abc` at `004a40ea`. The 1.5.3 executable still uses that address. Version 1.6.0 changes the operand to `007a1b90`, which now holds the atlas loader's count. In all four checked builds, the producer publishes the old sequence to the slot at `004a40e1` and stores the new remainder at `004a4114`. The old sequence therefore reaches the slot before any wrap against the newly loaded count. Reload scheduling remains unresolved.

The 256 file-backed bytes at `00552938..00552a38` match in the hosted original and all twelve Modern executables (SHA-256 `346257c5ba953ee12682ba73e839437b239f4052267f2730178ebc405d3728ca`). Extract each archived EXE, map that VA span to file bytes, and count distinct byte values to reproduce the check. The table contains each value from 0 through 255 exactly once. For a stable six-logo count and one full cursor cycle through the unchanged table, indices 0–3 occur 43 times each and indices 4–5 occur 42 times each. An eight-logo count gives 32 selections per index. These are counts for the ordinary selection path over 256 calls. Slot 9 uses its own sequence, and animation timing and other cursor writers can affect the observed mix of logos.

## First animation state versus later reloads

The audit verifies **file-backed** initial values, including PE file offsets, in both executable baselines: sequence **`0055e984=0`** and animation sentinel **`0055e95c=-1`**. These are actual initialized bytes, not values guessed from a zero-filled virtual section. The consumer’s sentinel test at `004a445f` selects its initialization loop when the first slot remains−1.

The ordinary selector's byte cursor `0057126b` has different storage from the slot 9 counter. In the hosted original and all twelve Modern PE headers, it falls inside the declared `.bss` extent. That section has raw pointer zero and characteristics `c0000080` (writable uninitialized data). The cursor is loader-zeroed. A generic RVA-to-file read that treats the nonzero section size as file-backed would incorrectly pull a byte from the start of the executable. The [race loading artwork selector](detailed-analysis-notes.md#loading-artwork-selection-and-rendering-00494fa0) also uses this wrapping cursor, so the first logo call's cursor value depends on preceding consumers.

The entire 74-byte initialization loop at `004a445f..004a44a9` is byte-identical in the hosted original and all twelve Modern executables (SHA-256 `2abb3c5f557e3969cf72efcb26d6bb62bd20b5a042d2d8d0d07c95942876025f`). Once the preceding eligibility checks admit the draw, the loop runs only if `0055e95c` is still `-1`. It calls `004a40c0` once for each slot 0–9 and then overwrites two producer outputs in slots 0–8 using `004a4060`. Slot 9 skips the overwrites. The loop survives the atlas upgrade, while its preceding gates and the producer it calls change. Equal loop bytes establish the retained initialization sequence, with first eligibility and helper results dependent on the release and runtime state.

The 68-byte helper `004a4060..004a40a4` also matches across all thirteen executables (SHA-256 `cb797ad6c6e5fe5bc0da56b85225f305c6de28d73699919d25143f0ed7e700bf`). It orders the signed bounds from EAX and EDX, reads the next byte from the shared table, advances cursor `0057126b` once, and returns the lower bound plus the remainder modulo the inclusive range width. The two fixed initialization calls request ranges 150–640 and 0–450. Both widths exceed 256, so their actual output ranges are 150–405 and 0–255. These are offsets applied to successive table bytes, with the exact initial positions dependent on the cursor and preceding producer calls.

With a stable positive loaded count and that initial counter, slot9 publishes index0 on its first producer call, then calculates the next sequence value modulo the count. This resolves the initial seed for that bounded case. It does not establish that the initial bytes remain unchanged until first use, that initialization runs exactly once, or that reloading a shorter list resets the sequence.

The decoded direct-reference search locates a load at `004a40dc` and store at `004a4114` for `0055e984`; this is a locator result, not proof that no indirect/bulk write exists. The retained logo loader clears output count but contains no explicit reset of that sequence cell. A prior index valid for a longer list can therefore require additional reset/order guarantees after list shrinkage; the preceding modulo constrains the next value only. No reload failure or out-of-range draw was observed.

## Animation producer: retained scaling, changed slot9 state constants

The audit now retains complete producer bodies: original **`004a40c0..004a4386`**, Modern **`004a40c0..004a4371`**. This avoids treating a Modern-shortened body as the original boundary. Other branches exist in these complete captures; the findings below concern the inspected slot9 and final-scale paths only.

At their corresponding final scale step, both load binary32 **`007a1b60 + 4*slot`**, multiply by the same file-backed binary64 constant **`0053cf04=0.8`**, and store binary32 to that same cell. Original additionally duplicates ST0 with `FLD ST(0)` and uses `FSTP ST(1)` before the final store; Modern performs the multiply/store directly. For ordinary finite values under equal x87 state, this retains the local arithmetic expression and final binary32 rounding. It does not establish matching status bits, exceptional behavior, full-stack preconditions or whole-animation equivalence.

Slot9 retains initial scale bits **`0x3fcccccd`** (binary32 approximately1.6), but changes the DWORD written to **`007a1ac0 + 4*slot`** from **60 to0**, and the DWORD written to **`0055e95c + 4*slot`** from **410 (`0x19a`) to390 (`0x186`)**. Its other inspected state writes remain0 at `007a1ae8 + 4*slot` and3 at `007a1b10 + 4*slot`. These cells participate in animation/update state, but no physical time units or visible smoothing effect are assigned here.

Both constant changes first occur in 1.5.0. Comparing the 63-byte span `004a40f7..004a4136` in the hosted original and all twelve retained Modern executables finds exactly two differing offsets: `004a40fd` changes from `3c` to `00`, and `004a4110` changes from `9a` to `86`. The span matches the original through 1.4.0 and matches 1.5.0 through 1.6.1. This comparison starts after the division, whose inputs and surrounding instructions can change independently.

This provides bounded evidence of changed slot state alongside retained final scaling. It does not yet verify the release-note claim about smoother logo disappearance: the draw/update consumer and time-to-state conversion must be compared before making that attribution.

## Position-dependent logo fade replaces hard admission cutoffs

Paired retained consumer span **`004a44c3..004a45c7`** establishes a direct display-policy change. Both compute a base intensity in ECX (initially150; slot9’s first pass uses255). After centring the first pass horizontally, original admits the draw only for signed **`150 < x < 640`** and **`0 < y < 450`**. Those tests simply skip the draw outside the interval; they do not locally reduce its colour intensity near those bounds.

Modern replaces that admission sequence with four conditional negative additions. For ordinary non-overflowing integers, the inspected arithmetic is:

`adjusted = base + min(x-200,0) + min(440-x,0) + min(y-100,0) + min(380-y,0)`

It skips drawing when the resulting signed value is negative. Zero still reaches draw preparation. The subsequent shift by24 packs its low byte into the high byte of the colour DWORD, with low24 bits white. This establishes a position-dependent opacity/intensity reduction in the caller; complete renderer interpretation of that byte and visible smoothness remain separate evidence. This is not an arbitrary-input C formula: the actual x86 SUB/ADD operations wrap32 bits and use sign-bit branches, so signed-overflow-free integer invariants must be established before translating it literally.

The first-pass centring expression also changes. Original halves a signed DWORD extent with truncation-toward-zero correction, applies scale through x87, then calls **`004dfd56`** to round toward zero before integer storage. In the supplied original, that helper preserves the incoming control word’s low byte, replaces its high byte with`1fh`, executes `FRNDINT`, then restores the saved word with waiting operations. Both rounding-control bits are set, requesting truncation toward zero; the original does **not** load Modern’s literal`0c3fh`. The [paired helper comparison](original-modern-slider-percentage.md) records the different exception masks, precision-control bits and waiting/nonwaiting sequences. Modern zero-extends the selected record’s WORD extent, halves it with SAR1, computes the adjusted position using `FISUBR`, and directly executes `FISTP`. Its final conversion therefore follows the active x87 rounding mode, rather than explicitly forcing truncation. Exceptional values and status flags are not proved equivalent.

The retained 1.4.0 and 1.5.0 executables date the fade separately from the final centring change. The 1.4.0 draw path still uses the four hard bounds at `004a4571..004a4590`. In 1.5.0, `004a454c..004a457f` already applies the same four position penalties described above and skips the draw only for negative adjusted intensity. Its first-pass centring still reads a DWORD extent and calls `004dfd56` before `FISTP` at `004a4549`. The 29-byte truncation helper is byte-identical in both historical builds. The fade is therefore present at the 1.5.0 boundary, while the final WORD extent and removal of explicit truncation are later changes.

The rounding and extent changes occur at different release boundaries. The retained 1.5.0–1.5.2 builds call the truncation helper at `004a4544`. In 1.5.3, the DWORD load from `0055e8e0 + 16*index`, halving and `FISUBR` remain, but `FISTP` now follows `FISUBR` directly at `004a4544`. This makes the conversion obey the active x87 rounding mode. In 1.6.0 and 1.6.1, `004a452c` instead zero-extends a WORD from `00661344 + 12*index` and still converts directly. These checks date the instruction changes. They leave the active rounding mode at the draw call and the resulting pixel differences unmeasured.

This gives bounded static support for **MP150-023**, the smoother-disappearance claim, while also identifying a numeric conversion difference relevant to C reconstruction. No logo frame or timing sequence was rendered; the complete animation update cadence and physical coordinate scaling remain unresolved.

## Retained update cadence and twelve local draw passes

Paired **`004a45c7..004a46e1`**,282 bytes, is byte-identical; the audit asserts its complete equality. This separates Modern’s changed fade/centering/resource inputs from a retained local movement/update tail.

At **`004a4697..004a46c4`**, each visited slot advances horizontal state **`0055e95c[slot]`** by **`007a1ae8[slot]`**, and vertical state **`007a1ac0[slot]`** by **`007a1b10[slot]`**, through32-bit ADD. Signed horizontal values outside150..640 or vertical values outside0..450 route to producer reinitialization. Endpoints remain admitted by these reset comparisons even though original draw admission used strict interior comparisons. This state advance is per visit to this routine, with no clock read or elapsed-time multiplier in the retained tail. The caller’s scheduling rate remains outside the evidence; values such as3 cannot yet be described as pixels per second.

For each admitted slot, EDI starts0 and increments until12. These are **twelve local rendering passes within one visit**, not twelve game frames. The first pass uses the special base intensity/centering path already described. Later passes compute their base intensity through the retained integer sequence based on `(12-EDI)*150`, signed division by12, then signed division by2 with truncation correction. They also adjust local drawing positions; those transient locals do not replace the stored base position cells updated once per slot.

Consequently the changed position-dependent fade applies over an existing multi-pass drawing pattern, while the local update-tail instructions remain unchanged. Equal instructions do not prove equal trajectories or cadence: Modern changes producer constants, list-derived extents and centering conversion before this tail. The x87/helper status, complete caller scheduling and actual frame output remain unresolved. No animation was executed.

## Manufacturer identities from the official atlas

Static visual decoding of the second official image entry resolves the earlier key-name uncertainty. Its header specifies256×256; interpreting the following262144 bytes after the16-byte header as BGRA32 produces a legible atlas. The existing payload rectangles align with these visible wordmarks:

| Model key | Rectangle x,y,width,height | Visually identified logo |
|---:|---|---|
| 0 | `4,123,190,49` | Ferrari |
| 37 (`25h`) | `6,4,130,54` | Ford |
| 38 (`26h`) | `4,59,184,63` | HSV |
| 26 (`1ah`) | `3,173,251,27` | Lister |
| 27 (`1bh`) | `3,213,251,37` | Spectre |

The audit retains the generated atlas/crop paths under ignored captures, their PNG hashes, exact source/member hashes and interpretation. These labels were read visually; the script checks rectangle bounds and reproduces crops, not semantic recognition. This is inert asset inspection, not rendered game output or a complete proof of every supported image format.

Combined with the loader’s key predicate, this establishes the intended final-package association: Ferrari’s record bypasses model checking; Ford/HSV/Lister/Spectre records depend on their respective keys. The shared two-key presence wrapper tests Ford/HSV-associated keys37/38. The trailing conditional record implicated by the fall-through is Spectre-associated key27. Actual model registry contents and runtime manifestations remain unresolved; the visual evidence identifies the records without proving installed car availability or historic introduction dates.

## Release-note correspondence: model-dependent logos

The preceding paired executable and official-asset evidence gives **partial static support for MP153-013**. Modern's parameterized presence lookup gates ordinary logo admission by each record's model key; the decoded atlas identifies keys37/38 as Ford/HSV. This is a code-and-data mechanism, not an inference from manufacturer strings alone. The shared presence wrapper also strengthens original's single-key test into a two-key test, but that wrapper selects a background resource and must not be mistaken for the per-record logo loader.

The release note names `LOGO2.QFS`, whereas the inspected final Modern loader uses `logos.qfs`; this final pair alone does not establish the historical asset relationship. The later historical LOGO2 follow-up below verifies1.5.0’s optional two-image implementation; the later consolidation into logos.qfs and1.5.3-specific filtering boundary remain separate. The rejected-final-record fall-through documented above also prevents a blanket claim that all missing-model inputs are safely handled. Actual registry contents, complete archive admission/lifetime and rendered animation remain unverified. The catalog therefore records partial evidence rather than treating the vendor claim as either wholly confirmed or wholly unsupported.

## Trailing rejection is at decoded EOF

The audit now verifies both type`0x6f` metadata lengths against the table records, not merely the `LTBL` magic. The first stored length **`0x50`**, measured from the `LTBL` payload after the8-byte metadata header, ends at decoded offset **`0x40088`**. The second stored length **`0x44`**, with the same origin, ends at **`0x800e4`**, which is exactly the declared and decoded `SHPI` size **524516 bytes**. Its final record is Spectre-associated key27; no trailing record or padding bytes exist inside that decoded asset.

Under the earlier conditional path (this table loaded and final key rejected), ESI advances to **decoded base+`0x800e4`** before `004a4417`. The two `MOVSD` instructions at `004a441b`/`004a441c` would then read eight bytes beginning at decoded EOF and append them as payload fields, unless an earlier failure prevents reaching this point. The later output-count stop check occurs after those reads; it does not guard this particular source boundary.

This is a precise **decoded-file bounds** finding. It is not proof of a process-memory access violation: the archive loader/decompressor may allocate more memory than the logical decoded extent, and that allocation contract has not been audited. Nor does the static asset establish that key27 is absent in the running game. Required follow-up is registry population, decoded allocation extent/lifetime and caller admission; no crash, overwrite or visible malformed logo was observed. A reconstruction must preserve the finding explicitly rather than silently insert a fictitious sentinel into the reference format.

## Animation function boundaries also change register preservation

The expanded [model/logo audit](scripts/audit_model_presence_difference.py) captures the complete original animation envelope `004a4410..004a46f0` and Modern `004a444c..004a46f0`, including final return and following padding. The [manifest](evidence/audits/original-modern-model-presence.json) also verifies shared direct callsite `004601c4`: original targets `004a4410`, Modern targets `004a444c`. This establishes the paired animation functions by a common caller, beyond comparing overlapping instructions.

Original entry saves EBX, ECX, EDX, ESI, EDI and EBP, establishes its frame and reserves 0x18 local bytes. Its shared exit at `004a46e1` restores those six registers and returns at `004a46e9`. EAX is not saved by that sequence. Modern entry uses PUSHAD, sets EBP to the resulting ESP and reserves the same 0x18 locals; exit uses `MOV ESP,EBP; POPAD; RET`, returning at `004a46e4`, followed by eleven NOPs through `004a46f0`.

Thus Modern additionally restores incoming **EAX** on ordinary exit through this epilogue, rather than exposing the working EAX left by the animation body. This is a register-contract difference even where the previously documented movement tail is byte-identical. PUSHAD/POPAD do not save arithmetic flags or x87 state. No assertion is made that callers depend on original EAX or that all machine state is equivalent.

The 13 changed bytes at `004a46e3..004a46f0`, outside the saved Modern body union used by the [outside-function inventory](original-modern-outside-function-index.md), belong to this epilogue replacement and padding. They do not establish a separate removed feature. The larger interval `004a40a4..004a4ba0` also contains the previously described selector, moved logo loader, fade/draw changes and unchanged animation segments; its maximal uncovered extent is not one function boundary.

**Bounded status: done; confidence: verified static caller target and paired frame/return sequences.** EAX liveness at other callers, full register contracts of transitive calls and rendered animation remain outside this finding. Executable bytes, Ghidra and reconstructed C are unchanged.

## Logo-state producer preserves EAX; two callers discard its working value

The model/logo audit now asserts the producer's own complete frame boundaries, separately from the animation consumer discussed above. Original `004a40c0` saves EBX/ECX/EDX/ESI/EDI/EBP and returns through `004a437d..004a4386`. Modern saves all general registers with PUSHAD and exits through `004a436d..004a4371` using POPAD/RET. Consequently Modern restores incoming **EAX=slot index** on an ordinary return, whereas original exposes the body's working EAX. This is an additional interface delta, not a new image-format or fade-policy change.

The two captured direct calls in the paired animation envelope are identical at `004a4473` and `004a44be`; both receive EAX copied from ESI, the slot index. Their local EAX liveness is now checked:

- After initialization call `004a4473`, execution tests ESI, not EAX. For slots below9 it assigns EAX150 before the random-position helper. At the loop boundary the next producer invocation assigns EAX=ESI; when initialization ends, `004a4697` assigns EAX=`4*ESI` before using it to address state. These paths discard the producer's returned working EAX.
- After regeneration call `004a44be`, the next instruction `004a44c3` reloads EAX from `0055e95c + 4*ESI`, overwriting the return value immediately.

Thus **neither inspected call site depends on the original working EAX**. A maintained helper for these callers need not invent a meaningful scalar return value from the original decompilation. This does not authorize ignoring EAX at unknown indirect callers or establish whole-function equivalence: memory writes, changed constants/counts, flags and x87 state remain material. PUSHAD/POPAD preserve neither flags nor floating-point state, and the producer still has the previously documented count/precondition limits.

Exact prologue/epilogue bytes, both calls, immediate overwrite witnesses and equality of the initialization continuation are retained in the [manifest](evidence/audits/original-modern-model-presence.json). The executable and Ghidra remain unchanged; no animation or instruction probe was run.

## Outside-body logo interval partition

The full2812-byte interval **`004a40a4..004a4ba0`** is now partitioned in the [outside-body manifest](evidence/audits/outside-function-differences.json). All490 differing positions lie in the producer/alignment range`004a40c0..004a4390`, overlapping loader/animation range`004a4390..004a444c`, or animation/epilogue range`004a444c..004a46f0`. The28 leading bytes and1200 trailing bytes match. Exact per-part hashes/counts are retained and asserted.

These are comparison partitions, not counterpart function definitions: original animation starts`004a4410`, while Modern’s expanded loader occupies part of that old animation prefix before its moved animation entry`004a444c`. Existing shared callsites and complete counterpart envelopes establish the semantic pairings. Producer/index invariants, the conditional decoded-source boundary, callback scheduling and actual frames remain limited as described above; accounting for byte positions does not close those questions.

## Historical LOGO2 loading and two-image draw selection

**Confidence: verified static1.4.0/1.5.0 producer/consumer change. Work status: done for the conditional second-image mechanism; runtime/asset contents remain unverified.** The [historical audit](scripts/audit_logo2_history.py) rechecks both author-hosted archives and EXE member hashes. Its [manifest](evidence/audits/logo2-history.json) retains complete loaders, slot-state producers and animation envelopes, shared caller witnesses, raw eight-record tables, file-check helper instructions and captures. No target, file API, upload or animation was executed.

### Paired loader admits a second uploaded image

Both historical versions reach loader`004a4390` through the same conditional `texteffects` call at`00460489`. The1.4.0 complete125-byte loader matches the legacy single-image role already compared with supplied original: build base path+`logo.qfs`, load named shape`logo`, upload to identifier cell`007a1b94`, free the loaded allocation. It has no local second-file load.

The1.5.0 loader and helper occupy`004a4390..004a4424` (148 bytes, including the separate helper at`004a43ce`). The outer routine uses PUSHAD/POPAD and publishes state instead of returning a new scalar status:

| Condition on normal returning path | Published count`007a1abc` | Identifier writes |
|---|---:|---|
| BYTE`007a3a58` intersects mask6 |0 | No new identifier |
| Primary`logo.qfs` helper returns0 |0 | No new identifier; **does not attempt LOGO2** |
| Primary returns nonzero, secondary`logo2.qfs` returns0 |6 | Primary result to`007a1b90` |
| Both return nonzero |8 | Primary to`007a1b90`, secondary to`007a1b94` |

The filename literals are at`0053cf28` and`0053cf34`. Helper`004a43ce` concatenates the common base path and supplied filename into local storage, calls`004f91ec`, and returns0 on that check’s zero result. The captured check delegates through`004f915e` to the actual imported **GetFileAttributesA** (`00534520`), rejects `ffffffffh` or directory bit10h and otherwise returns1. This establishes a file-attribute admission mechanism, not existence inferred merely from the filename.

On admission, the helper loads through`004956f0`, finds shape`logo` via`004ef1e0`, uploads through`004d6070` with EBX256/ECX0, frees the loaded object and returns the stored identifier. The general load/lookup/upload failure policies remain those helpers’ dependencies; this caller does not validate every intermediate result. A nonzero returned identifier is the outer count gate, not observed rendering success. The helper saves/restores EBX, preserving the outer0/6/8 accumulator across its normal return.

### Retained records become selectable through a changed count and handle contract

The eight16-byte records at`0055e8dc..0055e95c` are **identical** in1.4.0 and1.5.0. The first six have fourth DWORD0; the last two have fourth DWORD1. This is not newly inserted rectangle data at this boundary. Their use changes:

- 1.4.0 slot producer`004a40cd` writes literal6 to **old count`007a1b90`**. Its loader’s single uploaded identifier is`007a1b94`.
- 1.5.0 jumps over that store, uses **new count`007a1abc`**, and repurposes`007a1b90/+4` as a two-element uploaded-identifier array. Both slot9’s sequential selection and the other-slot table-derived selection use signed IDIV by the new count; selected remainders are published into`007a1b38[slot]`.
- The1.5.0 animation entry at`004a4424` exits when the new count is zero before ordinary slot initialization. This is a local gate; alternate producer callers or later count mutation are not excluded.
- At`004a4592`, the selected record index is multiplied by16 and added to`0055e8dc`. At`004a45ab`, record+0ch becomes the identifier-array index; the chosen identifier reaches draw helper`004d7d90` at`004a45bd`. Thus selected records6/7 use the second uploaded image, while0..5 use the primary.

This establishes the advertised **MP150-022 conditional LOGO2 animation mechanism** at its1.4.0→1.5.0 boundary. It does not establish the contents or manufacturer identities of an external historical LOGO2 file, exact selected-index distributions, successful uploads or visible animation. In particular, primary-file failure does not leave a standalone LOGO2-only mode in this inspected loader.

Final1.6.1 uses the separately audited **logos.qfs → LTBL →12-byte records** mechanism. The final atlas and conditional model keys must not be substituted for these historical16-byte records/two handles. This pass resolves the existence of the historical optional two-image route; the caller and package checks above date the metadata-driven consolidation to 1.6.0. Full asset correspondence remains follow-up work. For reconstruction, preserve version-specific count/identifier addresses: using1.4.0’s meaning of`007a1b90` in1.5.0 would overwrite its first uploaded identifier.

A four-build operand check confirms the storage handoff. Search the PE `.code` raw bytes for the little-endian DWORD addresses and decode each matching operand:

| Address | 1.5.2 and 1.5.3 | 1.6.0 and 1.6.1 |
|---|---|---|
| `007a1abc` | Four operands in each build. Two read the selection divisor, one publishes the loader count, and one tests it at animation entry. | No exact operand. The loader publishes its count at `007a1b90`. |
| `0066133c` | No exact operand. | Two operands in each build. The loader sets EDI to the table base at `004a43c8`, and the draw routine adds the base while indexing a 12-byte record at `004a4598`. |

Exact-address scanning covers direct operands in these EXEs. Computed aliases and address lifetimes across reloads remain outside that check.

### Adjacent resource-size helper and caller evidence

Official final Modern places a separate helper at `004f1f88..004f1fad`.
It passes the EAX name and type 10 to `FindResourceA`, returns zero on a
failed lookup, and otherwise returns `SizeofResource` for the found
resource. The file-backed import slots are `0053453c` and `00534578`.
This differs from the adjacent pointer loader at `004f1f58`.

A byte scan of the pinned Modern code section found no relative near call,
near jump or short jump targeting `004f1f88`. A scan across raw-backed
sections found no literal little-endian DWORD for that address. These
checks cover those encodings only. Computed entries and other jumps
remain possible. The inspected About resource path calls the pointer
loader, and the size helper's actual callers remain unresolved.

### Text widget coordinate callback

Both pinned EXEs retain registry row `00557a90` with type 3, the
`text` token pointer `00538358`, and template pointer `00556d9c`.
Template+0x24 at `00556dc0` points to callback `004600b0` in both.
The changed branch requires WORD widget+0x44 to equal 3. It uses
WORD widget+0x46 as a table index, signed in the original and
zero-extended in Modern. The two table results are still written to
widget WORDs +6 and +8. For the same valid row the added offsets change
from (146, 0) to (151, 1). The template identifies the widget class.
Specific rendered instances remain unverified.

### Color argument for the tbkn branch

In the pinned original and official final Modern EXEs, the 53-byte
span `00460352..00460387` differs only at `0046036a..0046036d`
(exclusive ends). The branch checks that widget+0x3c is non-null and
that comparison with the file-backed token `tbkn` at `0053a9a0`
returns zero. It passes ECX=`ff787878` in the original and
ECX=`ffa0a0a0` in Modern to `004d7160` at `00460380`.
The three gray components rise from 120 to 160. The branch and other
argument setup retain identical bytes. The observed screen and
runtime color output remain unverified.

### Frontend path formatting shares the alternate branch

In the original, the BL=1 branch at `00460699` advances the input
string pointer by one byte and formats it with `.\fedata\%s` into
`[EBP-0x50]`. Modern retains that pointer advance and instead pushes
the prefix buffer address `007a2bb4`. It jumps to `004606b9`,
where the shared formatter uses `%s%s` with the prefix and advanced
string pointer. The other branch still passes `007a2db4` as its prefix.
This accounts for the 16 differences at `004606a2..004606b3`.
The effective output depends on the initialized prefix and input string.

The [startup path initializer](original-modern-startup-paths.md) supplies
both prefixes. In official final Modern, the copy loop at `004a6ed1`
reads consecutive NUL-terminated strings starting at `0053f42c` and
writes them to 128-byte slots starting at `007a27b4`. A fresh read of the
pinned executable confirms zero-based slot 8 (`007a2bb4`) receives
`.\fedata\` and slot 12 (`007a2db4`) receives `.\fedata\art\`.
With those initialized values, the BL=1 path produces the same default
prefix as the original literal. Later writes and the effective path at
runtime remain open.

The file-backed coordinate tables also change. In direct reads of both
pinned EXEs, the first ten stride-four rows at `00559c6c` and
`00559c94` give the following effective Modern minus original
differences for the text callback, assuming the file-backed values have
reached the tables without later mutation:

| Row | ΔX | ΔY |
|---:|---:|---:|
| 0 | +11 | −22 |
| 1 | +8 | −22 |
| 2 | +5 | −22 |
| 3 | +4 | −22 |
| 4 | +2 | −22 |
| 5 | −1 | −22 |
| 6 | −1 | −22 |
| 7 | −3 | −22 |
| 8 | +13 | +293 |
| 9 | +14 | −22 |

The earlier (+5, +1) comparison isolates the instruction offsets for
equal table values. It does not describe the default per-row movement.
For example, row 0 stores (158, 138) in the original and (169, 116) in
Modern. These are WORD coordinate writes. Row admission, later table
writes, and screen placement remain separate evidence questions.

The audited window `00559c6c..00559cbc` contains two adjacent 40-byte
spans. Nine bytes differ in the first span and twelve in the second.
All differences fall in the low WORD of a stride-four entry. The
adjacency establishes ten entries before the second base, with the
same ten rows sampled at the second base. A full second-table extent
and a valid runtime index range still need separate evidence.
The [force feedback initializer](original-modern-force-menu-layout.md#six-per-widget-layout-branches-are-skipped)
also reads six rows from the original second span on its direct
layout path. Modern skips those local writes, so the shared table
deltas alone cannot predict positions for those controls.

## Numeric About resource in 1.3.1

In retained 1.3.1, page record 75 at `00555c08` contains DWORDs `5, 200, 0x64657263, 0`. The third DWORD holds the inline bytes `cred`. The type-5 path at `0040fed0` indexes the 16-byte record table through `00555c28`, loads resource identifier 200 from record+4 and passes it in EAX to `004f1ea0` at `0040fede`. That helper pushes resource type 10 and the incoming identifier before calling `FindResourceA` through `0053453c`. On the successful route the caller passes the resource pointer to the size reader `004f2710`.

In 1.4.0, the same record has type 5 and replaces the inline fields with pointers `0053ee28` and `0053ee34`. The [resource history](original-modern-pe-resources.md#resource-history-across-retained-releases) records the corresponding replacement of numeric `10/200/0` by named `10/ABOUT.QFS/0`. This identifies the numeric resource's use on the 1.3.1 About route. Successful resource loading and decoded pixels remain unverified.

The numeric resource route is already present in retained **1.0.0**. The original's record 75 holds type 3 and text IDs `0x470..0x475`. Every retained release from 1.0.0 through 1.3.1 holds the same type-5 record with ID 200 and inline `cred`. The resource call moves independently of the record.

| Release | Type-5 resource call | Loader entry |
|---|---|---|
| 1.0.0–1.1.0 | `0041d7d6` | `004b55d8` |
| 1.2.0 | `0041d7d6` | `004b5654` |
| 1.3.0 | `0040fede` | `004b5654` |
| 1.3.1 | `0040fede` | `004f1ea0` |

At each listed location the caller reads record+4 into EAX and the loader passes type 10 and the EAX resource identifier to `FindResourceA`. This dates the executable route to 1.0.0. The 1.4.0 change is from a numeric ID to a named resource. The decoded comparison below covers all twelve retained Modern releases.

### Decoded About resource across retained builds

The repository's [RefPack decoder](scripts/decode_logo_refpack.py) expands every retained About resource from 1.0.0 through 1.6.1 to 691,496 bytes. All twelve decoded headers are identical: an `SHPI` container, one `cred` entry at offset `0x18`, shape type `0x7d`, and dimensions 584 × 296. The remaining 691,456 bytes after offset `0x28` have twelve distinct SHA-256 hashes. Thus the decoded image data changes in every retained release, including the numeric-to-named transition in 1.4.0. This check compares image bytes and dimensions. Visual differences and successful in-game rendering remain unverified.

To reproduce, extract each archive executable and pass the language-zero type-10 payload to `decode()` from the linked script. Select numeric ID 200 through 1.3.1 and name `ABOUT.QFS` thereafter. Compare the decoded prefix through offset `0x28` separately from the remaining bytes.

The last three release transitions change between 18,803 and
20,521 of the 172,864 four-byte image records:

| Transition | Compressed bytes in later build | Changed image records | Changes per byte position (0–3) |
|---|---:|---:|---|
| 1.5.2 → 1.5.3 | 45,945 | 20,070 | 16,616 / 14,862 / 13,994 / 539 |
| 1.5.3 → 1.6.0 | 47,038 | 20,521 | 17,328 / 14,233 / 13,894 / 1,476 |
| 1.6.0 → 1.6.1 | 47,372 | 18,803 | 16,067 / 13,431 / 14,023 / 1,316 |

All four stored byte positions change in each transition. The fourth
changes far less often than the first three. The counts refer to
stored byte positions, with channel order and renderer interpretation
outside this comparison.

All three changed-record sets span columns 28–543 and stored rows
62–233, zero-based, assuming the 584-wide sequential layout.
Compare four-byte records after the 40-byte common prefix and use
quotient and remainder by 584 to reproduce the bounds. The decoded
content changes on every transition. Displayed orientation and
appearance remain untested.

All eleven adjacent release comparisons have the same changed-pixel bounds in the decoded storage order, `x=28..543` and `y=62..233` inclusive, zero-based within the 584 × 296 image. Pixels outside that rectangle are identical across all twelve builds. The 1.0.0 → 1.1.0 boundary changes 25,001 pixel slots. The 1.0.0 pixel area has SHA-256 `c62f34506d07c9fd727828fc7330c5de6596b5940ffa0649f64d296a04c6065a`. The smallest change is 16,387 pixel slots from 1.3.0 to 1.3.1, and the largest is 33,437 from 1.3.1 to 1.4.0. Reproduce by comparing four-byte groups after offset `0x28` and mapping each changed group index to its remainder and quotient by 584. This establishes which stored pixel slots changed and does not depend on channel order or display orientation.

### The 1.4.0 shape-name interface changes with the resource ID

The complete aligned type-5 arm `0040fed0..0040ff66` has six differing bytes between 1.3.1 and 1.4.0. Two change the resource-loader call operand, three change the immediate allocation label, and one changes `LEA` to `MOV` at `0040ff26`. Before that last change, EDX points to the inline `cred` bytes at record+8. After it, the instruction loads the pointer from record+8, which resolves to the same string. The call to shape lookup `004ef1e0`, the local centering arithmetic and the draw and free call sites are byte-identical. Record+4 likewise changes from numeric resource ID 200 to a pointer to `ABOUT.QFS`, passed in EAX in both builds. The instruction comparison explains how 1.4.0 changes the record layout while preserving the shape name supplied to the lookup. The resource contents and any downstream helper differences can still affect rendering.

### The type-5 arm moves again in 1.5.3

Retained 1.5.2 still uses `0040fed0..0040ff66`. Retained 1.5.3 moves the 150-byte arm to `00437820..004378b6`, the location retained in final Modern. Comparing the aligned spans shows changes only in relative branch and call operands. The resource-loader target changes from `004f1f64` to `004f1f58`. The size, allocation, unpack, shape lookup, drawing and free targets remain `004f2710`, `004e1620`, `004f2620`, `004ef1e0`, `004ef3f0` and `004e1890`. Failure exits and the final jump still reach `004421b8`. This establishes relocation of the caller and a loader retarget.

The corresponding resource loader also moved. Its complete 48-byte body at `004f1f64..004f1f94` in 1.5.2 is identical to `004f1f58..004f1f88` in both 1.5.3 and 1.6.1 (SHA-256 `5cbc7314ba5bccd0b50de883c5d98267abfa577ea418cdcaa4c5b93f26786018`). The three IAT slots resolve to the same APIs in each build: `FindResourceA`, `LoadResource` and `LockResource`. The loader's input, failure branches and return instructions are therefore retained across the move. Actual resource loading and rendered output remain untested.

### Module-handle storage across releases

Comparing the complete 48-byte About resource loader across the retained builds, the only byte differences are the two absolute operands that supply the module handle to the lookup and load calls. The code and relative failure branches otherwise match after aligning each body at its entry.

| Retained builds | Module handle cell | Verified initial store |
|---|---|---|
| 1.1.0 | `007a3a20` | `004a6e58` |
| 1.2.0–1.3.1 | `007a2768` | `004a6e58` in 1.2.0 |
| 1.4.0–1.6.1 | `009f3d48` | `004a3a2e` in 1.4.0 |

Each representative store takes EAX directly from `GetModuleHandleA(NULL)`. These witnesses link the relocated cells to the executable's own module. They leave later writes, failure behavior in the OS and in-game rendering untested.

### Dispatch-table history

At `00441d01`, the original compares EDX with unsigned maximum 4, then indexes the DWORD table at `00441c90`. Every retained Modern release changes the maximum to 5 and retains the first five targets. The sixth slot at `00441ca4` tracks the type-5 arm across both relocations:

| Retained releases | Type-5 target |
|---|---|
| 1.0.0–1.2.0 | `0041d7c8` |
| 1.3.0–1.5.2 | `0040fed0` |
| 1.5.3–1.6.1 | `00437820` |

This check connects the resource loader and renderer bodies above to the actual indexed branch. In the original, the bytes at the sixth slot are alignment outside the admitted index range.

## 1.0.0 enables flying brands on seven additional menu layouts

The hosted original and the 1.0.0 package both dispatch `texteffects` widgets through the same checked executable span `0046019c..004601ce`. The call at `004601c4` targets `004a4410` in both. The 1.0.0 package enables that existing draw route on seven shared layouts by adding one `codelink=texteffects` each: `advgrph.mnu`, `audio.mnu`, `connect.mnu`, `graphics.mnu`, `level.mnu`, `mainmult.mnu` and `mainsplt.mnu`. The last confirms the release note's split-screen example. Both packages already specify one on `main.mnu`.

To reproduce, list `nfs3_orig.7z` and `nfs3_modern_patch_v1.0.0.7z` from the retained history directory with `7z l -ba`, then extract and count case-insensitive `codelink=texteffects` assignments in each top-level `fedata/menus/*.mnu` member. Normalize paths to lowercase for pairing. The original has six matching layouts out of 80 and 1.0.0 has twelve out of 51. Five matching layouts are shared and retain the widget, seven shared layouts gain it, and the original-only `perdata.mnu` accounts for the remaining original match.

All seven layouts retain exactly one `texteffects` image in every retained Modern release through 1.6.1. Comparing key/value lines in each enclosing section shows that all seven keep `image=nfsl`, position (236, 118), and `fadelevel=0`. Their priorities also stay fixed, ranging from 4 in `connect.mnu` to 15 in `audio.mnu`. In 1.3.0, all seven drop the two demo switches, and `advgrph.mnu` and `graphics.mnu` also drop `postonly` and `mainonly`. In 1.4.0, the remaining five drop those two fields and all seven drop `borderColor=0`. No other key/value changes occur in these seven widget sections. The asset comparison leaves the effects of omitted fields dependent on loader defaults.

The `texteffects` draw dispatch at `0046019c..004601ce` persists in the hosted original and all twelve retained Modern executables. In this 50-byte span only byte `004601c5`, the low displacement byte of the call at `004601c4`, varies. Extract each archived executable and resolve the signed call displacement relative to `004601c9` to reproduce these boundaries.

| Executable | Animation call target |
|---|---|
| Hosted original and Modern 1.0.0–1.4.0 | `004a4410` |
| Modern 1.5.0–1.5.2 | `004a4424` |
| Modern 1.5.3 | `004a4430` |
| Modern 1.6.0–1.6.1 | `004a444c` |

The target history dates changes to the dispatch operand. An identical target address alone does not establish an identical animation body.

This verifies expansion on seven packaged menus. The vendor's “all slides without large amount of text” criterion and actual rendering remain unverified.

## 1.0.0 changes the graphics and opponent menu effect bindings

The layouts named in MP100-049 both change in the retained original and 1.0.0 archives. In `graphics.mnu`, the patch removes the `nfslogo` image widget at (23, 9), tagged `nbal`, and adds `texteffects` to the existing image widget at (236, 118). Both records use priority 8. The latter binding selects the existing flying brands route described above.

In `opponent.mnu`, the sole text diff removes `bandeffects` from the binding at (137, 0), priority 9, leaving `back maineffects`. The executable still contains the `bandeffects` test. At `004603e7`, the draw route checks the widget's binding through `004429c0`, then calls `004a47c0` at `004603f8` on a match. The 22-byte span `004603e7..004603fd` matches in the hosted original and 1.0.0 (SHA-256 `5922e1153d927e794864fdcd086084aa1d9ef8b437f15e3e85a00b7f6b1f1b53`).

To reproduce, extract `GRAPHICS.MNU` and `OPPONENT.MNU` from the original `fedata/MENUS` and their lowercase counterparts from the 1.0.0 `fedata/menus`. Normalize CRLF before diffing. These edits establish changes to which animation paths the two layouts request. The reported visual defect and whether these edits fix it remain unverified.

Both record changes persist in all twelve retained Modern archives through 1.6.1. In `graphics.mnu`, the priority-8 `nbal` logo remains absent and the `nfsl` image at (236, 118) retains `texteffects` at priority 8. A separate priority-2 `nbal` logo remains in both the original and Modern layouts. In `opponent.mnu`, the priority-9 `crbg` image retains `back maineffects`, and the separate priority-8 widget at (0, 0) retains its standalone `bandeffects` binding in both baselines and every retained Modern release. The opponent edit removes one binding to the effect while leaving the separate widget able to request it. Actual widget eligibility and rendered output remain unverified.

## 1.1.0 bypasses the Rage Pro animation check

The complete animation envelope `004a4410..004a46f0` matches between the hosted original and 1.0.0, including the return and following padding. In 1.1.0, the conditional branch at `004a4422` becomes an unconditional jump to `004a4452`, and the 46 bytes at `004a4424..004a4452` become NOPs. The removed path ran when bit `0x40` of `007a3a58` was set. It searched the string at `007a3a74` for either `RAGE PRO` or `rage pro` via `004e0820` and exited animation on a match. The separate bit-`0x02` early exit at `004a4452` remains in place.

Extracting the archived executables and hashing the 736-byte envelope gives SHA-256 `4280b8f44308bb880c4dccb64a22a87563fa8912b2d5cb562766e72f13f56d72` for the hosted original and 1.0.0, and `9670aada9c15285dd414a9cac1c716c043662904c9a3e1ecaa164109733cdc28` for every retained release from 1.1.0 through 1.4.0. The animation producer at `004a40c0..004a4386` has identical bytes across those seven executables. This dates a local eligibility change even though the caller still targets the same entry address. The effect on Rage Pro hardware remains unverified.

The original fills `007a3a74` through the [registry-backed `3D Device Description` query](original-modern-registry.md#original-selector-precedence-and-call-chain). In 1.0.0, the same selector call site at `004b5732` instead targets `004b62f0`. That helper sets a 50-byte destination capacity and passes section `NFS3` and key `VideoName` to `004fb704`, which calls the resolved `GetPrivateProfileStringA` import with the INI filename at `007a263c`. The setup span `004b6074..004b608b` is byte-identical in the hosted original and 1.0.0. It calls the selector and publishes `1 << selector` to `007a3a58`, so selector 6 supplies the `0x40` gate on this route. The check therefore survives in 1.0.0 with a different configuration source before being bypassed in 1.1.0. Later buffer writes and the effective runtime value were outside this static check.

`VideoName` was accepted by the 1.0.0 executable but omitted from its shipped `nfs3.ini` (SHA-256 `cb0dd15a473fbc2b4c9e74d8377a14e38133709bd7a3db6b64cb8c865e850424`). That INI contains `VideoDriver=Voodoo2` and `VideoDeviceId=0`, which are separate keys. Comparing the root `nfs3.ini` and ASCII NUL-terminated key literals in `nfs3.exe` across the twelve retained archives finds `VideoName` in the 1.0.0 executable only and in none of the shipped INIs. In 1.1.0, the prior reader span at `004b62f0..004b6316` is repurposed and the original call at `004b5732` is gone. The static evidence therefore dates removal of the known executable reader to 1.1.0, alongside the animation bypass. It leaves user-edited INIs and effective runtime buffer contents untested.

The [1.0.0 driver selector](original-modern-renderer-loading.md#version-100-reads-a-separate-device-key) supplies the other half of the condition. Without a command-line override or later state write, the shipped `Voodoo2` value selects index 4 and publishes mask `0x10`, so the Rage Pro string test is skipped. The reader's fallback `d3d` selects index 6 and publishes mask `0x40`, so that route reaches the string test. Even on that route, the checked early exit requires a matching adapter description in `007a3a74`. This distinguishes the shipped selector, the missing-key fallback and the separate description test.

The separate renderer mask `0x02` remains a direct animation early exit through 1.5.3. In 1.5.0–1.5.3, it coexists with the loader's broader mask `0x06` at `004a4393`, which leaves count `007a1abc` zero. Version 1.6.0 replaces the draw-side renderer-bit test at `004a4452` with a zero test on the new loader count `007a1b90`. Its atlas loader still checks mask `0x06` at `004a4381` after clearing that count. Thus a normal loader call in an excluded mode can still suppress animation through the count, even though the draw routine no longer reads the renderer byte directly. This distinction matters if the renderer mode changes without a loader call. Actual reload scheduling and mode-switch behavior remain unverified.

## The retained patch archives first ship a logo atlas in 1.6.0

A case-insensitive member census with `7z l -ba` finds neither `logo.qfs` nor `logo2.qfs` in any of the twelve retained Modern archives or the hosted original comparison archive. Releases 1.6.0 and 1.6.1 both ship `fedata/art/logos.qfs`, with the identical 131,789-byte payload documented above. Earlier packages therefore rely on artwork supplied outside those archives for the legacy loader paths. In particular, the 1.5.0 executable supports the optional second image while its patch archive supplies neither image.

The local `FEDATA/ART` and `fedata_org/art` copies each contain both legacy files. Their corresponding SHA-256 values match across the two directories: `415be36053eeeac6b1272b15cabe912ea3bd5046b20ee98be0bc4561474e6e40` for `LOGO.QFS` and `fb0a95a0744bbd060d6e7139d8323fbcaa741a261ffbf1b2d9b28b5907d55815` for `LOGO2.QFS`. Both directories also contain the atlas with the official Modern hash. These local files are evidence of available artwork, with disc provenance and actual historical installation contents unresolved.
