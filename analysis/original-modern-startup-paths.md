# Original versus Modern: working directory, INI selection and data directories

## Scope and evidence

**Static startup-path comparison; no filesystem/API operations executed.** Supplied original SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`; official Modern v1.6.1 SHA-256 `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`. See [baseline](original-modern-differences.md).

Run `python3 analysis/scripts/audit_startup_paths_difference.py` (Python `pefile`, GNU `objdump`). The [manifest](evidence/audits/original-modern-startup-paths.json) records input/span hashes, API identities, 22 initialized path slots and the required/create directory tables. Raw assembly remains ignored under `analysis/captures/modern-differences/startup-paths/`. No game/Ghidra/executable/configuration changes or directory creation.

## 1. Modern explicitly attempts an executable-relative working directory

Modern helper `004a38f0..004a3937`:

1. Allocates 260 stack bytes and calls GetModuleFileNameA(NULL, buffer, 260) at `004a3908`.
2. If the returned length is zero or at least 260, returns EAX=`0xffffffff`.
3. Otherwise walks backward to the last backslash, retaining that backslash and terminating immediately after it (`004a391d..004a3927`).
4. Calls SetCurrentDirectoryA on the resulting directory at `004a392b`.
5. Returns the **directory prefix length**, not the API's BOOL result, through saved EAX (`004a3931`). Other general-purpose registers are restored by POPAD.

Startup calls this helper at `004a3e24`, compares the return with **210 (`0xd2`) unsigned**, and only proceeds at `004a3e3f` when it is no greater. The extraction-failure return therefore reaches the error branch, as does an extracted directory prefix longer than 210. It does not prove SetCurrentDirectory succeeded: the helper discards that API result and returns a length even on an API failure. There is also no local backward-scan lower-bound check; the valid executable-path/backslash precondition is not revalidated here.

This statically supports **MP140-066**, the startup attempt to use the executable directory. Effective CWD under Windows/Wine was not observed. The instruction sequence does not guarantee a permanent working directory for the entire process lifetime.

## 2. What the original comparison establishes

Original `004a38f0` is an unrelated routine, not an earlier implementation of this helper. The inspected original startup block `004a3d4a..004a3f7c` contains race/session control paths, including calls at `004a3e2a` and `004a3ef4` to `004a3690`; it contains no direct call to the original directory wrappers below. That bounded observation does not exclude indirect/startup paths elsewhere.

The original already imports SetCurrentDirectoryA and has two wrappers:

- `004e3340` clears last error, calls SetCurrentDirectoryA and diagnoses failure; tail thunk `004fce30` jumps to it. Its indirect/function-pointer reachability remains unresolved.
- `004f0260` calls the same API, returns zero on success, and delegates failure translation to `00500ff4`.

Original frontend routine `004475a0` saves CWD through `004e33a0` at `00447689`, calls `004f0260` at `00447696` with a path from `007a2f34`, rebuilds its file-stem list, then calls the wrapper again at `004477f0` with the saved directory. This is a scoped directory switch/restore, not proof of executable-relative startup policy.

Therefore the verified difference is **Modern's explicit new startup hook**, not “the original never changes CWD” or “the API was newly imported.” Such universal claims are contradicted or unsupported by the original witnesses.

## 3. Executable-basename INI selection is independent of CWD success

Startup calls `004a6e10` at `004a3e3f`, before the [settings loader](original-modern-configuration.md). The helper writes a path into buffer **`007a263c`**:

- GetModuleFileNameA(NULL, buffer, 260) at `004a6e1e` supplies the executable path.
- It scans backward until the last dot or a directory backslash. At a filename dot, it replaces the suffix with `ini` plus NUL (`004a6e3b`).
- File check `004f91ec` accepts only successful attributes with directory bit `0x10` clear. If that candidate exists as a non-directory, retain it.
- Otherwise it walks back to the filename position and copies literal `nfs3.ini` from `0053f5d4` (`004a6e4c..004a6e63`). A filename without an extension also takes this fallback. The fallback's existence is not checked here.

Examples derived from the string operations, not filesystem tests:

| Valid executable path and candidate state | Selected INI path |
|---|---|
| `C:\game\race.exe`, `race.ini` exists as a file | `C:\game\race.ini` |
| `C:\game\race.exe`, candidate missing or a directory | `C:\game\nfs3.ini` |
| `C:\game\race` with no extension | `C:\game\nfs3.ini` |
| GetModuleFileName returns zero | Relative fallback `nfs3.ini` |

For an ordinary valid full executable path, this produces an absolute INI filename even if the earlier CWD attempt failed. It does not just search the inherited working directory. The integer/string profile readers **push the immediate buffer address `007a263c`**, rather than loading a pointer from that location.

This helper does not itself reject a returned length of 260, guarantee capacity for every suffix replacement, or validate all truncated/API-failure cases. The preceding directory-length gate is not a complete filename-length/capacity proof. These are implementation boundaries, not observed failures; no long-path test was run.

This statically supports **MP150-041**, the executable-name INI preference/fallback. Intermediate release provenance and all filesystem edge cases remain untested.

## 4. Path slots and directory preparation

Modern `004a6ec4` copies 22 consecutive NUL-terminated strings from file-backed source `0053f42c` into **128-byte slots** beginning at `007a27b4`. These are initialization writes into runtime storage; interpreting the destination addresses as file-backed strings would be incorrect. Several slots can subsequently change, notably the speech/language path. The manifest lists all initial values without asserting they are final runtime contents.

Startup calls directory routine `004a3984` at `004a3e6b`. The first pointer table (`004a3938`) requires 13 existing directories, resolving these default slot values:

- `gamedata\tracks`, `gamedata\carmodel`, `gamedata\render\pc`, `gamedata\dashhud`;
- `gamedata\audio\pc`, `gamedata\audio\sfx`, `gamedata\audio\speech`;
- `fedata\menus`, `fedata\art`, `fedata\text`;
- `fedata\art\slides`, `fedata\art\track`, `fedata\art\showcase`.

The second table (`004a3970`) calls `004f9214` for four destinations, in order:

1. `.\fedata\save\`
2. `.\fedata\stats\`
3. `.\fedata\config\`
4. `.\fedata\stats\carspecs\`

That helper returns success if the directory already exists, otherwise calls CreateDirectoryA through `004f9204`. It is not a generic recursive mkdir; ordering creates `stats` before `stats\carspecs`. Failure in either table returns zero from `004a3984`; startup tests it and enters its error path at `004a3e74`. This verifies the concrete Modern mechanism relevant to **MP140-065**, not automatic creation of every conceivable game-data directory or original-version behavior at all other paths.

Paths are relative unless a preceding initialization/configuration path changes them. No real directory was created or removed for this audit.

### Original installer records and final path slots

The [original installer reader](original-modern-language-table.md#original-installation-reader-also-produces-the-remote-prefix-source) fills 128-byte slots starting at `007a2634` from nonempty `install.win` records. Comparing the [retained local installer file identity](original-modern-reference-assets-index.md#the-retained-camera-loader-constructs-standard-can-names) with the final initializer manifest gives 15 case-insensitive matches at the same address across the 22 final slots. These include track, tutor, car model, renderer, HUD, SFX, art, text, save, stats, config, slides, track art and showcase paths. The seven differing slots are:

| Address | Local original `install.win` | Final 1.6.1 initial value |
|---|---|---|
| `007a2a34` | `G:\GameData\Audio\pc\` | `.\gamedata\audio\pc\` |
| `007a2b34` | `.\GameData\Audio\Speech\English\` | `.\gamedata\audio\speech\` |
| `007a2bb4` | `.\GameData\Audio\Speech\German\` | `.\fedata\` |
| `007a2c34` | `.\GameData\Audio\Speech\French\` | `.\fedata\plac\car.viv` |
| `007a2cb4` | `.\GameData\Audio\Speech\Spanish\` | `.\fedata\movies\` |
| `007a2d34` | `.\GameData\Audio\Speech\Italian\` | `.\fedata\menus\` |
| `007a30b4` | `G:\FeData\audio\` | `.\fedata\stats\carspecs\` |

The original local movie root is `G:\FeData\movies\` at `007a32b4`, beyond the 22 final slots. Address correspondence alone cannot establish subsystem correspondence. For example, the English slot becomes a shared speech base with a [separate language append](original-modern-sound-bank-language.md), while the final movie slot overlays an original speech record. `G:` is specific to the inspected installer file. These are initial path values derived from the file and executable, with actual media access unobserved.

For one directly paired audio consumer, both executables read `007a2a34` at `004105e0` on selector `18h`, pass `%sshow6` from `005368c4`, and call the formatter at `004105f3`. The original local installer therefore yields `G:\GameData\Audio\pc\show6`, while the final initializer yields `.\gamedata\audio\pc\show6` for the same branch. The numbered `show%d` branch also uses this slot, although its number producer differs. This verifies a path change for a retained audio route. Race playlist selection and startup have [separate executable changes](original-modern-music-selection.md), and neither audio access nor playback was observed here.

## 5. Consequences for earlier chapters

- **INI:** complete ordinary producer-to-reader linkage is now traced. Original setting-by-setting registry migration and later aliases/writes remain separate.
- **Screenshots:** [the worker](original-modern-screenshots.md) uses relative `.\screenshots\`. Successful startup CWD selection anchors that ordinary path to the EXE directory. Because the API result is ignored and later CWD changes are not excluded, the relative prefix is not an unconditional absolute-path guarantee.
- **HUD:** original [preset loading](original-modern-hud-layout.md) uses prefix slot `007a29b4`, whose Modern default path is `.\gamedata\dashhud\`. This default does not independently authenticate the original asset set or original runtime prefix contents.

Next: original complete installation/path discovery, live file/API edge cases if needed, and later CWD/path-buffer writers. Preserve ignored return values and fallback behavior during reconstruction rather than silently substituting filesystem “improvements.”

## Release-note correspondence: root-path diagnostic

MP161-007 bundles two diagnostics. The root-directory part has a verified branch and message: unsigned EAX greater than210 at `004a3e29` takes `004a3e30`, supplies string `0053d049` and calls fatal diagnostic helper `004b570c` at `004a3e35`. The exact string says the game root path must be no longer than210 characters. The audit now asserts both the22-byte branch/diagnostic sequence and the full message against the official hash-pinned EXE. The return value includes the retained directory separator; it is a byte-count path-prefix contract of this ANSI helper, not a Unicode character-count guarantee.

An extraction failure (`ffffffff`) reaches the same message as an overlong prefix. For release history, resolve the final message pointers `0053d049`, `0053d1a4` and `0053d1c4` in the packaged 1.6.1 executable. An exact NUL-terminated byte search finds the root-path, driver-not-found, and driver-load-failure messages once each in that release and nowhere in the hosted original or any retained Modern executable through 1.6.0. The final [renderer startup branches](original-modern-renderer-loading.md#missing-driver-diagnostic-correspondence) distinguish a failed configuration constructor from a failed load. In 1.6.0 the old load path instead tests the about slot at `004b5a1a` and reports the older invalid-driver diagnostic. This dates the exact new messages, with branch evidence in 1.6.1. Analogous diagnostics with different wording and live dialog behavior remain separate.

## Config path history: root-relative then restored

The [historical audit](scripts/audit_config_path_history.py) pins author-hosted1.1.0 and1.2.0 archives, their EXEs, readmes, complete path initializers, callsite and config-formatting witnesses in [its manifest](evidence/audits/config-path-110-120.json). Run `python3 analysis/scripts/audit_config_path_history.py`; first acquire missing archives from the recorded URLs into their ignored manifest paths. V1.1.0's internal banner calls it **Widescreen Patch** and uses `readme-en.txt`;1.2.0 says **Modern Patch** and uses `readme_en.txt`. The differing names are retained rather than normalized into unsupported artifact identity claims. No archive contents were installed or executed.

| Build | Path initialization | Config slot17, address `007a3034` | Derived ordinary filename |
|---|---|---|---|
|1.0.0 | `004a6f10`;24 strings from `0053ec2c` | `.\` | `.\config.dat` |
|1.1.0 | `004a6f0c..004a6f2d`;24 strings from `0053ec2c` | `.\` | `.\config.dat` |
|1.2.0 | `004a6f04..004a6f6e`;same24-slot copy scheme, then language-path work | `.\FeData\Config\` | `.\FeData\Config\config.dat` |
| Final1.6.1 | Previously audited `004a6ec4..004a6f2e`;22 strings from `0053f42c` | `.\fedata\config\` | `.\fedata\config\config.dat` |

Across the retained archives, slot 17 stays under FeData/Config
from 1.2.0 onward. The source table at `0053ec2c` supplies
`.\FeData\Config\` through 1.3.1. Version 1.4.0 moves the table
to `0053eb20` and uses lowercase `.\fedata\config\`, retained
through 1.5.3. The 1.6.0 and 1.6.1 tables at `0053f42c` retain
that lowercase string. To reproduce, follow the initializer's
source pointer and read the eighteenth NUL-terminated string
in each table. The casing observation concerns the initialized
prefix. Host filesystem lookup behavior remains untested.

The three early initializers copy NUL-terminated strings into128-byte slots starting `007a27b4`. In 1.1.0 and 1.2.0 the call at `004a6e36` targets the respective initializer. The config read witness at `004729aa` pushes that slot and format `%sconfig.dat` (`0053b00c`), then calls formatter `004df690`; the saved complete config-save envelope uses the same slot/format. Thus the changed initializer value has a concrete config consumer. These are default/dataflow-derived paths; effective CWD, later writers, API success, case-sensitive host filesystem behaviour and actual file I/O were not observed.

MP120-013's return to the original-style FeData/Config destination now has **bounded historical static support** from the1.1.0→1.2.0 transition. MP100-044's earlier root move has partial historical support because the recovered 1.0.0 EXE initializes slot 17 to the relative root and passes it at `004729aa`. The supplied original with the inspected installer file initializes the FeData/Config prefix, as shown in the [original installer comparison](#original-installer-records-and-final-path-slots). Reading MP100-044 as a statement about the final executable would be wrong: a later release reverses the path policy.

The final22-slot layout also explains the player-path builder follow-up in the [config report](original-modern-config-loading.md#executable-update-deletion-config-and-both-player-specifications). Final slot18 (`007a30b4`) contains `.\fedata\stats\carspecs\`, so Modern's removal of the explicit `carspecs\` append avoids duplicating that component under the initialized default. The builder and slot initialization changed together in 1.4.0. In the early 24-slot layouts, slot 18 instead contains `.\FeData\Audio\`. Applying the final slot meaning to an earlier EXE would therefore misidentify the path. This establishes the final default player-spec prefix; it does not prove absence of later mutation, scratch-buffer aliasing or other callers.

## Early four-directory installation check versus final preparation tables

**Verified static history and helper contracts; no filesystem operations executed.** The [directory-history audit](evidence/audits/install-directory-history.json), reproduced with `python3 analysis/scripts/audit_install_directory_history.py`, pins author-hosted1.1.0 and official final EXEs. The original/final startup-policy comparison remains separate above; original same-address bytes are not treated as this early Modern checker.

| Version | Required existing entries | Additional creation stage |
|---|---|---|
|Modern 1.0.0–1.1.0 |Four static strings: `.\GameData\Tracks\`, `.\GameData\CarModel\`, `.\FeData\Art\`, `.\FeData\Text\` |None inside this complete local checker |
|Final1.6.1 |Thirteen runtime path-slot pointers, listed above |Four save/stats/config/carspecs entries, listed above |

Early pointer table`004a3998..004a39ac` contains four direct string addresses plus a zero terminator. Complete38-byte checker`004a39ac..004a39d2` loads each path into EDI and calls complete33-byte predicate`004a3974..004a3995`. That predicate pushes the path for imported GetFileAttributesA, rejects`ffffffffh`, then requires attribute bit10h. A regular file without the directory bit therefore fails, even if a path exists. The checker stops at its first zero result and returns0; passing all four returns1. It neither reads asset contents nor creates directories in this local body.

Final uses the same attribute-success/directory-bit rule through complete helpers`004f915e..004f916a` and`004f916c..004f9184`. Its complete66-byte table walker`004a3984..004a39c6` checks all required entries first, then the preparation table; either stage stops on the first failure. These are runtime buffers populated by prior initialization, not direct file-backed path strings.

For preparation, complete21-byte helper`004f9214..004f9229` first tests whether the directory exists. If true, it returns1 without CreateDirectoryA. If false, it passes the same saved path to complete14-byte wrapper`004f9204..004f9212`, supplying null security attributes, and returns that API result. It does **not** distinguish a missing path from other attribute failures, recursively create parents, retry or requery after failed creation. Consequently an API-reported create failure remains a local failure even if another actor creates the path between check and create. That is a conditional code consequence, not an observed race. No rollback of directories created earlier in the table occurs in this walker.

**MP100-041 advances to partial historical support:** early Modern has a concrete four-directory installation check, and final expands the inspected mechanism to thirteen prerequisites plus four preparations. The 1.0.0 and 1.1.0 EXEs match across the 94 bytes at PE RVA `a3974h`, including the predicate, pointer table and checker. The four pointers resolve to the same paths, and IAT slot `00534520` resolves to `KERNEL32.GetFileAttributesA` in both builds. The four-directory check is therefore verified in 1.0.0. The intermediate expansion is dated below. The existing MP140-065 creation mechanism remains separately qualified. A passing directory check does not prove a complete installation, readable/correct assets, writable existing destinations, successful later I/O or startup completion. Effective CWD, slot overrides, concurrent changes, error diagnostics and all original installation-discovery paths remain separate requirements. No directory, executable, saved Ghidra database or maintained C was changed.

### The executable-name fallback appears in 1.5.0

Retained 1.1.0, 1.2.0, 1.3.1 and 1.4.0 write the executable path into `007a263c`, add the API's returned length to the buffer address, and replace the last four bytes with `.ini`. Their checked writer has no dot search or candidate file check. For a conventional `.exe` path this selects the matching basename. In 1.4.0 the write is at `004a6e5e`. Version 1.5.0 replaces the fixed-offset write with the scan from `004a6e60`, an attributes check at `004a6e7b`, and the fallback copy at `004a6e96`. The fallback points to the package's `nfs3.ini` name. Version 1.6.0 retains the scan and fallback structure, and 1.6.1 uses the relocated implementation described above. The readers keep passing the same buffer address throughout. These are instruction-level path-selection differences. Actual filesystem behavior remains untested.

The complete 85-byte filename helper at `004a6e48..004a6e9c` matches across retained 1.5.0–1.5.3. The 1.6.0 body changes only the two low bytes of the fallback string address at `004a6e92..004a6e93`. Both pointers select the literal `nfs3.ini`. Thus the local selection logic introduced in 1.5.0 remains stable through 1.6.0 despite the data relocation. This comparison covers the helper instructions and fallback text. Filesystem outcomes remain untested.

The candidate predicate at `004f91ec..004f9203` and its API adapter at `004f915e..004f9169` are byte-identical across every retained release from 1.5.0 through 1.6.1. In all six executables the call slot `00534520` names GetFileAttributesA. The predicate rejects the API's all-ones result or any result with the directory bit set, and otherwise returns 1. The check therefore retains the same file-versus-directory criterion across the 1.6.1 relocation. It neither opens the INI nor checks that it is readable.

Comparing the full 1.6.0 body at `004a6e48..004a6e9c` with its 1.6.1 counterpart at `004a6e10..004a6e64` yields exactly two changed bytes, both in relative call operands. The candidate predicate stays at `004f91ec`, while the fallback string-copy routine moves from `004f939c` to `004f93b8` with its complete 13-byte body intact. The literal fallback pointer is the same in both and still names `nfs3.ini`. This verifies preservation of the local selection sequence across the final relocation.

The startup call order also survives the relocation. Version 1.6.0 calls the filename selector at `004a3a6a`, the language reader at `004a3a6f`, the path initializer at `004a3a74`, and the main settings loader at `004a3a79`. Version 1.6.1 makes those four calls in order at `004a3e3f`, `004a3e44`, `004a3e49` and `004a3e4e`. The language routine calls `004fb714`, so the selected filename is already in place before that early INI read as well as before the main settings load.

The recovered 1.0.0 save route also uses slot 17. At `0047288c`
and `00472893` it pushes `007a3034` and the `%sconfig.dat` format
at `0053b00c`. It formats the filename into `[EBP-fch]` at
`004728ae`, then passes that buffer in EAX to the save helper
`004eeae0` at `004728be`, with byte count `20f0h` in EBX.
The load route uses the same slot and format at `004729aa..004729c0`.
Thus both operations build `.\config.dat` with the initialized
1.0.0 default. The working directory and successful file I/O were
outside the static comparison.

### Version 1.2.0 expands the directory check to 15 slots

In 1.2.0 the startup call at `004a3a72` reaches the walker
at `004a3954`. It walks the 15 pointers and zero terminator at
`004a3914`, calling the attribute check at `004a38f0`.
The predicate still rejects an API result of `ffffffffh` or
an entry without directory bit `10h`. Slot indices are
0, 2–7, 11–13, 15, 16 and 19–21, calculated as
`(pointer - 007a27b4h) / 128`. Resolve these indices in the
NUL-separated path table at `0053ec2c`. The four earlier
directories remain in the list. The new entries include the
render, dashboard, audio, menu, save, stats and artwork
subdirectories. The same pointers, path strings and predicate
are present in retained 1.3.0 and 1.3.1.

The walker only checks existence and attributes. Save and
Stats are required at this stage, before the later
check-and-create policy. File contents, permissions and
execution on a real installation remain unverified.

### Version 1.4.0 separates required and creatable directories

The 1.4.0 walker at `004a393c` first checks the thirteen
required pointers at `004a38f0` using `004f916c`. Compared
with 1.3.1, this list drops only Save and Stats. The walker
then processes a second list at `004a3928` using `004f9214`.
The four pointers resolve to slots 15–18 in order:
`fedata\save`, `fedata\stats`, `fedata\config`, and
`fedata\stats\carspecs`. Save and Stats therefore move from
required to creatable. Config and Carspecs join the creation
stage. The ordering lets the Stats parent be prepared before
Carspecs.

The 142-byte window at PE RVA `a38f0h`, covering both lists
and the walker, matches in all six retained EXEs from
1.4.0 through 1.6.0. The same two-stage policy appears in
the relocated final walker documented above. This dates
the table split behind MP140-065. Actual directory creation,
permissions and error handling remain untested.

### Startup uses a shared diagnostic for directory failures

In 1.2.0 a zero result from the directory walker reaches
`004b5e50` via `004a3a7b`. The helper builds a message from
the version banner and installation instructions at
`0053d698` and `0053c929`, with the required-files caption
at `0053c8fc`. The instructions ask the player to copy
FEDATA and GAMEDATA into the current directory.

In 1.4.0 both table stages return zero on the first failure.
Startup uses one failure branch at `004a3a95`, calling
`004b575c` with no failed-path argument. That wrapper passes
the message at `0053c8fc` to `004b5720`. The final build
passes its revised message at `0053d0a6` via `004a3e79`.
It advises using a new empty directory and extracting the patch
over the copied game data. These paths share the required-files
diagnostic for a missing prerequisite or failed save-directory
creation. The local branch and strings do not establish what
would be displayed for every startup failure.
