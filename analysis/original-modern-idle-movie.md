# Original versus Modern: idle movie admission and available-file cycling

## Scope

Static paired comparison of controller **`00496200`**, using the [baseline identities](original-modern-differences.md). Reproduce with `python3 analysis/scripts/audit_idle_movie_difference.py`; the [manifest](evidence/audits/original-modern-idle-movie.json) retains complete original `00496200..004962fd` and Modern `00496200..004962c2` envelopes, the Modern availability builder and file-attribute wrappers, and identical timer/input helper bodies. No movie playback, window interaction, instruction probes or Ghidra writes.

## Availability replaces a single disable gate

Original begins by rejecting nonzero gate global `007a1fdc`, then nonzero `006fbb54`. Modern instead requires **`[007a2768] & 0x0e != 0`**, then also rejects nonzero `006fbb54`. This requires at least one demo bit1..3, rather than accepting a title-only availability mask.

Modern mask builder **`004a2f90..004a2ffc`** first clears the entire DWORD `007a2768`. If **bit11 of `0055eb2c`** is set, it skips all file checks and returns zero. The [settings-loader analysis](original-modern-startup-policy.md#3-current-settings-exact-defaults-and-immediate-effects) independently establishes that the final executable’s **`NoMovies`** key sets that bit for a nonzero setting. The release notes call the option NoMovie; this chapter preserves the actual loader key instead of silently treating those spellings as proven aliases.

Otherwise the builder checks directory `007a2cb4`, appends each of four names and sets the corresponding bit only for a file attribute result that exists and is not a directory. Its helpers call **GetFileAttributesA through IAT `00534520`**, distinguish invalid attributes `ffffffff` and directory bit10h, and preserve the loop’s ECX/EDX in the attribute wrapper. These are file-availability checks, not decoder success tests.

| Bit/index | Modern filename pointer | Name |
|---:|---|---|
| 0 | `0053beac` | `titleav.mad` |
| 1 | `0053beb8` | `demoav1.mad` |
| 2 | `0053bec4` | `demoav2.mad` |
| 3 | `0053bed0` | `demoav3.mad` |

Modern’s table at **`004961f0`** holds these filename pointers. Original’s same-address table holds **code targets** for its four-way switch; its case arms load the corresponding filename pointers. Table addresses cannot establish identical data types across versions. Modern’s builder has a direct startup call at `004a3e66`; the expanded startup witness and its ordering are recorded below. No claim is made that changing the setting dynamically rebuilds the mask immediately.

## Idle timer and inactive application gate

Both versions compare two current input-state values `0055e5e4/e8` with remembered values `0055e550/54`. Changes copy the new values and reset idle timestamp `0055e548` through **`004961e0`**. That complete helper is identical and copies current counter `0079c1a4`. Both compare the wrapping subtraction `current−timestamp` against signed **`0x1400` (5120)** before playing. This chapter does not assign seconds to those raw counter units or generalize the signed comparison across arbitrary wraparound states.

Original also calls **`004438b0`**, which simply returns byte `00558b10` in AL, and resets the timer when nonzero before proceeding with the remaining checks. Modern moves that check after the unchanged-input comparison and adds **`009f3d4c != 0`** as a prerequisite. Inactivity or nonzero returned input byte branches to timestamp reset at `004962b6`, then returns0. It therefore keeps resetting the timer while that gate is closed, rather than merely postponing an already-expired playback attempt.

The [window-handling comparison](original-modern-window-handling.md) establishes the producer: Modern’s WM_ACTIVATEAPP handler stores raw wParam at `009f3d4c`, and window creation/destruction also set/clear it. Thus the verified gate is **application activation**, which is broader than an explicit minimized-window query. No IsIconic call appears in this retained controller; the release-note claim about minimized demos is partially supported by the activation gate, without assuming every driver/minimize event sequence was tested.

## Selection and return behavior

Once admitted and timed out, Modern stops current music through `004109d0`, increments the low byte of stored selector `0055e54c`, masks that byte with3, and tests the corresponding availability bit. It repeats until it finds a set bit, stores the selector, loads the filename pointer and calls `004960e0`. The admission mask guarantees a set bit among1..3 for ordinary selector state0..3. Only AL is incremented/masked, so arbitrary nonzero upper selector bits must not be silently normalized by a reconstructed full-width `selector = (selector+1)&3`.

Original selects the current value first through a switch for unsigned values0..3; after playback it increments and uses signed IDIV4 for the next selector. Modern increments before selection and skips unavailable files. These are separate ordering and availability changes, not just a rewritten switch.

Both paths then request menu music through `004104f0` with operation22, configured menu level `006fbbe8` and EBX=0, reset the timestamp and return1. That return denotes taking the playback-request path; no aggregate decode/audio success check is established. Early rejection paths return0. The [movie-volume comparison](original-modern-movie-volume.md) separately documents the menu-level parameter override inside playback.

## Catalog conclusions and follow-up

- **MP140-029:** partial static support. NoMovies bit11 forces availability mask0, and the idle controller requires demo availability. Local startup ordering is verified below; live option changes and all application paths remain unverified.
- **MP140-030:** partial static support. An inactive application resets the idle timer; the Windows activation producer is independently documented. Minimize/restore behavior under particular drivers and runtime timing remain untested.
- **MP140-031:** partial static support for startup-scanned availability filtering and idle selection. Original already checks existence inside the playback wrapper; live file changes, all request paths and introduction remain unverified.
- Additional verified differences: file-existence filtering, switch-to-filename table conversion and increment-before-selection.

The follow-up below retains startup ordering, intro admission and the playback wrapper. The complete purpose and producers of gate global `007a1fdc`, live mask rebuilding and decoder success remain separate follow-ups.

## Follow-up: startup ordering and title admission

The expanded Modern startup witness **`004a3e3f..004a3e6b`** establishes this local sequence:

1. Calls `004a6e10`, `004a6e68`, then path initialization `004a6ec4`.
2. Calls settings loader **`004b5580`** at `004a3e4e`.
3. Calls command-line parser **`004a5080`** at `004a3e59`; a zero result branches to outer exit `004a3f6c`.
4. On nonzero, calls movie-mask builder **`004a2f90`** at `004a3e66`.

The [command-line comparison](original-modern-command-line.md) establishes Modern’s `-nomovies` table entry at index11 and matching flag-bit write; the [settings-loader report](original-modern-startup-policy.md) establishes the NoMovies INI branch. Thus both parsed sources precede the builder on this path and use bit11. This is not proof of runtime rereading, every alternate startup path or successful settings/resource initialization.

The frontend setup prefix is retained from entry **`004730d0`**, ending at the reviewed movie-admission continuation (original `00473169`, Modern `0047314d`). Original checks `006fbb54 == 0`, abort flag `0055e88c == 0`, byte `0055eb2d & 8 == 0` (the same DWORD bit11), and `0055b03c != 0` before requesting `titleav.mad`. Modern instead reaches a check of `0055b03c != 0` followed by **mask bit0** at `00473135`, then requests the same filename at `00473143`. It resets the idle timestamp afterward; original also explicitly writes movie selector1 after its request. These are caller-prefix differences, not equivalence of every setup path. Other setup policy changes remain outside this bounded movie branch review.

## Follow-up: playback wrapper, relocated path and CPU-tier input

The paired **`004960e0..004961db`** wrapper envelope is now retained. Both versions first reject nonzero **`007a1fdc`**, concatenate a movie-directory buffer with the requested filename, check existence through `004e0e60`, prepare playback, call `00495bc0`, then restore state. Both return1 even on their early rejection route, so callers cannot treat the wrapper’s result as proof that a movie was decoded or played. It contains no direct bit11 or mask test; those policies are enforced by the reviewed callers and mask builder.

The directory source operand at **`00496104`** changes from original **`007a32b4`** to Modern **`007a2cb4`**. Aside from that operand byte, the prefix through `0049616c` is byte-identical; the suffix `004961ab..004961db` is also identical. Modern later uses the old address `007a32b4` as its RNG state, documented in the [playlist report](original-modern-music-selection.md#modern-playlist-seeding-and-race-load-update-placement). This is a concrete global-storage reuse, not evidence of a shared path/RNG union in either single version. The buffer contents and all initialization writes are not reconstructed by this operand comparison alone.

The middle block changes its interpretation of **`005652a4`**. Original compares it with133,000,000 and200,000,000 to choose ECX1,2,3; below the first threshold it also forces local field+7eh to1. Modern computes the signed value minus1, clamps ECX to1..3 and forces that local field when the unclamped result is at most1. The existing [CPU-tier analysis](original-modern-cpu-tier.md) verifies the producer changing from a frequency-like estimate to a small feature/family score. This identifies the formerly unnamed second consumer as the movie wrapper’s ECX playback input; its downstream display-conversion use is traced below, while visual-quality acceptance remains unverified. It offers partial static support for **MP100-019** without claiming a measured improvement or historical introduction proof.

The [startup slot comparison](original-modern-startup-paths.md#original-installer-records-and-final-path-slots) now supplies the directory producers. The original's 26th processed `install.win` record lands at `007a32b4`; the local record is `G:\FeData\movies\`. The final initializer writes `.\fedata\movies\` to `007a2cb4`. For a `titleav.mad` request reaching the shared append and existence check at `00496126..00496157`, those initialized values yield `G:\FeData\movies\titleav.mad` and `.\fedata\movies\titleav.mad`, respectively. `G:` comes from this installation's file. Admission, effective working directory, drive mapping and playback remain runtime conditions.

Remaining work: precise original rating accuracy, decoder consumption of ECX/local field, producers and complete semantics of `007a1fdc`, and runtime movie acceptance. No new game, decoder or instruction probes were run.

## Follow-up: CPU tier reaches display conversion, with unchanged consumers

The audit now retains and verifies byte equality for five complete downstream bodies:

| Body | Role established by the inspected instructions |
|---|---|
| `004957a0..00495852` | Store dimensions/placement, allocate frame-buffer slots and forward display setup arguments |
| `004df1f0..004df2af` | Store display inputs and conversion selector; choose presentation backend mode |
| `004df2b0..004df306` | Dispatch presentation, including raster conversion fallback |
| `004dee80..004df1e5` | Surface presentation and destination-rectangle construction |
| `004fdc90..004fe1c9` | Clipped raster conversion with selector-specific branches |

In the movie body, the incoming tier ECX is saved at `[EBP−30h]`. At **`00495cf5..00495cf8`** it is pushed as the third stack argument to `004957a0`; the immediately preceding first argument is literal6, the number of frame-buffer slots. Distinguishing these stack positions avoids misidentifying tier1..3 as the slot count. With that callee’s three-register prologue, the tier is at **`[EBP+18h]`**, while the literal6 is at `[EBP+10h]`.

`004957a0` forwards tier as the first stack argument to `004df1f0`. There it is loaded from **`[EBP+10h]`** at `004df202` and stored to **`008ca2cc`** at `004df233`. The second stack argument controls a separate backend-capability check. The tier is therefore a stored display-conversion input; it is not consumed by this setup chain as a frame-duration or frame-skip interval.

On raster fallback, `004df2b0` reads `008ca2cc` at `004df2d6`, pushes it, then pushes the stored height and calls `004fdc90` at `004df2f5`. The converter’s large local frame places the selector at **`[ESP+0xa5c]`**. It accepts0,1,2,3, selecting scale factor1 for0 and2 for1..3; unsupported values return−1. The 15/16-bit destination-format gate is separate and can return−2.

After clipping, nonzero selector3 takes a distinct row-processing branch at `004fdee9`, while selectors1/2 share the branch at `004fe06e`; selector2 additionally enters the pass gated at `004fe0d0`. Mode3 calls `004fd892` and `004fd61c` on its shown row path; the shared1/2 branch calls `004fd6ef`. The mathematical filtering performed by those leaf routines is not reconstructed here, so these modes are not given guessed labels such as nearest-neighbor or bilinear.

The surface path also reads this same selector at `004def55` and `004df0c7`, choosing multiplier1 forzero and2 fornonzero when building destination extents. Ordinary movie tiers1..3 therefore share that size multiplier even though their raster processing branches differ. Surface-driver acceptance and the exact choice between backend paths remain outside this static mode mapping.

**Result:** the changed original-frequency/Modern-score policy selects a display-conversion mode through an otherwise byte-identical downstream chain. This narrows MP100-019’s mechanism, while original rating accuracy, actual raster-filter quality, driver behavior and measured visual improvement remain unresolved. No decoder quality, cadence or pixel-equivalence claim follows solely from the tier numbers.

The [retained network-prefix follow-up](original-modern-command-line.md#retained-network-prefix-parser-the-movie-gate-is-a-port-value) now identifies `-PORT=` as a producer of `007a1fdc`, independently of NoMovies. Both playback wrappers retain its nonzero rejection; all producers and complete network-launch semantics remain unverified.

## Outside-body interval partition

The [outside-function inventory](original-modern-outside-function-index.md) interval **`004961ef..004962c2`** spans211 bytes and195 differing byte positions. It is mixed content: one Modern NOP at`004961ef`, the16-byte filename-pointer table`004961f0..00496200`, then the complete194-byte Modern controller`00496200..004962c2`. The interval ends before the separate playback-parameter wrapper. The inventory generator now asserts this partition and retains both versions’ raw bytes and hashes per part.

This is a saved-function coverage gap, not evidence that the controller is data or padding. Conversely, decoding the table as instructions would invent code: its original entries are switch targets and its Modern entries are the four filename pointers established above. The original controller continues beyond this interval to`004962fd`; the partition is not its full function boundary. Existing paired controller evidence remains authoritative for behaviour, and no function was created or changed in Ghidra.

## Selector initialization and full-width indexing boundary

Selector DWORD **`0055e54c`** has file-backed initial bytes`00000000` in both EXEs; the audit records its section and file offset. This is explicit initialized data, not an assumed loader-zeroed allocation. Modern instructions`00496268..0049626c` update only AL (`INC AL; AND AL,3`), while BT at`0049626c` and filename lookup at`0049627a` use the **full EAX** index.

From initial zero, the inspected iteration and DWORD store preserve the0..3 domain, provided no other writer changes the selector. With that domain and admitted availability bits1..3, the loop finds a set bit within at most four candidate tests. This is a conditional static invariant, not proof excluding aliases, bulk writes or alternate initialization. If upper24 bits are nonzero, the low-byte mask does not normalize them: memory BT can address beyond the mask DWORD and the scaled pointer lookup can address beyond the four-entry table. Reachability, fault behaviour and resulting runtime effects remain untested. A C reconstruction must preserve this machine distinction or document a separately validated input-domain restriction; it must not silently replace the update with full-width`(selector+1)&3`.

## Missing-file claim MP140-031: distinguish selection from the retained wrapper guard

The audit now binds the exact README line315 and its hash to **MP140-031**. Modern startup builds the title/demo mask from file attributes, and the idle loop skips indices whose cached availability bit is clear. This supplies a concrete paired-code mechanism for avoiding requests for files absent at that scan. For ordinary selector0..3 and a stable mask with admitted demo bits, selection terminates within four tests as established above.

Both versions’ playback wrapper`004960e0` already checks existence before preparing playback. The Modern difference must therefore be described as an additional **selection/admission policy**, not invention of all missing-file checking. A file removed after the startup scan can leave a stale availability bit; the retained wrapper guard is then separate from mask filtering. A file added later can remain unselected until an independently established rebuild. Current evidence does not enumerate every mask rebuild or movie request path, nor prove decoder/render success.

The catalog label is now Partial. Final-pair code supports this bounded mechanism but does not date it to v1.4.0 or verify every interpretation of “doesn’t try to play.” No files were deleted, movies played, or instruction probes run.

## Historical movie-option spelling and the early title gate

**Confidence: verified static four-build history. Work status: done for the key/switch transition and early title gate; partial for MP100-024.** The [historical audit](scripts/audit_movie_option_history.py) pins author-hosted1.1.0/1.2.0/1.5.1/1.5.2 archives and EXE hashes. Its [manifest](evidence/audits/movie-option-history.json) retains raw instruction spans, actual profile-import identities, key and switch pointers, title setup prefixes and later availability builders. No INI, environment, command line, movie or target instructions were executed.

| Build | INI key actually read | Switch-table slot11 | Local setting mechanism |
|---|---|---|---|
|1.0.0 |`NoMovie` at `0053ee90` | See title gate below | Default 0 passed to the integer reader. A nonzero result sets bit 11 of `0055eb2c`. |
|1.1.0 |`NoMovie` at`0053ee74` |`-nomovie` | Default0 passed to integer profile reader; nonzero ORs byte`[0055eb2c+1]` with8 |
|1.2.0 |`NoMovie` at`0053ee58` |`-nomovie` | Same flag write; reader now first checks environment fallback |
|1.5.1 |`NoMovie` at`0053ed24` |`-nomovie` | Default0; nonzero BTS bit11 of`0055eb2c` |
|1.5.2 |`NoMovies` at`0053ed24` |`-nomovies` | Same24-byte setting branch as1.5.1; strings change |
| Official final |`NoMovies` |`-nomovies` | Existing final-pair audit traces bit11→availability mask→title/idle admission |

The1.1.0/1.2.0 caller explicitly sets EDI=`0055eb2c` and section EBP=`NFS3`, then loads the key, supplies default EDX0 and calls`004fb6f0`. Its normal-return nonzero branch ORs byte+1 with mask08h, exactly DWORD bit11. The reader invokes the PE-resolved **GetPrivateProfileIntA**; its IAT address varies between the early and later historical builds and is recorded per version. This is a key-read-to-state chain, not inference from the string alone.

Both early frontend setup prefixes test that same byte/bit at`0047313d` and jump past the `titleav.mad` request at`00473159` when it is set. The supplied-original setup already checks this bit from its original command-line path; Modern adds the INI-derived producer. Therefore the supported early change is **an additional configuration source feeding a retained title-disable gate**, not invention of all movie suppression. The 1.0.0 producer and title gate are verified below. Other intro request routes remain unqualified.

The 251-byte wrapper at `004960e0..004961db` is byte-identical in archived 1.0.0 and 1.1.0 (SHA-256 `85accdff58846db55c544451f3ec802559ed1df92ea7b02612dc874d78b609fc`). Compared with the hosted original, all differing bytes are in the CPU-tier block at `0049616c..004961ab`. The later directory-source change described above is absent in both early builds. The title caller span `0047313d..0047315e` matches in all three. These checks date the wrapper's tier rewrite to 1.0.0 and show that DX8 arrived with the same wrapper in 1.1.0. The main playback envelope `00495bc0..004960e0` and the five downstream spans listed under CPU-tier display conversion above also match across those same three executables. Concatenate the main envelope followed by the five spans in table order to reproduce the SHA-256 `7dab1fe0022ba367ad4731f8b42a9082193d57160d356778e7f89207b0c348fb`. Thus the verified 1.0.0 tier change altered the input to existing conversion code, and the 1.1.0 DX8 introduction left the checked playback and conversion code intact. The 1.1.0 presentation probe at `004df26d` calls slot `+0x2c` on the game-side DirectDraw interface returned by `004eba90` from `009f38d0`. The executable's IID at `0056b928` matches `IDirectDraw2`, and this slot is `GetCaps`. The call passes two local capability structures, each initialized with size `0x16c`. A zero return allows the program to switch from its fallback mode to mode 1 if the first structure's byte +5 includes `0x60`, or to mode 0 if it instead includes `0x03`. A nonzero return leaves the fallback. The startup DX8 colour request and this DirectDraw capability selection are separate code paths. Actual capability values and the cause of the reported DX8 playback failure remain unresolved. [DirectDraw interface declarations](https://github.com/wine-mirror/wine/blob/master/include/ddraw.h)

The 1.1.0 raster fallback selects secondary raster record `0056502c` via `004ead20` before conversion. In the selector's refresh path, `004eae5c..004eae66` copies record byte +0x1c (`00565048`) to active depth byte `00565010`. The conversion gate at `004fdcc1..004fdcd5` reads that active byte and rejects any depth other than 15 or 16 with EAX=-2 at `004fded8`. The dispatcher does not branch on this return. It calls the deselection stub immediately at `004df2fa`. Thus an active depth of 32 on this fallback path would skip conversion without a dedicated failure branch in the dispatcher. There is a concrete producer for that record in 1.1.0. The mode setup at `00517721..00517737` requests renderer window 1 and passes secondary raster record `0056502c` to `005179d0`. The helper calls the bound `_THRASH_lockwindow@0` slot at `00517a36`. On a nonnull result, the DWORD at lock result +8 is decoded through the jump table at `005179a0`. Token 6 reaches `00517b10` and stores 32 at record +0x1c. The mode setup subsequently copies that byte back to `0056438c` at `00517767..00517776`, so the initial 16-bit game value can be overwritten by the renderer's lock format. The archived 1.1.0 DX8 export `_THRASH_lockwindow@0` at `600014c0` supplies this token on its successful lock path. It calls the selected surface’s vtable slots `+0x24` and `+0x20`, then feeds the first DWORD of the latter call’s output to classifier `600051c0`. Formats 21 and 22 (A8R8G8B8 and X8R8G8B8) both select relative index 1 via byte table `600052f4` and branch through `600052cc` to `60005203`, returning token 6. Format 23 (R5G6B5) instead selects index 2 and returns token 4 at `600051f7`. The token is stored at `6001da70` and the export returns record `6001da68`, placing it at the exact +8 offset read by the game. This establishes the format-to-token link if the selected DX8 surface reports format 21 or 22. The actual selected surface format and fallback reachability at title playback remain unverified.

The 1.1.0 and 1.2.0 executables match byte for byte in the playback envelope `00495bc0..004960e0`, raster converter `004fdc90..004fe1c9`, and selected-window record builder `005179d0..00517b22`. Their DX8 drivers also match in the lock export `600014c0..600015c0`, format classifier and tables `600051c0..6000530a`, and mode builder `60004550..600047f2`. To reproduce, extract root `nfs3.exe` from both retained releases and compare the listed PE VA spans. The DX8 members are root `dx8.dll` in 1.1.0 and `drivers/dx8/dx8.dll` in 1.2.0. The 1.2.0 DLL hashes to `451435c5161b934d3d95d8457a17710cd463c98e965857fcb1fb1cfe1d325348`. The separate [1.2.0 DX6 640×480 preference](original-modern-display-modes.md#early120-dx6-mode-policies-and-the640-by480-caveat) therefore cannot be applied to the DX8 mode builder. This comparison leaves API-selected formats and playback outcome open.

The raster converter and its dispatch also match across the hosted original and all twelve retained Modern releases through 1.6.1. The end-exclusive spans `004fdc90..004fe1c9` and `004df2b0..004df306` hash respectively to SHA-256 `929dc25c7b9eae8fa539d68cfd0ea2355c9e52c3989f989fbcbec568b7b64dea` and `f2bdfc6694bf5c690662ad4d18d92a88bf9efc49ecb6cb72c1182baf98632107` in each archived EXE. The 15/16-bit limit and the lack of a return-value branch therefore persist in this fallback through the final release. A successful movie in a 32-bit menu could still use a different presentation route or a separate 15/16-bit raster. Those runtime choices are outside the byte comparison.

The game-side format mapping likewise matches in all thirteen archived executables. The comparison covers table `005179a0..005179c8`, record builder `005179d0..00517b22`, and the depth-byte copy `004eae5c..004eae66`. Token 6 therefore maps to active raster depth 32 through the same checked instructions from original to final whenever the caller builds the secondary record from that token and refreshes the raster. These spans leave the renderer's selected format and the game callers' mode setup outside the equality claim.

The DirectDraw presentation branch also retains the same checked code across all thirteen executables. Concatenating `004df1f0..004df2af` (capability probe and mode initialization), `004dee80..004df1e5` (surface presentation), and `004eba90..004eba96` (DirectDraw pointer getter) in that order gives SHA-256 `5d6b52b1c12e93a84100b603417f20e3fd63afe1b1fd8a9af021e5cf7e2f4e00` in every archive. The checks therefore find no local movie-presentation rewrite at the early DX8 release or in the final executable. The returned capability flags, interface initialization and actual surface formats can differ independently of these spans.

For **MP110-010**, the archived 1.1.0 INI ships `NoMovie=0`, so its recommended workaround requires changing the setting. The verified reader and title gate above show that a nonzero result bypasses the title playback request before the renderer handles it. This verifies the bypass mechanism independently of the DX8 failure claim. The default INI does not activate it, and the evidence leaves the reported playback failure and its cause unresolved.


At1.5.1→1.5.2, the **complete24-byte INI branch `004b55b6..004b55ce` is identical**, while the pointed string grows from singular to plural. The **complete108-byte availability builder `004a2f90..004a2ffc` also matches**. Thus this pair supplies an actual option-spelling transition with retained disable-bit/mask logic. The switch-table entry independently changes in the same pair; that observation does not exclude every alternate parser or external launch wrapper.

### Compatibility and reconstruction consequences

The captured1.5.2 key-read branch performs no singular-key retry. Its integer reader uses the selected key for the existing environment fallback and profile API. Combined with the separately verified uppercase `SECTION_KEY` constructor, the singular and plural branches construct **`NFS3_NOMOVIE`** and **`NFS3_NOMOVIES`** respectively. This is a static name derivation; no process environment was queried or changed.

The final README’s v1.2.0 example uses `NFS3_NOMOVIE`, matching the historical singular key. It must not be presented as proof that final1.6.1 queries that exact spelling: the final selected reader receives `NoMovies`. No alias between those names is established by this path. Other flag producers remain possible, so an apparent runtime movie-disable outcome alone would not establish which key was consumed.

All inspected setting branches are **set-only locally**: a nonzero result sets bit11; zero skips the write instead of explicitly clearing an existing bit. Preserve that accumulation behaviour and the chosen version’s spellings in reconstruction. Replacing the whole flag DWORD, clearing the bit on zero, inventing a legacy-name alias or treating the playback wrapper as the sole disable gate would change the observed contracts. Actual profile files, initialization/flag lifetime, movie presence, and decoder results remain separate evidence requirements.

### Movie display conversion bodies match across all retained releases

Extract the root `nfs3.exe` from the hosted reference and all 12 retained
Modern archives, including [1.0.0](original-modern-dll-candidates.md#recovered-100-package-separates-code-changes-from-renames).
For each of the five bodies in the table above, subtract image base
`00400000` from the start VA and read the PE bytes through the exclusive
end. Every body matches the reference byte for byte in every release.

The [tier selection change](original-modern-cpu-tier.md#the-movie-conversion-tier-changes-in-100)
is already present in 1.0.0. This ties MP100-019 to a changed choice
among the existing conversion paths. The byte comparison covers
the five display bodies. Decoder behavior, callees outside those
ranges, backend selection on a live system and resulting image
quality remain outside this check.

### The INI title-movie gate is present in 1.0.0

In the [recovered 1.0.0 archive](original-modern-dll-candidates.md#recovered-100-package-separates-code-changes-from-renames),
the shipped INI contains `NoMovie=0`. The EXE reads the singular
key at `0053ee90` through its integer-profile wrapper at
`004b6345`, with default zero. A nonzero result sets bit 11 at
`004b634e..004b6356`. The existing gate at `0047313d` tests this
bit and can skip the title playback call at `00473159`. This dates
the INI producer for MP100-024 to the named release. The inspected
path covers the title movie. Other intro requests and actual
playback suppression remain unverified.

### Early title and idle paths use different movie gates

The complete 253-byte idle controller `00496200..004962fd` matches
the hosted original in 1.0.0, 1.1.0 and 1.3.1. Version 1.4.0 differs
in that window. The early controller tests the `RemoteOnly`-derived
flag at `00496217`. It has no local read of the `NoMovie` bit, and
the three decoded direct callers in 1.0.0 (`00452f63`, `0045cff7`,
`0045d307`) invoke it without an immediate test of bit 11.

The early INI setting therefore has a verified direct effect on title
playback admission. Whether higher-level callers can prevent entry to
the idle controller remains separate. The later availability-mask
mechanism supplies the independently verified option-to-idle path.

### Version 1.4.0 connects the option to idle playback

The retained 1.4.0 EXE calls its availability builder at
`004a3a87` (target `004a2f84`). The builder clears `007a2768`
at `004a2f87` and tests bit 11 of `0055eb2c` at `004a2f91`.
The rewritten idle controller tests mask bits 1–3 at `00496206`
and checks the selected candidate's bit at `0049626c`. The title
path separately tests bit 0 at `00473126`. These are the 1.4.0
addresses, distinct from those in the final EXE.

The 1.3.1 controller still matches the hosted original across its
253-byte body. This adjacent comparison dates the idle controller's
availability-mask admission in MP140-029 and MP140-031 to 1.4.0.
Whether the mask is rebuilt after a file or setting changes is
outside this check.

The same 1.3.1→1.4.0 comparison dates MP140-030's inactivity gate.
Version 1.4.0 adds the zero test of `009f3d4c` at `0049623a`.
Once the earlier idle admission checks pass, a zero value branches
to `004962b6`, which resets the timestamp through `004961e0` and
returns zero. The 1.3.1 controller has no corresponding read.
The 1.4.0 window handler at `004cce04..004cce14` also compares and
stores the activation argument to the same global, at `004cce0f`.
This dates the application-activation mechanism. Actual Windows or
Wine minimize/restore event sequences remain untested.

### Availability is cached on the inspected startup path

A GNU `objdump -d -Mintel` sweep found one decoded direct call to the
builder in each checked EXE. Scanning the executable sections for
the little-endian mask address `68 27 7a 00` found six occurrences
per EXE. They resolve to the two writes below, the builder's return
load, the title bit test and two idle bit tests.

| Build | Direct call | Clear mask | Set available bit |
|---|---|---|---|
| 1.4.0 | `004a3a87` | `004a2f87` | `004a2fd4` |
| 1.6.1 | `004a3e66` | `004a2f93` | `004a2fe0` |

The title and idle controller read the cached mask. A file added after
this scan remains ineligible on those paths until the mask changes.
A removed file can still reach a playback request, where the existing
wrapper performs its own file check. This is conditional on the
cached state. The evidence counts direct call sites and address
operands. It leaves indirect rebuilds and repeated execution of the
startup path unresolved.

### Idle controller release history

The 253-byte controller at `00496200..004962fd` matches the hosted
reference in all five retained releases from 1.0.0 through 1.3.1.
From 1.4.0 through 1.6.1, all seven retained releases have the same
194-byte replacement at `00496200..004962c2` (SHA-256 prefix
`baf8ac5f93293eaa`). Resolving the four dwords at `004961f0` in
each of these seven EXEs gives the same ordered filenames
`titleav.mad`, `demoav1.mad`, `demoav2.mad` and `demoav3.mad`.

Compare the root EXE members by PE RVA with exclusive ends and
dereference each filename pointer relative to image base `00400000`.
The controller's stability leaves its input producers, option
spellings and movie playback callees free to change separately.

### Availability builder release history

The complete 108-byte builder moves from `004a2f84` in 1.4.0 to
`004a2f90` in 1.5.0. Comparing by entry-relative offset shows four
changed bytes at offsets `1dh`, `35h`, `41h` and `48h`. Each
adjusts a relative call to preserve its target after the move.
The 1.5.0 body then matches every retained build through 1.6.0.

Version 1.6.1 changes two bytes in the body, at offsets `35h`
and `41h`. The path-building calls at `004a2fc4` and `004a2fd0`
retarget from `004f939c` to `004f93b8`. The mask logic and the
call to the file-attribute wrapper at `004a2fd7` retain their
bytes. The comparison establishes stability of the local policy.
Path helper behavior and live filesystem results are separate.

The retargeted path-copy routine is a relocation. The complete
13-byte body at `004f939c..004f93a9` in 1.6.0 equals the body at
`004f93b8..004f93c5` in 1.6.1. With the direction flag clear,
it copies through the NUL byte and leaves ESI and EDI pointing at
the source and destination terminators. EAX is preserved. In the
builder, the first call copies the directory from `007a2cb4` into
the stack buffer. The second uses the resulting EDI to write the
selected filename over the first terminator. The unchanged
file-attribute call follows at `004a2fd7`. This verifies the same
local path assembly given the same input bytes. The directory
producer and actual filesystem results are separate.

### The relative movie path predates the slot move

The playback wrapper's source operand at `00496104` points to
`007a32b4` in the hosted original and every retained Modern build
from 1.0.0 through 1.3.1. It switches to `007a2cb4` in 1.4.0 and
keeps that address through 1.6.1.

In 1.0.0, the initializer at `004a6f10` copies 24 NUL-terminated
strings from `0053ec2c` into 128-byte slots starting at
`007a27b4`. Zero-based slot 22 is `007a32b4` and receives
`.\FeData\Movies\`. Thus the executable supplies a relative movie
directory already in 1.0.0, while the old address remains in use.
The [original and final path comparison](original-modern-startup-paths.md#original-installer-records-and-final-path-slots)
traces the original installer record and final slot layout.
Effective working directory and filesystem results remain untested.
