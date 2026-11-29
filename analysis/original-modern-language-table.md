# Original versus Modern: language-table marker and fallback strings

## Evidence boundary

Static supplied-original/official-Modern comparison, with exact fingerprints in the [baseline](original-modern-differences.md). Reproduce with `python3 analysis/scripts/audit_language_table_difference.py`. The [manifest](evidence/audits/original-modern-language-table.json) retains loader/lookup/release instruction spans, six filename entries, the Modern marker and all 27 fallback entries. No language asset was loaded or rendered; no game/instruction probes were executed.

## Loader ownership and marker test

Both use filename pointers at `00563a68` for `text.eng`, `text.ger`, `text.fre`, `text.spa`, `text.ita`, `text.swe`, appended to directory buffer `007a2eb4`, and load the result through `004e0ec0`.

Original `004d1750` checks a signed upper index bound of 6, releases an existing resource before loading, then stores the new pointer at `00563a80`. That local bound alone is not a proof that every index is valid; the six inspected names and caller validation must be reconciled separately. Modern's rewritten routine indexes its table without that same local guard, relying on upstream selection, which is not re-audited here.

Modern loads first, then exchanges the pointer with `00563a80` and releases the prior nonzero pointer. It inspects the new table (`004d1788..004d17a5`):

1. Require first DWORD to be unsigned **greater than `0x1e24` (7716)**.
2. Read the relative string offset stored at byte offset `0x1e24` and compare that string with embedded **`v1.6.0`** through `004ee310`.
3. Store flag **`007a1b94=0`** on a matching marker; otherwise store **1**.

The first DWORD acts as the offset-table coverage boundary in this code. It is not independently established as the whole file length. The check locates string index **1929 (`0x789`)**; it is a language-table compatibility marker, not the running executable's exact patch release version.

No explicit null-new-resource or full payload-bound check precedes these dereferences in the inspected routine. Resource loading, allocation and validated offset/payload contracts remain dependencies. The marker comparison is not a complete parser validation.

## Lookup gains guarded fallback

Original `004d1850` routes signed IDs below `0x7a7` through direct relative-offset lookup, with no local table-coverage check; larger IDs go to dynamic lookup `004d17b0`.

Modern first compares the ID **unsigned** with **`0x7a2` (1954)**. Larger IDs go to dynamic lookup. Otherwise it computes offset `ID*4` and:

- If mismatch flag is nonzero and offset is **at least `0x1e24`**, choose embedded fallback.
- Otherwise require `[table] > offset` unsigned; if true, return `table + [table+offset]`.
- If that coverage test fails, choose embedded fallback too.

The fallback base is **`0053d310`**, with index derived from `offset - 0x1e20` when that difference is signed-positive, or zero otherwise. For ordinary handled IDs this maps **1928..1954** onto **27 entries**; lower IDs that fail coverage select entry zero (empty string). In particular, mismatch-marked tables fall back from ID 1929 onward even if their offsets appear present.

The manifest retains exact entries. Examples include empty entry zero, `v1.6.0`, `km`, `Port`, the legacy/modern port explanation, occupied-port notice, `Menu Sounds`, `Fog` and `Rear View Detail`. These are executable-embedded fallback text, not evidence that the selected external language file contains the matching translation.

The direct lookup path still trusts the stored relative offset and NUL termination. A passing table-coverage check does not prove an in-bounds string payload. Negative IDs are routed differently by the changed signed/unsigned entry condition; arbitrary invalid-ID equivalence is not claimed.

## Dynamic IDs and release helper also change

In `004d17b0`, the display-mode label range changes from original **`0x7a8..0x7bc`** to Modern **`0x866..0x8ca`**, with callback target changing from `00448400` to `00448428`. This links to the expanded [display-mode menu](original-modern-display-modes.md), rather than treating these IDs as external language-table offsets. Other car/resource dynamic-ID routes retain their surrounding structure in the inspected span; full semantic equality is not asserted here.

Original release helper begins at `004d1880`; Modern begins at `004d1890`. Modern exchanges the shared pointer with zero before conditionally freeing it; original frees first, then clears the pointer. This establishes ordering, not thread-safe language reload or successful ownership under every alias.

## Upstream language selection: install.win becomes INI setting

Original selector **`004a6e10..004a6f60`** opens embedded filename `install.win` with mode `rt`, reads/parses lines and compares the resulting buffer at `007a2634` against six strings from `0055fd24`. Its final comparison uses each candidate name's length through `004eb390`, so it is a case-sensitive prefix comparison. If none match it explicitly supplies EAX0 to `004b5e50`; the [verified diagnostic/exit follow-up](original-modern-startup-requirements.md#corruption-diagnostic-callers-supply-zero-or-a-language-value) establishes that this is a termination route, so its apparent later index6 store is not ordinary returning behavior. Open failure returns zero before that final selection route.

Modern selector **`004a6e68..004a6ec0`** instead calls configuration string reader `004fb714` with section **NFS3**, key **Language**, fallback **english**, destination **`007a2634`** and count **8**. The [configuration comparison](original-modern-configuration.md) documents the reader's INI/environment/caller-default precedence. It then lowercases ASCII in place through `004f93dc`, and compares against the six complete names:

`english, german, french, spanish, italian, swedish`

A match stores its index **0..5** at `007a3a50`. No match copies `english` to the buffer and stores zero. This guarantees a six-entry index from the ordinary selector return path, without relying on the resource loader's removed local guard. String truncation follows the reader's count argument; no overlong-setting test was run.

The original line-copy loop at `004a6ee3..004a6ef9` preserves the bytes after CR/LF trimming. The comparison call at `004a6f32` passes the table name in EAX, the copied text in EDX and the table name's length in EBX. The helper at `004eb390..004eb3be` compares raw bytes and returns zero when the requested length is exhausted. Modern instead folds ASCII uppercase and requires a full name match.

| Text in the selector buffer before matching | Supplied original | Official Modern 1.6.1 |
|---|---|---|
| `german` | German (index 1) | German (index 1) |
| `GERMAN` | No match, diagnostic/exit | German (index 1) |
| `germanX` | German (index 1) | No match, English fallback (index 0) |

These are outcomes derived from the instructions for the stated buffer contents. File parsing, INI truncation and game startup were outside this check.

Modern config initialization later copies `007a3a50` into active field **`006fbb4c`** (`00472aff..00472b08`). Both inspected loader callers read EAX from that active field before calling `004d1750` at **`0044b28a`** and **`0044b976`**. This provides a producer-to-consumer route for normal startup; it does not exclude later writes, saved-state restoration or indirect callers changing the active field. The INI selector index is not a global proof for arbitrary loader inputs.

## Catalog conclusions and limits

**MP160-013**, checking language-file version: the marker test, compatibility flag and lookup fallback are statically supported. This routine does not visibly reject the entire file solely because the marker differs; it changes selected lookup behavior.

**MP153-008**, corrected fallback regression: the historical comparison below now verifies a mismatched admitted range and fallback table in1.5.1/1.5.2, bounded by a consistent predecessor and successor. Original versus final alone could not establish this history.

Pending: all later active-index writes, actual localized asset contents, all IDs/consumers, null/malformed input paths and rendered translations. Historical release attribution and complete format compatibility remain separate from this marker mechanism.

## Historical fallback regression: v1.5.0 through v1.5.3

The author-hosted version archives are now retained for all four releases. [This audit](scripts/audit_language_fallback_history.py) checks archive/EXE/readme hashes and internal banners, retains disassembly, decodes embedded fallback entries and records conditional out-of-table reads in [its manifest](evidence/audits/language-fallback-history.json). Reproduce with `python3 analysis/scripts/audit_language_fallback_history.py`; acquire missing archives from each manifest URL into its specified ignored path first. These are author-hosted artifacts with internal version labels, not signature-authenticated publisher releases. No EXE or language file was executed or loaded.

All four historical lookup bodies occupy `004d1850..004d187e` (46 bytes, exclusive end). Only their upper-ID immediate differs. IDs above that unsigned limit call dynamic lookup `004d17b0`. Otherwise the function computes `offset = ID*4`, reads table pointer `00563a80`, and returns the external relative-offset string when `[table] > offset`. On failed coverage it instead selects fallback base `0053d294`, indexes by `max_signed(offset-0x1e20,0)`, adds the DWORD found there to that base and returns the resulting pointer. This historical code has no1.6.0 marker test; do not import the final release's mismatch-flag behaviour into it.

| Release | Highest ordinary ID | Embedded offset entries | IDs covered by embedded table | Result when external coverage fails |
|---|---:|---:|---|---|
|1.5.0 |1935 (`0x78f`) |8 |1928..1935 | Admitted fallback range fits |
|1.5.1 |1940 (`0x794`) |9 |1928..1936 | IDs1937..1940 index beyond offsets |
|1.5.2 |1940 (`0x794`) |9 |1928..1936 | Same four-entry mismatch |
|1.5.3 |1946 (`0x79a`) |19 |1928..1946 | Admitted fallback range fits |

The table sizes are corroborated by the first payload offset (0x20/0x24/0x24/0x4c), each decoded entry and the start of the string payload, rather than inferred from lookup limits. In1.5.1/1.5.2, index9 starts at fallback+0x24: those bytes are already string data. The four DWORDs read for IDs1937..1940 are `65685400`, `726f7020`, `73692074` and `726c6120`, fragments of the embedded text rather than offsets. Adding them to the fallback base yields pointers outside every mapped PE section in the inspected image. The lookup returns those pointers; it does not dereference their strings itself. A crash or corrupt display depends on subsequent consumers and process mappings and was not observed here.

V1.5.3 supplies valid entries for those IDs: `Rear View Detail`, `Rear View From`, `Active Camera`, and `In Car Camera`, followed by six music-mode entries. This repairs the specific structural overrun while expanding the supported ID range. The predecessor/adjacent versions support the release note's introduction in1.5.1, persistence through1.5.2 and repair in1.5.3 for this mechanism. It is not evidence that every fallback failure, localized asset, malformed offset or caller was corrected.

MP153-008 therefore moves from unresolved history to **bounded static support**. Whether a particular old language file reaches these IDs requires its coverage and caller inputs; full rendered localization remains a separate validation layer. The final1.6.x marker/fallback scheme described above is a later change with a different base and entry set.

## Removed defaults-time language mapper: 00472250

The [default-block audit](scripts/audit_removed_default_block.py) now captures
complete original mapper `00472250..00472300`, its complete comparison helper
`004ee310..004ee3b1`, and the Modern publication span in
[the evidence manifest](evidence/audits/removed-default-block.json).
Original default initialization calls the mapper at `00472561`; Modern
replaces that call with a jump over the following profile/audio block.

The mapper compares buffer `007a2634` against six literal lowercase names at
`0053afd8 + i*8`: english, german, french, spanish, italian, swedish.
A matching string writes ordinal0..5 to `006fbb4c`. These are six sequential
exact case-sensitive comparisons, not the separate installation reader's
prefix comparison. If none matches, this mapper makes no local destination
write; it does not supply a fresh English fallback. Its comparator's DWORD
reads also mean byte-level string equality is not an arbitrary-pointer safety
contract; this analysis assumes normal valid storage.

Modern's previously documented INI selector performs lowercase normalization,
validates the same six names and explicitly falls back to English. At
`00472aff..00472b09`, config initialization loads validated selector
`007a3a50` and writes active index `006fbb4c`. Thus removal of the old mapper
call is consistent with relocated language selection, not removal of language
support. It also establishes the language identity of the branch operand in
the immediately following original profile-default block. The separate
[HUD/unit comparison](original-modern-hud-layout.md#default-speed-units-header-selector-reaches-the-digital-kph-path)
qualifies the MPH/KPH consequence; no newly inferred unit conversion is needed.

**Status:** done for the removed call target, six-name mapping, local no-match
contract and Modern publication route; verified static evidence. Installation
buffer provenance on every caller, later active-index writes, actual assets
and runtime fallback outcomes remain separate. No target, language asset or
instruction probe was executed; executable/database bytes were preserved.

## Original installation reader also produces the remote-prefix source

The expanded [language audit](scripts/audit_language_table_difference.py)
asserts the filename/mode, zero-fill setup and indexed-copy instructions in
[its manifest](evidence/audits/original-modern-language-table.json), reusing
the already captured complete original reader `004a6e10..004a6f61`.
This closes the selected producer gap for buffer `007a26b4`.

Original's reader clears5120 bytes from `007a2634`, opens literal
`install.win` with mode `rt`, and repeatedly reads into its local buffer with
count127. It removes LF and CR when found, skips a processed empty buffer,
and copies each retained NUL-terminated result to:

`007a2634 + (record_index << 7)`

It increments the record index after each copy. Consequently:

| Processed record | Destination | Verified consumer |
|---:|---|---|
|0, first nonempty result | `007a2634` | Existing language-name selection |
|1, second nonempty result | `007a26b4` | Original six-byte `remote` prefix classifier `004b62a0` |
| Later results | Base+128×index | Consumers not qualified here |

The [config-load producer chain](original-modern-config-loading.md#mediaaudio-gate-snapshots-the-original-remote-prefix-classification)
then stores that classifier's0/1 return at `006fbb54`. This identifies the
source as installation-file record data; it does not establish that `remote`
means multiplayer, a remote player, a network mount or any other precise
external mode. Those meanings require separate evidence.

The cleared extent accommodates40 slots of128 bytes, but the shown copy loop
has **no local40-record bound**. Do not describe the zero-fill size as enforced
input admission. The read helper's return is not checked before scanning the
buffer; its exact failure and truncation contract is not established here.
“Second nonempty result” therefore describes ordinary successful processing,
not a guarantee about arbitrary long lines, failed reads or malformed files.
Record/address arithmetic and byte copies also retain machine-width/access
requirements in a faithful reconstruction.

The Modern selector documented above reads only the language setting from
INI instead of this installation-record path, and its config-load tail
explicitly writes0 to `006fbb54`. No whole-program exclusion of other file
readers, aliased/bulk field writes or later initialization is claimed.

**Status:** done, verified static for this original source producer and its
classifier/publication link. Actual file contents/provenance, all callers,
read-helper failure/truncation, other record consumers, later writes and
runtime media/audio effects remain unresolved. No installation file was
opened through the target, and no game/API/instruction probe was executed.

## Installer settings move to early INI, but RemoteOnly is not retained in final

**Verified static local configuration paths; startup success untested.** The [installer-settings history audit](evidence/audits/install-settings-history.json), reproduced with `python3 analysis/scripts/audit_install_settings_history.py`, pins supplied original, author-hosted1.1.0 and official final EXEs. It reuses the original processed-record ownership and remote-prefix publication above, plus the [config-tail comparison](original-modern-config-loading.md#mediaaudio-gate-snapshots-the-original-remote-prefix-classification).

| Settings stage | Language source | Remote/media gate source |
|---|---|---|
|Supplied original |First nonempty processed`install.win` record |Second record's six-byte`remote` prefix classification; published to`006fbb54` |
|Early Modern (1.0.0 and 1.1.0 checked) |`[NFS3] Language`, default`english`, capacity8, profile-string API |`[NFS3] RemoteOnly`, integer default0, normalized nonzero→1; published to`006fbb54` |
|Official final1.6.1 |INI language selector, already mapped above |Config-tail literal0 store; early RemoteOnly helper span replaced by NOPs |

Early complete33-byte helper`004b62a0..004b62c1` sets EBP to section`NFS3`, EBX to key`RemoteOnly`, EDX0 and calls`004fb6f0`. That complete19-byte wrapper passes the filename buffer`007a263c` to imported GetPrivateProfileIntA. The result is tested:0 remains0, any nonzero becomes1. Config tail`00472b38` calls this helper and`00472b43` publishes EAX to`006fbb54`, retaining the original caller's destination while changing the source.

The original decoder at `004b62a0..004b6311` is already gone in 1.0.0. The 33-byte INI helper occupies its entry, and the rest of the old code range is reused by two adjacent INI readers. The reader at `004b62c4` uses `VideoDriver` with default `d3d`. The one at `004b62f0` uses `VideoName` with a null default pointer. The original encoded prefix storage at `0055fdc0` holds the `RAM` pool label in this build. See the [renderer-loading analysis](original-modern-renderer-loading.md) and the [early data inventory](original-modern-differences.md#the-largest-code-changes-in-100).

Early language selector`004a6eb0..004a6f0a` supplies key`Language`, default`english`, destination`007a2634` and capacity8 to`004fb704`. That complete21-byte wrapper calls GetPrivateProfileStringA using the same filename buffer. The selector then normalizes/compares language names and publishes the selected index; full string/failure behavior remains governed by the linked language analysis. Filename-buffer initialization is a separate startup-path requirement; a static buffer address is not an observed valid filename.

Final's checked config tail`00472b1d..00472b2b` clears ECX and writes zero to`006fbb54`. The former early33-byte RemoteOnly helper span is NOPs, and the final file contains no case-insensitive ASCII`RemoteOnly` literal. This is a local changed producer plus a bounded string census, **not proof that every later alias/bulk write or computed setting name is absent**. The next section dates the removal to 1.4.0.

A literal-search qualification matters: early1.1.0 lacks the lowercase filename literal but retains **one case-insensitive INSTALL.WIN occurrence**, within`RENDITION not yet supported (INSTALL.WIN)`. This diagnostic is not itself a file-open call, nor is its presence evidence that the new INI path still depends on that file. Its complete caller/lifetime is not qualified by this audit. Final has no case-insensitive ASCII occurrence. Original file reading is established through the captured open/read/copy path, not merely its filename string.

**MP100-022 advances to partial historical support:** the original installer-record settings path is replaced by early INI selectors, while the old bullet's “Language and RemoteOnly moved to INI” must not be presented as final Modern's configuration contract. Actual startup without the file, every file-access path, original file/read failures, later gate writers remain unverified. `RemoteOnly` is the observed key name; it is not independently equated to multiplayer or a particular external-media arrangement. No installer file, INI, game, API, instruction probe or Ghidra database was executed or changed.


## RemoteOnly reader removal is dated 1.3.1 to 1.4.0

The [historical removal audit](evidence/audits/remoteonly-removal-history.json), reproduced with `python3 analysis/scripts/audit_remoteonly_removal_history.py`, pins both author-hosted archives, EXEs and shipped `nfs3.ini` members. It dates the earlier110/final observation above to131→140.

|Selected evidence |131 |140 |
|---|---|---|
|Shipped INI |`RemoteOnly=0` present |Entry absent |
|Case-insensitive ASCII key census in EXE |One occurrence |Zero occurrences |
|Reader `004b62a0..004b62c1` |Loads NFS3/RemoteOnly, caller default0; calls shared integer wrapper; normalizes nonzero result to1 |All33 bytes are NOP |
|Caller `00472b38` |CALL `004b62a0` |MOV EAX,0 |
|Publication `00472b43` |Stores EAX to `006fbb54` |Same store, now receiving literal0 |

The131 wrapper `004fb6f0..004fb713` includes shared override logic before GetPrivateProfileIntA at `004fb70a`, using filename buffer `007a263c`. Its earlier helper/parser branches are not fully qualified here: **caller default0 is not proof that every wrapper route passes fallback0 to the API**. This differs from blindly carrying the110 wrapper contract forward. The selected reader's final zero/nonzero normalization is explicit.

MP140-067 gains partial static support for removing this named setting/reader. The vendor adjective “useless” is not established. Literal absence does not exclude computed names, and this does not prove all writers of the destination, downstream media/network effects, INI I/O success or whole-game startup. No target/API instructions were executed and no executable or saved database changed.


### Direct references to the media/audio gate persist after removal

A linear `objdump -d -Mintel` scan of the supplied original and all eleven retained Modern `nfs3.exe` archive members counted decoded operands explicitly naming `0x6fbb54`. For every build the config-tail store was the only direct write found. The other decoded references were loads or comparisons.

| Build | Direct reads or comparisons | Direct store |
|---|---:|---|
| Supplied original and retained 1.0.0–1.3.1 | 24 | `00472b43` |
| 1.4.0 | 22 | `00472b43` |
| 1.5.0 and 1.5.1 | 20 | `00472b24` |
| 1.5.2 | 20 | `00472b20` |
| 1.5.3, 1.6.0 and 1.6.1 | 18 | `00472b25` |

A follow-up scan of the retained 1.0.0 archive found the same 25 decoded instruction lines as 1.1.0, identical in address and bytes. It includes the one config-tail store and the same 24 reads or comparisons.

The 1.4.0 change therefore removes the documented INI source while leaving many consumers in the executable. Counts describe decoded direct operands. They do not establish reachability or account for computed addresses, aliased or bulk writes, or instructions missed by linear disassembly.

Comparing the addresses between consecutive releases isolates the changes. In 1.4.0, the [TCP dialog’s alternate-menu check](original-modern-network-port-menu.md#nonzero-remoteonly-selected-a-different-menu-path-before-140) at `0043fe57` and the frontend helper read at `00473013` disappear. The frontend movie gate moves from `0047312b` to `0047312f` and still branches to `00473169` on a nonzero value. The idle-movie gate moves from `00496217` to `00496213` and still rejects a nonzero value, now via a branch to `004962bb`. The new locations therefore account for two address changes without reducing the count of consumers.

The lost reference at `00473013` was inside a 12-byte helper at `00473010` in the original and 1.3.1. It compares the gate to zero, preserves EBP, and leaves the result in flags without changing EAX. Its only decoded direct call, at `00473126`, immediately repeats the same comparison at `0047312b` before branching, overwriting the helper's flags. Version 1.4.0 pads the old body with NOPs and replaces the call with a test of title-movie availability bit 0 at `007a2768`. The surviving inline gate check follows that new test. This accounts for a redundant read disappearing while a separate availability condition was added.

In 1.5.0, the remaining frontend movie reference at `0047312f` and the title-draw reference at `00472fc4` disappear. In 1.5.3, the original music loader's reference at `0041004d` and its race-loading wrapper's reference at `00477fd3` disappear. The final 18 read addresses are already present at the same addresses in 1.5.3.

## Six language tables enter the140 package

**Bounded static support for MP140-070.** The [package audit](evidence/audits/language-asset-introduction.json), reproduced with `python3 analysis/scripts/audit_language_asset_introduction.py`, verifies the exact author-hosted131/140 archive hashes and inventories every path under `fedata/text/`.131 has none;140 has exactly the six files below. This is a package-content change, separate from the EXE language-selection mechanisms above.

|140 member |Bytes |Entries |
|---|---:|---:|
|`fedata/text/text.eng` |35,547 |1,933 |
|`fedata/text/text.fre` |37,059 |1,933 |
|`fedata/text/text.ger` |34,777 |1,933 |
|`fedata/text/text.ita` |35,920 |1,933 |
|`fedata/text/text.spa` |37,809 |1,933 |
|`fedata/text/text.swe` |33,824 |1,933 |

Each begins with7,732 bytes of little-endian offsets. The first offset equals that table extent; offsets increase strictly, and each string's NUL terminator ends exactly at the next offset or file end. The audit therefore accounts for the whole byte partition of each pinned asset and records its hash. This validates these files' structure, not a general parser for arbitrary inputs.

The inclusion claim advances vendor-only→bounded-static at this package scope.131 could still use language assets supplied by the installed game; absence from a patch archive does not mean language support was absent. First availability in alternate distributions, retail-versus-patch wording changes, codepage/font interpretation, translation quality and runtime loading remain unverified. Later [150→151 table changes](original-modern-localization-151.md) have different entry counts and must retain their version-specific indices. No assets were installed and no target instructions or Ghidra writes were performed.

### The final English fallback explicitly copies its terminator

The 1.6.0 language reader at `004a6ea0` and the 1.6.1 reader at `004a6e68` both pass an eight-byte buffer to the INI string reader, try six language entries, and use index zero if none match. The unmatched-name path in 1.6.0 passes ECX=7 to the bounded copy at `004a6eed`. Since `english` has seven nonzero bytes, that copy leaves the eighth destination byte as supplied by the preceding reader. The 1.6.1 path at `004a6eb2` instead calls the NUL-terminated copy helper `004f93b8`, which writes all eight bytes including the terminator. The same selector is published to `007a3a50` in both builds. This is a local write difference. No missing terminator or language-selection failure was observed at runtime.

The six-entry name pointer table at `0055fd24` and its six quoted names above match in the supplied original, retained 1.6.0 and official 1.6.1. The 1.6.0 and 1.6.1 selectors both walk that table in order, call `004ee310` for each candidate, and publish the matching index to the same slot. Thus the final startup relocation and fallback-copy change preserve the numeric mapping (English 0 through Swedish 5). The original obtains the selector input from `install.win` and uses its separate prefix-comparison path, so preserving the names does not establish identical acceptance of arbitrary strings.

The file-backed table at `0055fd24` resolves to the same six strings in the same order in every retained Modern archive from 1.1.0 through 1.6.1. The inspected early selector call sites in 1.1.0, 1.2.0, 1.3.1 and 1.5.0 also index this table and call the same comparison entry `004ee310`. This extends the language-index evidence across the configuration-reader changes. It does not establish unchanged downstream translations or matching semantics for all caller inputs.

The seven-byte fallback is present in all ten retained releases before 1.6.1. Its argument setup starts at `004a6eed` in 1.1.0, `004a6ee7` in 1.2.0–1.3.1, `004a6ea6` in 1.4.0, and `004a6ede` in 1.5.0–1.6.0. Each loads ECX=7 and the same source and destination, then calls a byte-identical bounded-copy wrapper at its release-specific address. The final 1.6.1 call replaces that sequence with the explicit eight-byte copy described above.

The full 161-byte comparison routine at `004ee310..004ee3b0` is byte-identical in the supplied original and every retained Modern archive (span SHA-256 `e2de07c2e8ce74e666f01edb1271e76c31a6a73b59b63c5fc7fbc0628e6a21d5`). It compares DWORDs and resolves differences byte by byte, with a zero result for equal NUL-terminated names. It performs no case conversion itself. In the Modern selector, case normalization happens upstream in the language buffer, then this routine compares the normalized name to the table entry. The original selector's prefix comparator remains a different call path even though this full-string comparator also exists in its executable.

The 1.6.1 selector also changes the lowercase helper's register interface. In 1.6.0, the call at `004a6ebf` passes the buffer in EDI to the in-place loop at `004f93cc`. In official 1.6.1, the call at `004a6e89` passes it in EAX to `004f93dc`, which supplies the same pointer as both source (ESI) and destination (EDI) to the shared loop at `004f93c8`. Both entry points preserve ESI and EDI. The 1.6.0 loop leaves EAX zero on normal completion, while the 1.6.1 wrapper returns the original pointer in EAX. Both selectors reload EAX from the name table before comparing.

Disassembly of the retained releases confirms that the 14-byte mapper at `004f0ae0..004f0aed` is identical in 1.6.0 and official 1.6.1. It adds `0x20` only to ASCII `A` through `Z`. With the direction flag clear and a NUL-terminated buffer, both selector call paths convert the same bytes in place and write through the terminator. This establishes the local normalization behavior by static inspection.

Direct extraction of `nfs3.exe` from each retained Modern archive and disassembly of the selector gives the following call sites. Each of the ten pre-1.6.1 helpers has the same 20 instruction bytes apart from the relative displacement of its call to `004f0ae0`.

| Retained releases | Selector call | Lowercase entry | Buffer register |
|---|---|---|---|
| 1.1.0 | `004a6ece` | `004f93b0` | EDI |
| 1.2.0, 1.3.0, 1.3.1 | `004a6ec8` | `004f93c8` | EDI |
| 1.4.0 | `004a6e87` | `004f93c8` | EDI |
| 1.5.0, 1.5.1, 1.5.2, 1.5.3, 1.6.0 | `004a6ebf` | `004f93cc` | EDI |
| 1.6.1 | `004a6e89` | `004f93dc` | EAX |

The byte mapper itself matches in all eleven releases (span SHA-256 `12faceab764ccdbbbeeaffb3213def7775e07263b5d2a97f620a888f07514172`). Thus 1.6.1 is the first retained release to switch this selector to the EAX wrapper, with the same ASCII mapping throughout the retained Modern history. This comparison covers the normalization step after the configuration reader returns. Reader precedence and handling of overlong values are separate questions.

### Both installer-setting replacements are present in 1.0.0

The retained 1.0.0 archive ships `Language=English` and
`RemoteOnly=0` in `nfs3.ini`. Its RemoteOnly reader at
`004b62a0..004b62c1` differs from 1.1.0 only in the key
pointer, which resolves to `RemoteOnly` at `0053ee98`.
It uses section `NFS3`, defaults to zero, normalizes a
nonzero result to 1, and reaches the same publication at
`00472b43`.

The 1.0.0 language setup at `004a6eb4..004a6ed2`
passes the `Language` key at `0053ee30`, default
`english`, an eight-byte capacity and destination
`007a2634` to the same profile-string wrapper as 1.1.0.
The selector checks the same six names and publishes
its ordinal at `004a6f07`. These two paths establish the
1.0.0 migration for the inspected settings. Complete file
access coverage and startup without the installer file
remain unverified.


In both 1.0.0 and 1.1.0, the only case-insensitive ASCII
`install.win` match is at file offset `13e7d1h`, inside
the Rendition diagnostic at VA `0053fdb4`. The executable
pushes that string at `004b5e11` and passes it to
`USER32.MessageBoxA` through IAT slot `00534764` at
`004b5e18`. The 1.0.0 renderer dispatch table at `004b5994`
lists `004b5e0a` as the branch for indices 9 and 10.
This identifies the retained literal's direct use as dialog
text. The scan leaves computed filenames and runtime
reachability open.

### Modern 1.4.0 removes the remaining installer filename literal

Each retained EXE from 1.0.0 through 1.3.1 has one
case-insensitive ASCII `install.win` match, at file offset
`13e7d1h` in the Rendition message. The complete 26-byte
dialog and exit-call sequence at `004b5e0a..004b5e24`
matches in those five builds. In 1.4.0 that code window
contains 26 NOPs and the filename match disappears.
It remains absent through 1.6.1. The hosted original has
three matches, including the renderer message and the
filename used by its installer-record reader.

This dates removal of the literal and the obsolete dialog
sequence. The check covers ASCII literals and the named
instruction window, leaving computed paths outside its scope.

### Menu item flags still depend on the stored value

The hosted original and official 1.6.1 retain the following checks at the same addresses. With a nonzero `006fbb54`, each successful lookup through `00442a40` sets bit 0 in the byte at item+4. With zero, these branches skip the OR and leave the existing bit untouched.

| Flag read | Lookup names resolved in both EXEs |
|---|---|
| `00440682` | `racenet`, `modem`, `serial` |
| `00440936` | `creategame` |
| `00442ab5`, `0044d141` | `AudioB` in two separate call paths |
| `00453068` | `SETUP_ONEPLAYERBUTTON`, `SETUP_TWOPLAYERBUTTON`, `SETUP_LOADBUTTON` |

Reproduce by disassembling the named branches and resolving the lookup arguments as PE strings. These item-state changes are separate from the [alternate TCP menu branch removed in 1.4.0](original-modern-network-port-menu.md#nonzero-remoteonly-selected-a-different-menu-path-before-140). The [Connect menu comparison](connect-menu-dispatch-crosswalk.md) documents the separate removal of the RaceNet callback store. The resulting visibility of each item depends on the loaded menu and other state writes.


In both executables, ordinary navigation at `0044a76c` tests the accumulated item flags with mask `0x1101` and rejects the candidate at `0044a772` when any tested bit is set. Thus bit 0 disables ordinary selection. This says nothing about drawing the item. The [selection-state analysis](connect-menu-selection-state.md#disabled-items-and-racenet-fallback) also records why an already selected item or another dispatch path needs a separate check.


The first-screen gate at `00453068..004530ad` is byte-identical in the hosted original, retained 1.0.0 and official 1.6.1. In all three, the same addresses resolve to the three Setup tokens. With a nonzero flag, it disables ordinary selection of any matching items before continuing at `004530ad`. With zero, it skips all three lookups. This links the flag to ordinary local-game entry choices as well as music, movies and the separate connection menu.

### Two car artwork checks report unavailable when the flag is set

Both helpers first resolve the car model through `004392b0`. A nonzero `006fbb54` then makes them return zero before formatting the artwork path or calling the resource existence check at `004e0e60`.

| Checked PE VA span (end exclusive) | Filename on the ordinary path | SHA-256 |
|---|---|---|
| `004530c0..00453155` | `SH<model>.qfs` | `e5795437b6d924fff45a9b7603bb763481e95f7610c5fe9353fef38d34da0f57` |
| `00453160..004531fd` | `IN_<model>.fsh` | `b4716ad33ac3bf0d80e7417bf5532953717ac4737b0929000fce32229048d7d5` |

The spans and format strings match in the hosted original, Modern 1.0.0 and official 1.6.1. The reads are at `004530d4` and `00453174`, respectively. The flag changes the availability result from these two helpers. Actual artwork display and other file access paths remain untested.

### Direct reference map from original to final

The map covers every decoded direct operand referring to `006fbb54` in the hosted original and official 1.6.1. Reproduce with `objdump -d -Mintel <exe>` and filter for `0x6fbb54`. The [release census](#remoteonly-reader-removal-is-dated-131-to-140) explains changes between the endpoints.

| Path | Original read addresses | Final change |
|---|---|---|
| Audio allocation, state update and cleanup | `00410335`, `00410375`, `00410532`, `004107eb`, `004109d6`, `00410a45`, `00410aa4` | All seven remain at the same addresses. |
| Pathfinder events and indexed sound | `00413343`, `004189a4`, `00418c76` | All three remain. See [audio branch details](original-modern-music-selection.md#two-retained-remoteonly-audio-checks). |
| TCP dialog substitute | `0043fe57` | Removed in 1.4.0. |
| Menu item state | `00440682`, `00440936`, `00442ab5`, `0044d141`, `00453068` | All five remain. |
| Car artwork availability | `004530d4`, `00453174` | Both remain. |
| Title drawing, helper and movie admission | `00472fc4`, `00473013`, `0047312b` | The helper disappears in 1.4.0. The title movie check moves to `0047312f` in 1.4.0, then disappears with the drawing check in 1.5.0. |
| Music loading | `0041004d`, `00477fd3` | Both removed in 1.5.3. |
| Idle demo movie | `00496217` | Moves to `00496213` in 1.4.0 and remains there. |

That accounts for 24 original and 18 final reads or comparisons. The respective direct producer stores are `00472b43` and `00472b25`. Indirect accesses and runtime reachability are outside this census.

### The flag record and the temporary music directory occupy separate slots

In the hosted original, a linear `objdump -d -Mintel` scan finds one decoded operand naming the exact second-record address `007a26b4`. It is the classifier argument at `004b62f1`. The install reader writes that slot by calculating its address from the record index. Computed and interior references are outside this operand scan.

The next slot, `007a2734`, receives processed record 2 (the third nonempty result) by the same indexing rule. The original music loader pushes that slot at `00410214` and passes it with the format `%stemp.mus` at `00536880` to `004df690` at `00410222`. This establishes a path prefix from a separate installer record. The second record controls admission via the flag. The third supplies the prefix for this temporary music filename. See the [music-copy comparison](original-modern-music-selection.md) for Modern's source-file path. Actual installer record contents and effective filesystem paths remain unverified.

### Packaging and entry counts across releases

None of the six `fedata/text/text.*` language members appears in the retained 1.0.0–1.3.1 archives. All six appear from 1.4.0 onward and follow the same byte-change boundaries.

| Modern release | Entries per language | Member bytes compared with the previous retained release |
|---|---:|---|
| 1.4.0 | 1,933 | All six first appear |
| 1.5.0 | 1,936 | All six change |
| 1.5.1 | 1,941 | All six change |
| 1.5.2 | 1,941 | All six match |
| 1.5.3 | 1,947 | All six change |
| 1.6.0 | 1,955 | All six change |
| 1.6.1 | 1,955 | All six match |

The comparison verifies all 42 packaged tables. The first little-endian DWORD gives the byte length of the offset array. In each file, offsets increase strictly and each string's first NUL ends exactly at the next offset or at EOF. Reproduce with `7z l -slt`, then hash each decoded member and validate its offset array. These counts describe packaged entries. They leave the meaning of individual changes and runtime compatibility open.

### Existing localization slots also change

Comparing the decoded string bytes at each shared zero-based index separates changes to existing slots from growth at the end of the table. The offset array itself is excluded from this comparison.

| Transition | English | German | French | Spanish | Italian | Swedish | Extra slots per language | Shared indices changed in all six |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1.4.0 → 1.5.0 | 7 | 4 | 3 | 4 | 4 | 4 | 3 | 157, 1283, 1504 |
| 1.5.0 → 1.5.1 | 1 | 1 | 2 | 1 | 1 | 1 | 5 | 1932 |
| 1.5.1 → 1.5.2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | None |
| 1.5.2 → 1.5.3 | 3 | 3 | 2 | 3 | 3 | 5 | 6 | 1283, 1504 |
| 1.5.3 → 1.6.0 | 6 | 6 | 6 | 7 | 7 | 6 | 8 | 1929–1933, 1936 |
| 1.6.0 → 1.6.1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | None |

The first six numeric columns count changed shared indices, excluding the extra slots. To reproduce, split each validated table at its offsets, strip the terminating NUL from each slice, and compare the two lists index by index through their common length. Extra slots are the difference in list length. This comparison tracks byte changes at numeric IDs. It leaves string meaning, moves between IDs and the corresponding executable consumers to the relevant feature traces.

One of the changed slots is a verified relocation. The track-length formatter `00456590` loads ID 1936 at `004565f2` in 1.5.3 and ID 1930 there in 1.6.0, then calls the localization lookup at `00456605`. All six packaged tables contain the same `km` bytes at the selected index in each release, including index 1930 in 1.6.1. This follows the same consumer that [moved from ID 1932 to 1936 in 1.5.1](original-modern-localization-151.md). Separately, the [frame option trace](original-modern-frame-setting.md) maps the old IDs 1932–1933 to four new choices at 1951–1954. Mixing executable and table releases can therefore change what a numeric ID refers to, even when a table contains enough slots. This check establishes the packaged strings and executable operands. Display and fallback paths have separate evidence.

The relocated `km` entry is protected by the 1.6.x marker check. Both 1.6.0 and 1.6.1 inspect ID 1929 for `v1.6.0`. The 1.5.3 English table instead has an occupied-port message at that index and a port label at 1930. With that older table successfully loaded, the marker comparison sets the mismatch flag, and the lookup for ID 1930 takes the embedded fallback. The offset array at `0053d294` in 1.6.0 and `0053d310` in 1.6.1 gives `km` at slot 2 in both. Thus the checked older table cannot supply its port label to the 1.6.x track-length formatter on the ordinary mismatch route. This result follows from the asset and executable branches. It does not cover assets that spoof the marker or actual rendered output.

### Local Swedish text installation

The original and final language loaders both map ordinal 5 to `text.swe`. Older installations could already have supplied this file separately from the patch archive.

The local Wine copy at `FEDATA/TEXT/text.swe` matches the 1.6.1 archive member (SHA-256 `c64f1ac7be5bfe762c9b6a961415c994e132c66dc3660bd5763d54eeedfc9b9a`). The same installation has [English speech banks and no Swedish speech directory](original-modern-sound-bank-language.md#local-installation-has-english-banks-and-no-swedish-speech-directory). Those files are consistent with the executable's independent Swedish text and English speech requests. Actual loading and display remain untested.

### Version-marker compatibility across packaged tables

All 30 shipped language tables from 1.4.0 through 1.5.3 cover ID 1929 and lack the exact `v1.6.0` marker there. All 12 tables shipped with 1.6.0 and 1.6.1 contain it at ID 1929. Both executables compare that entry against the same marker, so either accepts the marker in either release's six tables. With an older table successfully loaded, ordinarily covered IDs below 1929 still use the external strings, while IDs 1929–1954 use embedded strings. A mismatch therefore produces a mix of external and embedded text.

Decoding all 27 embedded strings from `0053d294` in 1.6.0 and `0053d310` in 1.6.1 produces identical byte strings at every index. Reproduce by resolving the DWORD at file offset `1929 * 4` in each packaged table, then decoding 27 relative DWORD offsets at each executable's embedded table base. This verifies the packaged marker and fallback payloads. It leaves successful loading and rendering outside the comparison.

### Embedded fallback matches the English extension range

In the 1.6.1 package, the 26 embedded strings for IDs 1929–1954 match the external English table byte for byte at the same IDs. ID 1928 is the sole difference in the 27-entry comparison. Its external English entry is `Exit Game`, while embedded slot zero is empty. The lookup's version-mismatch branch starts at ID 1929, so a mismatched file still supplies its own ID 1928 if that entry is covered. A failed coverage check at ID 1928, or at any lower ordinary ID, returns the empty embedded slot instead.

Reproduce by resolving the 27 embedded offsets at `0053d310` and comparing the NUL-terminated payloads with the corresponding indices of archived `fedata/text/text.eng`. This explains why the version-mismatch route uses English bytes for the extension range. It leaves the resulting screen text unobserved.

The reverse pairing shows why the guard is release-specific. If 1.5.3 successfully loads any shipped 1.6.0 or 1.6.1 table, its lookup at `004d1850` checks coverage without examining the version marker. The newer table covers ID 1936, so the formatter's kilometre branch at `004565f2` receives a pointer to that external slot. All twelve newer assets contain an empty string there. The formatter passes it through at `0045660a` instead of receiving `km` as it would from any of the six matching 1.5.3 assets. This is a derived result for a mixed-version asset pairing on the kilometre branch. No asset was installed or rendered to test it.
