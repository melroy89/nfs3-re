# Original versus Modern Patch: executable differences

## Main comparison and reconstruction focus

The goal is to explain **supplied original versus official Modern behavior** well enough to make deliberate reconstruction choices. Each linked chapter pins its own artifacts: a historical release pair, a renderer DLL and the locally edited analysis EXE are not interchangeable with the primary EXE pair. See the [three-way baseline](#1-three-way-provenance).

|Area |Established difference |Consequence and limit |
|---|---|---|
|[x87 policy](og-modern-x87-precision.md) |Original single-precision switches coexist with extended frontend/race-render regions; Modern removes those switches, with153→160 boundary verified |Preserve arithmetic scope, stores and conversions; neither “double everywhere” nor “OG extended only in menu/HUD” is accurate |
|[Clock source](original-modern-clock-source.md) |16 known calls switch GetTickCount→timeGetTime; selected timer instructions otherwise retained |Different timing input, not a proved simulation-frequency rewrite or measured accuracy benefit |
|[Network endpoints](original-modern-network-endpoints.md) |Fixed1030 becomes configurable default9803, with mutable address/port parsing |Connection settings differ; this does not establish packet schema or cross-version simulation compatibility |
|[Multiplayer motion updates](network-motion-coordinate-units.md#original-versus-official-modern-comparison) |Six type 11 send, receive and correction bodies retain identical bytes |The inspected field layout is retained. Motion inputs and correction outcomes still require behavioral comparison |
|[Ghost loading](original-modern-ghost-loading.md) |Modern refreshes and restores the 12-byte race configuration header and restores three additional identity fields after a successful ghost load |The low-level reader is retained. The surrounding state restoration differs |
|[Replay controls](og-modern-x87-precision.md#replay-input-blocks-in-both-executables) |The inspected default replay I/O, control codec and tick routines retain identical bytes |File acceptance, resolved assets and matched trajectories still need behavioral evidence |
|[Replay presentation](original-modern-replay-mirror.md) |Mirror admission and related UI gates change |Presentation evidence must not be used as replay-file/trajectory compatibility evidence |
|[Race and menu music](original-modern-music-selection.md#packaged-152-to-153-menu-seed-boundary) |Packaged 1.5.3 contains the final race selector, private RNG and weighted menu seed tables |The binary shows the rotation and style rules. Actual playback and per-race call counts remain unverified |
|[Worker lifecycles](original-modern-input-worker.md) |Selected forced-stop paths become sentinel/event exit; historical change dated120→130 |Preserve ownership/order; CloseHandle is not a join and event readiness remains separate |
|[Frontend layout tables](original-modern-frontend-page.md#text-widget-coordinate-callback) |Modern changes both shared coordinate tables and the text and slider instructions that read them |Positions depend on both changes. With file defaults, row 0 text moves from (158, 138) to (169, 116), and the single slider moves from (160, 138) to (169, 114). [Slider evidence](original-modern-slider-percentage.md#default-coordinates-with-the-changed-tables) |
|[HUD and data sources](original-modern-hud-layout.md) |External preset initialization becomes embedded/aspect-adjusted data; historical tables and x87 adjustments vary |Retain versioned data layout, dimension producers and hidden x87 inputs; source-coordinate deltas are not pixels |
|[Texture limits](original-modern-texture-limits.md) |1.5.0 raises the selected track extent and adds the Voodoo2 texture-width query. 1.5.1 adds the configurable extent and EXE renderer clamp. 1.6.1 reads the cached descriptor |A requested512/1024/2048 is not successful allocation/upload or universal support |
|[Renderer/configuration interfaces](original-modern-renderer-loading.md) |Selection, required exports, configuration and conditional dependencies change |Separate EXE, adapter and provider; a DLL name or resource label is not observed successful loading |
|[Reconstruction samples](original-modern-reconstruction-baselines.md) |Three selected function bodies match all three baselines despite surrounding changes |Equal code is reusable evidence, not proof of equal callers, globals or machine state |

The [physics dependency follow-up](og-modern-x87-precision.md#deeper-dependency-inventory-retained-local-extended-state-math) also verifies retained local extended-mode angle math in both EXEs, binary32 velocity stores, and a changed scoped truncation helper. Original race arithmetic is not uniformly single precision at every nested call.

The [clipping precision regression](og-modern-x87-precision.md#the-first-reconstruction-helper-is-unchanged-across-retained-releases) gives a concrete example. The helper at `00485c30` is byte-identical across the original and all 12 retained Modern releases. In isolated i386 tests, changing the x87 control word changes the returned coordinate, acceptance, or selected edge depending on the input. One case returns the same coordinates at 53 and 64 bits but a different edge mask. The maintained C matches the functional outputs for these nine runs. The status-word differences remain tracked separately.

**Compatibility is unresolved.** The supplied binaries establish a real precision-policy change; they do not by themselves prove the other developer's ARM64 port works, or that float/double inevitably causes multiplayer/replay divergence. A connection succeeding is also insufficient to prove matched trajectories. The [claim-by-claim precision assessment](og-modern-x87-precision.md#assessment-of-the-other-users-claims) records those boundaries.

The [290-entry list](#complete-release-note-change-list) is complete for the source release-note bullets. It is not an exhaustive semantic diff of the binaries. The list reports the current evidence counts. These labels track release-note support and leave whole-executable coverage open. The [361-entry function index](original-modern-function-index.md) is navigation, not proof every listed body is explained.

Next work follows the [core comparison priorities](original-modern-audit-status.md#core-comparison-priorities). Minor historical renderer/menu refinements are parked unless they answer one of those questions. No new reconstruction, compiler/toolchain work, instruction probes or gameplay tests are part of this documentation consolidation.

## Audit checkpoints and supporting investigations

The [current texture/clock/speech/loader checkpoint](original-modern-audit-status.md#current-texture-clock-speech-and-loader-checkpoint--2026-11-21) reviews `b1b26ab`: **16/16 static reruns** reproduce eight evidence outputs, with12 protected files and12 raw exports unchanged. Its table separates concrete historical changes from missing baselines and runtime claims. At that checkpoint the catalogue had 40 vendor-only, 57 bounded-static and 193 partial entries; these are not distinct EXE-change counts or a completion percentage.

The [preceding renderer/loading/menu checkpoint](original-modern-audit-status.md#current-renderer-loading-and-menu-checkpoint--2026-11-21) reviews `ea2fc48`: **22/22 static reruns** reproduce11 evidence files, with12 protected artifacts and12 raw exports unchanged. Its compact table links the recent wrapper, reference-driver/debug, DX6, loading screenshot and menu findings to their remaining limitations. This is repeatability/preservation evidence, not complete difference coverage or runtime acceptance.

The [preceding six-audit checkpoint](original-modern-audit-status.md#current-hud-glide-projection-and-affinity-checkpoint--2026-11-21) reviews `8706616`: **12/12 static reruns** reproduce the latest HUD, Glide, Frame Size, projection and affinity evidence. Twelve protected artifacts and12 raw exports retain prior hashes. The table separates established mechanisms from remaining runtime/provenance questions; this is not a completed whole-game difference analysis.

The [earlier historical checkpoint](original-modern-audit-status.md#earlier-historical-dx5-configuration-language-and-hud-checkpoint--2026-11-21) reviews `c15d718`: **8/8 static runs** reproduce four audits covering DX5 modes, RemoteOnly removal, six packaged language tables and all144 historical HUD rectangle records. Twelve protected artifacts and12 raw exports retain prior hashes. Actual display/HUD outcomes remain unverified; the full EXE comparison is incomplete.

## Current menu policy and keyboard findings

The [earlier five-investigation table](original-modern-audit-status.md#earlier-menu-policy-and-keyboard-checkpoint--2026-11-21) consolidates HUD selector availability, shared padding, four-dialog layout, key routing and template/entry order. The [checkpoint](evidence/validation/menu-policy-keyboard-checkpoint.json) reviews `92708c8`, reproduces five committed outputs twice (**10/10 runs**) and confirms12 protected artifacts plus12 raw exports match prior hashes. Reproduce with `python3 analysis/scripts/check_menu_policy_keyboard.py`. Runtime behaviour and each row's remaining unknowns are separate; this is not complete executable-difference coverage.

The earlier [DX8 checkpoint](original-modern-audit-status.md#earlier-dx8-admission-and-activation-checkpoint--2026-11-21) reviews `033f062`: two committed audits reproduce twice (**4/4 runs**) while the same protected artifacts and raw exports retain their hashes. It distinguishes the changed16-bit catalog admission from retained activation, adjustment and depth/stencil search policies. Actual device acceptance and rendered output remain unverified.

## Recent DX7, connection-hint and map-shape findings

The [current five-investigation table](original-modern-audit-status.md#earlier-dx7-hint-and-shape-checkpoint--2026-11-21) consolidates provider bundling, dithering requests, the Esc hint, Field-of-View wording and the map-marker asset candidate. Its [checkpoint](evidence/validation/dx7-hint-shape-checkpoint.json) reproduces five committed outputs twice each (**10/10 runs**) and verifies12 protected artifacts plus12 raw exports against prior hashes. Reviewed revision: `666a0c8`. Reproduce with `python3 analysis/scripts/check_dx7_hint_shape.py`. Runtime effects and each row's documented unknowns remain separate; the broader comparison is incomplete.

For current acceptance, limits and prioritized next work, see the [audit stopping-point report](original-modern-audit-status.md).

For a shallow inventory, see the [complete release-note change list](#complete-release-note-change-list) below. For address-based navigation, use the [361-entry changed-function index](original-modern-function-index.md); chapter mentions are not completion evidence.

**Audit in progress.** This document explains verified differences and indexes the remaining code-level investigation. It does not equate vendor release-note entries, differing bytes or Ghidra functions with independently explained gameplay changes. The original supplied executable, official Modern Patch release and local edited analysis target are kept distinct.

## Recent renderer and screenshot findings

The [renderer/screenshot checkpoint](evidence/validation/renderer-screenshot-history-checkpoint.json) pins reviewed revision`d57e760`,16/16 passing static reruns and eight evidence outputs byte-identical to their committed pre-run files.12 protected artifacts and12 raw reference exports retain the prior checkpoint hashes. Reproduce with`python3 analysis/scripts/check_renderer_screenshot_history.py`. This is primary-agent reproducibility and file preservation, not independent semantic review, live Ghidra validation, target/API execution, new instruction probes, compilation or fresh C exports.

| Investigation | Evidence established | Still unverified |
|---|---|---|
|[HUD preview](original-modern-hud-settings-policy.md#hud-preview-authored-coordinates-change-in150) |13 authored image-coordinate changes140→150; retained final |Runtime overrides, loaded assets and visual alignment |
|[Gameplay exit](original-modern-renderer-lifecycle.md#gameplay-exit-skips-frontend-mode-setup-from150) |150 zero-input shutdown gate skips frontend mode/viewport setup; checked state/input chain |OS resolution, mediated actions, other exits and full cleanup |
|[Loading budget](original-modern-loading-timing.md#preliminary-setup-elapsed-time-enters-the-budget-in150) |150 baseline precedes preparation; elapsed subtracts from later budget; clamp order changes |Actual network duration, completed synchronization and animation |
|[DX7 opt-in](original-modern-renderer-loading.md#dx7-fog-opt-in-changes-in152-while-its-driver-bytes-remain-identical) |151→152 FogSupport0→1; whole DX7 DLL identical |Active installed settings and visible fog |
|[Fog mode/enable](original-modern-renderer-loading.md#fog-formula-setup-separates-from-ordinary-enable-state-in152) |152 separates setup4 from effective1/0, connected to distinct DX7 branches |Complete API107 contract, device success and other providers |
|[Menu fog context](original-modern-state14.md#menu-fog-admission-becomes-contextual-at150) |150 support/effective split, selected context writers and retained state consumer |All lifecycle writers; taillight-specific attribution |
|[DX6 mode count](original-modern-display-modes.md#dx6-public-mode-count-gains-its-leading-slot-in150) |Added increment affects public descriptor count, whose table has a leading slot |Leading-slot contents, full-capacity/alias/switch bounds and visible modes |
|[Screenshot depth](original-modern-screenshot-pixels.md#historical150-correction-initializes-the-full-depth-local) |150 fixes partial-WORD local initialization before DWORD stride read; final core retained |Observed crash, XP specificity, complete capture/encoding stability |

At that earlier checkpoint, catalog labels were72 vendor-only/54 bounded-static/162 partial/2 unresolved across290 release-note entries. This is evidence classification, not a distinct-change count or completion percentage. All361 changed saved-function ranges have address-navigation links; that does not establish complete semantic coverage. The next work must still explain remaining changed-region semantics and qualify unresolved interfaces, assets and runtime compatibility. Selected DX6 consumer bounds are now qualified in the follow-up below; full-capacity/alias/switch behaviour and the actual menu-lighting chain remain open. Repeating the resolved count, selected body-identity or flag checks is unnecessary.

## Renderer, menu and screenshot follow-up checkpoint

The [seven-audit checkpoint](evidence/validation/renderer-menu-counter-followup-checkpoint.json) reviews `794ddde` and reproduces seven committed evidence outputs twice each: **14/14 runs**, with12 protected artifacts and12 raw exports unchanged against prior hashes. It covers DX6 count consumers, retained vehicle-effect bodies, DX6 selector/quad flag routes, Setup button history and screenshot counter serialization/history. The [current audit table](original-modern-audit-status.md#earlier-seven-audit-checkpoint--2026-11-21) states each finding and remaining boundary. Reproduce with `python3 analysis/scripts/check_renderer_menu_counter_followup.py`. This is primary-agent static reproducibility, not independent semantic review, runtime validation or evidence that all EXE differences are explained.

## Recent HUD, menu and import findings

The [eight-investigation checkpoint](evidence/validation/hud-menu-import-checkpoint.json) pins reviewed revision`be46b2b`,16/16 passing static reruns and eight evidence outputs matching their committed pre-run bytes. It also verifies12 protected artifacts (three EXEs, saved Ghidra database, retained probe evidence and maintained reconstruction/harness files) and12 raw reference exports against prior hashes. Reproduce with`python3 analysis/scripts/check_hud_menu_import_mechanisms.py`. This is primary-agent reproducibility, not independent semantic review, new exports, compilation, instruction probes, game testing or live Ghidra verification.

| Investigation | Verified scope | Remaining boundary |
|---|---|---|
|[Software list border](original-modern-hud-layout.md#historical-list-bevel-fix-retargets-the-software-branch) |140→150 branch retarget reaches eight-quad enqueue while skipping background |Visible bevel, Speeds List identity and provider handling |
|[Police editor items](original-modern-hud-settings-policy.md#police-only-widget-omission-is-authored-in-the-role-specific-menus) |Police-only authored item omissions, including mixed views; present by110 |Retail-reference provenance, installed loading and visible acceptance |
|[Top dropdown priorities](original-modern-common-menu-buttons.md#location-and-opponents-dropdown-priority-changes-in150) |140→150 top priority1→0; descending-group consumers retained |Compositing, state preparation and complete callback effects |
|[Subtitle style](original-modern-common-menu-buttons.md#showcase-and-compare-subtitles-adopt-the-race-results-text-style) |140→150 adds text records matching nine Race Results style fields |Font bank, complete title consumers and visible output |
|[DirectDraw imports](original-modern-glide-reference-identity.md#ddraw-import-removal-is-verified-across140-to150-for-both-named-binaries) |Both named140 binaries import DirectDrawCreate;150/final omit static DDRAW import |Conditional dynamic use remains; no no-dependency claim |
|[Callback selection](original-modern-common-menu-buttons.md#callback-selection-gains-a-none-check-and-narrower-sum-in140) |131→140 none sentinel check and16-bit sum; complete37-byte delta explained |Producer/callback effects and overflow-state reachability |

The checkpoint also reproduces the earlier negative renderer-gate and editor-draw checks. Their historical “unverified” conclusions are not the current status of the later positive branch/asset findings. A repeatable negative check cannot invalidate evidence from a different, now-bound route. At that checkpoint catalog labels were88 vendor-only/53 bounded-static/147 partial/2 unresolved; these count release-note bullets, not distinct EXE changes or completion percentage.

At that checkpoint the next static priorities were HUD-preview arrangement (MP150-020) and gameplay-exit resolution handling (MP150-035). The later preview comparison below now supplies partial support; the later shutdown comparison below now also supplies partial exit-path support, reusing existing window lifecycle evidence. Broader changed-region semantics, external components and cross-version runtime compatibility remain part of the active comparison; this checkpoint does not close them.

## Recent configuration and HUD mechanisms

These are bounded static findings, not proof of every release-note claim or runtime outcome. The [eight-audit checkpoint](evidence/validation/recent-static-mechanisms-checkpoint.json) pins reviewed revision`f92b1e7`,16 successful runs, eight unchanged evidence outputs,12 unchanged protected files and12 unchanged raw exports. Reproduce with`python3 analysis/scripts/check_recent_static_mechanisms.py`; each invocation records its current reviewed HEAD. This is primary-agent reproducibility, not independent semantic review, game testing, compilation, export regeneration or Ghidra reopening.

| Investigation | What the evidence establishes | Still unverified |
|---|---|---|
|[Historical nGlide settings](original-modern-renderer-loading.md#historical-nglide-configuration-precedes-provider-loading) |1.2.0 adapter writes six packaged NGLIDE settings before provider-load attempts; empty section skips writes |Provider effects; removing section does not clear inherited environment |
|[Menu music defaults](original-modern-music-selection.md#historical-romulus-default-is-not-the-final-modern-default) |Original Random; early Modern Romulus3; final Random (All) |Exact later change date, saved preferences and playback |
|[Cabin extent correction](original-modern-view-overlay.md#historical-fixed-expansion-becomes-resolution-dependent-in160) |Early fixed+1/+1 policy becomes resolution-dependent in1.5.3→1.6.0; final retains it |Actual pixels and seam removal; correction is not globally capped at3 |
|[Camera slots](original-modern-viewport-pose.md#default-camera-slots-change-without-removing-the-choice-table) |Original In Car/Roof/Heli/None defaults become Heli/In Car/None/None; choice tables remain |Runtime cycling, user overrides and UI restoration |
|[Map zoom defaults](original-modern-map-marker-scaling.md#historical-role-specific-defaults-become-equal-in140) |Early racer3/cop1 becomes both3 in1.3.1→1.4.0 |Active profiles, map coverage and saved settings |
|[Opponent HUD defaults](original-modern-hud-layout.md#opponent-name-and-list-have-distinct-profile-defaults) |Racer suffix1/2 profiles swap Name/List1/0→0/1; cop suffix profiles remain0/0; selected list gates retained |Complete session/view admission and displayed result |
|[Police-list spacing](original-modern-hud-layout.md#police-list-row-and-panel-spacing-use-smaller-data-coefficients) |Two coefficients20→12.414 feed row advance and panel layout |Actual compactness and resemblance to standard standings |
|[Alpha Intensity](original-modern-effect-renderer-masks.md#alpha-intensity-connects-menu-writeback-to-packed-colour-scaling) |Voodoo-type bit gains admission; inspected helper scales all packed bytes below intensity1, bypasses at1 |Provider output, car shine and full setting/state lifetime |

## Later startup, loading and mode findings

The [eleven-audit checkpoint](evidence/validation/later-static-mechanisms-checkpoint.json) pins reviewed revision`1a5b591`:22/22 static reruns passed, all eleven evidence files matched committed outputs, and12 protected files plus12 raw exports retained their prior hashes. Reproduce with`python3 analysis/scripts/check_later_static_mechanisms.py`; the runner records its current reviewed HEAD and its own hash. This is primary-agent repeatability, not independent semantic review, runtime testing, export regeneration, compilation or Ghidra reopening. The broader comparison remains incomplete.

| Investigation | Verified local mechanism/history | Remaining limit |
|---|---|---|
|[Music file copying](original-modern-music-selection.md#original-temporary-music-copy-is-removed-from-the-inspected-loading-route) |1.0.0 bypasses the copy and requests the source `.mus` path. 1.5.0 clears the temporary filename. 1.5.3 pads the old loader with NOPs and clears its two source-name slots |Successful playback, complete I/O handling and fixed10MiB/performance claims untested |
|[Progress estimator](original-modern-loading-timing.md#smoothing-is-branch-specific-not-a-monotonic-five-point-invariant) |Added in 1.4.0 with 50 ms admission and branch-specific five-point fallback; exact100 bypasses throttle |Visible smoothness and monotonic lifecycle not established |
|[Loading artwork](original-modern-loading-artwork.md#early-modern-already-has-the-six-tile-loading-artwork-path) | 1.0.0 introduces the six-tile path retained in final | Better visual quality and separate sprite-edge fix remain unverified |
|[Race-dialog preselection](original-modern-race-dialog.md) |1.1.0→1.2.0 introduces1↔3 remap; checked direct callers establish ordinary order and helper stores/clamps row index |Indirect/restricted admission and live menu interaction remain separate |
|[Border history](original-modern-border-geometry.md#historical-coefficient-halving-precedes-the-fitted-width-cache-rewrite) |Early coefficient4→2;1.5.3→1.6.0 adds fitted-width/cached thickness |Integer/visible ratio and refresh lifetime untested |
|[Installer settings](original-modern-language-table.md#installer-settings-move-to-early-ini-but-remoteonly-is-not-retained-in-final) |Original install records → early INI Language/RemoteOnly. Version 1.4.0 removes RemoteOnly and writes zero to the gate | Startup without the file and complete access coverage remain unverified |
|[Installation directories](original-modern-startup-paths.md#early-four-directory-installation-check-versus-final-preparation-tables) |Early checks four directories; final requires thirteen plus four preparations |Directory attributes do not validate assets, permissions or startup success |
|[Early mode restrictions](original-modern-display-modes.md#early-modern-already-bypasses-the-budget-gate-and-has-a-broader-depth-test) |1.0.0 bypasses the budget gate and admits signed depth >= 16 |Provider support and actual menu/display operation untested |
|[Mode refactor dates](original-modern-display-modes.md#depth-narrowing-and-descriptor-caching-occur-in-different-releases) |Depth16/32 helper introduced140→150; descriptor cache use160→161 |Cache/provider side effects and machine-state equivalence remain separate |
|[Diagnostic dialog](original-modern-startup-policy.md#early-release-already-contains-the-diagnostic-dialog-flag-change) |Early/final handler requests error icon and explicit topmost bit; original buttons/caption retained |Actual focus/appearance and all error boxes not verified |
|[Driver options](original-modern-renderer-loading.md#early-filename-and-device-suffix-interface-then-driver-key-rename) |1.0.0 accepts filename prefixes and reads a separate VideoDeviceId. 1.1.0 uses an @device suffix. VideoDriver becomes ThrashDriver in 1.4.0 |Malformed inputs and successful driver/device selection unverified |

## Evidence and scope

- [x87 precision comparison](og-modern-x87-precision.md): verified original single-precision switches removed by Modern Patch; frontend/render scopes and runtime limits explained.
- [Renderer FPU flags](original-modern-packaged-x87.md): the inspected original D3D, Modern DX5 and DX7 setup paths leave the FPU bits clear from their initial state. DX6 mode changes explicitly request FPU setup from the earliest retained DX6 package (1.2.0). The checked DX8 creation call omits the FPU preservation flag in every retained Modern release. These are API arguments. Effective x87 state during a race still requires runtime evidence.
- [Original/Modern/local function-range and PE inventory](evidence/audits/original-modern-function-diff.json): all 4,133 local functions in the saved Modern database, plus imports, resources and section-level byte counts.
- [Official download and local-edit provenance](evidence/audits/modern-official-provenance.json).
- [290-entry release-note catalog](modern-patch-change-catalog.md): a traceability backlog, not 290 verified code changes.
- [RaceNet callback comparison](connect-menu-dispatch-crosswalk.md): earlier explicit original-versus-active-binary evidence.
- [Renderer loader](original-modern-renderer-loading.md), [configuration precedence](original-modern-configuration.md), [window callbacks](original-modern-window-handling.md) and [screenshots](original-modern-screenshots.md): instruction-level comparisons and bounded unknowns.
- [Network endpoints](original-modern-network-endpoints.md) and [menu toggle/retry](original-modern-network-port-menu.md): default/selected ports and revised adapter behavior.
- [Startup policy/defaults](original-modern-startup-policy.md) and [RAM pool](original-modern-heap-initialization.md): optional OS requests, configurable size and retained allocator instructions.

Read-only PE parsing, disassembly and Ghidra metadata inspection were used. The original was separately imported/analyzed under ignored `analysis/captures/modern-differences/ghidra-original/`; the established Modern Ghidra project, executable and maintained C were not modified. No new game, multiplayer, replay or instruction-probe execution was performed for this audit.

The [historical renderer comparison](original-modern-renderer-texel-alignment.md) now traces half-unit X/Y corrections in DX6, DX7 and DX8 across author-hosted1.6.0/1.6.1 pairs. DX8 fog has separate state/table/channel evidence; actual rendered alignment and fog remain unverified.

The [DX5 reference/final comparison](original-modern-dx5-reference-pair.md) assigns all710 differing code-section bytes to six reviewed clusters: descriptor publication, lock callback handling, mode enumeration/adapter, two setup tails and state-selector removal. Modern adds a failure notification, dimension filters and raw-key scanning, and rejects selector15h. Actual32-bit rendering, the absolute640×480 depth claim, other runtime consequences and non-code PE differences remain unverified. These findings are separate from the historical DX6/DX7/DX8 comparisons.

The [reference asset index](original-modern-reference-assets-index.md) pairs all52 final menu files with the author-reference bundle and records differences beyond line endings. Another28 reference menus and six POS files are absent from the patch archive, which does not prove installed-file deletion. All six POS variants differ numerically from Modern’s embedded HUD table; parser/runtime equivalence remains unverified. The same audit now verifies all80 local backup menus match the reference bundle and records property-level additions/omissions, retaining duplicates and linking the prior visible-count evidence.

The [local track asset comparison](original-modern-reference-assets-index.md#local-track-asset-inventory) found one changed shared file, `TRK008/TR0804.CAN`, and two additional copies. The official 1.6.1 archive contains no CAN files. The original and final executables use the same integer rotation decoder for the inspected pose fields, so the differing matrix values in this case come from the local file contents. Asset provenance and in-game camera effects remain unverified.

The [Postgame Options follow-up](original-modern-options-postgame.md#postgame-to-options-transition-and-return-witnesses) connects the authored button in both reference/final assets to retained descriptor initialization and history-based return code. It supports the existing removed-mainonly mechanism while leaving callback state preservation and actual visibility unverified.

The [DX5 fog-admission linkage](original-modern-dx5-reference-pair.md#exe-fog-trial-connects-to-the-rejected-dx5-selector) connects its removed selector15h to the EXE’s decimal21 support trial: on the common route, rejection clears support. The bundled DX5 INI omits the opt-in key; actual selected configuration and rendered output remain unverified.

The [software-renderer comparison](original-modern-software-reference-pair.md) finds44 changed shared-code bytes in nine intervals. Its mode callback now rejects non16 raw-depth inputs, while the retained RGB555 path can still store depth15. All44 bytes are now assigned to four reviewed clusters, including state21 rejection and lock/page-flip failure notifications; callback contracts, non-code PE meaning and actual display acceptance remain unverified.

## Recent historical mechanisms at a glance

These are dated Modern Patch comparisons with explicit original/final links where verified; they are not silently attributed to every original-retail installation.

| Area | Verified mechanism | Remaining boundary |
|---|---|---|
| [Early renderer selection](original-modern-dll-candidates.md#the-exe-selects-the-renamed-adapters-by-path) | Original uses built-in filename indices. Modern 1.1.0 derives a DLL path from `VideoDriver`. The shipped INI selects Voodoo2 and the EXE fallback is DX5 | Successful load and device selection |
| [DX5 mode insertion](original-modern-dll-candidates.md#early-dx5-adapter-rewrites-mode-insertion) | All 283 unequal code bytes between reference and 1.1.0 fall in one mode callback and its padding. 1.2.0 adds a width floor. 1.4.0 matches on depth as well as dimensions and raises the count guard from 30 to 100 | Display API enumeration and the game-facing resolution list |
| [SoftTri mode filtering](original-modern-dll-candidates.md#softtri-mode-list-callback-changes-by-110) | The exact-16 input gate persists from 1.1.0 through 1.6.1. The general-size height floor lasts through 1.4.0. Version 1.5.0 removes it and restores the capacity-input query | Live accepted mode list and display behavior |
| [Voodoo2 mode discovery](original-modern-dll-candidates.md#early-voodoo2-adapter-changes-display-setup-references) | The 1.1.0 adapter uses Glide to query modes, filters the query records, writes a 16-bit depth field, and falls back to legacy setup on rejected query results | Provider output, later table writes, and screenshot behavior |
| [Lock-failure synchronization](original-modern-lockwindow-history.md) |1.5.0→1.5.1 DX5/DX6/SoftTri add callback0 on inspected failure paths; the corresponding EXE callback leaves a critical section. Selected callback/setup/registration bytes match supplied original and official final | Complete object/callback lifetime, all error paths and a real failure/deadlock reproduction |
| [Executable page-flip calls](original-modern-lockwindow-history.md#executable-page-flip-slot-and-direct-call-sites) | Two explicit calls disappear in 1.4.0 on loading and replay capture paths. In 1.5.2, mode setup shares its clear-and-flip helper. | Verified across all 12 retained Modern EXEs. Runtime flip frequency remains unmeasured. |
| [Localization and matched consumers](original-modern-localization-151.md) | All12 text assets partitioned; exact changed/appended entries; track length follows moved km, Frame Size adopts new Full label, rear-camera menu is added and mirror-detail label changes | Specific German correction, other consumers, mixed-version assets and runtime text/font selection |
| [Frame Size expansion/reset](original-modern-frame-setting.md#direct153-to160-expansion-boundary) |1.5.3→1.6.0 expands two choices to four; constructor changes Boolean handling to size/shift bits. Config version5→6 takes grouped defaults with Frame Size0;1.6.0 constructor matches final | Actual saved-file provenance/upgrade, other historical consumers and visible camera effects |

The [three-audit checkpoint](evidence/validation/historical-mechanisms-checkpoint.json) runs each selected audit twice: all six runs pass with identical repeat outputs. Three executable baselines and the saved database remain unchanged and match the prior checkpoint. Script/output hashes and scope limits are retained; this is primary-agent static reproducibility, not independent review, CI, runtime testing or whole-comparison completion.

## Five further mechanisms and verification checkpoint

The [five-audit checkpoint](evidence/validation/five-static-mechanisms-checkpoint.json) re-runs each selected audit twice against reviewed head`0da63d0`: **10/10 runs pass**, with all five result manifests matching their pre-run hashes. Twelve protected files remain byte-identical, including the three executable baselines, saved database, maintained reconstruction files and retained line-helper probe evidence. Twelve raw C/header exports match their original export manifests. This checks preservation and static reproducibility; it neither reopens Ghidra nor reruns reconstruction/instruction probes, and it is not independent semantic review, CI or whole-investigation completion.

| Topic | Verified code/data change | Remaining qualification |
|---|---|---|
| [DX7 viewport depth](original-modern-dx7-viewport-depth.md) |1.6.0→1.6.1 changes maximum-depth bits from1−1/65536 to1; selected QueryInterface/CreateDevice chain identifies the SetViewport receiver | Actual device acceptance and Old Church black-polygon causality |
| [Address commas and suffixes](original-modern-network-endpoints.md#historical-comma-normalization-and-exact-suffix-grammar) |1.4.0→1.5.0 adds comma conversion before first colon; final retains complete helper; shared decimal converter explains prefix parsing and32-bit wrapping | UI/provider acceptance, reachable input restrictions and cross-version synchronization |
| [Playback geometry detail thresholds](#playback-geometry-detail-thresholds) | 1.0.0 changes the distance bands that select body and wheel geometry. The new table persists through 1.6.1. For the installed Diablo, the same sample estimate selects the small body in the original and the high body and wheel path in Modern | Visible transitions and actual draw calls |
| [Car Detail and wheel timing](original-modern-vehicle-dispatch.md#car-detail-binding-and-historical-high-budget-bypass) | 1.5.0 introduces High-budget bypass and per-object wheel tick sources; final has a mirror-detail exception | Complete visual-wheel fix, texture quality and sole-cause attribution |
| [Video-mode capacity](original-modern-display-modes.md#historical-exe-capacity-expands-from51-to101-local-entries) | Original cap 20, 1.0.0–1.1.0 local 51, 1.2.0 local 101, with matching initializer, descriptor and inclusive label consumers |Actual provider lists, complete storage/UI lifetime and display acceptance |
| [Optional LOGO2](original-modern-frontend-page.md#historical-logo2-loading-and-two-image-draw-selection) |1.5.0 adds secondary image after primary success, count0/6/8 and second-handle selection; final instead uses logos.qfs metadata | Historical image contents, actual upload/animation and later asset consolidation |

These findings add code-level detail and correct headline interpretations. They are not an exhaustive list of original/Modern differences. Catalog entries still explicitly distinguish verified mechanisms, partial claims and vendor-only descriptions.

## Recent findings at a glance

The [Glide/border checkpoint](evidence/validation/glide-border-static-checkpoint.json) reproduces four selected static audits at `b272693`, fingerprints their scripts/results and confirms the same four preserved artifact hashes. It includes the corrected eight-quad border extent and withdrawal of earlier overlap claims. Saved Ghidra labels/comments remain stale; this checkpoint neither reopens nor changes the database. Runtime, independent semantic review and broader completion remain separate.

The [renderer/assets checkpoint](evidence/validation/reference-renderer-assets-checkpoint.json) re-runs five selected static audits against reviewed commit `fcd71a4` and verifies the supplied original, official Modern, local analysis EXE and saved Ghidra database hashes. It is primary-agent reproduction and bounded claim review, not independent semantic review, runtime testing or whole-EXE completion. The [earlier historical/startup checkpoint](evidence/validation/historical-startup-checkpoint.json) separately covers11 commands at `7c36f96`; its result is not silently transferred to later changes.

| Topic | Builds actually compared | Verified finding | Still unverified |
|---|---|---|---|
| [Author-reference identity](original-modern-original-reference-bundle.md) | Hosted reference / supplied original | Hosted EXE differs by exactly one branch byte; baseline not substituted | Pristine-retail authenticity and edit intent |
| [DX5 code changes](original-modern-dx5-reference-pair.md) | Hosted reference / final driver | All710 shared-code differing bytes assigned to six reviewed clusters; filters, callbacks and state rejection traced | Runtime effects, exhaustive data/callback contracts and non-code differences |
| [Glide code clusters and mechanisms](original-modern-glide-reference-identity.md) | Local candidate / hosted reference / final driver | All3307 differing code-section bytes routed to18 clusters; lifecycle, extended mode open, depth-dependent transfers/clear and expanded texture tables traced | Complete data/import/callee semantics, transitive cleanup/failure lifetimes, authenticated lineage, actual provider/pixel results and historical attribution |
| [Border extent, UVs and schedule](original-modern-border-geometry.md) | Supplied original / official Modern; local Modern body crosschecked | Eight quads/400h bytes in both;64 UV DWORDs match; static x87 schedule178→44 with separate updater; earlier ninth-quad overlap claim withdrawn | Full coordinate/machine-state equivalence, atlas/render results and complete caller lifetime; saved Ghidra labels/comments still need correction |
| [Automatic graphics defaults](original-modern-resolution-defaults.md#graphics-default-table-changes-in-100-140-and-150) | Hosted original / retained Modern releases | 1.0.0 changes top-tier view distance to Full, 1.4.0 changes two rows, and 1.5.0 adds a sixth tier and rear-view defaults. The fog initializer takes its value from the selected mode. | Effective settings after mode overrides and config load |
| [Display-mode application](original-modern-mode-selection.md#replacement-body-fingerprints) | Hosted original / retained Modern releases | Original routine survives through 1.5.1. Four callers move to its replacement in 1.5.2, centring changes in 1.5.3, and descriptor refresh and setup order change in 1.6.1. | Driver acceptance, actual geometry and recovery |
| [Renderer descriptor consumers](original-modern-renderer-lifecycle.md#release-history-of-the-seven-direct-call-replacements) | Hosted original / retained Modern releases | Seven direct query sites switch to cached descriptor reads in 1.6.1. The shape converter also drops its local null fallback. | Descriptor availability and lifetime during actual rendering |
| [Display-mode budget and field reuse](original-modern-display-modes.md#when-the-budget-field-was-retired-and-reused) | Hosted original / all twelve retained Modern EXEs | Original filters modes against fixed 2/4/8 MiB setup values. 1.0.0 skips the read, 1.4.0 removes the remaining direct writes, and 1.6.0 reuses the address for border thickness. | Indirect accesses, provider admission and selected runtime modes |
| [Paired DLL control sites](original-modern-paired-dll-x87.md) | Four hosted-reference / final pairs |102 primary and six environment-state decoded candidates retain sites/bytes/short contexts | Reachability, runtime CW/operands, other backends/providers and numerical effects |
| [Sound DLL](original-modern-sound-reference-pair.md) | Hosted reference / final component | All existing raw sections and16 exports match; header/version-resource changes account for file differences | Loader effects, ambient FPU/runtime state and retail authenticity |
| [Software-renderer changes](original-modern-software-reference-pair.md) | Hosted reference / final driver | All44 shared-code differing bytes assigned to four reviewed clusters; raw16 filter, rejection and failure notifications | Runtime effects, callback ABI and complete debug/resource interpretation |
| [Menu/HUD assets](original-modern-reference-assets-index.md) | Hosted reference / final package and embedded table | All52 paired menus have property changes;80 local backup menus match reference; six HUD variants compared numerically | Omitted-default semantics, original parser equivalence and actual UI |
| [Postgame Options](original-modern-options-postgame.md#postgame-to-options-transition-and-return-witnesses) | Reference/final assets and supplied-original/final EXEs | Conditional nested transition, initialization and history return connected to existing restriction analysis | Intervening callback state, actual selection/visibility and introduction date |
| [Texel alignment](original-modern-renderer-texel-alignment.md) | Historical1.6.0/1.6.1 drivers | DX6/DX7/DX8 add half-unit X/Y corrections with distinct wrappers | Visible sharpness and all drawing paths |
| [DX8 fog](original-modern-renderer-texel-alignment.md#guard-provenance-initial-storage-and-stopping-point) | Historical1.6.0/1.6.1 | Changed output channel/state routes; retained table expansion; capability guard traced | Complete lifecycle, CRT edge cases and visible fog |
| [DX7 display modes](original-modern-dx7-mode-admission.md) | Historical1.6.0/1.6.1 | Fixed mode seed removed; sorted insertion policy added | Device enumeration/acceptance and complete mode coverage |
| [Language fallback](original-modern-language-table.md#historical-fallback-regression-v150-through-v153) | Historical1.5.0/1.5.1/1.5.2/1.5.3 | Four-entry table/range mismatch in1.5.1/1.5.2, repaired in1.5.3 | Actual consumer crashes or localized rendering |
| [Full view-distance presets](original-modern-parameter-preset.md#the-final-preset-body-and-table-are-present-in-152) | Supplied original / all retained Modern releases | 1.0.0 replaces the original scaling factors on the inspected route and supplies the same first-record Full threshold in all four day/night and one/two-player combinations. The lookup data survive relocation through 1.6.1. | Visible distance and active record selection |
| [Rear View Detail](original-modern-track-detail.md#historical-v152-improvement-second-record-source-selection) | Historical1.5.1/1.5.2 | Second-record source selection changes; four of48 finite derived tuples differ | Visual/performance benefit and inputs outside the model |
| [Config path reversal](original-modern-startup-paths.md#config-path-history-root-relative-then-restored) | All 12 retained Modern releases | 1.0.0–1.1.0 use the relative root, then 1.2.0–1.6.1 use FeData/Config | Effective filesystem behavior |
| [x87 policy](og-modern-x87-precision.md#historical-release-boundary-v153-to-v160) | Historical1.5.3/1.6.0, earlier original/final context | Single/saved-CW helpers removed and selected FINIT boundaries verified | Every thread/DLL, all numeric results and replay/network compatibility |
| [Update-triggered deletion](original-modern-config-loading.md#executable-update-deletion-config-and-both-player-specifications) | Supplied original / retained Modern releases from 1.1.0 | The inspected timestamp-based deletion paths for config and both player specs were already bypassed in 1.1.0 | 1.0.0, other reset routes and actual file I/O |
| [Player specification paths](original-modern-config-loading.md#executable-update-deletion-config-and-both-player-specifications) | Historical 1.3.1 / 1.4.0 and final 1.6.1 | Since 1.4.0 the filename builder reads a configured prefix containing `carspecs`. With shipped defaults, the relative path changes only in case | Effective working directory and actual file I/O |
| [Renderer-change reset](original-modern-config-loading.md#renderer-type-mismatch-no-longer-requests-the-original-startup-reset) | Supplied original / official final | Conditional type-mismatch-to-defaults route removed | Every driver/device change and actual settings persistence |
| [Initial window style](original-modern-window-geometry.md#creation-policy-is-retained-through-the-api-call) | Supplied and hosted originals / all retained Modern releases | From 1.0.0, the base style gains the system-menu bit. Only the popup branch passes a different style because the captioned branch already supplies the bit. | Actual window decorations and later style changes |
| [Window startup input](original-modern-window-geometry.md#removed-startup-reset-of-keyboard-toggles) | Hosted original / all retained Modern releases | 1.0.0 skips the original Caps Lock, Num Lock and Scroll Lock reset calls. 1.4.0 removes the local cursor calls and clears the internal keyboard latch even on creation failure. | Runtime keyboard, cursor and failure behavior |
| [Keyboard hooks](original-modern-window-handling.md#the-120-keyboardhook-setting-gates-the-original-style-installer) | Hosted original / retained Modern releases | 1.2.0 gates the original installer through `KeyboardHook`. 1.4.0 introduces `PreventMinimize` and ties hook installation and teardown to the window lifecycle. | Actual shortcut suppression and OS hook acceptance |
| [Keypad translation](original-modern-window-key.md#the-message-translator-changes-in-150) | Hosted original / all retained Modern releases | 1.5.0 replaces the key comparison tree with two tables and checks Num Lock before the keypad lookup. The new translator and tables match through 1.6.1. | Keyboard layout, message delivery and actual keypad behavior |

These rows summarize documented increments. They are neither all EXE differences nor a percentage of whole-game reconstruction. Historical-driver findings must not be relabelled as original-retail DLL comparisons. No new target execution or database mutation was used by this checkpoint.

### Further code-level findings and reproducibility checkpoint

The [14-audit checkpoint](evidence/validation/recent-static-increments-checkpoint.json)
reproduces the following recent investigations at its recorded repository head.
All14 scripts passed, and the supplied original, official Modern, local Modern
and saved Ghidra database hashes were identical before/after. This is a
primary-agent static reproducibility check, not an independent review, runtime
test, CI result or whole-comparison completion claim.

| Area | Compared artifacts | Verified finding | Still unknown |
|---|---|---|---|
| [Audio defaults](original-modern-config-loading.md#changed-audio-defaults-have-named-slider-bindings) | Supplied original / official final | Menu/race music, SFX and engine defaults100→95; speech127→108; named sliders retain approximate1/127 scale | Actual loudness, mixing and effective saved settings |
| [Installation and media flag](original-modern-language-table.md#remoteonly-reader-removal-is-dated-131-to-140) | Supplied original and retained Modern releases | Original reads the second processed `install.win` record. Early Modern reads INI `RemoteOnly`. Version 1.4.0 removes the setting and writes zero. The [checked Pathfinder update and indexed sound paths](original-modern-music-selection.md#two-retained-remoteonly-audio-checks) retain their original flag branches across all twelve Modern releases. The title-movie check disappears in 1.5.0 and two music-loading references disappear in 1.5.3. Its [TCP menu rewrite](original-modern-network-port-menu.md#nonzero-remoteonly-selected-a-different-menu-path-before-140) also removes the alternate branch | Indirect writes, the original installation mode’s intended meaning, and runtime effects |
| [Resource path initialization](original-modern-startup-paths.md#original-installer-records-and-final-path-slots) | Supplied original with local `install.win` / official final | 15 of 22 final slots match apart from case. Modern embeds paths, uses relative movie and selected audio paths, and moves `carspecs` into the initialized prefix while preserving the resulting player paths | Actual working directories, drive mappings and file access |
| [Render lifecycle wrappers](original-modern-heap-initialization.md#removed-wrappers-relocate-arena-lifetime-and-shorten-race-shutdown) | Supplied original / official final | Arena calls move into subsystem setup/teardown; three substantive shutdown targets keep order; four omitted paths are original no-ops | Full lifetime and transitive cleanup equivalence |
| [Replay description](original-modern-replay-description.md) | Supplied original / official final | Heading removed, detail rows start five units earlier; retained row loop and equivalent narrower signed-coordinate loads | Actual rendering; no replay-format or trajectory conclusion |
| [Help construction](original-modern-command-line.md#help-banner-error-text-and-dialog-title-change) | Supplied original / official final | Embedded patch banner, revised newlines and fixed About title; only initial copy has a local count bound | Whole buffer/formatting contract and actual dialogs |
| [Race-render frame](og-modern-x87-precision.md#complete-race-frame-partition-against-the-official-final-executable) | Supplied original / official final | Complete414-byte original envelope differs in three regions: x87 entry, same-target wrapper bypass and x87 exit/epilogue | Callback state, full numeric/render equivalence and replay/network outcomes |
| [Mouse message routing](original-modern-window-handling.md#mouse-registrations-move-callback-bodies-stay-identical) | Supplied original / official final | All ten mouse registrations remain; two complete callbacks are identical; tail code was compacted | Downstream processing and OS/Wine/VM input behaviour |
| [Viewport adapters](original-modern-viewport-geometry.md#new-record-to-setup-adapters-occupy-the-original-initializer-tail) | Supplied original / official final | Two new record-to-setup helpers reuse initializer space and call234-byte-identical setup | Outer helper reachability and complete state effects |
| [Legacy DirectDraw enumeration](original-modern-renderer-loading.md#removed-legacy-directdraw-enumeration-wrapper-and-register-adapter) | Supplied original / official final | Enumeration wrapper/register adapter removed, including temporary zero-GUID substitution; adjacent636 bytes match | Original reachability and visible device enumeration effects |
| [WindowedMode startup](original-modern-config-loading.md#the-old-reset-cell-becomes-the-windowed-mode-setting) | 1.5.1→1.5.2 and final | 1.5.2 reuses the former config reset cell for the INI value. Display setup captures its inverse before the config load can clear the cell. The same order is verified in 1.6.1 | Other setup routes and live renderer/window behavior |
| [Compatibility configuration](original-modern-renderer-loading.md#historical-directdrawlagfix-configuration-relocation-130-to-131) | Historical1.3.0/1.3.1, then1.6.0/final | Setting moves to driver INI, supplied default1→0; later key/section become DDRAW/DisableMaxWindowedMode with changed bitmask dispatch | OS/performance effects and full reconfiguration lifetime |
| [Historical capability keys](original-modern-renderer-loading.md#historical-lightbeams-reader-and-capability-defaults) | Historical1.2.0/1.3.1 and final context | Real LightBeams/FogSupport readers/INIs; defaults change; old LightBeams gates state14 rather than proving a beam-only role | Exact later key removal, full consumers and visible effects |

The [historical mouse comparison](original-modern-window-handling.md#mouse-registrations-move-callback-bodies-stay-identical) dates the registration move to 1.4.0. Both handlers, the checked frontend polling and scaling code, and the buffered mouse reader and input-format data match the hosted original across the retained releases. Live device and window state remain outside the static comparison.

All findings above are **verified within their stated static scope**. Their
remaining-work status varies; the linked reports retain the precise unknowns.
This table does not convert a verified local mechanism into a verified whole
feature, or historical-package evidence into original-retail provenance.

### Renderer, focus and memory changes by release

| Change | Earliest verified release or boundary | Code-level finding | Open question |
|---|---|---|---|
| [Recurring foreground requests](original-modern-window-handling.md#the-foreground-and-cursor-branches-disappear-at-different-points) | Original → 1.0.0 | The original loop's foreground request is bypassed. The separate cursor branch remains through 1.3.1 and is removed in 1.4.0. | Actual OS focus outcomes |
| [Renderer failure dialog](original-modern-renderer-loading.md#renderer-initialization-failure-dialog-introduced-in-120) | 1.1.0 → 1.2.0 | Six original-style zero-state branches gain a message box before the shared termination call. | Actual dialog display and other failure routes |
| [DirectDraw compatibility setting](original-modern-renderer-loading.md#initial-directdrawlagfix-route-in-120) | 1.1.0 → 1.2.0 | Startup adds the INI-gated SetAppCompatData call. The setting moves to the selected driver's INI in 1.3.1. | Windows performance effect |
| [Startup RAM pool](original-modern-heap-initialization.md#the-constructor-survives-changes-to-its-backing-size-input) | Original → 1.0.0; routing changes in 1.4.0 | `OwnHeapLimitMb` replaces the fixed 16 MiB request with a 32 MiB fallback and a 16–512 MiB range. 1.4.0 removes the renderer fallback. The pool constructor stays byte-identical across all retained builds. | Live allocation outcomes and complete pool lifetime |
| [Startup pool minimum and failure dialog](original-modern-startup-requirements.md#pool-initialization-has-a-separate-minimum) | Original → 1.0.0 | The signed minimum remains 16,572,416 bytes of usable pool memory. 1.0.0 introduces the fixed 16 MiB error text and dedicated termination path. | Runtime failure and callback behavior |
| [Startup handle and heap adapters](original-modern-heap-initialization.md#process-heap-adapters-appear-at-the-140-boundary) | 1.3.1 → 1.4.0 | The process heap replaces the named mutex in the shared handle slot and feeds four heap operations. | Full allocation-caller migration |
| [Large-drive free-space check](original-modern-startup-requirements.md#directory-and-error-paths-qualify-the-false-free-space-warning-fix) | Original → 1.0.0 | The original uses a signed comparison on the low 32 bits of the geometry product. Modern uses unsigned arithmetic and treats overflow as sufficient free space. Directory, geometry and local error handling survive. | Live drive and API behavior |
| [Low-memory check](original-modern-startup-requirements.md#memory-arithmetic-changes-before-the-threshold) | 1.3.1 → 1.4.0 | Startup changes from adding byte counts to adding separately truncated MiB counts. Both paths retain the 16 MiB threshold and allow continuation unless the warning returns Cancel. | Actual memory figures on Windows and Wine |
| [Desktop depth and DirectX 5](original-modern-startup-requirements.md#the-directx-5-startup-gate-disappears-in-150) | 1.3.1 → 1.4.0, then 1.4.0 → 1.5.0 | The original selector-6 depth check moves into common startup in 1.4.0. Version 1.5.0 removes the separate DirectX capability probe but keeps the depth check. | Actual OS-reported depth and driver-level DirectDraw dependencies |
| [Render scratch arena](original-modern-heap-initialization.md#the-render-arena-migrates-in-150) | 1.4.0 → 1.5.0 | The arena moves from the game pool to the process heap and grows from 799,744 bytes to 8 MiB. Its reset, limit check and paired-record logic are retained. | Runtime allocation and high-poly-car coverage |
| [Race setup and shutdown](original-modern-heap-initialization.md#race-lifecycle-callers-change-in-two-steps) | 1.5.3 → 1.6.0 | The setup wrapper is bypassed while its calls keep their order. Shutdown invokes its three substantive routines directly and omits four no-op paths. | Full transitive lifecycle and exceptional paths |
| [Driver export and descriptor validation](original-modern-renderer-loading.md#the-descriptor-check-changes-in-161) | 1.6.0 → 1.6.1 | The loader now requires all 34 exports and a nonnull descriptor with `+8 == 0x68`. A failed check calls cleanup, and startup tests the loader return instead of checking only the about-export slot. | Actual DLL unload and driver-specific behavior |
| [Rejected startup video mode](original-modern-renderer-lifecycle.md#the-startup-mode-result-gate-appears-in-161) | 1.6.0 → 1.6.1 | Startup checks the mode request result before publishing renderer state. This is separate from the earlier check of driver initialization. | Live driver failure and exit behavior |

The 1.5.2 → 1.5.3 comparison locates **4,561 changed code bytes across 45 pages** and **407 changed data bytes**. It identifies changes to the clock source, x87 transitions, playlists, Credits, localization and display-mode setup. The counts compare bytes at fixed virtual addresses, so relocated instructions contribute to the totals. The reported startup repair still lacks a confirmed cause. [Code inventory](original-modern-startup-requirements.md#where-the-153-code-bytes-changed) · [Data inventory](original-modern-startup-requirements.md#where-the-153-data-bytes-changed)

### Startup findings added after the14-audit checkpoint

These later investigations have their own reproducible static audits; the earlier14-audit checkpoint does not cover them.

| Difference | Verified evidence | Still unknown |
|---|---|---|
| [Version-header production](original-modern-config-loading.md#scanner-width-and-conditional-version2-header) | Original queries/parses a resource into overlapping DWORD destinations; successful parsing of inspected `27, 2.0` conditionally produces version2. Modern uses static version6 and removes the static VERSION.dll dependency | Actual queried file, later writes and real saved-file migration |
| [Optional floating-point errors](og-modern-x87-precision.md#removed-optional-startup-exception-unmasking) | Original `-fpuerrors` startup clears five exception-mask bits; Modern removes69-byte sequence, retains identical helper | Guard lifetime, other callers and exception delivery; separate from precision control |
| [Demo startup overrides](original-modern-command-line.md#removed-demo-startup-writes-and-precedence) | Two original branches differ at two WORD stores; e3demo executes second when both flags are set. Modern replaces456-byte region with NOPs | Meaning of raw storage and visible demo behaviour |
| [Low-address/filter path](original-modern-startup-policy.md#removed-low-address-read-and-exception-filter-handler) | Original reads absolute`0x190`; associated filter path conditionally publishes a global. Modern removes local sequence and changes metadata target | Intended policy, full exception dispatch and global consumers |

The [complete diagnostic-handler comparison](original-modern-startup-policy.md#diagnostic-dialog-flags-are-the-only-local-handler-body-change) additionally accounts for its two changed bytes: warning icon→error icon and an explicit topmost flag; both already request system-modal/topmost styling. Runtime UI behaviour remains untested.

The later [five-audit startup checkpoint](evidence/validation/startup-static-checkpoint.json) runs each selected audit twice: all ten runs pass with identical outputs, and all three executable baselines plus saved database remain unchanged and match the prior checkpoint. This verifies selected static reproducibility, not independent review or runtime behaviour.

The [974-byte startup partition](original-modern-startup-policy.md#contiguous-accounting-of-the974-byte-nop-region) accounts for the whole NOP interval and links remaining gaps. Byte accounting is complete within that interval; semantic recovery is not.

## 1. Three-way provenance

| Artifact | Bytes | SHA-256 |
|---|---:|---|
| Supplied `nfs3_org.exe` | 1,589,248 | `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b` |
| Official v1.6.1 executable downloaded from VEG | 1,698,304 | `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6` |
| Local v1.6.2 preparation / saved Modern analysis target | 1,699,840 | `2a20f80465ed53d320f1a6f41c9dde2c07de0bc5525af1f23f8e6aff3e6181fb` |

Official source: [VEG's v1.6.1 page](https://veg.by/en/projects/nfs3/), [package](https://veg.by/files/nfs3/nfs3_modern_patch.7z), fetched 2026-10-31. The archive is 1,663,896 bytes, SHA-256 `c023058bde17d1430d874c29dae71b61cf998a66e8a1b6994dae401205b444b3`. Its English readme matches the installed one exactly (`02bf4684dce1073b4fe7c00c747f020b43508b0cf1407b5dc3f3b864ea46d81d`). No publisher signature or independent original-retail provenance was established; these are exact downloaded/supplied artifact identities.

The [author-hosted original-reference bundle](original-modern-original-reference-bundle.md) now provides98 hash-pinned files, including candidate original renderers and80 menu files. Its EXE is a distinct one-byte variant of the supplied baseline (JNE→JMP at004b639b), not an interchangeable original. Later wrapper/patch files in that bundle prevent a pristine-retail provenance claim.

**Local edits are not silently attributed to VEG.** Official versus local `.code` has exactly three changed bytes at `004a534f..004a5351`, changing `004a534e MOV ESI,immediate32` from About-string pointer `0053d698` to `00a52bf2`. The relocated string contains the local v1.6.2 date and VEG/Melroy attribution. The corresponding `.data` span differs at 131 bytes; `.idata` and `.reloc` are identical. Resource/header/version changes account for the other measured local differences and file growth. The original-versus-Modern function inventory uses the **official executable**, with names/ranges from the local saved analysis; the one code operand difference is recorded explicitly.

The precision blocks studied in the first chapter are the same between official and local Modern builds. Thus that precision finding is not an accidental consequence of our local attribution edit.

A targeted PE byte comparison also verifies the recent camera, HUD, and replay findings against both Modern hashes above. The official EXE was streamed from the retained `nfs3_modern_patch.7z`. The intervals below matched in full. End addresses are exclusive.

| Evidence | Matching virtual-address intervals |
|---|---|
| Track camera filename and decoder | `0040f280..0040f322`, `004b6ca0..004b6d81` |
| Track path initializer and literal block | `004a6ec4..004a6f2e`, `0053f42c..0053f630` |
| HUD presets, initializer, mirror bounds | `0053eb20..0053f42c`, `00485680..00485875`, `004be752..004be7e6` |
| Rear-camera pose, dispatch, snapshot, and scene pointer table | `00422913..00422932`, `00426472..004264ec`, `00552ec8..00552f90` |
| Replay description callback, binding, and selected metadata path | `004470e0..0044718f`, `0044748f..004474a6`, `00447190..0044734e`, `00446050..004461c4`, `00439250..00439287` |

This cross-check covers the listed code and data. The [local menu inventory](original-modern-reference-assets-index.md) documents asset differences separately.

## 2. Whole-section and function-range inventory

The supplied original and official 1.6.1 differ at 54 byte positions in their first `0x400` file bytes. Both have contiguous file-backed sections through EOF and no overlay. Exclude `.bss` when checking file coverage because its raw pointer is zero.

| PE field | Supplied original | Official 1.6.1 |
|---|---:|---:|
| Stack reserve / commit | `0x7d00` / `0x7d00` | `0x100000` / `0x10000` |
| Heap reserve / commit | `0x2000` / `0x1000` | `0x100000` / `0x10000` |
| OS version fields / subsystem version fields | 1.11 / 3.10 | 4.0 / 4.0 |
| Size of image | `0x632000` | `0x653000` |
| Size of uninitialized data | `0x4aa400` | `0x4b1000` |
| Stored PE checksum | Zero | `0x19eb24` (matches recalculation) |

Reproduce by parsing the PE optional headers and comparing the first 1,024 bytes of the hash-pinned files. The stack and heap values are loader declarations. They do not measure runtime memory use or the separate game-pool allocations.

All 54 changed header bytes can be assigned to PE structures at identical file offsets in the two baselines.

| Structure | Changed bytes | Fields covered |
|---|---:|---|
| COFF file header | 4 | Timestamp |
| PE32 optional header, excluding data directories | 19 | Uninitialized size, OS and subsystem versions, image size, checksum, stack and heap declarations |
| Data directories | 12 | Import size (2), resource RVA and size (3), base relocation RVA and size (2), IAT RVA and size (5) |
| Section headers | 19 | Code and data names (11), uninitialized section size (2), relocation RVA and raw size (2), resource RVA, raw size and raw pointer (4) |

To reproduce, diff file offsets `0x000..0x400` and assign each unequal offset to the containing structure from the two PE header parses. The directory entries begin at offsets `0x100` (import), `0x108` (resource), `0x120` (relocation) and `0x158` (IAT). All changed header bytes fall within these four structure groups. This accounts for header bytes only. The contents of the pointed-to tables and downstream loader effects require separate evidence.

The stack, heap, OS and subsystem declarations shown for final Modern are already present in 1.0.0 and match in all twelve retained Modern releases. The stored checksum is zero in 1.0.0 and 1.1.0. It is populated from 1.2.0 onward and matches recalculation in all ten later releases. To reproduce, extract the root `nfs3.exe` from each retained archive and compare those named optional-header fields. This dates the header changes separately from later startup and allocator changes.

The uninitialized section starts at RVA `0x16e000` throughout. Its header has zero raw pointer and zero VirtualSize, with the length recorded in SizeOfRawData. Read the latter as a section declaration here. There are no file bytes for the section.

| Baseline | Declared uninitialized length | Relocation RVA | Resource RVA | SizeOfImage |
|---|---:|---:|---:|---:|
| Supplied original | `0x4aa400` | `0x619000` | `0x631000` | `0x632000` |
| 1.0.0–1.1.0 | `0x4ada00` | `0x61c000` | `0x634000` | `0x650000` |
| 1.2.0–1.3.1 and 1.5.0–1.6.1 | `0x4b1000` | `0x61f000` | `0x637000` | `0x653000` |
| 1.4.0 | `0x4b1000` | `0x61f000` | `0x637000` | `0x654000` |

The 1.4.0 image grows one page alongside a larger resource section. The uninitialized declaration and later section RVAs already match their final values in 1.2.0. The [display-mode comparison](original-modern-display-modes.md) identifies one consumer of the added address space. In 1.0.0 and 1.1.0, seven HIGHLOW operands point to `00a18400`, the record-bank base and the end of the original declared uninitialized range. From 1.2.0, the bank starts below that boundary at `00a18320`, and code reaches later records by adding a `0x114` stride per index. A scan of all HIGHLOW operands finds no direct value inside the added range in 1.2.0–1.6.1. The indexed bank illustrates why this scan alone cannot establish which storage is used. Reproduce by reading each type-3 relocation's file-backed DWORD and filtering values between the original end VA and the inspected build's declared uninitialized end.

### Code and data changes across retained releases

The supplied original and all twelve retained Modern executables share the same code and initialized-data VAs and raw lengths. Compare each root executable to its predecessor at equal offsets within those two sections. The counts include embedded data in the code section and bytes shifted by relocation.

| Transition | Unequal code bytes | Unequal initialized-data bytes |
|---|---:|---:|
| Supplied original → 1.0.0 | 10,541 | 9,129 |
| 1.0.0 → 1.1.0 | 1,585 | 859 |
| 1.1.0 → 1.2.0 | 2,531 | 1,044 |
| 1.2.0 → 1.3.0 | 879 | 454 |
| 1.3.0 → 1.3.1 | 1,054 | 152 |
| 1.3.1 → 1.4.0 | 16,672 | 2,862 |
| 1.4.0 → 1.5.0 | 14,890 | 2,650 |
| 1.5.0 → 1.5.1 | 2,958 | 442 |
| 1.5.1 → 1.5.2 | 3,354 | 470 |
| 1.5.2 → 1.5.3 | 4,561 | 407 |
| 1.5.3 → 1.6.0 | 7,697 | 3,824 |
| 1.6.0 → 1.6.1 | 7,460 | 1,774 |

The 1.4.0 and 1.5.0 transitions have the largest code diffs. These counts help locate work for the historical comparison. They cannot be added to obtain the original-to-final diff, since later releases may edit or restore the same bytes.

### The largest code changes in 1.0.0

The supplied original → 1.0.0 comparison yields 10,541 unequal code bytes in 352 contiguous runs across 54 aligned 4 KiB pages. The eight densest pages contain 5,891 of those bytes. Compare the two file-backed code sections at equal VAs and group unequal positions by `VA & ~0xfff`. Each window runs from its first difference through one byte past its last. The links identify relevant code in or near these windows.

| Window | Unequal bytes | Related analysis |
|---|---:|---|
| `004be5eb..004bef35` | 957 | [Viewport geometry](original-modern-viewport-geometry.md) and [mode selection](original-modern-mode-selection.md) |
| `0048568e..00485a60` | 837 | [Display modes](original-modern-display-modes.md) |
| `004b5580..004b5fd2` | 778 | [Renderer initialization](original-modern-renderer-initialization.md) |
| `004b6097..004b65e9` | 750 | [Renderer loading](original-modern-renderer-loading.md) and [startup requirements](original-modern-startup-requirements.md) |
| `00494be3..00494fa0` | 685 | [Pending overlay](original-modern-pending-overlay.md) and [loading artwork](original-modern-loading-artwork.md) |
| `004f2000..004f22b0` | 685 | [CPU tier and instruction paths](original-modern-cpu-tier.md) |
| `00472170..00472ed7` | 608 | [Configuration loading](original-modern-config-loading.md) and [resolution defaults](original-modern-resolution-defaults.md) |
| `004e3000..004e324f` | 591 | Original file/resource helper regions become NOP padding |

Of the 10,541 unequal code bytes, 4,981 become `0x90`. Eleven contiguous NOP runs at least 100 bytes long account for 3,699 of those positions. The two biggest are `004f1ea0..004f22b0` (1,036 changes, including the [CPU calibration tail](original-modern-cpu-tier.md#removed-calibration-helper-span)) and `004e2eb0..004e3250` (927 changes, described below). To reproduce, find maximal runs of at least 100 consecutive `0x90` bytes in the 1.0.0 code section, then count unequal original bytes inside each run at the same VA. The cutoff identifies long padding regions. Shorter runs and isolated `0x90` bytes need instruction or data context.
The 1,040-byte CPU region splits at `004f1ff0`: 335 unequal positions before that boundary and 701 after it. Both windows are entirely NOPs in 1.0.0–1.3.0. The first window regains 85 non-NOP bytes in 1.3.1 and 242 in 1.4.0, while the second stays padded in both. The [outside-function index](original-modern-outside-function-index.md) tracks later reuse of the second window. Count file bytes at equal VAs to reproduce. This identifies when the original CPU code disappeared and when those addresses were reused.
The first 85 reused bytes in 1.3.1 are two type-10 resource helpers. At `004f1ea0..004f1ed0`, the first calls FindResourceA, LoadResource and LockResource. At `004f1ed0..004f1ef5`, the second calls FindResourceA and SizeofResource. Both use the module handle at `007a2768` and the identifier supplied in EAX. A direct-call sweep finds the frontend call at `0040fede` to the first entry and none to the second. The [About page trace](original-modern-frontend-page.md) establishes the first call’s resource input. Indirect calls remain outside this sweep.
In 1.4.0 four heap wrappers occupy `004f1ea0..004f1f04`. Their import targets are HeapAlloc, HeapReAlloc, HeapFree and HeapSize. The type-10 resource helpers move to `004f1f04` and `004f1f34`, followed by the shutter-sound wrapper at `004f1f5c`. The last reused block, at `004f1f78..004f1f9c`, supplies virtual keys `0x10`, `0x11` and `0x12` to a shared GetAsyncKeyState call and returns whether the result’s high bit is set. This accounts for the routines that occupy the formerly padded window. It leaves their runtime results open.
In 1.5.0 these three resource-related bodies move forward by `0x60`: pointer loader `004f1f04` → `004f1f64`, size query `004f1f34` → `004f1f94`, and shutter wrapper `004f1f5c` → `004f1fbc`. Their complete bodies of 48, 37 and 25 bytes match at aligned entries. The About page call at `0040fede` and the shutter wrapper’s internal call both follow the pointer loader. This verifies code relocation at this boundary, with the later About call move tracked in the [frontend page comparison](original-modern-frontend-page.md).

On page `00494000`, the 685 differences split into 123 in the rewritten overlay body through its new return (`00494bd0..00494c60`), 79 in the space reused for the label formatter and padding (`00494c60..00494cb0`), and 483 in the tiled loading artwork routine (`00494cb0..00494fa0`). The new overlay omits the original two calls to `004dfd56` and keeps its final drawing and renderer calls at earlier addresses. This locates the first-patch changes separately from the later abort-presentation timing change.

The full 928-byte span `004e2eb0..004e3250` becomes NOP padding in 1.0.0 and stays byte-identical through 1.3.1. This includes all 591 unequal positions on page `004e3000`. Across the full span, 927 bytes differ from the original because one byte already equals `0x90`. The original window includes file and resource helpers, with calls through the `FindResourceA` and `LoadResource` import slots. The 1.4.0 screenshot rewrite later reuses these addresses for the [GDI+ and screenshot routines](original-modern-screenshot-gdiplus.md). The first-release page diff is therefore removal of the original bytes. The later screenshot implementation must be attributed to its own release boundary.
At the 1.4.0 reuse boundary, 907 of those 928 byte positions differ from the old padding. The loader fills 252 positions at `004e2eb0..004e2fac`, cleanup fills 64 at `004e2fac..004e2fec`, and the filename converter and PNG/JPEG writer fill 119 of 120 at `004e3000..004e3078`. The screenshot worker fills all 472 at `004e3078..004e3250`. The 20-byte gap between cleanup and the converter remains NOPs. These counts compare 1.4.0 against 1.3.1 and distinguish code-space reuse from the original routines at those addresses.

The first release changes 9,129 initialized-data bytes across 17 aligned 4 KiB pages. The five densest pages are `0053f000` (3,440), `00540000` (1,616), `0053d000` (1,559), `0053e000` (938) and `0055d000` (576). The last is fully explained by clearing the original file-backed [auxiliary HUD rectangle table](original-modern-hud-layout.md#initialized-data-reuse-old-rectangle-table-cleared-new-presets-occupy-old-strings) at `0055d454..0055d694`. All 576 bytes are zero at that address in every retained Modern executable from 1.0.0 through 1.6.1. The other pages need further structure and string attribution.
On page `00540000`, 1,119 differences lie in the new 1,152-byte HUD preset table `00540500..00540980`. The 1.0.0 initializer loads its WORD pairs from that address at `00485694`. The other 497 unequal bytes follow the table and all become zero. The prefix `00540000..00540500` matches the original. The denser page `0053f000` has 3,407 changes to zero and 33 changes to nonzero values. Its 1.0.0 contents predate the final binary32 HUD table described in the [HUD layout comparison](original-modern-hud-layout.md). Both entire pages match between 1.0.0 and 1.1.0.
All 33 unequal nonzero bytes on `0053f000` belong to two strings: 11 in the extended window-title text at `0053fe08` and 22 in `SetProcessAffinityMask` at `0053fe28`. The 1.0.0 code references those addresses at `004b603b` and `004a6e78`, respectively. The original bytes in the same area include the shorter title, an allocation diagnostic and `install.win`. This accounts for the page’s nonzero changes. The zeroed bytes still include several original data objects.
Of the 3,407 bytes that become zero on this page, 3,290 lie in the contiguous cleared span `0053f000..0053fd34`. It includes original localized desktop-depth, damaged-file, low-memory, disk-space, installation and CD-ROM messages. The remaining 117 zeroed bytes lie in the page tail, which also retains some original strings. The [startup requirements comparison](original-modern-startup-requirements.md) traces the replacement fixed-English warnings and the checks that still run.
The remaining 117 clears partition by original string: 15 at `0053fde0` (diagnostic format), one at `0053fe1c` (within the overwritten out-of-memory text), 14 at `0053fe3c` (old title), 43 at `0053fe50` (Electronic Arts registry path), and 44 across the three renderer-related registry names at `0053fe7c`, `0053fe8c` and `0053fe98`. Counts cover only original nonzero bytes that become zero. The two newer strings account for the other changed values on the page. See the [registry comparison](original-modern-registry.md) for the corresponding code paths and remaining registry uses.
All 938 changed bytes on page `0053e000` fall after `0053ec2c`. The preceding renderer names and DLL strings at `0053eb20..0053ec2c` match. The 24-entry [startup path table](original-modern-startup-paths.md) replaces 487 bytes in `0053ec2c..0053ee28`, formerly part of the localized DirectX and missing-DLL message bank. The remaining 451 differences occupy `0053ee28..0053f000`, where 1.0.0 stores the INI section and key strings, including `Language`, `VideoDriver` and `RemoteOnly`. This locates early data reuse independently from the final HUD table at the same addresses.
Page `0053d000` changes at 1,559 positions. Of those, 1,546 are in `0053d000..0053d800`, where 1.0.0 rewrites command-line switch and help text, updates the build banner, and relocates the invalid-argument message from `0053d70c` to `0053d71e`. The other 13 changes are in `0053dc3c..0053dc4b`, where the standalone `install.win` string and two preceding bytes become zero. The [command-line comparison](original-modern-command-line.md) follows switch and help entries by identity, and the [startup requirements comparison](original-modern-startup-requirements.md) traces the old installer-file reference.
Several small pages have isolated changes. Page `00537000` changes seven bytes, all in the binary64 constant at `00537340` (15.0 → 3.7). Page `0054a000` changes 40 bytes, all in the cleared GetVolumeInformation failure text beginning at `0054a268`. Page `00555000` changes eight bytes in the [About page records](original-modern-frontend-page.md), including the type-5 record’s resource ID 200 and inline `cred` tag. Page `00561000` has one changed byte, `0056128e`, which adds `0x00080000` to the base style DWORD at `0056128c` in every retained Modern executable. The [window geometry comparison](original-modern-window-geometry.md) traces that bit to the window creation call and shows which branches already supplied it.
The three differences on page `00556000` all belong to the `winsize` descriptor’s label-bank pointer at `005566bc`. It moves from `005591ec` in the original to `00a18398` in 1.0.0, alongside the increase from 20 to 51 admitted mode records. The collector writes label IDs to the same bank at `004482ab`. The descriptor and collector then stay byte-identical in 1.1.0. The [display-mode comparison](original-modern-display-modes.md) traces later bank moves and the consumer’s ID bounds.
All five unequal bytes on page `00536000` are in three floating-point fields. The original music-copy progress operands at `005368b4` and `005368bc` change from binary64 25.0 and 10.0 to 10.0 and zero. Their original direct FMUL/FADD references at `004102c8` and `004102d9` are absent from the 1.0.0 disassembly. Separately, the indexed-texture progress budget at `00536d1c` changes from binary32 15.0 to 81.0, and the FDIVR at `0041db3b` still reads it in 1.0.0. See the [texture progress comparison](original-modern-texture-progress.md) for the consumer’s arithmetic. Computed references to the music constants remain outside this check.
The six changes on page `00538000` affect two display-mode label strings. At `00538d48`, the format gains two trailing spaces in 1.0.0. At `00538d58`, the four bytes of ` (z)` become zero. The 1.0.0 collector still passes the format at `0044824c` and still conditionally copies from the now-empty suffix at `0044826a`. The [display-mode comparison](original-modern-display-modes.md) dates the separate removal of that conditional copy to 1.3.1.
Page `0055f000` has 22 unequal bytes in three groups. Six at `0055fdc0..0055fdc8` replace the [original encoded remote prefix](original-modern-startup-requirements.md) with the NUL-terminated `RAM` pool label. The immediate at `004f9289` points to that slot in 1.0.0–1.5.3 and to `00540468` in 1.6.0–1.6.1, where the final EXE stores the same label. The original also names this pool `RAM`, using `0054d92c`. In the original, 1.0.0 and 1.6.1 the call at `004f9290` still passes the label in EDX to the [pool constructor](original-modern-heap-initialization.md). The checked change is a relocation of the label and reuse of the former prefix storage. Thirteen are in the binary32 table window `0055fdf4..0055fe20`, whose base is read by rendering instructions at `004b9fd7` and `004bb66b` in 1.0.0. Three at `0055fecc` change the initial DWORD from `0x00000280` to `0x0004b010`. The [projection comparison](original-modern-projection.md) documents a later use of that address with a different initial representation.
The startup caller at `004b6102` passes the DWORD at `0055fecc` to the mode selector at `004bee80` in both builds. The 1.0.0 selector scores eligible modes as low-32-bit `width * height + depth` and minimizes distance from that input. The new file-backed value `0x0004b010` is exactly the score of 640×480 at 16 bpp. This identifies the stored request, while actual selection depends on the driver’s available records and eligibility checks.

#### Playback geometry detail thresholds

The three rendering rows at `0055fdf4` each contain four binary32 thresholds. Both inspected 1.0.0 readers select a row with `16 * [006fbc1c]`. The original rows are `(30,60,120,300)`, `(0,45,90,300)` and `(0,20,60,300)`. In 1.0.0, the first row becomes `(100,175,250,300)` and the next two take the original first and second rows. In the path at `004b9fb9`, a value strictly above the fourth threshold branches to `004ba306`. Otherwise the first three thresholds are tested in order, and each strict exceedance writes selector 1, 2 or 3 respectively. Equality does not trigger a write. The path at `004bb663` loads all four thresholds into locals. Both reader windows match byte for byte in the supplied original and all twelve retained Modern executables. Compare end-exclusive PE VA ranges `004b9fb9..004ba023` (SHA-256 `c7eacace468a4659f34854b1f85ee0bc9315a01bc96b304ed3d0f100b8b9c9c9`) and `004bb663..004bb695` (SHA-256 `605a2190e011173a27b70922c5984a8a1d4e198e63fdea1f03ae3f6979e48bca`). These are verified inputs to render selection. The visible transition distances remain untested. Across all twelve retained Modern releases from 1.0.0 through 1.6.1, the 48 file-backed bytes at PE RVA `0x15fdf4` match (SHA-256 `21222082e4b7ab65e99e1cae5530f803f3dde90e35533e2679ec7e19cc158430`). The later [Car Detail changes](original-modern-vehicle-dispatch.md#car-detail-binding-and-historical-high-budget-bypass) alter admission to the vehicle budget helper while retaining these table values.

For the playback-pose reader, the compared value comes from the call at `004b9f9d` to `004965b0`, with XYZ triples at `[ebp+0x5a]` and `[edi+0x8]`. The caller stores the x87 result as binary32 at `[ebp+0x76]` before applying a separate lower-bound test and then the detail thresholds. The supplied original and all twelve retained Modern builds match byte for byte over the producer window `004b9f97..004b9fb9` (SHA-256 `90be0a50ab91d5af5a7b13b569c6afe0522a85957e8f473b810aef527cc584cb`) and the complete helper `004965b0..0049668c` (SHA-256 `c7a1c68714fad2dae3de3d3388af9e09f04ed2fd464f95500e16dd4bb4f18325`). Its file-backed binary32 weight at `0053bedc` is 0.25 in every build (bytes `00 00 80 3e`). This comparison establishes the retained implementation and initial weight. It leaves the incoming x87 environment and coordinate provenance outside its scope. The [distance helper analysis](spike-strip-runtime.md) describes the finite-input metric: combine absolute X and Y differences as the larger plus one quarter of the smaller, store as binary32, then combine with the absolute Z difference the same way. The thresholds in this path therefore apply to that approximation. Physical units and visible transitions remain unresolved.

The playback-pose path initializes the selector to zero at `004b9e2d`. With the other admission checks satisfied, the row-0 intervals below follow from the decoded comparisons for finite inputs. Each right endpoint is inclusive. For example, a metric of 80 selects band 2 in the original and band 0 in Modern.

| Row 0 | Band 0 | Band 1 | Band 2 | Band 3 | Early return |
|---|---|---|---|---|---|
| Original | ≤30 | (30, 60] | (60, 120] | (120, 300] | >300 |
| Modern | ≤100 | (100, 175] | (175, 250] | (250, 300] | >300 |

The selected band indexes the four DWORD targets at `004b9ddc`: `004ba0ba`, `004ba18c`, `004ba25e` and `004ba27e`. The corresponding cases pass geometry selectors 0–4, 5–9, 10 and 11 respectively to `0049de20`. Thus the row-0 example at 80 changes the requested geometry from selector 10 to the band that uses selectors 0–4. The table and dispatch window `004ba0a5..004ba2a6` match byte for byte across the original and all twelve retained Modern builds (SHA-256 `1b61c2d57c7bc111f584bbfe62a7c7a533dc224320a842dabc2709c78fc51571` and `a160141834e31d41f36a38737954633218c7234f6ed342e1a4c74a3cb51a49ba`, respectively). The model assets and actual draw results were outside this check.

The receiver `0049de20` uses the selector as an FCE part index. It checks the index against the model part count at `model+0xf8`, then reads the selected part’s entries at `model+0x3fc+4*index` and `model+0x4fc+4*index` before projecting and queuing geometry. The complete receiver `0049de20..0049e058` disassembles identically in the supplied original, 1.0.0 and 1.6.1. This ties the changed thresholds to part selection for the same model input. It leaves the contents of each model’s parts and downstream renderer behavior outside the comparison. See [FCE part projection and queue orchestration](detailed-analysis-notes.md#fce-part-projection-and-queue-orchestration).

The locally installed Lamborghini Diablo archive (`GAMEDATA/CARMODEL/DIAB/CAR.VIV`) provides a concrete example. Its BIGF directory locates `car.fce` at file offset `0x14d0`, length `0x25574` (member SHA-256 `e8eadb61e842e4f83df0523e96e80865585c18775c0ddf103aa62026f44f304b`). Read the part count at member offset `0xf8` (13), the NUL-terminated name within each 64-byte record at `0xe04+64*index`, and the triangle count at `0x4fc+4*index`. Part 0 is “high body” (344 triangles), parts 1–4 are its four wheels, part 5 is “medium body” (187), parts 6–9 are medium wheels, part 10 is “small body” (182), and part 11 is “tiny body” (18). For that model input, the row-0 example at 80 changes from the small body request to the high body and wheel path. These are asset counts and static requests. Actual submission, culling and the installed asset’s retail provenance remain unverified.

### The largest 1.4.0 code changes

The 1.3.1 → 1.4.0 code diff contains 16,672 unequal bytes in 724 runs across 74 aligned 4 KiB pages. The eight densest pages are below. Windows are end exclusive and include any unchanged bytes between the first and last differences.

| Window | Unequal bytes |
|---|---:|
| `004b5580..004b5ff0` | 2,145 |
| `004900b0..00490430` | 890 |
| `004cd475..004cdcd0` | 837 |
| `004be5e0..004bea2c` | 708 |
| `004e3000..004e342f` | 637 |
| `004856ab..00485a14` | 625 |
| `004a3477..004a3ac1` | 589 |
| `004374d0..00437e5f` | 551 |

The `00490000` page illustrates two changes in one address range. Of its 890 differences, 271 fall in `004900b0..004901c3`, where overlay rendering and loading-progress code reuse former browser code addresses. The other 619 fall in the retired DDE tail at `004901c3..00490430`. The remaining two bytes in that tail are already NOPs in 1.3.1. [Browser code comparison](original-modern-removed-dde.md) · [Overlay comparison](original-modern-view-overlay.md)

The `004e3000` page's 637 differences split at `004e3250` and `004e3410`. The first 591 replace padding with the [image-save wrapper and asynchronous screenshot worker](original-modern-screenshots.md). The worker ends with `RET 4` at `004e324d`. The intervening file-helper instructions at `004e3250..004e3401` match, and 15 alignment bytes at `004e3401..004e3410` become NOPs. The last 31 differences pad the old file-record table query and its alignment at `004e3410..004e3430`. This page combines new capture code with nearby runtime-file cleanup. [Outside-function index](original-modern-outside-function-index.md)

The window-management page `004cd000..004ce000` accounts for 837 differences. The first 141 lie before `004cd6c0` in the message-loop region, where 1.4.0 changes the continuation after the retained deferred-destruction block. The next 575 fall in `004cd6c0..004cd939`, the window initializer. Its class-registration failure still has a diagnostic, but no longer includes the GetLastError result. The final 121 are in `004cdc50..004cdcd0`, where the new timing code starts with a clock read at `004cdc55`. These ranges cover every unequal byte on the page. Actual window creation and message handling remain untested. [Window handling](original-modern-window-handling.md) · [Loading timing](original-modern-loading-timing.md)

All 625 differences on the `00485000` page fall in two HUD initialization windows. The preset initializer region `00485680..00485880` accounts for 320. The default-header initializer region `00485880..00485a14` accounts for 305. Each build's default-header initializer calls the preset initializer at the same entry, `00485680`. This code count is separate from the data comparison, which finds 14 changed rectangles across the six HUD profiles in this release pair. See the [HUD layout report](original-modern-hud-layout.md) for the table and coordinate conversions.

The 708 unequal bytes on page `004be000` concern viewport geometry. There are 615 differences in `004be5e0..004be872`, covering the initializer and its shortened return, and 92 in `004be872..004be8e0`, covering the moved helper region. The final byte at `004bea2b` changes the call at `004bea2a` from `004be874` to `004be868`, following the helper that copies `007cdb88` to `007a2750`. The [viewport comparison](original-modern-viewport-geometry.md) verifies that 1.4.0 preserves the initializer's incoming EAX on ordinary return, while 1.3.1 leaves the value read by that helper in EAX. This change to the register contract is distinct from the many bytes moved by the shorter prologue.

The application page `004a3000..004a4000` contains 589 differences. The [loading-progress comparison](original-modern-loading-timing.md) accounts for the mechanisms in the first two windows: 243 differences in `004a3477..004a3578` cover the revised submission sequence, and 86 in `004a3578..004a35d0` cover the timing and progress helper region. The main race-session body at `004a3690..004a38bc` matches byte for byte. The startup side accounts for 115 changes in `004a38f0..004a397e` around the path checks and 145 in `004a3a26..004a3ac1` around application initialization. In the latter window, 1.4.0 calls the INI filename selector, language reader, path initializer and main settings loader consecutively at `004a3a60`, `004a3a65`, `004a3a6a` and `004a3a6f`. [Startup path comparison](original-modern-startup-paths.md)

The `00437000` frontend page has 551 differences. Calls to the new [Race Now and background policy](original-modern-race-now.md) appear at `004374d7`, `00437611` and `00437e3b`. Their surrounding callback windows account for 33, 26 and 37 changes respectively. The other 455 are in `004377c0..00437990`, including the policy's 231-byte body and the old instructions replaced with padding. The policy looks up both `2btt` and `3btt`. The 1.4.0 package adds the latter token to eleven menu image sections, so the change spans the executable and menu assets. Actual visibility still depends on menu state. [Menu asset evidence](original-modern-options-postgame.md#where-the-140-package-drops-main-only-restrictions)

The largest 1.4.0 page, `004b5000..004b6000`, contains 2,145 unequal bytes. Using the 1.4.0 fatal diagnostic entry and the two releases' renderer load sites as landmarks gives 283 changes in `004b5580..004b5720`, 379 in `004b5720..004b58aa`, 686 in `004b58aa..004b5c18`, and 797 in `004b5c18..004b5ff0`. These are fixed-address windows across startup settings, diagnostics and renderer setup. In particular, the load call moves from `004b58af` in 1.3.1 to `004b5c18` in 1.4.0 and still reaches `004f8390`. The subsequent about-slot check remains, but its error path uses a fixed message and the new one-argument diagnostic interface. See the [renderer startup comparison](original-modern-renderer-loading.md) for that control flow. Full attribution within these large windows remains open.

The 1.3.1 → 1.4.0 initialized-data diff contains 2,862 unequal bytes across 52 aligned 256-byte windows. Four disjoint regions account for 1,871 of them:

| Window (end exclusive) | Unequal bytes | Examples from the paired data |
|---|---:|---|
| `0053c900..0053cb00` | 488 | Revised required-files and invalid-driver diagnostics. |
| `0053eb00..0053ef00` | 868 | Language and startup path storage, including the change from `GameData/Tracks` to lowercase `gamedata/tracks` in the stored Windows path. |
| `0053fd00..0053ff00` | 232 | Earlier Glide environment strings give way to screenshot-related desktop-folder strings in part of the window. |
| `0054d700..0054d900` | 283 | Renderer and screenshot data, including the former `THRASH_DRIVERNAME` string location. |

Separately, the 1,152-byte [HUD preset table](original-modern-hud-layout.md#complete131-to140-preset-table-difference-inventory) accounts for 32 unequal bytes across 26 changed WORD values. These are fixed-address counts and examples of their contents. Further field-level attribution remains open.

Two further clusters account for 277 unequal bytes. At `0055eb34..0055ec3c`, all 66 DWORD pointers move, contributing 198 unequal bytes. Resolving each pointer in its own executable yields the same string in the same slot, so this window adds no new string values to the [command-line tables](original-modern-command-line.md). At `0055e35c..0055e3cf`, 79 bytes differ across five old `WWW_*` strings associated with the retired [browser integration](original-modern-removed-dde.md). These two spans distinguish moved text references from removal of text at its old addresses.

### The largest 1.5.0 code changes

The 1.4.0 → 1.5.0 code diff contains 14,890 unequal bytes in 707 runs across 71 aligned 4 KiB pages. The eight densest pages contain 8,491 of those bytes. The windows give the first and last changed positions on each page, with exclusive ends.

| Window | Unequal bytes | Mechanisms in or near the window |
|---|---:|---|
| `004b5582..004b6000` | 1,937 | [Startup and renderer configuration](original-modern-renderer-loading.md) |
| `00472155..00473000` | 1,214 | [Configuration defaults](original-modern-config-loading.md) and frontend initialization |
| `004b6000..004b67b0` | 1,135 | Startup and configuration helper region |
| `004be5e6..004bef50` | 1,130 | [Viewport geometry](original-modern-viewport-geometry.md) and [mode selection](original-modern-mode-selection.md) |
| `004ccaa0..004cce80` | 928 | [Key translation](original-modern-window-key.md) and [window callbacks](original-modern-window-handling.md) |
| `00448000..004487ac` | 911 | [Sorted display modes](original-modern-display-modes.md) and [graphics menu transitions](original-modern-graphics-menu-transition.md) |
| `004374d8..00437e5c` | 695 | [Race Now policy relocation](original-modern-race-now.md) and [frontend audio](original-modern-frontend-sound.md) |
| `004bbba0..004bbddf` | 541 | Vehicle rendering and [render arena allocation](original-modern-heap-initialization.md#race-lifecycle-callers-change-in-two-steps) |

The page totals include relocated instructions. Near the end of the last window, the render arena changes from a game-pool allocation to an 8 MiB process-heap request, and the free path switches to the corresponding heap adapter. Those are separately traced behavior changes. The whole-page count does not assign every changed byte to the arena rewrite.

The 541 differences on the `004bb000` page split into 291 within `004bbba0..004bbcd5`, 155 within `004bbcd5..004bbd70`, and 95 within `004bbd80..004bbde0`. The first window contains the 1.5.0 vehicle-render dispatch body. Its six direct calls keep the same targets as in 1.4.0, at shifted call sites. The second is entirely NOPs in 1.5.0, padding the remainder of the old [registry wrapper group](original-modern-registry.md). The 16-byte arena reset between the second and third windows matches. The third contains the rewritten arena allocator and free entries. This separates three mechanisms within the same page.

### Final release file layout

Modern Patch 1.6.0 → 1.6.1 changes 11 bytes in the first `0x400` file bytes. Four belong to the COFF timestamp, three to the PE checksum, one each to the resource directory and section sizes, and two to the relocation directory size. Both stored checksums match recalculation (`0x1ac6f2` and `0x19eb24`). The resource section accounts for all 512 bytes of file growth. Both builds have contiguous file-backed sections and no overlay.

| File region | Unequal paired bytes | Bytes present only in 1.6.1 |
|---|---:|---:|
| Headers | 11 | 0 |
| Code | 7,460 | 0 |
| Imports | 0 | 0 |
| Initialized data | 1,774 | 0 |
| Relocations | 66,823 | 0 |
| Resources | 49,172 | 512 |
| **Total** | **125,240** | **512** |

The table pairs bytes by offset within each region. Changes that shift later records count as unequal positions. The following inventories compare their contents by address or record identity where applicable.

### Final release code changes relative to 1.6.0

The archived 1.6.0 and official 1.6.1 code sections differ at **7,460 byte positions** in 256 contiguous runs across 31 aligned 4 KiB pages. The nine densest pages contain 6,980 of those positions. Extract the root executables, pair the code section bytes by VA and group unequal positions by `VA & ~0xfff` to reproduce.

| Page start | Unequal bytes | Evidence in or near the page |
|---|---:|---|
| `004b5000` | 1,999 | [Renderer startup checks](original-modern-renderer-loading.md) |
| `00517000` | 1,170 | [Retired renderer snapshots](original-modern-renderer-loading.md) and [video initialization](original-modern-renderer-lifecycle.md) |
| `004f8000` | 1,164 | [Renderer load and cleanup](original-modern-renderer-loading.md) |
| `004a3000` | 1,043 | Application startup and dispatch |
| `004be000` | 430 | [Display-mode setup and refresh](original-modern-mode-selection.md) |
| `00448000` | 416 | [Collector and accessors](original-modern-display-modes.md) and [graphics-menu callers](original-modern-graphics-menu-transition.md) |
| `004a6000` | 340 | [Startup paths](original-modern-startup-paths.md) and [language configuration](original-modern-language-table.md) |
| `00524000` | 231 | [Application entry redirect and retired raster lifecycle code](original-modern-raster-session.md) |
| `004f9000` | 187 | Reorganized [string and conversion helpers](original-modern-small-conversion-helpers.md) |

The 1,999 unequal bytes on the renderer startup page split at the following 1.6.1 landmarks. These are fixed-VA windows. The 1.6.0 function boundaries can differ.

| Window (end exclusive) | Unequal bytes | 1.6.1 code in the window |
|---|---:|---|
| `004b5000..004b570c` | 362 | Startup settings and supporting helpers before the fatal diagnostic entry |
| `004b570c..004b5844` | 304 | Fatal diagnostic and renderer compatibility helpers before the configuration constructor |
| `004b5844..004b5a58` | 510 | Renderer configuration constructor and surrounding startup code |
| `004b5a58..004b6000` | 823 | Renderer configuration/load/init result handling and subsequent setup and cleanup |

The [renderer loading comparison](original-modern-renderer-loading.md) traces the three separate final error paths for configuration, DLL validation and video initialization. The counts locate the changes and include moved instructions. They do not measure the number of behavior changes.

The `00517000` page splits into two groups. Of its 1,170 unequal bytes, 1,038 fall in the former [renderer snapshot bank](original-modern-renderer-loading.md) at `00517170..00517580`. The entire 1,040-byte final bank is NOP padding. The other 132 differences fall in `00517620..005176a9`, at the start of the [video initialization routine](original-modern-renderer-lifecycle.md). The page has no differences in the later mode and RNG helper regions at this release boundary. Those regions still differ when comparing the supplied original with final Modern.

The `004f8000` page contains 1,164 unequal bytes. Of these, 396 fall within `004f8390..004f853c`, where 1.6.1 places its export name/slot table, loader and cleanup. Another 120 fall in `004f853c..004f85c0`, starting at the descriptor refresh entry. The remaining 648 are replaced with NOPs in `004f85c0..004f9000`. The [loader analysis](original-modern-renderer-loading.md) maps the removed bodies and verifies the new export and descriptor checks. The page totals include pointer data embedded in the code section.

The `004a3000` application page contains 1,043 unequal bytes. One at `004a3409` follows the selected-mode accessor from `00448378` to `00448374`. The entire race-session body `004a3690..004a38bc` matches. The other differences split into 236 in `004a38f0..004a39f0` (including the new [executable-directory helper](original-modern-startup-paths.md)), 463 in `004a39f0..004a3db0` (the former application entry region), and 343 in `004a3db0..004a3f4b` (the final application's startup and dispatch block). These fixed-address counts include former pointer data, padding and relocated code. The [startup policy report](original-modern-startup-policy.md) distinguishes the final dispatch table from the adjacent padding.

The display-mode and graphics-menu page `00448000` has 416 unequal bytes. There are 126 before `00448320` in the sorted collector and 284 in `00448320..00448440` where the following routines move four bytes earlier. Five bytes in the [graphics-menu block](original-modern-graphics-menu-transition.md#the-161-mode-helper-relocation-leaves-menu-entries-in-place) follow those entries. The final byte at `00448632` retargets the call at `00448631` from `0044836c` to `00448368`, the relocated accessor that reads field +`0x10` of the selected row.

The mode-application page `004be000` has 430 unequal bytes. Five fall in `004be581..004be586`, where 1.6.1 reads the cached descriptor instead of calling the about export. Another 173 fall in `004bed90..004beeb0`, covering the enumerator and lookup changes, and 252 in `004beeb0..004bf000`, covering application of the requested mode and surrounding helper code. The [mode-selection comparison](original-modern-mode-selection.md) traces the descriptor source, refresh order and window requests. These counts cover both pages at fixed addresses.

The `004a6000` page has 340 unequal bytes. The final filename selector window `004a6e10..004a6e68` accounts for 85, the language reader window `004a6e68..004a6ec4` for 91, and the path initializer window `004a6ec4..004a6f2e` for 106. The last 58 are in `004a6f2e..004a6f68`, where the shortened block leaves padding. These fixed-address counts include relocated code. Comparing the filename selector at aligned entries shows only two call-displacement changes. The [language reader](original-modern-language-table.md) changes how it copies the English fallback and passes the buffer to the lowercase helper. The [startup path trace](original-modern-startup-paths.md) records the retained call order from filename selection through the main settings load.

On page `00524000`, two bytes redirect the application call at `005242de` from `004a39f0` to `004a3db0`. The other 229 differences fall in three raster lifecycle ranges: 54 within `00524620..00524661` (retired shutdown callbacks and a shortened early exit), 58 within `0052474d..00524787` (removed callback registration and changed session publication), and 117 within `005247ab..00524820` (retired remote shutdown tail and dimension publisher). The [raster analysis](original-modern-raster-session.md) records the retained active shutdown path. This page inventory concerns the executable's local instructions. Backend session behavior remains untested.

On page `004f9000`, one byte at `004f9194` follows the relocated NUL-copy routine, whose 13-byte body moves unchanged from `004f939c` to `004f93b8`. The other 186 differences lie in `004f9390..004f9451`. Two examples show why these addresses need version-specific labels. The binary32-to-integer conversion at `004f9408` in 1.6.0 becomes a nine-byte PUSH/FLD/FISTP/POP/RET helper at `004f939c` in 1.6.1. Both conversions use the active x87 rounding mode. The terminator scan at `004f9390` in 1.6.0 has a matching nine-byte body at `004f9448` in 1.6.1. The range counts cover the whole page. The [helper comparison](original-modern-small-conversion-helpers.md#helper-correspondence-from-160-to-161) records the remaining bounded copy, case conversion and resource routines.

On page `004e2000`, all 17 unequal bytes occur in address operands. Resolving them in each executable yields the same `GDIPLUS.DLL` name, the same ordered seven export names from `GdiplusStartup` through `GdiplusShutdown`, and the same PNG/JPEG MIME strings. The export table and slots, startup structure and two 16-byte encoder ID destinations move back by `0x80`. The DLL name and MIME strings move back by `0x84`. The startup structure and initial encoder IDs match byte for byte. This accounts for the page’s changes as data relocation. Screenshot behavior still depends on the surrounding code and the loaded GDI+ implementation.

The adjacent screenshot page `004e3000` has 13 unequal bytes across nine operands. The three indirect calls still resolve to the slots for `GdipCreateBitmapFromGdiDib`, `GdipSaveImageToFile` and `GdipDisposeImage`. The screenshot directory prefix and `nfs3_%04d.%s` format match at their new addresses. The copy call follows the byte-identical 13-byte helper from `004f939c` to `004f93b8`. The last three operands follow the relocated PNG/JPEG encoder IDs and JPEG parameter record, whose initial bytes match. The page-level comparison establishes relocation of these references. Actual screenshot output remains untested.

Across pages `00489000`, `00441000` and `00490000`, all 20 unequal bytes are in 13 direct call operands. The six calls on `00489000` follow three reorganized helpers, including the binary32-to-integer call at `00489b39`. Three calls on `00441000` follow bounded byte copy from `004f93ac` to `004f93ec`. Four on `00490000` follow signed integer-to-binary32 conversion from `004f93f4` to `004f9390`. The [helper comparison](original-modern-small-conversion-helpers.md#helper-correspondence-from-160-to-161) explains the callee changes, including the retained x87 rounding dependence.

All five unequal bytes on page `004f1000` are in four operands. At `004f1e04`, the CPU warning points to identical text at its new address. The call at `004f1e09` follows the dialog helper from `004b5714` to `004b5728`. Its 30-byte body changes only the displacement of the call that still targets `004f2a7d` when the dialog returns 2. At `004f1ed9` and `004f1ede`, the pointers still identify `KERNEL32.DLL` and `SetDllDirectoryA`. This accounts for the page as relocation of code and text references.

All six unequal bytes on page `004d1000` are in five address operands. Two calls follow the unchanged NUL-copy helper. The call at `004d17c2` follows the 17-byte mode-label accessor from `0044842c` to `00448428`, with identical instructions. The two data pointers follow the version label and fallback language table, both shifted by `0x7c`. The complete 461-byte table matches, including its 27 offsets and the embedded `v1.6.0` string. That string describes this lookup path only.

The four unequal bytes across pages `00473000`, `004cd000` and `00533000` follow moved code or text. The call at `00473279` follows the saved-mode selector from `00448398` to `00448394`. Both calls at `004cd750` and `00533e8b` follow the fatal dialog helper from `004b56f8` to `004b570c`. Its body retains the dialog arguments, import slot and termination call target. The pointer at `00533e86` still resolves to `DDRAW.DLL is not imported.` at its new address.

The four differences on page `004c4000` are the low bytes of four address operands. At `004c44a2`, the screenshot handler still passes `SNAP.WAV` to `004f1fb0`. At `004c44f1`, `004c44ff` and `004c450d`, all three instructions still pass the same relative screenshot directory string to their original targets. Both strings move forward by `0x24` and their bytes match.

The five unequal bytes across pages `004a4000` and `004a2000` belong to four calls at `004a4395`, `004a439f`, `004a2fc4` and `004a2fd0`. All four follow the byte-identical NUL-copy helper from `004f939c` to `004f93b8`. The subsequent calls to `004f91ec` retain their target.

The changes on pages `00488000` and `0049c000` are different in kind. Each replaces the six-byte indirect call through `009ef980` with one NOP and a five-byte load from cached descriptor cell `007a3a5c`. The first path retains that pointer in ESI. The second immediately follows descriptor offset `+0x30` and tests the low bit at offsets `+0x0c` and `+0x1c` of the resulting structure. See the [loader trace](original-modern-renderer-loading.md) for descriptor initialization and refresh. Runtime equivalence depends on what the old export would have returned at each call.

The other 480 unequal bytes fall across the 22 pages below. Each window runs from the first difference through one byte past the last and may contain matching bytes. For example, `00470000` contains the [state 14 rewrite](original-modern-state14.md), while `004fb000` contains the [INI environment key rewrite](ini-environment-contract.md#environment-key-construction-by-release).

| Page start | Unequal bytes | Window (end exclusive) | Mechanism |
|---|---:|---|---|
| `00470000` | 80 | `00470ad0..00470b20` | [Renderer state 14 rewrite](original-modern-state14.md) |
| `004a5000` | 68 | `004a516d..004a5355` | [Command-line parsing](original-modern-command-line.md) |
| `004d3000` | 68 | `004d37be..004d3f6b` | [Shape conversion](original-modern-shape-conversion.md) and [texture loading](original-modern-texture-loading-followup.md) |
| `00418000` | 62 | `00418cc2..00418d00` | [ShellExecute wrapper rewrite](original-modern-shell-open.md) |
| `0041d000` | 55 | `0041db78..0041dbc0` | [Track texture setup](original-modern-texture-limits.md) loads the existing configured limit inline and drops a trampoline. |
| `004fb000` | 36 | `004fb747..004fb76e` | [INI environment key construction](ini-environment-contract.md#environment-key-construction-by-release) |
| `00472000` | 27 | `00472158..00472de5` | Replaces the 25-byte [state 14 input gate](original-modern-state14.md#the-intermediate-gate-in-150-through-160) with NOPs and updates two call operands for relocated mode helpers. |
| `004e2000` | 17 | `004e2ec3..004e2fdd` | Follows relocated GDI+ loader data and encoder storage. |
| `004e3000` | 13 | `004e3041..004e3215` | Follows relocated GDI+ slots, screenshot data and the unchanged NUL-copy helper. |
| `00489000` | 8 | `00489ade..00489bb2` | Six calls follow the NUL-copy (three), type-10 resource (two) and binary32-to-integer (one) helpers. |
| `00441000` | 6 | `00441baa..00441bc1` | Follows the relocated bounded byte copy at three call sites. |
| `00490000` | 6 | `004900d1..00490124` | Follows the relocated integer-to-binary32 conversion. |
| `004d1000` | 6 | `004d175e..004d187e` | Follows relocated NUL-copy and mode-label helpers, version label and fallback table. |
| `00488000` | 5 | `00488a8e..00488a93` | Reads the cached renderer descriptor in place of the about call. |
| `0049c000` | 5 | `0049c5c5..0049c5ca` | Reads the cached renderer descriptor in place of the about call. |
| `004f1000` | 5 | `004f1e05..004f1ee0` | Follows the moved CPU warning, dialog helper and optional SetDllDirectoryA lookup strings. |
| `004c4000` | 4 | `004c44a3..004c450f` | Follows relocated shutter-sound and screenshot directory strings. |
| `004a4000` | 3 | `004a4396..004a43a2` | Two logo loader calls follow the relocated copy helper. |
| `004a2000` | 2 | `004a2fc5..004a2fd2` | Follows the relocated NUL-copy helper at two call sites. |
| `00533000` | 2 | `00533e87..00533e8d` | Updates a diagnostic message pointer and its call target. |
| `00473000` | 1 | `0047327a..0047327b` | Follows the relocated saved-mode selector. |
| `004cd000` | 1 | `004cd751..004cd752` | Follows the relocated diagnostic helper. |

The links identify mechanisms within each page. Full attribution by instruction or data item remains pending for the final release pair.

### Final release initialized-data changes

The 1.6.0 → 1.6.1 executable comparison finds **1,774 unequal bytes** in the equal-sized initialized-data sections. The 5,632-byte import sections match byte for byte. The three largest data windows below contain 1,763 differences.

| Window (end exclusive) | Unequal bytes | Evidence in the window |
|---|---:|---|
| `0053d000..0053d700` | 1,131 | Startup diagnostics, [embedded language fallback](original-modern-language-table.md), and version text. The fallback moves from `0053d294` to `0053d310`, with all 27 decoded strings preserved. |
| `0053f600..0053f900` | 226 | [Startup paths](original-modern-startup-paths.md) and [screenshot strings](original-modern-screenshots.md). |
| `0054d300..0054d900` | 406 | Renderer and screenshot interface data, including names and slot tables. |
| Other initialized data | 11 | Five at `00564400..00564500`, two each on the `00555c00` and `0055e800` pages, and one each on the `00561200` and `00567d00` pages. These are 256-byte windows. |

The counts use equal virtual addresses. A relocated table contributes unequal bytes even when its decoded entries match. Field-level attribution remains open for parts of the three larger windows.

In `0053d000..0053d700`, the separate version banner at `0053d6de` changes from 1.6.0 (2016/09/22) to 1.6.1 (2016/10/28), while the embedded fallback still contains `v1.6.0`. The final build adds a game-root path-length diagnostic at `0053d049`, separates the missing, failed-to-load and failed-to-initialize driver messages at `0053d1a4`, `0053d1c4` and `0053d1e3`, and revises the low-memory warning at `0053d27a`. These are verified text changes. The [startup path](original-modern-startup-paths.md) and [renderer loader](original-modern-renderer-loading.md) comparisons establish the relevant caller conditions.

The 406 differences in `0054d300..0054d900` split into three at `0054d3a0..0054d3a3` (the bytes of `%sa` become zeros), 132 in `0054d67c..0054d700` (GDI+ data takes the place of old THRASH version diagnostics), and 271 in `0054d700..0054d870`. The 34 decorated THRASH export-name strings retain their bytes and addresses. The GDI+ names and MIME strings move back by `0x84`, while the seven-entry import resolver table moves back by `0x80` and its seven name pointers follow the strings. This comparison covers the initialized name bank and resolver table. See the [loader analysis](original-modern-renderer-loading.md) for the separate change to renderer export binding.

After aligning the GDI+ data tail by `0x80`, the 104-byte span starting at old `0054d808` differs only in two bytes of the JPEG parameter’s value pointer. The pointer moves from `0054d860` to `0054d7e0`, where the initial quality value remains 95. The format parser’s store at `004b56ba` in 1.6.0 moves to `004b56cd` in 1.6.1 and targets that same relocated cell. The final parser accepts a decimal suffix after `@` when its first character is a digit and the parsed unsigned value is at most 100. Runtime encoder output remains untested.

The 226 differences in `0053f600..0053f900` split into one default-driver byte (`6` → `7` at `0053f62e`), 20 bytes in the driver path fragments at `0053f6f4..0053f70c`, 60 in `0053f730..0053f770`, and 145 in the remaining tail. The separator moves from the start of the INI filename to the front of the driver directory fragment. The 36-byte block from `THRASH` through `FogSupport` matches at the same addresses. The old `DirectDrawLagFix` key gives way to the `DDRAW` section and two compatibility keys. Aligning the subsequent 164-byte block from `DDRAW.DLL` through the screenshot format at its new address (+`0x24`) yields an exact byte match. See the [renderer loader comparison](original-modern-renderer-loading.md) for how the settings are read.

The 11 differences outside the three large windows resolve to these fields:

| Field | Unequal bytes | 1.6.0 → 1.6.1 |
|---|---:|---|
| Projection defaults at `00564424`, `00564428`, `00564434`, `00564438`, `00564450` | 5 | Four nonzero extent and centre values and the final state value become zero. See the [projection comparison](original-modern-projection.md). |
| About page pointers at `00555c0c` and `00555c10` | 2 | Both move forward `0x24` and still resolve to `ABOUT.QFS` and `cred`. |
| Startup exception metadata at `0055e8cf` | 2 | First handler target moves from `004a3afd` to `004a3f7d`. The second target already points to `004a3f7d` in 1.6.0. See the [startup exception path](original-modern-startup-policy.md#removed-low-address-read-and-exception-filter-handler). |
| Icon name pointer at `005612a8` | 1 | `0053f7a4` → `0053f7c8`, still `MAIN.ICO`. |
| Mode callback pointer at `00567dc8` | 1 | `00517630` → `00517620`, following the [video initialization rewrite](original-modern-renderer-lifecycle.md). |

### Final release relocation changes

The 1.6.0 and 1.6.1 relocation directories cover the same 332 page RVAs in the same order. The declared directory falls from 94,160 to 93,708 bytes, while the raw section stays at 94,720 bytes. The 452-byte reduction consists of 223 fewer HIGHLOW records and three fewer ABSOLUTE padding records, each two bytes wide.

| HIGHLOW comparison by target RVA | Code | Initialized data | Total |
|---|---:|---:|---:|
| Present only in 1.6.0 | 562 | 8 | 570 |
| Present only in 1.6.1 | 339 | 8 | 347 |
| Present in both, with a changed stored DWORD | 65 | 5 | 70 |

The retired renderer snapshot bank at `00517170..00517580` loses 142 HIGHLOW sites and gains none. The rewritten loader and padding span `004f8390..004f9000` loses 139 sites and gains 68. Together these windows account for 213 of the net reduction of 223 HIGHLOW entries. The startup window `004a38f0..004a4000` loses 42 and gains 40, illustrating how a rewrite can move many rebasing sites while barely changing their total. Counts use the address of the rebased DWORD, with exclusive range ends.

Reproduce by parsing PE directory 5, then comparing type-3 sites and the DWORDs at those RVAs. Sites that move with an instruction or pointer appear in both exclusive sets at different addresses. The table measures rebasing records and stored operands. It does not measure the number of distinct behavior changes.

### Final release resource changes

The same 13 resource keys appear in 1.6.0 and 1.6.1. Match by type, name or ID, and language, then compare the bytes at each data entry's RVA. Ten payloads match, including `SNAP.WAV`, whose RVA moves from `0x6512b4` to `0x651400`. Three payloads differ:

| Resource | Size in 1.6.0 → 1.6.1 | Change |
|---|---:|---|
| `ABOUT.QFS` | 47,038 → 47,372 bytes | Changed artwork payload at the same RVA. See the [decoded comparison](original-modern-frontend-page.md#decoded-about-resource-across-retained-builds). |
| Version resource | 984 → 980 bytes | The product version advances to 1.6.1, the file version advances to `2016.10.28.0301`, and the product name drops parentheses around Modern Patch. |
| Application manifest | 603 → 603 bytes | One changed byte, updating the assembly identity from `1.6.0.0` to `1.6.1.0`. |

The resource section grows by 512 bytes. The end of the last payload advances by 328 bytes (RVA `006525af` to `006526f7`), and the zero-filled file padding after it grows from 81 to 265 bytes. `ABOUT.QFS` grows by 334 bytes, but its four-byte alignment padding falls from two bytes to zero, shifting `SNAP.WAV` and the version resource by 332 bytes. The version resource shrinks by four bytes, so the manifest shifts by 328. All 13 language IDs, code pages and reserved fields stay zero. The directory prefix changes in its timestamps and five data-entry fields (two sizes and three payload RVAs).

The raw section grows 512 bytes, from `0x1b600` to `0x1b800`, at the same file offset. Comparing equal positions across the common span gives 49,172 differences, including shifts after the About payload. The keyed comparison identifies the changed content independently of those shifts.

The [outside-function address map](original-modern-outside-function-index.md) now ranks all337 uncovered intervals containing changed bytes and retains their full changed-run/hash inventory. Its NOP/zero/other classes are byte observations, not semantic completion.

A direct recheck of the pinned executables reproduces every initialized-data run's original and Modern bytes, the full section hashes, and each run's HIGHLOW overlap annotations. The union of the 605 runs equals the 11,576 unequal positions in the raw section comparison, with no overlap between runs. Reproduce by reading each raw extent from the manifest, taking the set of byte offsets that differ, and comparing it with the union of the listed half-open VA ranges after subtracting their common section base. A relocation operand overlaps a run when its four-byte span intersects it, even when some bytes in the operand are unchanged.

The [initialized-data address index](original-modern-initialized-data-index.md) separately records all11,576 differing `DGROUP`/`.data` bytes in605 contiguous runs, with original/Modern bytes and relocation-operand annotations. It covers file-backed data only; types, object correspondence and initialization lifetimes still require explicit tracing.

The [bounded ASCII string index](original-modern-string-index.md) lists112 Modern-only and186 original-only initialized-data text values with addresses;4027 values are shared. It excludes short/non-ASCII/control-containing text and other sections. Text candidates do not independently prove a feature or loaded dependency.

The [PE relocation comparison](original-modern-relocation-index.md) records2205 removed,1178 added and44193 shared HIGHLOW sites, including325 shared sites with changed file operands. It explains the relocation directory/section size change separately from code/data semantics.

Original and official Modern share a 1,257,472-byte code span at VA `00401000`, raw offset `400`. Within that span **41,441 bytes differ**. Section renaming from `AUTO` to `.code`, and `DGROUP` to `.data`, is not itself an algorithm change.

| Original / Modern region | Unequal paired bytes | Original-only tail | Modern-only tail |
|---|---:|---:|---:|
| Headers | 54 | 0 | 0 |
| `AUTO` / `.code` | 41,441 | 0 | 0 |
| `.idata` | 3,517 | 0 | 0 |
| `DGROUP` / `.data` | 11,576 | 0 | 0 |
| `.reloc` | 88,393 | 1,536 | 0 |
| `.rsrc` | 1,564 | 0 | 110,592 |
| **Total** | **146,545** | **1,536** | **110,592** |

This compares the two endpoint executables at equal offsets **within each corresponding region**. The relocation and resource sections move to different file offsets or VAs, so pairing the entire file by offset would give a different count. The net growth is 109,056 bytes, matching the difference in file lengths. The uninitialized section grows by 27,648 bytes in its declaration and has no file payload to compare.

The saved Modern Ghidra inventory has **4,133 local entries**, including thunks:

- **3,772** have identical bytes at all corresponding original VAs in their current Modern body ranges.
- **361** have differing bytes at those same VAs.
- Every selected range could be read from file-backed sections in both binaries.

These are **same-address body comparisons**, not proved semantic function matches. Of the 361 differing entries, 202 also have an automatically identified original entry at the same address; 159 do not. Even the former need boundary/control-flow confirmation. The separate original autoanalysis identified 3,619 functions; that count difference is not proof that the patch added exactly 514 functions, because analysis coverage and manually recovered boundaries differ.

Of the 41,441 differing code bytes, 19,515 lie inside the saved Modern function ranges and 21,926 lie outside them. The [outside-body address index](original-modern-outside-function-index.md#research-index-coverage) now covers every changed byte across its 337 intervals. The 18,098 NOP bytes and 605 zeros are byte-pattern counts. Several rows identify an original instruction or a candidate linear decode without establishing reachability or behavior. The [changed-function index](original-modern-function-index.md) links all 361 changed saved entries to comparison chapters. Those links establish navigation coverage, while full explanations of the changes within each function and differences in data, imports, and resources require separate evidence.

A function with unchanged bytes can still change behavior because a caller changes the FPU control word, globals, imports or input domain. Conversely, a changed operand does not necessarily represent a new feature.

## 3. Confirmed numerical difference

The [precision chapter](og-modern-x87-precision.md) records six original FINIT/save/AND/FLDCW sequences selecting CW `007f` (24-bit significand), their removal, and Modern FINIT/extended boundaries. It also shows conditional extended precision around original race-frame rendering, so “only menus/HUD use extended precision” is too narrow.

The following representative Modern-named body ranges are byte-identical in the original and official Modern executable:

| Entry | Current analysis label | Bytes |
|---|---|---:|
| `00485c30` | Line-boundary candidate helper | 747 |
| `004a78d6` | Apply car tuning to physics parameters | 2,777 |
| `004aca4f` | Calculate wheel planar response record | 2,049 |
| `004ad7a3` | Integrate four-wheel responses | 3,358 |
| `004ae4c1` | Vehicle physics dispatch | 257 |
| `004bd000` | Record participant replay input tick | 135 |
| `004bd090` | Apply participant replay input tick | 335 |
| `004bcee0` | Decode replay four-channel input block | 285 |

This supports a specific mechanism: important unchanged physics/input-replay instructions can run under different surrounding precision settings. It is **not** proof that the full simulation is otherwise unchanged, that the replay format is wholly identical, or that cross-version multiplayer/replays do or do not desynchronize. Their dependencies, headers/timing and runtime behavior need separate comparison.

### Base relocation table changes

All non-padding relocation entries in the 13 retained EXEs are type 3 (HIGHLOW), which identifies a DWORD to adjust when the image is rebased. The supplied original has 46,398 sites and 1.6.1 has 45,371. There are 44,193 shared site RVAs, 2,205 original-only sites (2,165 code, 40 initialized data), and 1,178 final-only sites (1,161 code, 17 initialized data). A shared site can still hold a different operand.

The endpoint counts below use the hash-pinned supplied `nfs3_org.exe` and official 1.6.1. The hosted `history/nfs3_orig.7z` member has SHA-256 `8ace9af9d197a938f0ddd6b013f552104d23b34580b900a52f052ed800938fe2`. It yields the same relocation-site and stored-DWORD counts, though it is a distinct executable baseline.

Comparing the four file-backed bytes at each shared site finds **325 changed stored DWORDs**. All shared sites fall within corresponding code or initialized-data sections in both baselines.

| Section containing the relocation site | Equal DWORD | Changed DWORD |
|---|---:|---:|
| Original `AUTO` / Modern `.code` | 39,357 | 236 |
| Original `DGROUP` / Modern `.data` | 4,511 | 89 |
| Total | 43,868 | 325 |

To reproduce, intersect the type-3 site RVAs, confirm each four-byte range is within its section's raw extent in both images, then compare the DWORD at that RVA. These counts describe the stored operand at each site. A changed value may refer to a relocated object or to a different object, and an unchanged value may address data whose contents changed.

The five largest code-page clusters account for 1,279 of the 3,562 code-site changes. Page counts use the address of the relocated DWORD, and count a moved site once at each of its old and new addresses.

| Code page | Original only | Modern only | Shared, value changed | Related analysis |
|---|---:|---:|---:|---|
| `004b5000` | 216 | 145 | 15 | [Renderer configuration and startup](original-modern-renderer-lifecycle.md) |
| `004f8000` | 209 | 68 | 18 | [Renderer binding and cleanup](original-modern-renderer-loading.md) |
| `00472000` | 130 | 78 | 5 | [Configuration loading](original-modern-config-loading.md) |
| `004a3000` | 129 | 49 | 5 | [Application startup](original-modern-startup-policy.md) |
| `00517000` | 154 | 15 | 3 | [Renderer snapshot retirement and video initialization](original-modern-renderer-lifecycle.md) |

Reproduce by grouping the two exclusive site sets and changed shared sites by 4 KiB page RVA within the matched code section. The remaining 2,283 sites are spread across other pages. These links identify investigated code on each page. A site-by-site mapping to instructions and data still needs the corresponding function or range comparison.

On page `00517000`, the retired snapshot bank at `00517170..00517580` accounts for 142 of the 154 original-only sites. It has no new sites or changed shared operands, consistent with the final NOP fill. The other 30 site changes all fall in the video setup region starting at original entry `00517610`. The original-only site at `0051761a` precedes the final entry at `00517620`. The rest of the page outside those two regions has no relocation-site changes under this comparison. [Snapshot code and dispatch evidence](original-modern-renderer-loading.md#removed-original-renderer-snapshot-bank) · [Paired video startup paths](original-modern-renderer-lifecycle.md)

The loader page at `004f8000` accounts for 295 changed relocation sites. Partitioning by the final layout distinguishes pointers embedded in the code section from instruction operands.

| Site VA range (end exclusive) | Original only | Modern only | Shared, value changed | Final contents |
|---|---:|---:|---:|---|
| `004f8000..004f8390` | 0 | 0 | 0 | Preceding code |
| `004f8390..004f84a0` | 25 | 53 | 15 | 34 export-name/slot pairs |
| `004f84a0..004f853c` | 25 | 10 | 1 | Table terminator, loader and cleanup |
| `004f853c..004f85c0` | 20 | 5 | 2 | Descriptor refresh region |
| `004f85c0..004f9000` | 139 | 0 | 0 | Retired code replaced by padding |

The 68 final table fixups consist of 53 new sites and 15 reused addresses whose DWORDs changed. In the original those same addresses lie in loader code. This is a replacement of instructions with pointer data. Use the site RVA, not the DWORD's destination, to assign each row. [Renderer loader and export table](original-modern-renderer-loading.md)

The configuration page at `00472000` accounts for 213 relocation-site changes. The counts below partition the page at known routine entries. Range ends are exclusive, and the labels identify the starting routines rather than every instruction in each range.

| Site VA range | Original only | Modern only | Shared, value changed | Related code |
|---|---:|---:|---:|---|
| `00472000..004723f0` | 17 | 17 | 3 | Preceding helpers, including setting normalization |
| `004723f0..00472820` | 53 | 9 | 0 | Header and default initialization |
| `00472820..004728e0` | 1 | 0 | 0 | Configuration save entry and tail |
| `004728e0..00472980` | 4 | 6 | 1 | Original timestamp helpers and reused code |
| `00472980..00472d10` | 18 | 13 | 1 | Configuration load and post-load code |
| `00472d10..00473000` | 37 | 33 | 0 | Display defaults and following code |

The header/default initialization window has the largest net removal on this page (44 sites). The display-defaults window has 70 site changes but a net removal of only four. Compare type-3 RVAs and shared DWORD values as above, then group by these boundaries. This locates the changes. Individual operand and saved-setting semantics follow from the corresponding code paths. [Configuration load and save](original-modern-config-loading.md) · [Display defaults](original-modern-resolution-defaults.md)

The remaining two pages in the top-five ranking partition at the startup landmarks below. These are fixed-address windows in the original-to-final comparison, so the same window can contain different routines in the two EXEs.

| Site VA range (end exclusive) | Original only | Modern only | Shared, value changed | Related code |
|---|---:|---:|---:|---|
| `004b5000..004b570c` | 75 | 26 | 5 | Startup settings and helpers |
| `004b570c..004b5844` | 4 | 18 | 1 | Diagnostics and compatibility helpers |
| `004b5844..004b5a58` | 34 | 47 | 2 | Renderer configuration constructor |
| `004b5a58..004b6000` | 103 | 54 | 7 | Renderer startup and setup tail |
| `004a3000..004a3690` | 15 | 13 | 0 | Code preceding the race-session entry |
| `004a3690..004a38bc` | 3 | 0 | 0 | Race-session body |
| `004a38bc..004a3db0` | 86 | 26 | 2 | Earlier application entry and final startup helpers |
| `004a3db0..004a4000` | 25 | 10 | 3 | Final application entry, dispatch and following code |

The three race-session removals at `004a36c8`, `004a36d1` and `004a36dd` all held the DWORD `00552854` in the supplied original and are NOP-filled in final. All three sites belong to the [old race-music style toggle](original-modern-music-selection.md). The complete 27-byte window `004a36c6..004a36e1` and the three HIGHLOW site entries survive through 1.5.2. In 1.5.3 the block becomes a short jump over 25 NOPs and the relocation entries disappear. This dates the removal of the outer toggle without assigning the unrelated call-operand change in the same routine to that boundary. The separately documented byte match for the entire body is specifically 1.6.0→1.6.1. Together the fixed windows account for 376 renderer-page and 183 application-page site changes. [Renderer startup](original-modern-renderer-lifecycle.md) · [Application startup](original-modern-startup-policy.md)

The 89 initialized-data sites with changed DWORDs are confined to two pages. Page `0055e000` contains 66 consecutive changed pointer entries at `0055eb34..0055ec3c` in the [command-line table](original-modern-command-line.md#table-contents-change-while-layout-remains), plus the [startup exception handler pointer](original-modern-startup-policy.md) at `0055e8cf`. The table count covers that full pointer span, while the ordinary switch scan uses its first 33 entries. Page `00556000` contains the other 22 sites, including the [rear-camera descriptors](original-modern-viewport-pose.md), the [fog descriptor](original-modern-state14.md) and [list pointer changes](original-modern-startup-requirements.md). The [initialized-data byte index](original-modern-initialized-data-index.md) retains the changed offsets and values. Four of the 22 sites are callback pointers, verified against the [menu registration table](original-modern-menu-callback-table.md):

| Pointer site | Original → Modern target | Change |
|---|---|---|
| `00556078` | `004484e0` → `004484bc` | Graphics transition rewrites display-mode application. [Graphics transition](original-modern-graphics-menu-transition.md) |
| `0055611c` | `004377d0` → `00437600` | Hardkeys shares its initializer with Funkeys and goes through the shared Race Now policy. [Hardkeys setup](original-modern-race-now.md) |
| `00556194` | `00454ea0` → `00454dc8` | Credits initializer changes its navigation bindings. [Credits setup](original-modern-credits-panorama.md) |
| `00556198` | `00454e80` → `00454da8` | Credits transition moved. Its full original and Modern bodies are byte-identical. [Credits transition](original-modern-credits-panorama.md) |

The other 18 changed sites are fields in the following 20-byte frontend descriptors. Offsets are relative to the record start.

| Record | Original → Modern token | Changed relocated fields |
|---|---|---|
| `00556550` | `level` → `rearcamera` | Name (+0), list (+4), selector storage (+0x10). [Rear-camera binding](original-modern-viewport-pose.md) |
| `00556564` | `DownloadWebSite` → `mirrorlevel` | Name, list, selector storage. [Mirror-level binding](original-modern-night-lighting.md) |
| `005566b8` | `winsize` | List and selector storage. [Window and resolution defaults](original-modern-resolution-defaults.md) |
| `00556758`, `005567a8` | `viewangle`, `widescreen` | One list pointer per record. |
| `005567bc`, `00556938` | `buyERTS`, `buyERTS_at100` → `hudtypesingle`, `hudtypesplit` | Name only in each record. [HUD binding](original-modern-hud-settings-policy.md) |
| `00556924` | `buyERTS_at75` → `fog` | Name, list, selector storage. [Fog binding](original-modern-state14.md) |
| `00556bcc`, `00556be0`, `00556bf4` | `enginesound`, `tunenames`, `menutunes` | One list pointer per record. [Audio list comparison](original-modern-startup-requirements.md) |

Reproduce by reading five little-endian DWORDs at each record in both pinned EXEs, resolving field +0 as a string, and intersecting the changed DWORD addresses with the shared relocation sites. This census excludes fields that lost or gained a relocation, such as the original secondary list pointer at `00556558`. The view lists also have a verified release timeline. Read the pointers at `0055675c` and `005567ac`, then decode little-endian WORD label IDs through the first zero in each archived EXE.

| Release | `viewangle` IDs | `widescreen` IDs |
|---|---|---|
| Original and 1.0.0–1.3.1 | 274, 275 | 229, 228 |
| 1.4.0 | 175, 274, 275 | 229, 228 |
| 1.5.0 | 175, 274, 275 | 184, 1933 |
| 1.5.1–1.5.3 | 175, 274, 275 | 1932, 1933 |
| 1.6.0–1.6.1 | 1947–1950 | 1951–1954 |

The angle list moves when the third choice appears in 1.4.0, then adds Automatic in 1.6.0 at the same address. The frame list moves twice, in 1.5.0 and 1.6.0, with a label ID change at the same address in 1.5.1. The linked reports trace the [angle chooser](original-modern-projection.md) and [Frame Size consumers](original-modern-frame-setting.md). Visible menu behavior and migration of persisted ordinals remain unverified.

The number of relocation blocks rises from 331 to 332 in 1.4.0, with a new block for RVA page `0x14d000`. Its eight non-padding entries in 1.4.0 cover seven GDI+ resolver name pointers at `0054d880..0054d8b8` (stride 8) and the JPEG quality value pointer at `0054d90c`. Official 1.6.1 has the same roles on that page, with the pointer fields moved to `0054d750..0054d788` and `0054d7dc`, respectively. The relocation block follows the added screenshot data and survives later moves within the page.

Reproduce by parsing the archived EXEs with `pefile`, comparing `(entry.rva, entry.type)` across `DIRECTORY_ENTRY_BASERELOC`, and excluding type-0 padding. For the new block, read each relocated DWORD at its RVA and resolve the stored preferred VA in the same image. This accounts for relocation-site membership and the new block. It leaves operand-level attribution elsewhere and actual rebasing behavior open.

The initialized-data sites present at only one endpoint partition as follows. Compare the type-3 RVA set differences, then read the file-backed DWORDs at those addresses in both images.

| Sites | Count | Record or storage change |
|---|---:|---|
| Original only, `00555c70` through `00556108` | 8 | Cleared menu callback slots for Main, MainMult, MainSplt, Slides, Interior (two), Graphics and Funkeys. [Callback table](original-modern-menu-callback-table.md) |
| Original only, `00556558` | 1 | The secondary list pointer disappears when `level` is replaced by `rearcamera`. |
| Original only, `0055968c..005596b0` | 9 | Third track-length string pointer table cleared. [Track length text](original-modern-track-length-text.md) |
| Original only, `0055fd3c..0055fd94` | 22 | Retired pointer bank. Modern reuses its first portion for switch and help text and zeroes the last five DWORDs. [Command-line text](original-modern-command-line.md) |
| Modern only, `0054d750..0054d7e0` | 8 | GDI+ resolver names and JPEG parameter pointer described above. |
| Modern only, `00555c0c`, `00555c10` | 2 | About page resource and token pointers. |
| Modern only, `005612a4`, `005612a8` | 2 | File-backed window class and icon name pointers. [Window initialization](original-modern-window-handling.md) |
| Modern only, `00567dc4..00567dd8` | 5 | Graphics callback targets `00517580`, `00517620`, `00517920`, `00517990`, `005179d0`. These become file-backed defaults in 1.5.0. See the lifecycle note below. |

The groups sum to 40 original-only and 17 Modern-only sites. Counts are relocation sites and can include fields in the same record.

The five graphics slots start as zero DWORDs in the supplied original and all retained Modern releases through 1.4.0. Original setup installs the pointers at `004f885d..004f887a`, and the clear path writes zero to all five at `004f88cc..004f88ea`. Both store sequences are still present in 1.4.0 and disappear from the decoded direct references in 1.5.0, when the five file-backed defaults appear. Four defaults match the original installed target addresses, and the video initializer in slot `00567dc8` goes from original installed `00517610` to file-backed `00517630` in 1.5.0–1.6.0 and `00517620` in 1.6.1.

The original and final EXEs both have decoded indirect calls through slots `00567dc4` at `00508597`, `00567dc8` at `00508a0f`, and `00567dcc` at `004eae0e`. No direct operand referring to either remaining slot is decoded in final. Reproduce by reading five DWORDs at PE RVA `0x167dc4` in each archive and filtering `objdump -d -Mintel` output for the slot addresses. This establishes the shift from runtime registration to file-backed initialization. It leaves computed references and runtime call order open. [Renderer lifecycle evidence](original-modern-renderer-lifecycle.md)

The three consumer windows retain identical bytes in the hosted original and all twelve archived Modern EXEs. The change to file-backed callback defaults therefore alters the inputs to existing dispatch code.

| Slot | Checked VA window (end exclusive) | Retained branch |
|---|---|---|
| `00567dc4` | `00508510..005085a0` | Deselects the active raster window, then a non-null slot takes the override call at `00508597` instead of the local graphics restoration path. |
| `00567dc8` | `005089d0..00508a17` | A non-null slot takes the mode-request override at `00508a0f`, bypassing the initial fallback mode dispatch. |
| `00567dcc` | `004ead90..004eae16` | A non-null slot selects the callback at `004eae0e` and rejoins the raster selection routine to check the result. |

Reproduce by comparing these file-backed windows at image-base-relative RVAs. Before 1.5.0, a consumer reached before registration or after clearing could see a null slot. From 1.5.0, the file-backed initial value already selects the callback route if it remains untouched. This is a startup-state distinction. The byte comparison does not establish when the consumers first execute in a live session.

For the two remaining slots, a raw scan of the final EXE's file-backed sections finds neither their preferred VAs (`00567dd0`, `00567dd4`) nor their RVAs as little-endian DWORDs. The only literal encodings of their target VAs occur in the slots themselves. The disassembly does find direct calls at `00517732` and `0051774c` to target `005179d0`, independently of the stored pointer. It finds no direct CALL or JMP to `00517990`, whose short body calls `005178d0` and then the renderer slot `009ef940`. The two direct calls already exist in the original and retain identical argument setup through 1.6.1. The first sets `00564364=1` and passes EAX=1, EDX=0 and EBX=`0056502c`. The second is taken only if the signed DWORD at `00564394` exceeds 1, and passes EAX=2, EDX=0 and EBX=`00565064`. Reproduce by comparing the file-backed window at RVA `0x117721..0x117751` across all 13 archived EXEs. The direct calls therefore predate the file-backed callback pointer introduced in 1.5.0. Computed and indirect routes through that pointer remain possible.

## 4. Import and resource changes

Both executables have 207 import entries. Of these, 193 retain the same DLL, symbol or ordinal, and IAT address. Fourteen original bindings are removed and fourteen Modern bindings are added.

The table dates every named import that differs between the original and final Modern. It uses the first retained executable with the final presence or absence. Each listed change persists through 1.6.1.

| First retained release | Added | Removed |
|---|---|---|
| 1.0.0 | `GetPrivateProfileIntA`, `GetPrivateProfileStringA`, `GetProcessHeap`, `HeapAlloc`, `HeapFree`, `HeapReAlloc`, `HeapSize`, `FindResourceA`, `LoadResource`, `LockResource`, `SizeofResource` | `CompareFileTime`, `GetFileTime`, `GetDriveTypeA`, `GetLogicalDriveStringsA`, `GetLogicalDrives`, `GetVolumeInformationA`, `GetVersionExA`, `_lopen`, `_lclose`, `GetFileVersionInfoA`, `GetFileVersionInfoSizeA`, `VerQueryValueA` |
| 1.4.0 | `GetPrivateProfileSectionA`, `PlaySoundA` | `DirectDrawEnumerateA` |
| 1.5.0 | | `DirectDrawCreate` |
| 1.5.3 | `timeGetTime` | |

The `VERSION.dll` descriptor is already absent in retained 1.0.0. The `DDRAW.dll` descriptor is absent from 1.5.0. The [DirectDraw thunk comparison](original-modern-small-entry-followup.md#directdraw-import-transition) traces the replacement diagnostic. The [configuration comparison](original-modern-config-loading.md) traces the original version-query callers. To reproduce, extract `nfs3.exe` from each retained archive and compare the DLL and symbol pairs with `objdump -p`. This table covers the net differences against the final executable.

The sole import found in an intermediate retained release and absent at both endpoints is `KERNEL32.dll!WritePrivateProfileStringA`. It is present in every retained release from 1.0.0 through 1.3.1 and disappears in 1.4.0. In 1.0.0, the decoded thunk at `00533e8c` already jumps through its slot at `0053467c`. In 1.3.1, thunk `00533e8c` jumps through its slot at `0053467c`, the same thunk address used by original `VerQueryValueA`. A raw relative-CALL/JMP scan found no branch encoding targeting that thunk in the four inspected 1.1.0–1.3.1 executables. An additional scan of sections with a nonzero file offset found no literal address of the thunk and only one literal reference to IAT slot `0053467c` in each executable, the thunk operand at `00533e8e`. The uninitialized section has a zero raw-data pointer, so reading it as file bytes would count the same operand twice. Computed or indirect references and actual INI writes remain unverified. Every import shared by the original and 1.6.1 is present in every retained intermediate release.

The full adjacent-release scan finds only four transitions that change the import set or any retained IAT address. Compare DLL names case-insensitively, preserving symbol spelling and ordinal values.

| Transition | Added / removed bindings | Retained bindings that move |
|---|---:|---|
| Supplied original → 1.0.0 | 12 / 12 | None |
| 1.3.1 → 1.4.0 | 2 / 2 | `DirectDrawCreate` |
| 1.4.0 → 1.5.0 | 0 / 1 | `GetPrivateProfileIntA`, `GetPrivateProfileSectionA`, `GetPrivateProfileStringA` |
| 1.5.2 → 1.5.3 | 1 / 0 | The same three profile functions and `PlaySoundA` |

All other adjacent pairs retain the same binding-to-slot map. In particular, `1.5.3`, `1.6.0` and `1.6.1` share the final map. This comparison covers static imports.

The import-directory metadata changes in **1.5.3**, independently of the import count. The import directory starts at RVA `0x134000` in all 13 retained EXEs. Its declared size is `0x14f7` in the supplied original, `0x14e2` in 1.0.0–1.3.1, `0x14db` in 1.4.0, and `0x14bd` in 1.5.0–1.5.2. From 1.5.3 it is `0xdc`, exactly ten 20-byte descriptors plus the 20-byte zero terminator. The separate IAT directory first appears in 1.5.3 and declares RVA `0x134458` and size `0x368`. The earliest `FirstThunk` and the end of the last null-terminated thunk table bound that same span, `0x134458..0x1347c0`, even in the original. Thus the new directory describes a span already occupied by the thunk tables, while the binding changes above describe the entries within it. Reproduce by reading PE data-directory entries 1 and 12 and calculating the thunk span from `FirstThunk + 4*(entry_count + 1)` for each descriptor. Loader effects of the new declaration remain unmeasured.

These are verified dependency-table changes, not yet complete proofs of behavior at every use. Removed static DirectDraw imports do not prove DirectDraw support was removed: dynamic loading and renderer interfaces must be traced. Added INI/heap/resource imports provide concrete anchors for the corresponding code chapters rather than establishing all of their semantics on their own.

Original PE resources contain icon `3/1/0`, group `14/32512/0`, version `16/1/0`. Official Modern includes icon payloads `3/100..105/0` and `3/200/0`, groups `14/MAIN.ICO/0` and `14/ORIG.ICO/0`, RCDATA `10/ABOUT.QFS/0` and `10/SNAP.WAV/0`, version `16/1/0`, and manifest `24/1/0`. The exact RVAs, sizes and payload hashes are retained in the JSON inventory. The [resource payload comparison](original-modern-pe-resources.md) verifies icon-group references, retained original icon bytes, new image dimensions and manifest declarations. Existing screenshot/About chapters trace selected uses; runtime success remains separate. The local variant changes version and manifest payloads and adds the separately redirected About text.

## 5. Confirmed menu-routing difference

The existing [connect menu crosswalk](connect-menu-dispatch-crosswalk.md) directly compared the two local binaries. Original `nfs3_org.exe` stores a RaceNet callback at `004406d7`; active Modern jumps from `004406c7` to `004406de`, with the original assignment region replaced by NOPs. The unchanged TCP route is registered separately at `004406ee`. This is a specific removed registration, not evidence that all RaceNet/network transport functionality was removed or that a provider works at runtime.

The official/local code comparison establishes that this region is the same in the downloaded Modern release. The earlier mistake of treating original registration as active Modern evidence must not recur in broader cross-version analysis.

The 23-byte registration block `004406c7..004406de` matches the original in every retained release from 1.1.0 through 1.3.1. It loads the `racenet` key from `005378f8`, looks it up through `00442a40` and writes callback `0043fd10` to the result's `+0x64` field on a hit. **1.4.0** is the first retained release with `EB 15` and 21 NOPs at this site. The replacement persists through final 1.6.1.

Extract `nfs3.exe` with `7z x -so <archive> nfs3.exe` and compare with `objdump -d --start-address=0x4406c7 --stop-address=0x4406de`. Transition SHA-256 values:

| Release | Archive | Extracted executable |
|---|---|---|
| 1.3.1 | `6f12b2806378c4b2c843f82265b0c7d20ee8427b963d017e940717c468a23934` | `199aa49dc76e7a2549949760b3d00d9118340a288cc77d4642c4a4d37c9a4664` |
| 1.4.0 | `8181722b8aadd9b7a0a5de6f9d16a6db4034c71ef755aec21d4d64b76e933aa9` | `7cfecaac5e78dcbd8de059ea4e25bee1922c37df867e4d794c9b05960984d80d` |

## 6. Renderer loading: verified semantic comparison

The [renderer-loading comparison](original-modern-renderer-loading.md) establishes the original `004f8390` / Modern `004f84a8` correspondence: all 34 export names retain their pointer slots, while Modern adds mandatory export/null-descriptor checks, table-driven cleanup and changes local fallback/return behavior. It also traces driver-specific INI/ENV configuration. Original selection precedence, renderer DLL implementation changes and runtime acceptance remain separate work.

The ordinary renderer selector in 1.1.0–1.3.1 still uses the original jump table but emits only four indices. The dedicated Rage and PowerVR startup branches therefore drop out of that route in 1.1.0. Version 1.4.0 replaces the old dispatcher with type-based setup. [Renderer setup history](original-modern-renderer-initialization.md#early-modern-keeps-the-jump-table-but-narrows-startup-selection)

The cleanup follow-up distinguishes three contracts: zero-handle cleanup skips slot clearing; deferred-cleanup registration failure does not change load success; and the cached about descriptor is separate from the cleared export slots. The shared callback registry is retained between executables. For packaged DX7, the descriptor points into module-owned storage and fresh about calls reread environment overrides, so stable pointer identity alone does not justify treating queries as pure or proving cache validity across unload/reset.

## 7. Game configuration lookup

The [configuration comparison](original-modern-configuration.md) traces the Modern caller and INI/environment readers: explicit INI values precede environment defaults, then caller defaults. Original registry imports and the new profile API calls support a migration. The [registry follow-up](original-modern-registry.md) maps original renderer values and retained online/memory queries; generic key producers and complete migration coverage remain pending. The configured filename is passed as direct buffer address `007a263c`; its executable-basename selection and fallback are now traced in the startup-path chapter; later writes remain outside that bounded audit.

The [renderer lifecycle comparison](original-modern-renderer-lifecycle.md) maps original callback installation and `00517610` to Modern’s direct `00517620`, including mode-call return checking, a byte-identical setup tail and original hard-coded environment values. This is static control-flow evidence; driver success/failure recovery remains untested.
The five Direct3D startup request pairs at `0055fd94` match byte for byte in the original and all twelve retained Modern builds. The execution changes are in the [result handling](original-modern-renderer-lifecycle.md#version-161-preserves-the-calls-and-drops-the-result-mask): 1.5.0 accumulates results locally and publishes once, and 1.6.1 drops that publication and uses the former mask cell for the renderer descriptor. Preserve the request values and the version-specific meaning of `007a3a5c` when reconstructing this path.

## 8. Window initialization and callback lifecycle

The [window comparison](original-modern-window-handling.md) records all 26/27 initializer registrations, the shift from focus callbacks to application activation, hook install/teardown changes, and an ABI/result anomaly in the added power handler. The 120-byte window dispatcher is unchanged. Actual window style/size and every focus-restoration path remain to be compared; no suspend behavior was tested.

## 9. Screenshot input and encoding

The [screenshot comparison](original-modern-screenshots.md) traces original Alt+P to synchronous Desktop TGA writing, versus Modern Print Screen to a pending request and encoding worker under `.\screenshots\`. Modern format selection, PNG default and BMP fallback are documented with ownership/runtime limits. No screenshot was taken.

## 10. Network ports, endpoint conversion and menu

The [endpoint comparison](original-modern-network-endpoints.md) traces original literal 1030 versus Modern configured/default 9803, comma normalization and colon-port handling. The [menu comparison](original-modern-network-port-menu.md) identifies the two-value toggle and conditional alternate-port retry. Local notice suppression/reinitialization changes are traced; actual occupied-port joining and original/Modern race synchronization remain untested.

## 11. Startup policy and RAM pool

The [startup comparison](original-modern-startup-policy.md) traces optional error-mode suppression, dynamically resolved affinity mask 1, and the final binary’s settings defaults/clamps. The [RAM pool comparison](original-modern-heap-initialization.md) confirms original fixed 16 MiB versus configurable default 32 MiB, the original null-backing-pointer guard and unchanged allocator instructions. Effective OS policy, allocator callback state and historical multicore fixes remain separate, untested claims.

## 12. Display modes and texture extents

The [display-mode comparison](original-modern-display-modes.md) traces exact-4:3/15-or-16-bit original admission versus Modern approximate aspect/16-or-32-bit admission, internal callback ABI changes, sorting and `Hide16bitModes` grouping. It records the inclusive count boundary separately from the advertised 100-mode limit. The [texture comparison](original-modern-texture-limits.md) follows configured extents, renderer reductions and fixed/bypass branches; the original helper is not universally capped at 256. Driver DLL behavior, all list storage/reachability and actual rendering remain untested.

## 13. Viewport, aspect factors and border geometry

The [viewport comparison](original-modern-viewport-geometry.md) derives the centred 4:3 reference rectangle, changed internal setter ABI, dynamic aspect-factor writes and profile rectangle rounding differences. The [border comparison](original-modern-border-geometry.md) traces the cached thickness source and changed wrapper call, while keeping the original same-address global’s meaning separate. The [map-marker comparison](original-modern-map-marker-scaling.md) now links the changed reference-width read to retained marker-quad dimensions, closing the map-point source/consumer gap for MP160-006. Complete HUD/camera/map behavior and visual correctness remain pending.

## 14. Menu and multiplayer text input

The [input comparison](original-modern-menu-input.md) traces Tab/Shift+Tab routing, explicit Tab/Escape bypass of the lobby handler, generalized named-arrow actions and the new empty-text send guard. The lobby handler, previous/next routines and send routine are byte-identical; the relevant changes are in their callers. Active entry callbacks can still consume keys, and actual original/Modern UI behavior remains untested.

### File changes across retained patch archives

Each row compares the package with the preceding retained Modern release using exact relative paths and SHA-256 of extracted regular files.

| Release | Files | Added paths | Removed paths | Changed at same path | Unchanged at same path |
|---|---:|---:|---:|---:|---:|
| 1.0.0 | 60 | — | — | — | — |
| 1.1.0 | 62 | 5 | 3 | 4 | 53 |
| 1.2.0 | 72 | 17 | 7 | 2 | 53 |
| 1.3.0 | 72 | 0 | 0 | 57 | 15 |
| 1.3.1 | 72 | 0 | 0 | 9 | 63 |
| 1.4.0 | 80 | 14 | 6 | 65 | 1 |
| 1.5.0 | 84 | 4 | 0 | 57 | 23 |
| 1.5.1 | 84 | 0 | 0 | 18 | 66 |
| 1.5.2 | 84 | 0 | 0 | 9 | 75 |
| 1.5.3 | 84 | 0 | 0 | 19 | 65 |
| 1.6.0 | 85 | 1 | 0 | 18 | 66 |
| 1.6.1 | 85 | 0 | 0 | 16 | 69 |

All 52 shared menu files change at 1.3.0 and again at 1.4.0. At 1.6.0 the only added path is `fedata/art/logos.qfs`. A file moved to another path is counted as a removal and an addition. Payload equality alone does not establish semantic equivalence.

In the 1.2.0 → 1.3.0 change, all 52 menu files still differ after normalizing line endings, trimming surrounding whitespace, and dropping blank lines. The 1.2.0 set contains 994 assignments each to `EnableForDemo` and `EnableForE3Demo`. The 1.3.0 set contains neither key. Ignoring those two keys in the ordered line comparison leaves 45 of the 52 files equal. The seven with additional changes are `advgrph.mnu`, `cedbasic.mnu`, `connect.mnu`, `control1.mnu`, `graphics.mnu`, `options.mnu` and `psgraph.mnu`. This isolates the widespread asset cleanup from the remaining menu edits. The original and all twelve retained Modern executables still recognize both names through the common menu field descriptors at `00557c80` and `00557c90`. Both remain form 1 and target the same two-byte field at entry offset `+0x18`. Thus the 1.3.0 package stops supplying the assignments while retaining their parser descriptors. See the [field writer trace](original-modern-control-component-keys.md#common-property-stores-do-not-directly-overlap-either-byte) for the store mechanism. All 32 named templates in the registry at `00557a84..00557c10` have zero at offset `+0x18` in the original and all twelve retained Modern executables. The template copy at `00449060` therefore supplies zero before parsing an entry with neither property. Later writes and the runtime effect of that value remain unverified.

The 994 affected 1.2.0 menu sections always supply both names in the same order and with the same value. There are 552 zero pairs, 440 pairs set to 1, and one pair each set to 2 and 3. The exceptional values belong to `SETUP_CONNECTPLAYERS` and `SETUP_ONEPLAYERBUTTON` in `setup.mnu`, respectively. Removing both assignments therefore leaves the zero template value in place of 442 authored nonzero values, assuming the entry reaches normal template copy and property parsing. A linear disassembly search in 1.2.0 found no direct operands naming `00604ef8` or `00604ef9`; the generic parser calculates the destination. The search does not rule out consumers using a record pointer and field displacement.

The 1.3.1 → 1.4.0 transition removes six repeated zero-valued lines from the menu assets: `postonly=0` (941), `mainonly=0` (893), `listx=0` (397), `listy=0` (397), `value=0` (384), and `borderColor=0` (263). Excluding those exact lines after whitespace normalization leaves 21 of 52 ordered menu files equal. The other 31 have additional edits. The package also drops all 48 `mainonly=1` lines. The [Postgame Options trace](original-modern-options-postgame.md) shows how specific removals change the eligibility checks. The larger line inventory does not establish the default or effect of each omitted field.

### What changed in the 1.6.1 archive

The retained 1.6.0 and 1.6.1 archives contain the same 85 regular-file paths. SHA-256 comparison of extracted payloads finds 69 unchanged and 16 changed. The changed files are `nfs3.exe`, the eight configured renderer DLLs, five renderer INIs (DX5, DX6, DX7, DX8 and SoftTri), and the English and Russian readmes. The menu and language assets, auxiliary Glide DLLs, `eacsnd.dll` and packaged `nfs3.ini` all match.

Reproduce by extracting each archive to a separate temporary directory and hashing each regular file by relative path. This inventory compares payloads and paths. Timestamps, compression and effective installed files are outside it. See the [renderer package comparison](original-modern-renderer-loading.md#all-eight-configured-161-renderers-export-the-required-interface) for the specific INI and export differences.

## 15. HUD presets and loading artwork

| Build or transition | Verified preset change |
|---|---|
| Original → 1.0.0 | The locale-specific `.POS` reader gives way to six embedded HUD profiles and aspect calculations. The preset table and converter match 1.1.0. |
| 1.0.0 → 1.1.0 | All 144 embedded rectangles match. Both initializer calls use the same converter body at its new address. |
| 1.1.0 → 1.2.0 | All 144 embedded rectangles match. The converter moves to a new address with identical instructions. |
| 1.2.0 → 1.3.0 | 55 rectangles change. The selected scaling code changes its arithmetic and dimension sources. |
| 1.3.0 → 1.3.1 | All 144 rectangles match. The mode publisher switches from comparing width × height + colour depth to comparing width and height separately. A depth-only change updates the stored mode without rebuilding the HUD. |
| 1.3.1 → 1.4.0 | 14 rectangles change. |
| 1.4.0 → 1.5.0 | Eight rectangles change in slots associated with the digital speedometer and tachometer. The 1.5.x tables match through 1.5.3. |
| 1.5.3 → 1.6.0 | The initializer switches from converting 16-bit scaled integers to copying binary32 values. After nearest rounding of the old data, 74 rectangles differ. |
| 1.6.0 → 1.6.1 | The full table, initializer and scaling constants match. The reviewed dimension-driven refresh rule is retained. |

The [HUD comparison](original-modern-hud-layout.md) gives the addresses, exact counts, and input assumptions. The timeline covers the preset tables and selected callers. On-screen output remains untested.

The original English initialization selects mph for the digital speed display. The other five recognized languages already select km/h. Every retained Modern release initializes all six HUD profiles to the digital km/h selector. This covers the default before saved preferences and later profile changes. See the [speed-unit instruction trace](original-modern-hud-layout.md#default-speed-units-header-selector-reaches-the-digital-kph-path).

The [HUD initializer comparison](original-modern-hud-layout.md) traces original locale-selected `*def.pos` parsing versus Modern embedded coordinate data and x87 aspect adjustment, plus exact six-profile header defaults. The [loading-artwork comparison](original-modern-loading-artwork.md) traces 300 small-tile iterations versus six larger/overlapping tiles, reference-rectangle placement and changed progress calculations. Both retain the original floor/ceil helper bodies; this is not a new floor/ceil algorithm. Original asset-to-preset correspondence, full progress meaning and rendered output remain pending.

The loading label changes from the English Escape prompt to “Loading...” in 1.0.0, while Escape polling remains. Version 1.2.0 suppresses the bare ellipsis when the translation is empty. Version 1.5.0 clears the abort flag on frontend entry after resource setup returns. Version 1.6.0 short-circuits repeat Escape polls once that flag is set and moves the cancellation overlay to the loading-exit path. The [label and asset comparison](original-modern-loading-artwork.md#progress-and-text-bounds) and [abort and overlay comparison](original-modern-pending-overlay.md#abort-state-at-the-frontend-boundary) trace these separate changes. Live cancellation and visible message duration remain untested.

## 16. Startup paths, INI basename selection and directories

The [startup-path comparison](original-modern-startup-paths.md) traces Modern’s explicit executable-directory attempt, its ignored API result/210-character gate, executable-basename INI preference and fallback, 22 initialized path slots and 13-required/four-create directory tables. Original already has directory setters and a frontend switch/restore path; the change is not a newly imported API. Ordinary INI producer-to-reader linkage and conditional screenshot-directory anchoring are now explained. Complete original installation discovery and later CWD/path writes remain separate.

## 17. Clock source and loading timing

The [clock comparison](original-modern-clock-source.md) verifies 16 direct GetTickCount-to-timeGetTime replacements, while three timer functions retain every other body instruction. This supports the API-change claim, not measured accuracy or frame pacing. The [loading-timing comparison](original-modern-loading-timing.md) traces seconds-to-milliseconds conversion, low-32-bit arithmetic, signed 0–10,000 ms clamp, progress throttling and input cancellation. Exact visible duration, all synchronization consumers and cross-version behavior remain untested.

The expanded loading comparison also establishes Modern's early update admission, exact-bit completion Boolean, final caller retry and separate100% resubmission tail. Original makes a one-shot final update and discards its return. Its removed input-drain call is not a fixed sleep. These mechanisms explain control-flow changes without establishing the vendor's broad faster-loading claim or a guaranteed splash duration.

The [race-loading call-site comparison](original-modern-loading-timing.md#explicit-progress-values-in-the-race-loading-caller) shows that early Modern changes most percentage arguments while retaining ten direct submissions in the inspected caller window. Version 1.4.0 reduces that count to eight by removing the first 0% submission and the 99.7% submission. It also moves the call to `00422cf0` after the retained 99.8% submission. These counts describe static call sites. Visible updates depend on the progress helper and the path taken through the caller.

## 18. CPU rating and defaults tier

The [CPU comparison](original-modern-cpu-tier.md) traces original’s million-scaled estimate versus Modern’s family/feature score at the same global, with coordinated changes in two consumer neighborhoods. This is not a measured CPU benchmark or evidence of SIMD racing physics. Full calibration/vendor paths and runtime default choices remain pending.

## 19. Frontend sound requests and separate volume

| Modern Patch release | Verified change in the inspected frontend sound paths |
|---|---|
| 1.4.0 | Limits request IDs to 0–7, adds a five-count cooldown per ID, and routes dialog and dropdown feedback through shared sound calls. |
| 1.5.0 | Uses a dedicated frontend volume setting and slider. Eight decoded calls switch from a wrapper that forced the volume multiplier to the main sound handler. |
| 1.5.2 | Consolidates the branches that select request mode 1 while retaining the checked mode conditions and record writes. |

All twelve retained releases use the original instructions for frontend bank setup, bank directory rebasing, ID-to-entry lookup and the two inspected tagged-patch routines. When `FESFX.BNK` is loaded, IDs 0–7 map to its eight entries in file order. The installed bank and its local backup match. Audible content, actual cooldown timing and backend playback remain untested. [Frontend sound comparison](original-modern-frontend-sound.md)

Modern 1.5.3 adds an [accepted-config check for D3D/EAX](original-modern-config-loading.md#accepted-config-audio-mode-normalization-in-153), retained through 1.6.1. When the capability result has bit `0x20000` clear, the game changes the loaded setting from D3D/EAX to Stereo. The [sound DLL](original-modern-sound-reference-pair.md#where-the-dll-sets-the-capability-bit-used-by-the-game) can set that bit from the maximum hardware 3D buffer count, subject to later format checks. Its errors −1, −10 and −18 also have the bit set and can leave D3D/EAX selected. The separate audio-start path skips backend startup if its own query returns a nonpositive result. Actual device transitions and audible results remain untested.

The [music comparison](original-modern-music-selection.md) traces menu subset cycles, race-state progression and contextual restart/continuation gates. Asset labels, other progression producers, once-per-race cadence and volume/fade claims remain separate.

## 20. Command-line table and driver override

The [command-line comparison](original-modern-command-line.md) traces 33 retained slots reduced to two nonempty names, universal driver-prefix handling, INI bypass linkage and empty-row help suppression. It also records ASCII-copy and machine-shift contracts, and traces duplicate driver arguments: name and numeric suffix can come from different options, while an empty driver option can still bypass INI selection. Full legacy option semantics, argument edge cases and runtime acceptance remain pending.

## 21. Ghost loading and preserved current settings

The [ghost comparison](original-modern-ghost-loading.md) traces the changed snapshot/save order, refreshed header restoration and three additional identity-field copies. The reader/model-resolver bodies are byte-identical. These support settings/name preservation mechanisms; full file/version validation and trajectory compatibility remain separate.

## 22. Config-file acceptance and reset routing

The [config-load comparison](original-modern-config-loading.md) traces removal of the old file-time gate, retained exact file-size check, Modern size/version-byte reset decisions and header template. The version-only reset is not necessarily a full reset. Complete serialization, failure paths and cross-release file compatibility remain pending.

Its [save-policy comparison](original-modern-config-loading.md#save-entry-policy-removed-flag-gate-added-header-refresh) now covers the complete179-byte save entry: Modern replaces original's `-msdemo` bit gate with a header-refresh call; the other166 bytes are identical. Header stamping occurs before remaining checks, including on paths that subsequently skip writing. The same bit still gates the inspected load prefix despite removal of the named switch. This is a bounded policy change, not unconditional saving or a full serialization-compatibility result.

The [View Angle linkage](original-modern-projection.md#view-angle-option-list-and-release-note-correspondence) ties labels and option-list IDs to actual chooser storage: original0 selects90°, Modern0 selects Automatic, and Modern adds explicit105°. Modern graphics defaults explicitly write0. Accepted config headers bypass that reset, whereas the original initializer's ordinary version-zero prefix would fail Modern's version admission if retained intact. Later writes, real saved-file provenance and complete migration remain unverified; copying an ordinal alone does not preserve its meaning.

## 23. Automatic FOV and projection angles

The [projection comparison](original-modern-projection.md) traces dimension-derived automatic FOV clamped to 90–107 degrees, fixed alternatives, moved-wrapper correspondence and the integer-to-float angle interface. The complete projection builder remains identical. All camera/horizon consumers and rendered output remain pending.

## 24. Language-table compatibility and fallback

The [language comparison](original-modern-language-table.md) traces the v1.6.0 marker test, compatibility flag, table-coverage tests, 27 embedded fallback entries and changed dynamic display-label range. This is selected-string fallback rather than complete format validation; external localized assets and historical regression claims remain pending.

## 25. Replay mirror/variant admission

Modern 1.4.0 changes the F7 toggle and replay eligibility while retaining the existing input, HUD refresh and render call sites. Both ordinary mirror consumers check the same layout field that F7 toggles. One submits the HUD rectangle and the other admits the secondary viewport render. Live rendering and complete reset coverage remain unverified. Replay trajectory compatibility requires separate evidence. [Replay presentation comparison](original-modern-replay-mirror.md)

## 26. Retained and replaced registry paths

The [registry comparison](original-modern-registry.md) inventories 15 original versus 6 Modern direct open/query call sites, traces renderer preferences into the original selector, and verifies unchanged online-DLL and memory-query bodies. Modern retains registry use; a one-for-one migration of every INI option is not established.

## 27. Race-vehicle render scheduling

The [vehicle-dispatch comparison](original-modern-vehicle-dispatch.md) traces retained participant loops, new admission around an identical selection helper, changed tick/parity bookkeeping and EAX preservation. The downstream randomizer changes from a global snapshot gate to an object tick gate; three render bodies and their dispatch tables remain byte-identical. Its RNG generator, seed routine, fraction wrapper and file-backed initial state also match, but changed gate admission can advance the shared state differently. The admission globals now have exact CPU/renderer-tier default tables and selected initialization/restore producers; complete UI/context meanings remain unresolved. Downstream visual effects and historical release attribution remain pending.

## 28. Localized numeric-scale layout

The [numeric-scale comparison](original-modern-numeric-scale.md) maps original `00489b30` to Modern `00489ab0` using three redirected callers, then traces measured-label spacing, fallback scale and text-helper changes. Invalid inputs, asset lengths and visible output remain unresolved.

## 29. Frontend Race Now entry policy

The [Race Now comparison](original-modern-race-now.md) maps Modern’s complete helper and the related original credits gate. Full original counterparts and entry-flag/global meanings remain unresolved; the same address is not a valid function pairing.

## 30. View Distance preset application

The [preset comparison](original-modern-parameter-preset.md) identifies shared setting `006fbc28` as **View Distance: Full/Far/Medium/Close**. Original `0041d620` scales constants using two three-entry factor tables; Modern replaces that calculation with a256-byte WORD table and explicit writes to two84-byte records. Exact original integer arithmetic, record templates, retained caller paths and all four Modern-written fields' rendering consumers are now mapped. The source-value differences occur before floating-point conversion; they must not all be attributed to x87 precision.

For **Full**, the inspected first-record distance thresholds change as follows:

| Setup branch | Original | Modern |
|---|---:|---:|
| Day, non-two-player | 500 | 500 |
| Day, two-player | 440 | 500 |
| Night, non-two-player | 375 | 500 |
| Night, two-player | 330 | 500 |

Night and two-player identities are backed by shared descriptors, the two-player menu callback and official assets. Converted fields feed track-chain squared-distance classification and geometry cutoffs; Modern's second-record selection also depends on Rear View Detail. This gives bounded static support to MP100-013/014. Exact source values do not establish visible scenery distance, active second-view state, whole-game compatibility or historical introduction.

The [retained track-chain comparison](original-modern-track-detail.md) separately explains the removed classifier context argument, new mirror-quality adjustment and removed discarded classification call. Remaining preset limits concern alternate writers/lifetimes, input bounds, the pre-existing +20h/+2ch field, complete coordinate/submission semantics and runtime output. Original's signed negative-count skip versus Modern's nonzero LOOP remains a conditional contract difference; its reachability is unproven.

## 31. Viewport camera selection

The original defaults are In Car, Roof Cam, Heli Cam and None. Modern 1.1.0 already uses Heli Cam, In Car, None and None, with the full choice list retained. 1.5.0 moves those writes into a separate helper. The shared fallback forwards In Car in the original and Heli Cam in final when the respective defaults are intact and its camera table has been rebuilt.

Modern 1.5.1 adds the rear-camera menu control, initializes it to In Car, and adds pose-selection and dispatch checks. The new route uses a separate 284-byte scene descriptor snapshot in zero-filled storage. The source descriptor and selected initialization code, including its position and orientation inputs, already exist in the original. The reviewed selector checks, dispatch table and menu binding remain byte-identical through 1.6.1. Live selection, update ordering and rendered output remain unverified. [Viewport and camera evidence](original-modern-viewport-pose.md)

The rear-view mirror geometry changes at two separate release boundaries. Version 1.5.0 changes the logical height calculation and centers the logical projection rectangle vertically within the physical mirror bounds. Version 1.6.0 makes the logical height depend only on physical width, retains centering, and applies a border inset to the physical bounds before clipping. Version 1.6.1 retains those calculations and writes. These findings support parts of MP150-005, MP150-006 and MP160-005. Camera pitch, horizon position and visible image proportions still need runtime evidence. [Mirror centering](original-modern-viewport-pose.md#earlier-mirror-direction-claim) · [Mirror bounds and aspect](original-modern-viewport-geometry.md#4-profile-rectangle-conversion-and-rounding-change)

## 32. Resource-backed frontend page

The [frontend-page comparison](original-modern-frontend-page.md) verifies a one-byte dispatch extension plus an out-of-line resource arm, and page record 75 changing from localized text to `ABOUT.QFS`/`cred`. The type-5 route already loads numeric resource 200 in 1.0.0. Version 1.4.0 switches to the named resource. The decoded image data differs in each of the twelve retained builds. In-game rendering remains untested.

## 33. Pending localized overlay

The [overlay comparison](original-modern-pending-overlay.md) traces changed formatting and coordinated producer/consumer coordinate storage. The loading-abort caller and installed ID235 labels are now traced. All flag writers, full producer correspondence and actual rendering remain pending.

## 34. Prioritized semantic work remaining

The full JSON inventory gives every current Modern local function name, entry/ranges, original/Modern hashes, changed-byte count, thunk marker and original-entry candidate flag. The following ten high-change clusters now have initial instruction-level comparisons linked above. Remaining column entries identify what is still needed for complete semantic/behavioral coverage; they are not ten untouched investigations:

| Current Modern entry / label | Differing same-VA body bytes | Required next evidence |
|---|---:|---|
| `0047f650` BuildNineTexturedRectangleBorderQuads | 800 / 828 | Matched builder/inset and six callers traced; full quad/UV rewrite and visual output remain |
| `004be5e0` InitializeViewportGeometryForProfile | 608 / 634 | Reference/aspect/profile-rectangle deltas traced; all projection consumers and visual comparison remain |
| `004cd6c0` InitializeGameWindow | 514 / 918 | Initializer/callback lifecycle traced; creation style/size instructions and helpers compared; context producers and remaining hook semantics remain |
| `004b5844` LoadThrashDriverSettings | 486 / 504 | Modern INI/driver path traced in renderer report; original environment/name wrapper and selector branch targets traced; direct original selector/override/setup chain traced; higher-level callers, alternate writes and external driver behavior remain |
| `00494cb0` RenderTiledLoadingArtworkAndInitializeProgressBounds | 480 / 748 | Tile/reference/rounding deltas traced; full progress/UI contract and output remain |
| `004e3078` ScreenshotEncodingThread | 451 / 464 | Original synchronous counterpart mapped in screenshot report; GDI+ success, resources and runtime lifetime remain |
| `004b5a58` InitializeThrashRenderer | 407 / 421 | Loader/export checks traced in renderer report; numeric/type dispatch, callback-to-direct mode initialization and compatibility calls traced; selector producers and DLL semantics remain |
| `004b5580` LoadGameIniSettings | 374 / 393 | Modern defaults/API effects traced; original renderer registry preferences now mapped; generic key producers and other option counterparts remain unresolved |
| `0044a2d0` DispatchFrontendMenuKeyToSelectedEntry | 332 / 358 | Dispatcher/named keys/chat guard traced; all assets, entry callbacks and sound paths remain |
| `00485880` InitializeDefaultHudLayoutProfileSettings | 332 / 375 | File versus embedded preset source and header stores traced; asset/consumer/reset mapping remains |

Continue by matching original functions/control-flow neighborhoods, documenting changed instructions/data and linking the corresponding release-note ID. When a same-VA comparison is not a valid counterpart, explicitly map moved/reused/deleted code instead of interpreting a large byte count as a rewrite of the same routine.

The 290 catalog entries span multiple releases and include driver/assets/configuration changes outside `nfs3.exe`. They cannot all be explained by this executable pair alone. Items still marked vendor-claimed have not been verified simply because their names resemble a current annotated function. Runtime acceptance is separate from static code correspondence.

## Reproduction and completion boundary

`analysis/scripts/ghidra/ExportFunctionInventory.java` exports metadata only. `analysis/scripts/compare_nfs3_executables.py` compares PE sections, imports/resources and selected body bytes without changing an executable or producing C. The JSON records input identities and inventory provenance. Raw downloads, original analysis database, disassemblies and metadata dumps remain under ignored `analysis/captures/modern-differences/`.

Completed static chapters are linked above: exact three-way baseline and whole-code inventory; precision, loader/configuration, windows/screenshots, network ports/input, startup/heap, display/texture, viewport/border, HUD presets/loading artwork, startup paths and clock/loading timing; renderer selection/initialization/lifecycle; display defaults and mode selection; CPU tier, frontend sound and music selection/start; command-line, ghost/config loading, projection, language fallback and replay mirror admission; plus import/resource deltas and the existing RaceNet byte witness. Each chapter states its own bounded coverage and unresolved behavior. **Still pending:** full semantic mapping of changed regions, catalog-to-code coverage and decisive cross-version runtime compatibility tests. This is progress toward the active audit, not a claim that every Modern Patch change is understood.

### Integrated static-evidence check — 2026-10-31

All 23 `analysis/scripts/audit_*_difference.py` scripts were rerun with Python 3, pefile and GNU objdump; each exited 0. SHA-256 comparisons of all 33 existing `analysis/evidence/audits/*.json` files before and after the run found no changed or newly created JSON files. This checks reproducibility against the retained inputs and current tools, not independent correctness of every interpretation. The scripts hash-check their executable baselines and do not execute target instructions.

The saved main Ghidra database remained SHA-256 `7d15851180f215eb14609d4a87148b1cb9a33ae105372f172228f2f5f9c2817f`. No Ghidra edits, executable edits, reconstruction edits or runtime probes were made for this checkpoint.

Next priority is the original setting-by-setting registry correspondence for `004b5580` and its Modern INI counterpart, reusing the existing settings audit. External driver behavior and runtime comparisons remain separate follow-ups. This bounded next step does not require resolving the unrelated dispatcher investigation.

The subsequent [registry audit](original-modern-registry.md) completes the bounded renderer preference mapping and narrows the remaining work to generic key producers, selector overrides/callers and driver-specific preference handling.

### Current static-audit checkpoint — 2026-10-31

After the registry, vehicle-dispatch, numeric-scale and Race Now follow-ups, all **27** `audit_*_difference.py` scripts exit zero. All **37** existing audit JSON files reproduce without byte changes. This supersedes the earlier 23-script/33-file coverage count, not its historical result. The saved Ghidra database still matches SHA-256 `7d15851180f215eb14609d4a87148b1cb9a33ae105372f172228f2f5f9c2817f`. No target instructions, new runtime probes or game sessions were executed.

| Recent cluster | Evidence now established | Next unresolved evidence |
|---|---|---|
| Registry/renderer selection | Original preferences, fixed flag priority, setup-to-initializer chain, retained registry helpers | Generic key producers, external driver preference mapping, higher callers |
| Vehicle dispatch | Paired loops, changed tick gate/order, retained render/RNG bodies, selected default producers | UI/context meanings, cross-subsystem RNG order and effects, visual behavior |
| Numeric HUD scale | Moved counterpart, three caller setup regions, labels, revalidated 47-profile installed-data bound | Full caller state admission, actual profile/language selection, visual comparison |
| Race Now policy | Modern helper, original setup body, eleven direct caller witnesses, flag consumers, five state writers | Complete original/alternate policy mapping, lifecycle meanings and caller validity, language ABI/text |

This is reproducible static coverage, not a count of fully explained vendor changes or a whole-game completion percentage. Remaining changed-function regions, external components/assets and historical release claims still require the broader comparison described above. At that checkpoint the next targets were `0041d620` and `004228e0`; subsequent [preset](original-modern-parameter-preset.md) and [viewport-pose](original-modern-viewport-pose.md) reports now cover their bounded static comparisons. Their remaining limitations and the follow-ups in this historical table still apply.

## Setup website button follow-up

[MP100-052: website versus Credits](original-modern-setup-website.md) records removal of the website entry in the official menu asset, alongside byte-identical original/Modern callback and conditional binding. The final official asset instead routes that slot to Options, consistent with later entry MP140-017; the historical v1.0.0 Credits implementation remains unresolved. The follow-up also verifies retained button-handler, action-5 dispatch and descriptor-lookup bytes, connecting the asset route to generic engine behaviour within a stated conditional scope.

## Standard menu controls and official asset inventory

[MP140-018 and the menu inventory](original-modern-common-menu-buttons.md) records Options/Exit additions in three official menu files versus local uppercase backups. A reproducible 52-file inventory retains routing fields and hashes, checking each official file directly against its archive member. Runtime visibility and related postgame/Race Now lifecycle claims remain separate.

## Complete menu loader comparison

[The menu graph loader](original-modern-menu-loader.md) matches the original through 1.1.0. Version 1.2.0 changes three immediate-operand bytes to use a startup-initialized directory buffer, and that loader body is retained through 1.6.1. Version 1.4.0 lowercases the buffer’s default path. The full local body comparison narrows the code delta while preserving asset, helper, initialization and filesystem limitations.

## Menu text conversion and callback helpers

[The field-writer comparison](original-modern-menu-text-fields.md) identifies Modern numeric `str_<ID>` lookup and removal of the original literal-text fallback. Ten official assignments connect this delta to six menu assets. The audit also checks five complete retained helpers; registration-table and runtime equivalence remain separate questions.

## Static menu callback registration map

[The complete 57-row callback comparison](original-modern-menu-callback-table.md) identifies every changed field: nine rows, 12 pointers, including eight null registrations and four redirects. Static-table and runtime-descriptor offsets are mapped explicitly. All eight nulled original targets are verified seven-byte return-zero stubs. First counterpart reports now account for all four redirects, including duplicate original Hard Keys/Function Keys bodies replaced by shared Modern initialization. Caller-level null-versus-zero behaviour, transitive dependencies and runtime ordering remain separate.

## Graphics menu transition counterpart

[Original versus Modern graphics transition](original-modern-graphics-menu-transition.md) maps the redirected callback: snapshot/Cancel restore, Modern reselection, extra global outputs and final-row/depth request encoding. The report links existing display-mode evidence and keeps runtime display/persistence validation separate. Its fog-gate follow-up maps both shadow-copy directions, three checked call sites and differing snapshot order; Modern fog-support state is distinguished from the original selector at the reused address.

## Credits panorama callback counterparts

[The panorama comparison](original-modern-credits-panorama.md) maps the two redirected registrations, moved-identical state restore, new Next/Previous controls, direct subtitle lookup and a distant missing-button exit. Official assets partially support MP140-022/024; keyboard dispatch, rendering and historical introduction remain separate.

## Ordinary Credits navigation and initial selection

[The Credits page follow-up](original-modern-frontend-page.md#ordinary-credits-nextprevious-removed-conditional-text-page-skip) verifies removal of the original conditional text-page skip and page0-to-last-page initialization change. Both navigation callbacks drop the Ford Falcon GT presence check by 1.0.0. The official More button is repositioned while retaining `credits1` routing. Visual effect and runtime selection remain untested.

Version 1.5.3 introduces a separate check during Credits initialization. A failed model lookup skips six text indices on page 74, including the Holden notice and, where present, the Ford notice. Final 1.6.1 requires both model keys to keep the full range. This changes the text within the selected record. [Credits text evidence](original-modern-frontend-page.md#credits-text-start-depends-on-model-presence-from-153)

The [car-selection background comparison](original-modern-frontend-page.md#shared-presence-consumer-background-resource-substitution) traces a separate use of the same lookup. On selector 3, the original requests `opp4.qfs` when the Ford Falcon GT is registered. Starting with Modern 1.6.0, the HSV VT GTS must also be registered. Otherwise that path requests `opp3.qfs`. Both files decode to distinct assets and each matches its local backup. Actual registry membership and rendering remain untested.

## Car slideshow navigation and deferred refresh

[The slideshow comparison](original-modern-slideshow-navigation.md) maps changed callback returns, a retained Previous core and the Modern shared-counter/periodic-refresh protocol. It supplies the remaining slideshow binding in MP140-022. The original action9 follow-up traces conditional entry cleanup and descriptor reinitialization, contrasting that broader path with Modern periodic refresh; actual input, rendering and historical release attribution remain untested.

## Reproduced static-audit checkpoint after menu follow-ups

Against revision `f26a71d`, all **39** `analysis/scripts/audit_*_difference.py` scripts exited0. SHA-256 comparisons before/after found **no changes to the 49 existing audit JSON files**, and no new audit JSON appeared. The script set, hashes, individual results and scope are retained in the [checkpoint manifest](evidence/validation/original-modern-static-checkpoint.json). Some audit JSON originates from other producers; unchanged files outside these scripts' output sets are preservation evidence, not freshly reproduced analysis.

The main saved Ghidra database still hashes to `7d15851180f215eb14609d4a87148b1cb9a33ae105372f172228f2f5f9c2817f`. No target instructions, runtime sessions, compilation, executable edits or Ghidra writes were used. A file-target check across the 53 `original-modern-*.md` reports plus the detailed catalog found **367 relative file links, zero missing targets**. That check does not verify anchor fragments, external URLs or rendered Markdown.

At that historical checkpoint, the 290-entry catalog distinguished **37 bounded-static**, **35 partial**, **5 unresolved/historical** and **213 vendor-only** entries. Current labels are generated with the complete release-note list below. The 77 entries beyond vendor-only include unresolved findings and bundled claims, so neither77/290 nor any static count is a whole-game completion percentage. Uncatalogued code differences, same-address pairing uncertainty, external DLLs/assets, intermediate-release provenance and original/Modern runtime compatibility remain part of the active investigation.

This supersedes the earlier numerical checkpoint counts while preserving their historical results. Next priorities are the remaining ordinary menu policy claims (including postgame controls), then further high-change regions selected from the retained function-difference inventory. Reuse the completed menu callback/loader evidence rather than repeatedly treating those bounded comparisons as untouched work.

## Options controls in postgame context

The [Setup history trace](original-modern-options-postgame.md#the-display-helper-stops-overwriting-the-history-pointer-in-120) dates a menu-routing regression to Modern 1.0.0. The original display helper preserves EDX, which carries the selected history pointer. In 1.0.0 and 1.1.0, a multiply can overwrite it with zero and cause the menu loop to skip restoring the history. Version 1.2.0 preserves EDX on both HUD paths, and later wrappers retain that property through 1.6.1. This provides static support for MP120-009. The actual menu reached in a running game remains unverified.

[The postgame Options comparison](original-modern-options-postgame.md) connects removal of three asset `mainonly` fields to unchanged template defaults, parser destinations, context producer and suppression consumer. This partially supports MP140-019. The first-screen follow-up also verifies the five-byte setup-state store inserted by Modern and connects it to conditional Options Race suppression (MP140-020). Actual nested-menu admission, later flag writes and runtime visibility remain unresolved.

## Obsolete Download car control

[MP100-053](original-modern-car-download.md) is narrowed to removal of the authored control from the official car-menu asset. The complete car initializer and conditional binding to the retained website/download handler remain byte-identical; service removal, repair or runtime reachability is not inferred.

## Scene-view offset interface and policy

[The view-offset comparison](original-modern-view-offset.md) identifies a new Modern EDX mode, changed fallback offsets and a gated fixed-view update. Its complete function delta is confined to branch policy, while the later x87 transform and two helpers retain identical bytes; numeric/runtime equivalence remains unproven.

## Viewport overlay gate, rectangles and added quads

[The viewport overlay comparison](original-modern-view-overlay.md) maps the narrower bit gate, moved rectangle operands and added fixed-colour shapes. The rectangle producer is now traced to a distinct extent-correction helper and two update calls. Its source initialization distinguishes a width-based covering frame from physical and fitted rectangles, with explicit zero-flag examples. The comparison also retains the complete 143-byte delta envelope: the Modern-range count of138 excludes five bytes belonging to an original CALL operand, so it is not a complete original-instruction diff.

Its resource follow-up separates optional gear-labelled records from primary dash.qfs tiles, and follows the expanded rectangle through retained tile-coordinate construction to vertex submission. The complete1360-byte tile builder is identical; source rectangles, assets and changed conversion helpers remain separate dependencies. MP160-008 has partial static support: ordinary widths640..2560 produce0..3 extra extent units, but this is neither a global cap nor verified pixel coverage/seam removal.

## Viewport resize input and admission

[The paired resize comparison](original-modern-frame-resize.md) traces held-action +1/−1 callers, the narrower Modern bit gate and its added refresh-on-skip path. The complete adjustment helper is retained unchanged. The [Frame Size list/selector follow-up](original-modern-frame-setting.md) now closes the setting association and two-to-four-choice expansion, making MP160-004 partial; its advertised camera-shift effect and introduction date remain unverified.

## Pause-title coordinate adjustment

[The pause-title asset comparison](original-modern-pause-title.md) verifies a five-unit authored upward move with shared X/alignment, while recording omitted legacy fields separately. This partially supports MP100-050; screen pixels, improved alignment and historical introduction remain unverified.

Version 1.5.3 replaces the original movie-volume default of 127 with the low seven bits of menu music volume. The value feeds the stereo levels written to an active mixer record. Sample scaling and audible playback remain unverified. [Movie volume evidence](original-modern-movie-volume.md#mixer-path-comparison-across-the-153-change)

The [idle movie controller comparison](original-modern-idle-movie.md) traces NoMovies through the availability mask, application activation through timer reset, and the changed movie-selection order and table type.

The [movie screenshot comparison](original-modern-movie-screenshots.md) separates unchanged movie-stop logic from the changed screenshot consumer and handled Print Screen hook path.

The [official DX7 mode-admission follow-up](original-modern-dx7-mode-admission.md) locates minimum640×480 checks in a packaged driver, with original-driver and exact-size depth-policy limits stated.

The same final-package audit now pins descriptor ownership and its environment reader: DX7-prefixed values take precedence over THRASH-prefixed values, including descriptor signature/version overrides. This explains concrete about-query side effects; it does not establish historical driver changes without a justified older counterpart.

The [current comparison-document link audit](evidence/validation/comparison-document-links.json) records file hashes and checks relative file targets and plain ATX heading anchors. Its parser limitations are explicit; external URLs and rendered Markdown are not validated. Reproduce with `python3 analysis/scripts/audit_comparison_document_links.py`.

The [colour-control dispatch comparison](original-modern-colour-control.md) retains complete counterpart bodies and separates removed release-action sound requests from the still-unverified padding claim.

The [cursor-position comparison](original-modern-cursor-position.md) identifies new Boolean return contracts, narrower field reads and adopted sound wrappers in space freed by the HSV handler. Replay-specific attribution remains open.

The [replay-list cursor follow-up](original-modern-replay-list-cursor.md) ties the official replay control to its selection-list callback and documents the60-unit Y correction and shared-tail retargeting.

The early DX8 intro issue has a conditional explanation in the retained code. In 1.1.0 and 1.2.0 the DX8 lock export reports token 6 for the checked 32-bit formats, the game records that as depth 32, and the movie raster fallback accepts only depths 15 and 16. Actual format selection and use of the fallback at title playback remain unverified. The 1.2.0 preference for a 16-bit 640×480 catalog row is a separate DX6 policy. [Movie and DX8 trace](original-modern-idle-movie.md#historical-movie-option-spelling-and-the-early-title-gate) · [DX6 mode policy](original-modern-display-modes.md#early120-dx6-mode-policies-and-the640-by480-caveat)

The [title-delay comparison](original-modern-title-delay.md) maps IntroSplashTime’s0..10-second consumer, zero-skip behavior and changed clock policy, separately from movie admission.

The [startup requirements comparison](original-modern-startup-requirements.md) maps changed memory arithmetic and desktop-depth admission, plus removed original corruption/resource diagnostics, DirectDraw capability and installation/media gates. It distinguishes removed callers from retained directory/file-enumeration helpers and records their capacity, shared-state and API-failure limits. These additional code findings have no assigned release-note ID.

The [night-lighting comparison](original-modern-night-lighting.md) isolates an expanded context admission gate, unchanged lighting tail and retained scratch-allocation limitation; mirror attribution remains unresolved.

See also [track-chain detail selection](original-modern-track-detail.md): mirror quality policy, classifier interface changes and removed next-block classification.

See also [indexed-texture loading progress](original-modern-texture-progress.md): changed stage progress budget and retained cancellation limits.

See also [input-worker lifecycle](original-modern-input-worker.md): relocated callback, sentinel-controlled exit and changed shutdown synchronization.

See also [window-key translation](original-modern-window-key.md): table-driven mappings, Num Lock gate and keypad-separator handling.

See also [car-list rendering aliases](original-modern-car-alias.md): expanded name matching at two list-renderer call sites.

Earlier catalog reconciliation linked mirror admission/track-selector and Num Lock translation findings as **Partial**. The [car-class display chain](original-modern-car-alias.md#alias-expansion-reaches-localized-car-class-text) now has partial static support, including localized text identity; visible output remains unverified. The [subsequent historical1.5.1/1.5.2 comparison](original-modern-track-detail.md#historical-v152-improvement-second-record-source-selection) now supplies partial support for the specific rear-view improvement; rendered benefit remains unverified. Input-worker lifecycle, discarded next-block classification, progress budgets and screenshot file policies remain separately documented code findings; they are not forced into unrelated release-note bullets.

The [logo loader and animation investigation](original-modern-frontend-page.md#original-loader-counterpart-one-named-image-becomes-metadata-driven-output) now pairs original `logo.qfs` loading with Modern `logos.qfs`, decodes official tables, and traces model filtering, metadata access, draw fields and index initialization. Its conditional last-record fall-through and reload-state boundaries remain static findings requiring further validation.

The [renderer state comparison](original-modern-state14.md) records the gate history for states 14 and 15. Modern 1.5.0–1.6.0 skips enabled state 14 input zero and requests 500 for disabled stale state. Final 1.6.1 requests 500 for enabled input zero and uses the existing reset helper for disabled stale state. The state 15 setter differs from the original only in 1.0.0–1.1.0, when it uses the driver-class mask. These findings establish local cache writes and requests. Backend effects remain untested.

Modern 1.4.0 adds Shift-sensitive Tab routing, calls the four dialog handlers directly, adds cursor and result-3 sound requests, and preserves prefilled IP addresses and player names on the first accepted character. The three inspected edit callers retain their original text limits. The inspected connection notice gains a second line with the Escape instruction in the same release. Live input, sound and cancellation remain untested. [Dialog input evidence](original-modern-dialog-input.md)

Modern 1.0.0 and 1.6.0 each adjust four horizontal texture-coordinate arguments for the dialog quads. The shared quad builder, partial-clipping path and inspected Glide conversion retain their original bytes. The visible texture-sampling effect remains untested. [Dialog rendering evidence](original-modern-dialog-input.md#four-renderer-float-arguments-receive-small-adjustments)

Modern 1.4.0 consolidates dropdown sound requests and moves the Enter-opening sound after cursor positioning. A 1.5.0 call retarget follows the frontend volume change. [Dropdown input comparison](original-modern-dropdown-input.md#release-boundary-for-the-shared-sound-tail)

The [droplist count follow-up](original-modern-common-menu-buttons.md#droplist-effective-count-signed-word-minimum) corrects the overlapping stack-read interpretation: the handler compares the signed low WORD of the actual list count with the authored limit. Within0..32767 this is a minimum, shared by both executable baselines. This handler belongs to droplist; the nine cascade authored increases require separate callback/field tracing. Populated lists, active instance selection and rendered row counts remain unverified.

The [complete expanded-list layout comparison](original-modern-common-menu-buttons.md#complete-layout-helper-difference-coverage) accounts for every changed byte in the379-byte helper: a narrower mode3/name selector, width padding5→15, and count extent5→2. The resulting width contribution can increase or decrease, depending on the list name; no universal wider-menu claim follows.

The [additional track-policy caller comparison](original-modern-car-alias.md#other-consumers-start-from-different-original-policies) distinguishes two further transitions: one original caller already accepts both track-list names and gains a mode gate; another gains a name gate. A common Modern helper therefore replaces different original policies, rather than introducing the same alias change everywhere.

The [measurement-wrapper comparison](original-modern-car-alias.md#width-dependency-removes-an-intermediate-integer-conversion) identifies an additional x87 conversion-boundary change: original integerizes the `004d1000` result inside `004d1430`; Modern returns it directly. Its shared-global policy also changes from forcing1 to increment/decrement. This is a local menu-width dependency, not proof of a whole-game precision policy.

The [numeric-scale anchoring follow-up](original-modern-numeric-scale.md#right-anchor-helper-changes-its-x87-return-contract) verifies an x87 return-ownership change: original anchoring helper discards the draw advance; Modern returns it and the inspected HUD-scale caller explicitly pops it. This is an ABI/stack-effect difference in addition to layout arithmetic.

The [complete list-renderer comparison](original-modern-car-alias.md#complete-renderer-difference-coverage-at-004634d0) now accounts for all36 changed bytes in its2,316-byte body: the track-policy selector and two car-alias CALL retargetings. This closes local byte-difference coverage without claiming identical drawing dependencies or runtime output.

The [widget registration correction](original-modern-common-menu-buttons.md#type-registration-separates-cascade-and-droplist-consumers) identifies the inspected renderer/input/layout callbacks as droplist type1dh. The nine authored cap increases are cascades type11h, requiring separate callback tracing. Their apparent linkage through matching list names was insufficient and has been corrected.

The [cascade-specific follow-up](original-modern-common-menu-buttons.md#cascade-cap-reaches-its-own-effective-count-and-layout-fields) now traces type11h callbacks and the correct cap0x54→effective0x56→layout-extent chain. The nine authored increases have a registered local consumer; list population, active assets and visible row counts remain unverified. This evidence is separate from the droplist chain corrected above.

The [cascade input comparison](original-modern-common-menu-buttons.md#cascade-input-changes-beyond-the-cap-calculation) covers changed bytes across the handler envelope, including reordered opening sound, merged close paths and navigation sound/action-code changes. The higher dispatcher meaning and audible result remain unresolved.

The [menu dispatcher follow-up](original-modern-common-menu-buttons.md#dispatcher-consumes-result2-and-normalizes-it-to0) connects registered input slots directly to construction records and verifies result2 as “skip generic navigation, then return0”. It also identifies Modern’s PUSHAD/POPAD return-slot convention. Other changed branches and upstream admission remain open.

The [complete slideshow refresh comparison](original-modern-slideshow-navigation.md#complete-refresh-envelope-and-persistent-resource-slots) identifies three creator calls routed through persistent WORD slots, alongside the deferred-update protocol. The wrapper and reset are traced; full resource lifetime, index admission and allocation savings remain unverified.

The [complete cascade-renderer comparison](original-modern-car-alias.md#complete-cascade-renderer-and-one-unit-text-argument-change) accounts for its1,556-byte body and identifies an additional one-unit text coordinate argument change on one path, alongside the track-policy selector. Physical-pixel placement and historical attribution remain unverified.

The [geometry-color admission comparison](original-modern-geometry-color-admission.md) identifies an additional context1 gate admitted at Rear View Detail High only, distinct from the High/Medium lighting gate. All envelope differences are confined to admission/prologue/early-return code; context producers and the rendered effect remain unresolved.

The [shape-conversion comparison](original-modern-shape-conversion.md) accounts for the cached renderer descriptor, removed null fallback and unchanged conversion suffix at `004d37a0`.

The [shell-open wrapper comparison](original-modern-shell-open.md) records the removed module-handle query and null owner argument; the [music-selection report](original-modern-music-selection.md#override-wrappers-follow-the-shifted-fixed-choice-index) records both retained override wrappers’ setting-index adjustment.

The [mouse-cursor callback comparison](original-modern-mouse-cursor.md) distinguishes conditional cursor hiding, removed display-count calls and the result-pointer stack-slot anomaly.

The [sound-bank language comparison](original-modern-sound-bank-language.md) accounts for five cached-selector reads and the removed language-indexed path switch across three loading functions.

The [grouped effect-renderer comparison](original-modern-effect-renderer-masks.md) verifies eleven one-byte `40h`→`50h` mask expansions, with complete unchanged surrounding function envelopes.

The [texture-loading follow-up](original-modern-texture-loading-followup.md) verifies cached/removed descriptor queries and four redistributed progress milestones in three complete function envelopes.

The [async-read wait comparison](original-modern-async-wait.md) verifies an added shared flag/event notification before the retained alertable polling loop.

The [car-profile comparison](original-modern-car-profile.md) records the changed base-path source, removed literal directory append and removed file-time rejection branch.

The [music-worker cleanup comparison](original-modern-music-worker-cleanup.md) verifies replacement of forced termination plus close with direct handle closure at one shutdown tail.

The [controller comparison](original-modern-deadzone-sliders.md) separates three release changes. Most Modern builds refresh 15 frontend cache slots instead of 16, with 1.3.0 briefly reverting to 16. The controller initializer, enumeration routine and device query retain the separate sixteen-slot setup and sweep. Version 1.5.0 changes dead-zone row numbering and removes a widget flag-update block. Version 1.5.3 removes explicit truncation from device-value writeback, while the [two-axis caption path](original-modern-slider-percentage.md#display-and-device-writeback-use-different-conversions) retains a truncation call. These are static findings. Actual device counts, displayed values and driver behavior remain untested.

The [car-registry comparison](original-modern-car-registry-flags.md) verifies removal of Ferrari/Mercedes flag assignment and a changed copy-source getter; the Hot Pursuit claim has partial static support.

The [environment-grid comparison](original-modern-environment-grid.md) accounts for the revised context/detail admission, expanded renderer mask and changed vector argument.

The [small conversion-helper contracts](original-modern-small-conversion-helpers.md) document ASCII copy pointer/count outputs, the wide-character API wrapper and current-rounding-mode float conversion; original functional counterparts remain unresolved.

The [raster-session comparison](original-modern-raster-session.md) accounts for removed cleanup publication/callbacks and the shortened inactive shutdown branch, including its original remote tail.

The [small-entry follow-up](original-modern-small-entry-followup.md) accounts for a shortened no-op, vehicle-loading progress inputs (including changed referenced data), duplicate-choice helper boundaries, three Modern wrappers and the application-wrapper call retarget. Original counterparts and runtime effects remain explicit unknowns.

The [removed DDE code comparison](original-modern-removed-dde.md) identifies original browser URL-command construction under a large Modern NOP span, while distinguishing retained DDE imports, unrelated Modern address reuse and unresolved original reachability.

The [force-feedback menu comparison](original-modern-force-menu-layout.md) verifies the complete initializer: Modern delegates the local Credits policy and removes six conditional widget-layout blocks while retaining value/callback setup. Device and visible behavior remain untested.

The [HUD-settings policy comparison](original-modern-hud-settings-policy.md) verifies the complete initializer and its four-way-to-two-way list selection, shared policy delegation and zeroed third list. Widget flags, lifecycle and visible behavior remain qualified.

The [reconstruction-baseline sample comparison](original-modern-reconstruction-baselines.md) verifies all three selected reference bodies across original/official/local executables, the leaf’s29 relocation sites,104 tyre-table bytes and retained oracle identity. This supports bounded evidence reuse, not game-facing equivalence.

The [local DLL candidate inventory](original-modern-dll-candidates.md) pins distinct game-root/setup renderers, shared THRASH export surfaces and static imports. Local sound matches the packaged member. The author-hosted reference DLLs provide the comparison baselines below. Pristine retail provenance remains open.

The [x87 status-observer inventory](original-modern-x87-observers.md) adds a complete linear-decoding candidate index and bounded special-case analysis, separately from arithmetic precision and storage sizes. It identifies reader-address differences without treating them as independently established features or proof of runtime compatibility.

The [unlisted control-component callback](original-modern-control-component-keys.md) explains all52 differing bytes in uncovered interval `00464fca..004654c0`: halved step deltas, finite component cancellation for token0020h, and a raw return-code change2→0. The InteriorBx registry/menu binding and selected-entry dispatcher normalization are established: both raw0020h paths expose0 through that dispatcher. Rendered behavior, other indirect callers and release attribution remain unverified.

The [music-setting request comparison](original-modern-music-start.md#setting-change-requests-publish-the-pending-flag-earlier-and-on-both-branches) identifies an additional pending-flag change at00438260: Modern publishes before both changed-setting requests, while original publishes after only the first. This is verified local ordering; audible outcome and final helper-modified state remain untested.

The [audio-slider rounding comparison](original-modern-music-start.md#five-audio-slider-callbacks-remove-explicit-truncation) verifies five complete callbacks with seven removed truncation calls. Scale127.0 and integer destinations remain, but Modern’s final FISTP follows ambient rounding; integer equality and audible effects are not assumed.

The [track-length formatting comparison](original-modern-track-length-text.md) identifies a selector/global rewrite and localized-unit consolidation at004565d6: two pointer tables remain with decimal commas changed to dots in the second table, a third is zeroed, and the hard-coded km paths are replaced by language lookup. Official unit labels and first-profile/default linkage are verified, giving MP140-032 partial static support; live bank selection, rendered output and introduction remain unverified.

The [existing-window startup warning comparison](original-modern-startup-requirements.md#removed-existing-window-warning-and-embedded-table) pairs the retained FindWindowA detector with Modern’s relocated caller and common fatal warning helper: text, flags and exit routing change. The old116-byte zero/data/table region becomes NOPs; that replacement does not remove instance detection.

The [window-key translator comparison](original-modern-window-key.md) identifies a branch-tree-to-table rewrite, toggle-gated keypad mappings and an added raw6ch mapping. Complete bodies and data tables are retained; EDX reuse across GetKeyState is an explicit provider dependency, and runtime key delivery remains untested.

MP150-028 still needs a pinned Motor City Online driver to verify the claimed DX7 lineage. MP140-060 needs controlled loading measurements tied to a specific mechanism. The observed loading-budget changes alone leave the speed claim unresolved.

<!-- BEGIN GENERATED MODERN CHANGE LIST -->
## Complete release-note change list

Current catalog labels: **13 Claimed, 62 Static, 215 Partial, 0 Unresolved**. These are evidence labels, not a completion percentage.

This first-reference index includes all **290 release-note entries across 12 releases**, grouped newest first. Descriptions below reproduce the full source bullets, including vendor claims; they are not all independently verified differences between the supplied original and final Modern executables. Historical fixes, reversals, DLLs, assets and configuration changes are included. This is a release-history inventory, not an exhaustive inventory of undocumented binary changes.

Use the stable IDs when choosing original or Modern behaviour for a reconstructed C module. An executable comparison can guide reconstruction of original behaviour; it does not supply the original source code. The [detailed catalog](modern-patch-change-catalog.md) retains source line numbers, categories, evidence links and qualifications. **Static** means bounded static support, **Partial** means only part of the claim is supported, **Unresolved** includes historical claims needing other releases, and **Claimed** means vendor-only. None of these labels establishes runtime equivalence.

Generated from the hash-pinned English README and the catalog by `python3 analysis/scripts/update_change_list_appendix.py`. Refresh after catalog status changes; do not edit this generated section manually.

### Version 1.6.1 (2016-10-28)

| ID | Reported change | Review |
|---|---|---|
| MP161-001 | Fixed the problem with Texel Alignment in the DX6, DX7 and DX8 renderers, so everything looks sharp, like when Glide3x is used. | Static |
| MP161-002 | DX8 supports fog effect. Thanks to Verok for investigation. | Partial |
| MP161-003 | The DX7 graphical glitches like the black polygon near the Old Church were workarounded. | Partial |
| MP161-004 | DX7 doesn't output 640×480×16 if this mode isn't supported. Also it returns sorted list of resolutions now. | Static |
| MP161-005 | A small optimization of texture loading. The thrash_about isn't called when it is not really needed. | Partial |
| MP161-006 | More strict checking of validity of a thrash driver (a renderer). | Static |
| MP161-007 | New error messages for some problematic situations: too long path to the root directory (it has not to be longer than 210 characters); thrash driver not found. | Static |
| MP161-008 | DirectDrawLagFix was renamed to DisableMaxWindowedMode in the thrash.ini files. It is disabled by default now. | Partial |
| MP161-009 | A new DirectDraw compatibility flag NoDwmOffForPrimaryLock was added to the thrash.ini files. | Partial |
| MP161-010 | The game asks a renderer if it supports the fog effect. DX5 and SoftTri always report that they do not support the fog effect. | Partial |
| MP161-011 | Refactoring of the video mode init code. Video mode restore function will not be called twice at exit. | Partial |

### Version 1.6.0 (2016-09-22)

| ID | Reported change | Review |
|---|---|---|
| MP160-001 | Automatic View Angle (FOV H+ mode). | Static |
| MP160-002 | More accurate vertical view angle. | Partial |
| MP160-003 | Camera doesn't shift down when frame is wide (to match the FOV H+ better), the horizon is always in the middle of the screen. | Partial |
| MP160-004 | Frame Size setting was extended to be able to return this camera shift. | Partial |
| MP160-005 | Proportions of the image in the mirror are the same regardless of the aspect ratio of the selected resolution. | Partial |
| MP160-006 | Size of the borders and map points are calculated based on the vertical resolution. | Partial |
| MP160-007 | More accurate positions for the following HUD elements: Rear View Mirror, Cop Detector, Analog Speedometer and Tachometer. | Partial |
| MP160-008 | Cabin image in “In Car” view now rendered 0-3 pixels wider (depending on the resolution) for get rid of chinks on the edges of screen. | Partial |
| MP160-009 | Ferrari, Lister and Spectre logos were added to the flying logos animation in the menu. | Partial |
| MP160-010 | Ford, HSV, Lister and Spectre logos will not be used in the animation if these addon cars aren't installed. | Partial |
| MP160-011 | When gameplay loading is aborted using Esc key, "Aborted" string will be displayed for 200ms (it was just a frame before). | Partial |
| MP160-012 | FPU always uses extended precision for all calculations. | Static |
| MP160-013 | The game checks if proper version of language files is used. | Static |
| MP160-014 | dgVoodoo v2.5.3 (Napalm). | Static |

### Version 1.5.3 (2016-05-03)

| ID | Reported change | Review |
|---|---|---|
| MP153-001 | Fixed a bug of the original game which was a cause of different volume of the race music each race. | Partial |
| MP153-002 | Fixed a bug of the original game which was a cause of ignoring of the latest Rock track and all Techno tracks when Random race music is choosed. | Partial |
| MP153-003 | Added two additional random race music modes: Random (Rock) and Random (Techno). | Static |
| MP153-004 | Added two additional random menu music modes: Random (Fast) and Random (Slow). Fast: Romulus 3, Triton, Pi. Slow: Minotaur, Whipped, Whacked. | Static |
| MP153-005 | Random race music actually works as a playlist (each race a new track). It prevents from repeating same music tracks frequently. | Partial |
| MP153-006 | Prevented double music fading in the audio settings when user presses Race button. | Partial |
| MP153-007 | Fixed a regression of the v1.5.2 which was a cause of problems with windowed mode of the nGlide. | Partial |
| MP153-008 | Fixed a regression of the v1.5.1 in the fallback code for the unupdated language files. | Static |
| MP153-009 | Menu music volume will be used for the movies. | Partial |
| MP153-010 | Proper handling of the case when EAX was presented in the system and choosed by user, but for some reason had become unavailable. | Partial |
| MP153-011 | Sound Volume and Dead Zone slider values are rounded correctly. | Partial |
| MP153-012 | More accurate time measure function is used (timeGetTime instead of GetTickCount). | Static |
| MP153-013 | HSV and Ford logos from the LOGO2.QFS aren't used in the menu animation if there is no cars from the Australian Edition. | Partial |
| MP153-014 | Fixed a problem which was a cause of the inability to start the game on some systems. | Claimed |

### Version 1.5.2 (2016-04-10)

| ID | Reported change | Review |
|---|---|---|
| MP152-001 | Better Rear View Detail setting. Light from the car headlights and cop flashers will be rendered even on Medium value of this setting. View Distance and Car Detail in the Rear View Mirror now depends on Rear View Detail also. So, if you have performance problems with High level of the Rear View Detail setting, just use Medium. It have to be much more usable now. | Partial |
| MP152-002 | Better compatibility with the Thrash API v107 according to fog. So, the DX7 renderer can render fog in the NFS3 now. | Partial |
| MP152-003 | Fixed a bug which was a cause of config reset after loading of ghost files from the other versions of the NFS3. | Static |
| MP152-004 | Fixed a bug which was a cause of using player name from the loaded ghost file instead of the current player name. | Static |
| MP152-005 | Step size for the Alpha Intensity and sound volume sliders is 5%. | Partial |

### Version 1.5.1 (2016-03-25)

| ID | Reported change | Review |
|---|---|---|
| MP151-001 | “Rear View Camera” setting which allows to lock the rear view camera in the car. It greatly increases visibility and reduces the blind spot when the current main camera is not “In Car”. | Partial |
| MP151-002 | Fixed a bug which had allowed to save duplicated cameras when the user presses "Race", "Credits", or "Exit game" buttons instead of the "Done" button. | Partial |
| MP151-003 | Experimental ini setting AllowHugeTextures which enables huge texture (512×512, 1024×1024, and 2048×2048) support for track elements and cars during gameplay. Useful for the game modding. | Static |
| MP151-004 | Fixed a small bug in the DX5, DX6, and SoftTri renderers in the thrash_lockwindow function. | Partial |
| MP151-005 | Fixed mistakes in new strings in German, Spanish and French languages. Thanks Gonzalo's and Kirill Diduk for hints. | Partial |

### Version 1.5.0 (2016-03-20)

| ID | Reported change | Review |
|---|---|---|
| MP150-001 | No more non-rotating wheels in the rear view mirror and in the split screen mode (when Car Detail is High). | Partial |
| MP150-002 | Rear View Mirror can display clouds, lightnings, and light from the headlights of cars and from the flashers of cops. | Partial |
| MP150-003 | Rear View Mirror can use better 3D models of the track, so the problem with the holes in the objects (displayed in the mirror) is solved now. | Partial |
| MP150-004 | “Rear View Mirror” detail setting. Low is equivalent to the original; Medium is for better track 3D model and view distance; High is for the best track 3D model, clouds, lightnings, and light from the car headlights and cop flashers rendering. | Partial |
| MP150-005 | Better proportions of the objects in the rear view mirror. | Partial |
| MP150-006 | Fixed direction of the camera of the rear view mirror. The horizon is on the middle of the mirror now (for a better view). | Partial |
| MP150-007 | Fixed a small horizon glitch at the edge of a screen when the wide view angle is enabled. | Partial |
| MP150-008 | An ability to enable or disable the fog effect directly from the graphics settings menu. | Partial |
| MP150-009 | An ability to set volume of menu sounds separately from the volume of the ingame special effects. | Static |
| MP150-010 | No more "Render_GetTm() raM out of raN" error for high poly cars. Corresponding buffer is increased from 0.8 MiB to 8 MiB. | Partial |
| MP150-011 | 512×512, 1024×1024 and 2048×2048 textures support in the voodoo2a.dll. Support of such textures was introduced in the 3dfx Voodoo 4 and 5. | Partial |
| MP150-012 | The limit of texture size for track elements was expanded from 128×128 to 256×256 pixels in this release. | Partial |
| MP150-013 | Support of the big 512×512 and 1024×1024 textures for cars and track elements still available only in beta versions of the patch. | Claimed |
| MP150-014 | Smooth edges of the cop/player points on the map. | Partial |
| MP150-015 | Gear numbers are right-aligned now, like the digital speedometer. | Partial |
| MP150-016 | Gear numbers use smaller font if there is not enough space for them. | Partial |
| MP150-017 | Opponents List and Speeds List have standard bevel when SoftTri is used (as it was for other renderers). | Partial |
| MP150-018 | An ability to enter digits from the Num Pad when Num Lock is on. | Partial |
| MP150-019 | Commas are treated as dots when parsing an IP address. | Static |
| MP150-020 | HUD preview in the settings now arranged well. | Partial |
| MP150-021 | Volume and Alpha sliders display own value (in percents). | Partial |
| MP150-022 | Logos from the LOGO2.QFS (if it exists) are used for animation in the menu (together with logos from the LOGO.QFS). Original version of the game have this file, but it is unused. | Static |
| MP150-023 | Animated logos of automobile manufacturers are disappearing more smoothly. | Partial |
| MP150-024 | Fixed rendering piority errors for the top dropdown lists in the the “Location” and “Opponents” menus. | Partial |
| MP150-025 | “Car Showcase” subtitle and “Compare All Cars” subtitle are displayed using the same font as the “Race Results” subtitle. | Partial |
| MP150-026 | Other insignificant improvements. | Claimed |
| MP150-027 | DX7 renderer is included into this patch. Just for a collection :) | Static |
| MP150-028 | Based on the dx7z.dll from the Motor City Online. | Claimed |
| MP150-029 | Dithering is disabled by default. | Partial |
| MP150-030 | Resolutions under 640×480 are hidden. | Partial |
| MP150-031 | Gameplay loading animation takes into account time of preliminary synchronization of a network game. | Partial |
| MP150-032 | IntroSplashTime ini setting, which allows you to set duration of the intro splash image. | Static |
| MP150-033 | Fixed a problem with discolored light from the taillights in the menu when DX6 renderer is used and fog support is enabled. | Claimed |
| MP150-034 | Fixed a bug which cause a crash when using the screenshoter feature on Windows XP. | Partial |
| MP150-035 | The game doesn't change resolution to 640×480 when “exit to system” is used during the gameplay, so closing the game is faster in this case. | Partial |
| MP150-036 | Updated version of nGlide with fixes according to the NFS3 is included. | Partial |
| MP150-037 | dgVoodoo v2.5.1 (Napalm). | Static |
| MP150-038 | Fixed a bug in the SoftTri renderer. Now it outputs all available resolutions. | Partial |
| MP150-039 | DX8 renderer outputs 16-bit resolutions also. However, it still can't play movies at all. | Partial |
| MP150-040 | nfs3.exe sorts resolutions that it gets from the renderer. Refactoring of the graphics initialization and resolution choosing code. | Static |
| MP150-041 | If ini file with the same name as a executable file name (e.g. nfs3test.ini for nfs3test.exe) is not found, nfs3.ini will be used. | Static |
| MP150-042 | Hide16bitModes ini setting which hides 16 bit resolutions if similar 32 bit resolutions are available. | Static |
| MP150-043 | Use32bitModeInMenu ini setting which enables 32-bit video mode for the menu. However movies can't be played in 32-bit video modes. | Partial |
| MP150-044 | All renderers can use any DLL wrappers from the own subdirectories on the Windows XP SP1+. | Partial |
| MP150-045 | DDRAW.DLL is removed from imports of the nfs3.exe and voodoo2a.dll. | Static |

### Version 1.4.0 (2016-02-16)

| ID | Reported change | Review |
|---|---|---|
| MP140-001 | TCP port 9803 is used by default, because original port 1030 often is occupied by Windows, so a network game can't start. | Static |
| MP140-002 | You can change the port in the “TCP connection” menu. You can choose between 1030 (legacy) и 9803 (modern). Every player have to use the same value! | Static |
| MP140-003 | You can specify a port after “:” symbol when joining IP game. If not specified, a value from the previous dialog will be used. | Static |
| MP140-004 | When you're trying to open TCP multiplayer game menu, “The port is already occupied” error message will be shown if needed port is occupied by other application. | Partial |
| MP140-005 | You can join to other's game even when the same port on your system is occupied. Original game doesn't allow to do this. | Partial |
| MP140-006 | For compatibility with the original NFS3 use 1030, but it is not recommended because this port often is occupied by Windows. | Partial |
| MP140-007 | Don't allows to send empty chat messages. | Static |
| MP140-008 | Tab and Shift+Tab can be used to switch between controls of the menu. | Static |
| MP140-009 | Tab, Shift+Tab, and Esc work even when multiplayer chat is in the focus, so you can switch focus to another control without using your mouse (original game doesn't allow it). | Static |
| MP140-010 | All menu sounds have same volume. | Partial |
| MP140-011 | Consistent sounds for the mini dialogs when using the keyboard. | Partial |
| MP140-012 | Consistent sounds for the top dropdown lists when using the keyboard (the same as for general dropdown lists). | Partial |
| MP140-013 | A car color dropdown list uses consistent (with other controls) sounds and has a normal padding. | Partial |
| MP140-014 | List of replays works correctly using keyboard (fixed an invalid positioning of the mouse cursor). Also it uses consistent sounds (like others). | Partial |
| MP140-015 | Fixed errors of element switching order (when keyboard is used). | Partial |
| MP140-016 | 3D view of a car interior can be stopped using Space key. Arrow keys change rotating speed more smoothly now. | Partial |
| MP140-017 | Options button is placed near Exit button on the first menu screen (Game Setup). | Partial |
| MP140-018 | “Connect Players”, “Connect IPX” and “View Car Interior” menu screens also have standard set of buttons (Exit and Options). | Partial |
| MP140-019 | This set of buttons don't disappear in the Options when they are opened directy from the race results screen. | Partial |
| MP140-020 | This set of buttons is smart: when user opens Options from the first screen without choosing game mode, the Race button are hidden. | Partial |
| MP140-021 | Drop down list of cars displays the class of the current car not only for the 1st player, but also for the 2nd player. | Partial |
| MP140-022 | You can use Left and Right keys to switch slides in the car slideshow and in the credits (inclusive 3D panoramas of the developers). | Partial |
| MP140-023 | Noticeable “More...” button in the credits (opens the 3D panoramas of the developers). | Partial |
| MP140-024 | Credits page with the 3D panoramas of the developers has same controls, as general credits (with Back and Next buttons). | Partial |
| MP140-025 | Increased quantity of visible elements in some long drop down lists (resolution list, car lists). | Partial |
| MP140-026 | Fixed unaligned paddings of the all drop down lists. | Partial |
| MP140-027 | “Reset To Defaults” button in the Controllers menu was shifted one position down. | Partial |
| MP140-028 | “Predefined Keys”, “View Car Interior”, “Load”, and “IPX connection” are aligned well. | Partial |
| MP140-029 | NoMovie ini setting also disables demo movies on menu idle. | Partial |
| MP140-030 | Demo movies aren't starting when the game is minimized in the menu mode (useful for the nGlide driver). | Partial |
| MP140-031 | If demo video files are removed, the game doesn't try to play them. | Partial |
| MP140-032 | Length of a track in the track info is displayed in units, which is choosed in the HUD of the 1st player. | Partial |
| MP140-033 | “Wide Screen” setting was renamed to “2:1 Field of View”, just to avoid ambiguity. | Partial |
| MP140-034 | The top dropdown with the player type selection is always displayed in the HUD settings. | Partial |
| MP140-035 | Fixed bug, when previous text was lost on first key press when entering player name or IP address. | Partial |
| MP140-036 | A hint about an ability to abort using Esc button in the “Connecting...” window. | Partial |
| MP140-037 | Refactoring of the Voodoo thrash driver. 32bpp support for 3dfx Voodoo 4 or 5 was added. | Partial |
| MP140-038 | DX6 thrash driver outputs 16bpp resolutions and sorts them. | Partial |
| MP140-039 | DX5 thrash driver outputs 16bpp resolutions, limit of resolutions count is expanded from 30 to 100. | Partial |
| MP140-040 | Refactoring of the thrash driver initialization code. | Partial |
| MP140-041 | No more hardcoded environment variables for the 3dfx Voodoo. | Partial |
| MP140-042 | Instead of this the game sets environment variables from the [ENV] section of the current thrash.ini file. | Partial |
| MP140-043 | The nGlide uses general voodoo2a.dll now, its settings can be changed using the [ENV] section of the thrash.ini. | Partial |
| MP140-044 | Added separate Glide3x thrash driver for using on the real 3dfx Voodoo hardware. | Partial |
| MP140-045 | VideoDriver ini setting was renamed to ThrashDriver (original name). Filenames of all thrash drivers also were renamed using original format. | Static |
| MP140-046 | Included glide3x.dll from the gGlide v1.05. | Partial |
| MP140-047 | Included glide3x.dll from the dgVoodoo v2.5.1 (Napalm, WIP16). | Partial |
| MP140-048 | Uses Print Screen key instead of inconvenient combination Alt+P. | Static |
| MP140-049 | Does one screenshot per second when Print Screen is held for long time instead of hundreds of screnshots without delays. | Static |
| MP140-050 | Saves screenshots in the BMP format (instead of rare TGA). | Partial |
| MP140-051 | Better quality of 16bpp screenshots (original code converts RGB565 to RGB555 because of limitation of the TGA). | Static |
| MP140-052 | Smaller files for 32bpp screenshots because BMP allows to drop alpha channel, so the result is stored as 24bpp. | Static |
| MP140-053 | Ability to save screenshots in the PNG or JPG formats (use ScreenshoterFormat ini setting). | Static |
| MP140-054 | Saves screenshots to the screenshots subdirectory instead of the Desktop directory. | Static |
| MP140-055 | Remembers last screenshot number. If you would like to reset this counter, just empty screenshots directory. | Partial |
| MP140-056 | Makes shutter sound while screenshoting. | Static |
| MP140-057 | Saving a screenshot file was moved to a separate thread, so the game have to freeze for less time while the screenshot is taking. | Static |
| MP140-058 | Ability of making screenshots of the gameplay loading screen. | Partial |
| MP140-059 | Screenshoting doesn't stop intro movie. | Partial |
| MP140-060 | Super quick gameplay loading on modern systems (thanks Zeus for a hint). | Claimed |
| MP140-061 | LoadingSplashTime ini setting for slowing down gameplay loading, set desired time in seconds or 0 to disable this feature (and get maximum possible speed). | Static |
| MP140-062 | If this “splash” is enabled, it can be skipped just by pressing any key (but Esc aborts loading). | Static |
| MP140-063 | The View Angle setting allows to enable wider view angle, which is useful for the widescreen resolutions. New set of options: Narrow, Normal (former Wide), Wide. | Partial |
| MP140-064 | It is possible to show rear view mirror when viewing replays (using F7). | Partial |
| MP140-065 | Autimatic creation of empty directories for saving game data. | Static |
| MP140-066 | Working directory is set automatically to the directory of the exe file. | Static |
| MP140-067 | Useless RemoteOnly ini setting was removed. | Partial |
| MP140-068 | The KeyboardHook ini setting was replaced by the PreventMinimize. Now it works on Windows NT also. | Partial |
| MP140-069 | Better code for the system cursor hiding, as result the cursor isn't hidden in the standard system menu of the window. | Partial |
| MP140-070 | Language files with text strings are included, so the patch is compatible with rare prerelease version of the game now. | Static |
| MP140-071 | Opponent Name HUD element was moved to the top of screen, just under the rear view mirror. | Partial |
| MP140-072 | Reset HUD just after installation of this patch over the original version of NFS3. | Partial |
| MP140-073 | Zoom of cop's minimap will be the same as zoom of racer's minimap (by default, can be changed). | Partial |
| MP140-074 | i586 and newer are recommended. The game displays a warning for older systems. | Static |
| MP140-075 | nfs3.exe has an application manifest now. | Static |

### Version 1.3.1 (2015-07-14)

| ID | Reported change | Review |
|---|---|---|
| MP131-001 | DirectDrawLagFix is readed from a thrash.ini of according driver, not from the nfs3.ini. So, this setting isn't applied for drivers that doesn't require it. This option is useful only for drivers that use DirectX 5/6/7 on Windows 8+. | Static |
| MP131-002 | A small optimization in the voodoo2.dll and nglide.dll: grGlideInit and grGlideShutdown functions aren't called when display mode is changing. | Partial |
| MP131-003 | Windows 98/Me support was returned. | Partial |
| MP131-004 | If you choose the biggest available resolution, when resolutions list is changed (e.g. when you are using external display with notebook), the biggest resolution will be choosed automatically from the new list. | Partial |
| MP131-005 | KEY_READ access right is used instead of KEY_ALL_ACCESS for reading path to desktop from the registry for saving a screenshot (Alt+P). | Static |

### Version 1.3.0 (2015-06-22)

| ID | Reported change | Review |
|---|---|---|
| MP130-001 | Hangs on multicore systems were completely fixed, so you don't have to use SingleProcAffinity kludge now. The game works much smoother without this kludge (expecially with nGlide and dgVoodoo drivers). | Partial |
| MP130-002 | Unexpected game termination at the end of gameplay loading was fixed. (Thanks Zeus for help with debugging.) | Partial |
| MP130-003 | Multiplayer game bug were fixed. It had been introduced by the first version of this patch. (Thanks Ivan_83 for testing.) | Partial |
| MP130-004 | HUD was updated a little. | Partial |
| MP130-005 | The Wide Screen setting has no any relation to proper widescreen support, so its location next to the Resolution setting is confusing. This is why this setting was moved from the Graphics to the Advanced Graphics settings. Now it's placed near the View Angle setting because it is more logical. The View Distance setting was moved to freed space in the Graphics settings. | Partial |
| MP130-006 | Menu subitems in the Controller and in the Connect menus aligned vertically like in the other menus. | Partial |
| MP130-007 | nGlide is updated to version 1.04.3. Now you can safely minimize and restore NFS3. (Thanks Zeus for it.) | Partial |

### Version 1.2.0 (2015-06-10)

| ID | Reported change | Review |
|---|---|---|
| MP120-001 | If ini file hasn't some setting, program tries to read environment variable with name like SECTION_SETTINGNAME, e.g. for setting NoMovie in the [NFS3] section environment variable name will be NFS3_NOMOVIE. If environment also isn't present default value will be used. | Static |
| MP120-002 | Fixed a bug according to race type autoselection in the race selection dialog (Hot Pursuit and Tournament were mixed up). | Partial |
| MP120-003 | Mercedes and Ferrari cars aren't locked in the Hot Pursuit mode. It seems that it had been done because of licensing restrictions. Thanks to Manticore for a hint. | Partial |
| MP120-004 | Structure of thrash video drivers was changed. All drivers stored in “drivers” directory. Every driver has own subdirectory with name which is used in VideoDriver ini setting. Inside this subdirectory have to be dll file of the driver and file thrash.ini with information about this driver (File and Type are required fields, type may be null, d3d, voodoo, or software). This change allows to save several different Glide API emulators to neighbour directories and use them when needed. | Partial |
| MP120-005 | Some thrash driver capabilities could be set in thrash.ini: FogSupport and LightBeams. For example, it allows to override hardcoded values and allow to use fog for d3d thrash driver (if this driver supports it). It allows to use fog in the dx6 thrash driver from NFS4/3DSETUP. | Partial |
| MP120-006 | Thrash driver is loaded only once. | Partial |
| MP120-007 | When game can't init thrash driver error message box is displayed. In the original version there was no error reporting. | Partial |
| MP120-008 | Resolutions count limit was extended up to 100. | Partial |
| MP120-009 | Fixed a bug of the first release of this patch: returning to the main setup menu instead of a menu of a current game mode. | Partial |
| MP120-010 | Added an ini setting DirectDrawLagFix which fixes performance problems of DirectX 5/6/7 in Windows 8+ via enabling “DXPrimaryEmulation -DisableMaxWindowedMode” compatibility mode (enabled by default). | Partial |
| MP120-011 | Added an ini setting KeyboardHook which allows to disable keyboard hook that has been used by the game for blocking Win key and keystrokes like Ctrl+Esc, but this code doesn't work in Windows 7+ so it is better to disable it (disabled by default). | Static |
| MP120-012 | Slightly better multilanguage support. When language directory is absent in the ./GameData/Audio/Speech/ directory the game doesn't crash and uses sound files from the English subdirectory. Also Swedish language can use own speech sounds (original game uses English sounds for it) now. The name of the language directory have to be Swedish, and the one-letter code in file names is W. | Partial |
| MP120-013 | config.dat was moved to its original destination (./FeData/Config/) for preserving settings of original NFS3 when updating. However, graphics settings are reset to their defaults in this case (because format is changed a little). | Static |
| MP120-014 | Based on the 3dsetup/d3da.dll from the NFS4, supports fog effect in the NFS3. | Claimed |
| MP120-015 | Fixed a bug according to non-working fog effect on modern systems. (Thanks Dege for debugging this driver and much valuable information about Direct 3D.) | Claimed |
| MP120-016 | Fixed a crash when system supports too many texture formats. (Also thanks Dege.) | Partial |
| MP120-017 | Resolutions count limit was extended up to 100. | Partial |
| MP120-018 | The driver hides resolutions with height lower than 480 pixels now. | Partial |
| MP120-019 | 640×480 always reported as 16-bit because intro movie doesn't works in 32-bit mode. Other resolutions are reported as 32-bit if they are available. | Partial |
| MP120-020 | Firstly file glide3x.dll is searched in the same directory from where voodoo2.dll is loaded, then it is searched in current directory, and then in system directory. This change allows to save several different Glide API emulators to neighbour directories and use them when needed. | Partial |
| MP120-021 | Thrash driver voodoo2.dll distributed with two different Glide API emulators: nGlide and dgVoodoo. You have to choose nglide or dgvoodoo instead of voodoo2 in the VideoDriver ini setting. | Static |
| MP120-022 | If you would like to play NFS3 on the real 3dfx Voodoo or 3dfx Voodoo 2 hardware, create new subdirectory with name voodoo2 in the drivers directory, copy into this subdirectory thrash.ini and voodoo2.dll from the dgvoodoo subdirectory, set VideoDriver ini setting to voodoo2. | Partial |
| MP120-023 | glide3x.dll is loaded only once. | Partial |
| MP120-024 | Resolutions count limit was extended up to 100. | Partial |
| MP120-025 | It's a slightly changed version of voodoo2.dll with special code for the nGlide wrapper. It's created to prevent unwanted using global settings of nGlide. | Partial |
| MP120-026 | This is done by setting NGLIDE_* environment variables before glide3x.dll loading. Every setting is gotten from the [NGLIDE] section of according thrash.ini file. Each setting of this section is formatted like NGLIDE_SETTINGNAME and used as name of an environment variable. Names of settings and their formats can be found at the official nGlide forum: http://www.zeus-software.com/forum/viewtopic.php?f=9&t=796 | Static |
| MP120-027 | If you would like to use global nGlide settings, just remove [NGLIDE] section in the ./drivers/nglide/thrash.ini file. | Partial |
| MP120-028 | Bundled with nGlide v1.04.2 (this version also fixes possible problems with projected headlights). | Partial |

### Version 1.1.0 (2015-05-22)

| ID | Reported change | Review |
|---|---|---|
| MP110-001 | VideoDriver ini setting now accepts a name of a driver file, not one of the predefined values. Thus, you can put several thrash video drivers of the same type in the game's directory and switch between them with a simple changing of the ini setting, without renaming files. It is important to understand that the game uses drivers in different ways depending on the type. The type of driver is determined by the first letter of the name of the driver file (d — d3d; v — voodoo; s — software; the rest — none). | Partial |
| MP110-002 | VideoDeviceId ini setting became a part of VideoDriver. If it is necessary to specify device number, just put “@” and device number just after the driver name (e.g. dx8@0). | Partial |
| MP110-003 | -voodoo2, -d3d and -softtri command line arguments are replaced by one universal -driver=. This argument has the same format as VideoDriver ini setting. | Static |
| MP110-004 | Improved validation of thrash video drivers. | Partial |
| MP110-005 | Original dx5.dll not always works on modern operating systems (e.g. Windows 8.1). That's why dx8.dll was created. | Claimed |
| MP110-006 | Based on the dx8z.dll from the Motor City Online (uses DirectX 8). | Claimed |
| MP110-007 | The driver hides resolutions lower than 640×480 pixels. | Partial |
| MP110-008 | The driver reports resolutions in a slightly different order. | Partial |
| MP110-009 | The problem with ugly 16-bit menu was fixed by using 32-bit mode. | Partial |
| MP110-010 | The problem with non-working video still not solved. It's recommended to disable the intro video by the NoMovie ini setting. | Partial |
| MP110-011 | Renamed from voodoo2a.dll to voodoo2.dll. | Partial |
| MP110-012 | Always reports that all resolutios are 16-bit even when nGlide is used. Otherwise making screenshots by pressing Alt+P will not work because in low-level all Glide resolutions are still 16-bit modes from the game's side. | Partial |
| MP110-013 | Renamed from d3da.dll to dx5.dll similar to dx8.dll, because it uses DirectX 5. | Partial |
| MP110-014 | Renamed from softtria.dll to softtri.dll. | Partial |

### Version 1.0.0 (2015-05-17)

| ID | Reported change | Review |
|---|---|---|
| MP100-001 | All resolutions with aspect ratio from 5:4 to 16:9 (inclusive 4:3 and 16:10) are supported. | Partial |
| MP100-002 | All objects will be properly scaled for every aspect ratio and you will see them in correct proportions. | Partial |
| MP100-003 | There is no unreasonable limits for maximum resolution anymore (e.g. for D3D it was 800×600), you can use almost every resolution which is supported by your system (e.g. 1920×1200). | Partial |
| MP100-004 | Font size is choosed on the basis of screen height, not screen width. It prevents from choosing too big font for widescreen resolutions. | Partial |
| MP100-005 | HUD will be completely recalculated with the purpose of different aspect ratio support when resolution is changed in settings. Besides the result looks more accurate than original one even on 4:3 resolutions. Files ./GameData/DashHud/*.POS are unnecessary now and can be removed. | Partial |
| MP100-006 | HUD borders was reduced twice to look better on modern huge resolutions. Without this change they look too fat. | Partial |
| MP100-007 | Compact cop's speeds table. Now it looks like the standard opponents list. | Partial |
| MP100-008 | As a whole positions of all HUD elements were adjusted a little to look better on all supported resolutions. | Partial |
| MP100-009 | Resolutions list limit was extended from 20 to 50. | Partial |
| MP100-010 | The games uses the best possible graphics settings by default when it detects that the game is runned on the modern computer. | Partial |
| MP100-011 | On first run game tries to choose gameplay resolution nearest to current Windows default resolution. | Partial |
| MP100-012 | New “High” car detail level. New quality of graphics for cars other than 1st player. There is no non-rotating wheels and disappearing side-view mirrors! Also the game uses twice better textures for all cars. Even traffic cars looks twice better. Also it fixes unfairness when 2nd player's car has worse graphics. Old “High” car detail is “Medium” now, old “Medium” is “Low” now, old “Low” was removed. Warning! You have to restart the game when you've changed car detail level to see full effect because the game loads textures only once when loading gameplay. | Partial |
| MP100-013 | Much better “Full” view distance level. Now it also affects rear view mirror (in “Far” and “Full” levels). | Partial |
| MP100-014 | View distance in “Full” level renders farther in splitscreen and night driving modes, the same as in singleplayer day driving mode. | Partial |
| MP100-015 | “Alpha Intensity” setting works for Voodoo2 mode now. Cars look too shining without it. | Partial |
| MP100-016 | A little better rendering of an image when loading gameplay. An attempt to improve quality of scaling of this image. | Partial |
| MP100-017 | An attempt to get rid of glitch lines near some sprites (e.g. in exit dialog near NFS logo). | Claimed |
| MP100-018 | Cabin image in “In Car” view now rendered for a pixel bigger in every dimensions for get rid of chinks on the edges of screen. | Partial |
| MP100-019 | Because of fixed hardware detection bug quality of the starting movie will be much better (in comparison to original version) on modern computers. | Partial |
| MP100-020 | The game reads system settings from ini file now. No more registry! Name of the ini file have to be exactly like the name of game's exe file, but with *.ini extension. For example, for nfs3.exe it have to be nfs3.ini. | Partial |
| MP100-021 | The game automatically binds own process to one core for avoiding hang, so there is no more reasons to install any SDB compatibility files to run this game. This behaviour might be disabled, see SingleProcAffinity setting in ini file. | Partial |
| MP100-022 | The game doesn't require file install.win which was created by NFS3 installation utility. All settings which were in this file were moved to ini file (Language and RemoteOnly options). | Partial |
| MP100-023 | You can choose thrash video driver from ini file, simply set VideoDriver setting to D3D, Voodoo2, or SoftTri. You can set device number in VideoDeviceId setting (but it affects only D3D mode, as in original version of NFS3). | Partial |
| MP100-024 | You can disable all intro movies by NoMovie setting in ini file. | Partial |
| MP100-025 | Suppressing of displaying Windows Error Reporting dialog on fatal errors is disabled by default. So if something go wrong you will know about it. But you can enable suppressing of error reporting via NoErrorReporting setting in the ini file. | Static |
| MP100-026 | Internal heap memory limit was extended from 16 to 32 MiB. It have to solve “Out of memory” problem on some rare cases. Also you can control it by OwnHeapLimitMb ini setting (it may be from 16 to 512). | Static |
| MP100-027 | Bugfix for situation when you are cancelled editing audio setting, Engine Volume wasn't restored and set to maximum value, and Sound Effects also sometimes wasn't restored to original value. | Partial |
| MP100-028 | Fixes for hardware detection function. Original game by mistake tries to simplify intro video graphics for modern computers because internal benchmark thinks that it is 166MHz processor (signed integer, result of benchmark too big and it is treated as negative). This benchmark was replaced to cpuid which sees processor family (i586/i686 or newer), support of MMX/SSE/SSE2, and in result calculates class of processor which is used by game for choosing default settings and deciding which level of video quality user will see. | Partial |
| MP100-029 | Bugfix for error when game says that on your HDD is less than 1 MiB is free which is not true. | Partial |
| MP100-030 | Use km/h for speedometers by default. | Partial |
| MP100-031 | Two camera views: Heli Cam and In Car (you can restore original set in camera settings). | Partial |
| MP100-032 | Mini map has 1x scaling for cops and 3x for racers by default. | Partial |
| MP100-033 | Opponent list is displayed by default in splitscreen mode (instead of opponent name which looked a little confusing). | Partial |
| MP100-034 | “Romulus 3” is used by default for menu soundtrack (but you can change it in audio settings). | Partial |
| MP100-035 | New icon in variants from 16×16 to 256×256 pixels. Old icon also available and you can set it for your shortcut in properties. | Static |
| MP100-036 | Smooth loading indication. Original game does almost nothing between 58% and 100%. | Partial |
| MP100-037 | Original game makes a copy of music file when loading gameplay, maybe to solve problem with slow CD-ROMs in 90's. Now game plays gameplay music directly from source file. It saves a little time and 10 MiB of resource of your SSD on every gameplay start. | Partial |
| MP100-038 | Num Lock, Caps Lock и Scroll Lock aren't turned off automatically on every game start. | Static |
| MP100-039 | The game doesn't requires CD anymore. | Partial |
| MP100-040 | The game doesn't try to revert focus every time when it was loosed because it might be a cause of impossibility to kill game process in some situations when the game continuously steals the focus from Task Manager. | Partial |
| MP100-041 | Smart installation checking (it checks existance of some critical game data directories). | Partial |
| MP100-042 | Some error message boxes were fixed a little. All errors have “error” icon, all warnings have “warning” icon, all fatal errors are displayed with one button “Ok”, not “Ok” and “Cancel” where both buttons do same thing. | Partial |
| MP100-043 | Information about all unworked debug arguments were hidden in command line help dialog (you can run it with -h argument). | Static |
| MP100-044 | Game's config was moved from ./fedata/config/config.dat to root directory (you can delete ./fedata/config/). | Partial |
| MP100-045 | The game doesn't removes config.dat, player1.spc, and player2.spc files when exe file is updated. | Static |
| MP100-046 | The game doesn't resets video settings when video driver is changed. | Partial |
| MP100-047 | “About” slide was added to Credits. | Partial |
| MP100-048 | Cone Stats and Tuturial Icon widgets are hidden in HUD editor for cops because these widgets can't be used in this mode. | Partial |
| MP100-049 | Buggy background animation in graphics settings and opponents choosing screens were fixed. | Partial |
| MP100-050 | Title in pause menu is more aligned now. In original version of the game it was a little misplaced. | Partial |
| MP100-051 | Flying brands effect added to all slides without large amount of text for consistency. For example, in original version this effect is present on main singleplayer game screen, but it is absent on main splitscreen game screen. | Partial |
| MP100-052 | On the first menu screen irrelevant link to Need For Speed website was replaced to “Credits...” button. Really, you can't find any mention about NFS3 on this website for 10 years or even more. | Partial |
| MP100-053 | In choose car menu “Download car...” button is hidden because it doesn't work properly anymore. | Partial |
| MP100-054 | Yellow rect which indicates current player in HUD settings screen doesn't overlaps other controls. | Partial |
| MP100-055 | Standard bottom set of buttons was added to camera settings screen. | Partial |
| MP100-056 | Based on voodoo2a.dll from the Future Cop L.A.P.D. game. It seems that it is a slightly updated NFS3 driver which uses Glide3x API instead of Glide2x API. So it seems that these drivers are highly compatible and all special effects are present. Original voodoo2a.dll from NFS3 uses Glide 2x API which doesn't have ability do detect supported resolutions. Official update of this file which uses Glide 3x API is based on NFS4 and it seems that it lacks fog effect. So it doesn't fit us. | Claimed |
| MP100-057 | Added support of huge Glide resolutions with ability to use Z-buffer. Now list of supported Glide resolutions are: 640×480, 800×600, 960×720, 1024×768, 1280×1024, 1600×1200. Widescreen resolutions aren't possible with standard Glide API. This list is used when extended Glide API isn't supported. | Partial |
| MP100-058 | Jointly with the author of nGlide wrapper we are extended Glide API to support all possible resolutions. So if voodoo2a.dll detects that this extended Glide API is supported then it displays all possible resolutions (inclusive widescreen ones). | Partial |
| MP100-059 | nGlide 1.04.1 with support of extended API is included in this archive. | Static |
| MP100-060 | If you would like to use other Glide wrapper with support of all resolutions, please write to author of this wrapper a suggestion to add support of extended resolutions Glide API. This extension is easy to implement and it should not take a long time. | Claimed |
| MP100-061 | Based on the original d3da.dll from NFS3 (works on DirectX 5). Newer versions of this driver not fully compatible with NFS3 and may be a cause of graphical glitches like huge black polygon near Old Church in Hometown. | Partial |
| MP100-062 | The driver hides resolutions with height lower than 480 pixels now. It frees space in the list for modern resolutions. | Partial |
| MP100-063 | The driver works in 32-bit mode if it is available in the system. It improves quality of dust or splashes from wheels. | Partial |
| MP100-064 | 640×480 always reported as 16-bit. Original title movie doesn't works in 32-bit mode. | Partial |
| MP100-065 | Light beams effect now works in D3D mode. In original version this effect available in Voodoo2 mode only. | Partial |
| MP100-066 | Based on the original softtria.dll from NFS3. Newer versions of this driver render worse image or crash. | Partial |
| MP100-067 | The driver reports only 16-bit resolutions now. Original version was reported that 32-bit resolutions are supported, but it isn't true. This driver can't work in 32-bit modes. | Partial |

<!-- END GENERATED MODERN CHANGE LIST -->


## Historical three-driver lockwindow failure handling

The [1.5.0→1.5.1 comparison](original-modern-lockwindow-history.md) identifies a shared mechanism behind MP151-004: DX5, DX6 and SoftTri add a callback0 request on their inspected nonzero surface-lock-result paths. The preceding paths request callback1; DX5/DX6 introduce guarded adapters. The [same-archive EXE callback](original-modern-lockwindow-history.md#exe-callback-table-identifies-critical-section-enter-and-leave) identifies critical-section enter/leave; full registration/lifetime and actual bug/runtime effects remain unresolved, so this is partial support rather than a verified whole feature. These are historical Modern driver pairs, not new original/final EXE differences.


The [four-EXE correspondence check](original-modern-lockwindow-history.md#correspondence-with-supplied-original-and-official-final-exes) now confirms that the selected callback table, registration witness and critical-section setup/callback bodies also match the supplied original and official final EXEs. The historical repair is in the driver failure path using retained EXE synchronization code; full lifetime/runtime qualification and DLL provenance limits remain explicit.


## Historical1.5.1 localization changes

The [complete six-language asset comparison](original-modern-localization-151.md) identifies all changed existing indices and five appended entries in each table. French changes `Champ de vision` to `Champ de vue`; all languages remap the old1932 `km` entry and add rear-view labels. Other shared German/Spanish wording is unchanged, so the advertised corrections are only partly explained. Exact bytes/indices and consumer/encoding limits are documented; this is packaged-asset evidence, not rendered UI or an EXE-code change.


## Historical Frame Size expansion boundary

The [direct1.5.3→1.6.0 descriptor/asset comparison](original-modern-frame-setting.md#direct153-to160-expansion-boundary) now dates the two-to-four Frame Size expansion with matched English labels and unchanged selector storage. This is distinct from1.5.1's earlier Full-label retargeting. Saved ordinal compatibility, complete historical geometry behaviour and rendered shifts remain unverified.


## Historical nGlide windowed-mode regression: bounded component evidence

The [1.5.2→1.5.3 package comparison](original-modern-nglide-window-history.md) finds an identical nGlide provider and INI, while the adapter differs in seven PE-header bytes only. Import/IAT-directory metadata changes are documented rather than dismissed as padding. Their role in the advertised windowed-mode repair, and any EXE-side changes, remain unresolved. This is partial package evidence, not a reproduced fix.


The [three-release predecessor check](original-modern-nglide-window-history.md#predecessor151-separates-refactor-introduction-from-a-simple-revert) further shows that1.5.2 introduces the inspected sizing branch in a replacement mode body;1.5.3 removes it. The1.5.1/1.5.2 adapter files match exactly, distinguishing the later header edits from a simple metadata revert. This remains a static regression candidate, not observed recovery.


## Historical dgVoodoo bundled-version update

The [matched package identity comparison](original-modern-dgvoodoo-version-history.md) verifies the dgVoodoo wrapper/setup2.51→2.53 update between1.5.3 and1.6.0, while adapter/INI remain byte-identical and binary config changes. Product metadata supports the narrow bundled-version claim; it does not establish provider code semantics, upstream authentication or runtime compatibility.


## Historical DX7 missing-display environment argument

The [DX7 wrapper comparison](original-modern-dx7-mode-admission.md#missing-display-environment-stops-forwarding-saved-ecx) finds that1.6.0 forwards saved entryECX when THRASH_DISPLAY is absent, while1.6.1 forwards0; both reach an identical complete selection consumer. A local flag write is also omitted. These are verified display-selection differences, not an established explanation of the separately advertised black-polygon workaround.


## Historical DX7 clip-record maximum-depth candidate

The [paired clip-export comparison](original-modern-dx7-viewport-depth.md) identifies the only two differing bytes in its complete150-byte body: a binary32 bound changes1−1/65536→1.0. Record layout and vtable slot match the SDK viewport maximum-depth interface. This is a rendering-state candidate for the separately advertised black-polygon workaround, with object/device/symptom attribution still unverified; it is not an x87 precision-control change.

## DX7 viewport device producer follow-up

The [viewport-depth audit](original-modern-dx7-viewport-depth.md#device-producer-identifies-the-receiving-interface) now pins identical paired QueryInterface and CreateDevice witnesses. The exact IID identifies IDirect3D7; its factory output identifies IDirect3DDevice7 in`60058d9c` on a successful selected path, supporting SetViewport at+34h. Object lifetime, other writers, call admission and Old Church symptom attribution remain unverified. MP161-003 remains partial; catalog counts unchanged. No target execution or database changes.

## Historical network comma parser boundary

The [endpoint follow-up](original-modern-network-endpoints.md#historical-comma-normalization-and-exact-suffix-grammar) verifies1.4.0→1.5.0 adds the ten-byte comma-to-period branch and that final retains the complete61-byte body. Identical shared converters/classification tables resolve whitespace, prefix parsing and wrapping port acceptance; examples remain static derivations. MP150-019 advances vendor-only→bounded-static, giving125/49/114/2 catalog labels. Provider/UI acceptance and cross-version race compatibility remain untested; no target execution or database writes.

## Car Detail and historical wheel-related policy

The [vehicle-detail follow-up](original-modern-vehicle-dispatch.md#car-detail-binding-and-historical-high-budget-bypass) binds Car Detail0/1/2 to High/Medium/Low, links the [threshold remap](#playback-geometry-detail-thresholds) and dates the High-budget bypass plus two per-object wheel-tick reads to1.4.0→1.5.0. Final retains a mirror-detail exception to that bypass. Complete classifier, budget and selected render bodies remain equal across the four pinned EXEs. MP100-012 and MP150-001 advance vendor-only→partial; counts123/49/116/2. Actual wheel motion, texture quality and sole-cause attribution remain unverified; no target execution or database mutation.

## Historical EXE mode-menu capacity and label consumers

The [capacity history](original-modern-display-modes.md#historical-exe-capacity-expands-from51-to101-local-entries) verifies 20 in the original, 51 in 1.0.0–1.1.0 and 101 in 1.2.0–1.6.1, alongside matching cleared label banks, inclusive dynamic-label ranges, descriptor pointers and record-label accessors. Headlines50/100 are not exact local limits. MP100-009 advances vendor-only→partial; MP120-008’s historical mechanism boundary is now verified. Provider ceilings, complete storage/UI lifetime and actual displays remain unverified. No target execution or database changes.

## Historical optional LOGO2 producer and draw consumer

The [two-image follow-up](original-modern-frontend-page.md#historical-logo2-loading-and-two-image-draw-selection) verifies1.4.0→1.5.0 adds an optional logo2.qfs attempt after primary success, publishes0/6/8, and selects the second uploaded identifier through the retained records’ fourth DWORD. Primary failure prevents the second attempt. Count/identifier address roles change; final uses the separately audited logos.qfs metadata path. MP150-022 advances vendor-only→bounded-static; counts121/50/117/2. Historical image contents, actual uploads/animation and later consolidation remain unverified; no target execution or database mutation.

## Named default graphics policy

The [default-policy follow-up](original-modern-resolution-defaults.md#named-graphics-defaults-and-the-limits-of-automatic-high-settings) binds eight tier-table destinations through descriptor labels, verifies effective-tier ECX preservation across mode calls and records score5’s renderer-dependent choices. Maximum-score High/Full defaults remain conditional on renderer bits and selected-mode overrides; fog receives record EAX rather than the ninth table. MP100-010 advances vendor-only→partial; counts120/50/118/2. The [release table comparison](original-modern-resolution-defaults.md#graphics-default-table-changes-in-100-140-and-150) verifies the earliest retained top-tier view-distance change in 1.0.0. Actual settings, full initialization lifetime and visual quality remain unverified.

## Audio Cancel volume-source correction

The [paired Cancel follow-up](original-modern-frontend-sound.md#audio-cancel-restores-the-block-without-the-original-cache-overwrite) verifies identical64-byte snapshot instructions and matching audio callbacks, then isolates original’s conditional overwrite from separately saved caches after block restoration. Final retains the configured Engine Volume/Sound Effects block values locally. MP100-027 advances vendor-only→partial; counts119/50/119/2. The [archived EXE comparison](original-modern-frontend-sound.md#modern-100-already-removes-the-cancel-overwrite) verifies that 1.0.0 already skips the overwrite. Actual flag/cache values, audible behavior and downstream application remain unverified.

The [dialog cleanup comparison](original-modern-vehicle-dispatch.md#frame-finalization-adds-a-snapshot-call-dialog-cleanup-bypasses-one-reset) dates removal of one write to the shared Audio Cancel context field `00559234` to **1.5.0**. The finalizer still calls the dialog-clear routine. The separate [`RemoteOnly` media setting](original-modern-language-table.md#remoteonly-reader-removal-is-dated-131-to-140) was removed in **1.4.0**. Whether the missing reset changes the flag between the Audio Cancel callbacks remains unverified.

## Historical movie-disable key and switch spelling

The [movie-option history](original-modern-idle-movie.md#historical-movie-option-spelling-and-the-early-title-gate) traces early NoMovie INI reads to the retained title-disable bit and verifies1.5.1→1.5.2 renames both INI key and switch to NoMovies/-nomovies with identical setting-branch/mask-builder code. Final’s environment name is plural; the README’s singular example is historical, not a proven alias. MP100-024 advances vendor-only→partial; counts118/50/120/2. All intro paths,1.0.0 introduction, actual configuration and playback remain unverified; no target execution or database mutation.

## CPU-rating overflow and low-class consequence

The [signed-wrap follow-up](original-modern-cpu-tier.md#original-signed-wrapping-can-select-the-lowest-class) links original’s low32 million-scale IMUL to signed default/movie thresholds and records twelve hypothetical arithmetic cases. Negative stored results select the lowest default class/movie selector1 on the admitted paths; repeated wrapping is not monotonic. “166MHz” denotes a class, not a literal reassignment. MP100-028 advances vendor-only→partial; counts117/50/121/2. The [1.0.0 comparison](original-modern-cpu-tier.md#modern-100-already-uses-the-feature-score) verifies the replacement producer and defaults consumer. Calibration inputs, CPU/video outcomes and bypass paths remain qualified.

## Free-space warning arithmetic and retained failures

The [directory/error follow-up](original-modern-startup-requirements.md#directory-and-error-paths-qualify-the-false-free-space-warning-fix) verifies four retained helper bodies, used-buffer length/copy conditions and normal geometry-error return. It connects the previously verified unsigned overflow-aware arithmetic to MP100-029 without claiming the check was removed. Directory return remains unchecked by the caller; actual API outcomes and warnings remain unverified. [Modern 1.0.0 already contains the final overflow-aware disk check](original-modern-startup-requirements.md#modern-100-already-uses-the-overflow-aware-check). Catalog advances that row vendor-only→partial, counts116/50/122/2. No disk, dialog or target execution.

## Fitted reference dimensions reach text scaling

The [text-scale follow-up](original-modern-hud-layout.md#fitted-reference-scales-reach-a-conditional-text-path) connects the changed width/coefficient producer to retained85-byte adapter00451530 and bitmap setter. Wide-branch fitted width is height-derived; backend/font flags and unchanged width-based bitmap paths prevent a universal all-font claim. MP100-004 advances vendor-only→partial; counts115/50/123/2. The [early executable comparison](original-modern-hud-layout.md#the-fitted-text-scale-path-is-already-present-in-100) verifies this wide-branch text-scale route in 1.0.0. Actual glyph sizes, other font routes and reference lifetime remain unverified.

## Police HUD widget claim remains unverified

The [bounded HUD-editor review](original-modern-hud-settings-policy.md#police-cone-stats-and-tutorial-icon-claim-remains-unresolved) binds Tutorial Icon/Cone Stats to preset slots6/7, records nonzero reference/final defaults, and verifies retained pshud initializer/HudItem rectangle-loader/template bytes. These checked routes do not identify the advertised police-only hiding mechanism. At that historical checkpoint MP100-048 stayed vendor-only; the later role-specific asset comparison below supersedes this status. The next question was active item-list construction and slot/role draw/input admission, with archive omission kept separate from installed deletion. No menu or target execution.

## Historical software list-border admission

The [list-bevel comparison](original-modern-hud-layout.md#historical-list-bevel-fix-retargets-the-software-branch) identifies the1.4.0→1.5.0 two-byte JNE retarget at004847bc: software now reaches the eight-quad border enqueue while continuing to skip the separate background quad. Allocation, layout, enqueue/removal and queue helpers bind the actual border bank. MP150-017 advances to partial static support; visible output, Speeds List identity and provider behaviour remain untested. This supersedes the earlier vendor-only assessment without invalidating its two unchanged nearby gates.

## Police editor widget draw linkage remains retained

The [registered editor draw-chain review](original-modern-hud-settings-policy.md#registered-editor-draw-chain-retains-both-widget-cases) binds the HudItem callback to the23-case renderer table and retained Tutorial Icon/Cone Stats arms. Selected role-policy helpers are also unchanged. This narrows MP100-048 to earlier instantiated-item/admission or active-asset evidence; at that checkpoint it remained vendor-only. The subsequent asset comparison below establishes partial package support; no visible hiding result is established. Reuse these checked boundaries rather than repeating the rectangle-loader or draw-case comparison.

## Police editor omission resolved in packaged menu records

The [role-specific menu comparison](original-modern-hud-settings-policy.md#police-only-widget-omission-is-authored-in-the-role-specific-menus) verifies six paired files: Modern removes only the police view’s Tutorial Icon/Cone Stats HudItem IDs, preserving racer items in mixed split-screen menus. Named EXE page registrations and the shared initializer remain retained. MP100-048 advances to partial package/static support, superseding the preceding vendor-only checkpoint; retail-reference provenance, active asset loading and visible acceptance remain unverified.

## Historical top dropdown priority correction

The [Location/Opponents comparison](original-modern-common-menu-buttons.md#location-and-opponents-dropdown-priority-changes-in150) verifies1.4.0→1.5.0 authored top priorities1→0 and Location lower groups0..4→1..5. Named property storage and selected retained draw consumers establish descending priority traversal, putting group0 last. MP150-024 advances to partial support; actual overlap correction, rendering state and installed asset selection remain untested.

## Historical Showcase and Compare subtitle styling

The [subtitle comparison](original-modern-common-menu-buttons.md#showcase-and-compare-subtitles-adopt-the-race-results-text-style) verifies new list-bound text records in1.4.0→1.5.0, paired with cascade notitle0→1. Nine authored style/layout fields match the pre-existing Race Results subtitle. Named EXE property bindings are retained. MP150-025 advances to partial support; actual font-bank identity and visible output remain untested.

## Historical DDRAW import removal verified in both binaries

The [two-member import comparison](original-modern-glide-reference-identity.md#ddraw-import-removal-is-verified-across140-to150-for-both-named-binaries) verifies static DDRAW!DirectDrawCreate removal in both nfs3.exe and the selected Glide voodoo2a.dll at1.4.0→1.5.0, with no migration into historical PE delay imports. Final snapshots corroborate; existing code analysis still proves conditional dynamic DirectDraw use. MP150-045 advances to bounded-static support without a runtime or no-dependency claim.

## Historical menu callback selection contract

The [complete callback-loop comparison](original-modern-common-menu-buttons.md#callback-selection-gains-a-none-check-and-narrower-sum-in140) accounts for all37 differing bytes in its363-byte envelope.1.3.1→1.4.0 adds the100 none-selection check and changes sum width to16 bits before sign extension. The retained query already shares the sentinel policy but keeps32-bit summation. Derived boundary cases and runtime reachability limits are explicit; this independent EXE change is not forced into the later dropdown-priority release note.

## Historical HUD preview coordinate arrangement

The [HUD preview comparison](original-modern-hud-settings-policy.md#hud-preview-authored-coordinates-change-in150) measures13 linked-image coordinate changes in1.4.0→1.5.0, all retained final. Same38 historical linked controls and unchanged moved-image aliases distinguish arrangement from renaming; paired EXE property descriptors bind x/y stores. MP150-020 advances to partial support, with runtime geometry overrides, actual loading and visual quality explicitly unverified.

## Gameplay exit avoids the frontend mode-request block

The [shutdown-route comparison](original-modern-renderer-lifecycle.md#gameplay-exit-skips-frontend-mode-setup-from150) verifies140→150 adds a zero-input gate around frontend mode/640×480 viewport setup, retaining cleanup. Selected accepted-action5→terminal-state1→shutdown-input0 linkage is retained, including ECX preservation through the intervening finalizer. MP150-035 advances to partial support; configured mode selection, actual OS resolution, network mediation and other exits remain qualified.

## Loading budget accounts for preceding setup from150

The [historical timing comparison](original-modern-loading-timing.md#preliminary-setup-elapsed-time-enters-the-budget-in150) verifies140→150 captures an earlier baseline around artwork/input/network preparation and subtracts elapsed from the later progress budget. It also distinguishes clamp order and historical GetTickCount from final timeGetTime. MP150-031 advances to partial support; synchronization success and visible progress remain untested, and elapsed includes other preparation too.

## SoftTri display-mode changes across releases

Modern Patch 1.0.0 is the first retained package to filter SoftTri mode enumeration to 16-bit input. Version 1.5.0 replaces the generic height check with a page-size-based insertion limit tied to the table allocation. The two reserved resolution rows still bypass that limit. Version 1.5.1 adds missing follow-up notifications on lock and page-flip failures. Version 1.6.1 changes the fog command from a successful no-op to an explicit rejection. These dates come from the packaged DLLs. Actual mode lists, rendering and failure recovery remain untested. [SoftTri comparison and reproduction](original-modern-software-reference-pair.md)

## Startup fog check added in 1.6.1

The 1.6.1 common renderer initializer tries mode 4 when the selected profile opts into fog, clears the support flag if the driver returns zero, then sends a disable request. The 1.6.0 initializer already reads the profile flag but lacks those calls at the corresponding site. Final DX5 and SoftTri both return zero for the trial selector. DX8 is the only bundled profile that changed its fog opt-in at that boundary. This supports MP161-010 for the compared startup path. The generic path bypasses the check, and visual rendering remains unverified. [Startup instructions and profile comparison](original-modern-state14.md#support-producer-configuration-opt-in-followed-by-mode-trial)

## Historical DX7 fog opt-in and unchanged driver

The [151/152 package and reader comparison](original-modern-renderer-loading.md#dx7-fog-opt-in-changes-in152-while-its-driver-bytes-remain-identical) verifies FogSupport0→1 for DX7 with a byte-identical110,592-byte driver, unchanged other parsed INI values and retained selected EXE reader/state contracts. The following EXE/provider follow-up extends MP152-002 beyond configuration-only evidence; the complete API107 contract and visible fog remain unresolved.

## Fog mode and enable requests separate in152

The [EXE/provider follow-up](original-modern-renderer-loading.md#fog-formula-setup-separates-from-ordinary-enable-state-in152) resolves the selected mechanism beyond the prior configuration checkpoint:151→152 stops forcing every nonzero effective intersection to4, adds supported-only mode4 setup, and retains scene restore to submit effective1/0. The unchanged DX7 dispatcher distinguishes those payloads. MP152-002 stays partial; full API107 interoperability and rendered fog remain unverified.

## Historical menu fog context and distinct DX6 initializer edit

The [140/150 comparison](original-modern-state14.md#menu-fog-admission-becomes-contextual-at150) verifies parsed support/effective separation, selected menu0 versus in-race1 context writers, new gate-refresh calls and retained selector15h consumption. It also localizes every DX6 code-section difference to an eight-byte initializer edit, without inventing the counter meaning. MP150-033 remains vendor-only because taillight-specific linkage and visible colour repair are unverified.

## DX6 count increment is mode-catalog bookkeeping

The [descriptor/callback follow-up](original-modern-display-modes.md#dx6-public-mode-count-gains-its-leading-slot-in150) resolves the150 DX6 counter edit: about exposes the count at+3c and table base one40-byte record before insertion storage, explaining reportedN→N+1 after enumeration. Retained callback and sorted insertion bodies are captured. The [consumer follow-up](original-modern-display-modes.md#dx6-extra-count-slot-reaches-inclusive-scans-but-can-fail-admission) verifies inclusive scans and conditional rejection of the extra zero row. Leading-slot contents, full-capacity behaviour, external writes and actual mode visibility remain unresolved; this is not a lighting/fog change.

## Historical screenshot depth-local correction

The [worker-width comparison](original-modern-screenshot-pixels.md#historical150-correction-initializes-the-full-depth-local) verifies140 stores only a WORD into a later DWORD stride input;150 initializes the complete depth local and uses full-width tests, retained final. Derived examples expose stale-upper-word stride amplification without executing target instructions. MP150-034 advances to partial support; actual crashes and XP-specific causation remain untested.

## DX6 count consumers and zero-slot admission

The [historical consumer comparison](original-modern-display-modes.md#dx6-extra-count-slot-reaches-inclusive-scans-but-can-fail-admission) verifies inclusive140/150 scans and150 flag-first rejection. Under an explicit fresh-clear/insertion-only premise, the extra slot is zero/rejected forN<100; atN100 that proof stops at the arena boundary. Nearest fallback1 and direct/same-current switching remain distinct contracts. No runtime safety or missing-last-mode claim is inferred.


## Vehicle-effect code is retained across the taillight-fix boundary

The [four-build comparison](original-modern-state14.md#selected-vehicle-effect-bodies-remain-unchanged) verifies5,567 bytes across eight selected vehicle-effect/rendering bodies are identical in the supplied original,140,150 and official final EXEs. Six direct calls to the tagged-effect helper are decoded within these bodies. This narrows where to look for MP150-033: changed state/inputs or other code, rather than edits inside these ranges. It does not prove the menu taillight repair or visual equivalence.


## DX6 provider branch behind contextual fog gating

The [selector15h comparison](original-modern-state14.md#dx6-provider-distinguishes-the-menu-gate-payloads) connects the140/150 menu effective4→0 change to distinct unchanged DX6 raw-state requests: payload4 requests1Ch=1 plus parameters, while0 requests1Ch=0. Provider success and the actual taillight draw/colour remain unverified; MP150-033 is still vendor-only.


## DX6 quad attribute flag is unchanged by menu4-to0 policy

The [quad follow-up](original-modern-state14.md#dx6-quad-attribute-copying-is-not-switched-by-payload4-versus0) verifies four retained per-vertex flag checks. Both selector15h payload4 and0 clear that flag, selecting the same source+14h attribute copy if it remains unchanged. Their raw device-state requests differ; a newly disabled CPU-side vertex rewrite is not the established mechanism. Actual taillight inputs and visible repair remain unverified.


## Setup Credits-to-Options chronology verified in retained assets

The [four-package menu audit](original-modern-setup-website.md#early-credits-route-and140-options-replacement-are-present-in-assets) finds explicit Credits text/codelink/nextmenu in1.1.0 and1.3.1, replaced by Options in1.4.0 and retained final. This closes the intermediate authored-route gap behind MP100-052/MP140-017. The retained 1.0.0 package also ships the authored Credits route. Historical callback activation and visible placement remain unverified. Both catalog entries remain partial.


## Screenshot counter has a configuration serialization route

The [extent audit](original-modern-screenshot-feedback.md#counter-belongs-to-the-saved-configuration-block) places counter006fd1e0 at config offset16A0h within the20F0h save/load block. The save body's explicit temporary clear targets1860h instead. This establishes a conditional persistence mechanism beyond process-local collision skipping; actual I/O, save timing, resets and cross-launch results remain unverified. MP140-055 remains partial.


## Screenshot saved-counter change dated to131-to140

The [historical pair](original-modern-screenshot-feedback.md#saved-counter-mechanism-appears-at131-to140-boundary) verifies the counter moves from005600f8 outside the config block to006fd1e0 inside it, becomes atomic, and adopts the four-digit/extension filename format. The selected config save-copy/request suffix is unchanged. This dates the mechanism supporting MP140-055 without claiming a successful cross-launch test.


## DX7 bundling verified at140-to150 boundary

The [archive comparison](original-modern-renderer-loading.md#dx7-provider-is-added-to-the150-package) verifies150 adds the configured i386 DX7 provider and INI under a directory absent in140. MP150-027 advances to bounded-static package support. Source ancestry, dithering policy, installed selection and device/rendering success remain separate; catalog labels now82 vendor-only/54 bounded-static/152 partial/2 unresolved.


## DX7 dithering claim now has a concrete request witness

The [150 provider/SDK audit](original-modern-renderer-loading.md#dx7-contains-an-explicit-dithering-disable-request) verifies an explicit DITHERENABLE0 request through the selected IDirect3DDevice7 object, plus a selector5 alternative request branch. MP150-029 advances vendor-only→partial. Enclosing setup reachability, complete default/reset lifetime, later overrides and actual output remain unverified; current labels are81 vendor-only/54 bounded-static/153 partial/2 unresolved.


## DX7 dithering-disable initializer path traced

The [initializer follow-up](original-modern-renderer-loading.md#disable-request-is-on-the-checked-initializers-normal-path) identifies entry6000a490 and direct call60009ec0. Seven forward prefix branches converge before the disable request, so it is reached if preceding calls return normally. Parent/export admission, later overrides and device output remain open; MP150-029 remains partial.


## DX7 mode interface connects to dithering initialization

The [call-chain follow-up](original-modern-renderer-loading.md#mode-export-contains-the-selected-setup-call-chain) verifies direct edges from exported60003750 through60002850 and60009680 to initializer6000a490. This resolves the missing export connection at call-graph scope. It does not establish all branch admission conditions, successful setup or later state lifetime; the dithering claim stays partial.


## DX7 dithering selector payload contract resolved

The [dispatcher follow-up](original-modern-renderer-loading.md#selector5-normalizes-its-payload-against-a-verified-zero) verifies selector5 payload0 requests dithering off and nonzero requests on. The preceding dispatcher preserves its initialized EDX0 up to this branch. Actual EXE callers and post-setup state lifetime remain unresolved; the provider's ability to enable dithering is not proof the game does so.


## Connection Esc hint traced to a new two-line notice helper

The [131/140 caller comparison](original-modern-network-port-menu.md#connecting-notice-gains-an-explicit-esc-hint-in140) verifies the Connecting path replaces its notice call with a helper resolving text12 plus hint11. All six140 language assets are bounded/hashed, and the44-byte helper matches final. MP140-036 advances vendor-only→partial; visible output and actual cancellation remain untested. Current labels are80 vendor-only/54 bounded-static/154 partial/2 unresolved.


## 140 Field-of-View label maps to the retained widescreen setting

The [label/binding comparison](original-modern-frame-setting.md#140-field-of-view-wording-retains-the-earlier-setting-interface) verifies140 English2:1 Field of View labels with unchanged131/140 descriptor, storage, symbolic bindings and Off/On choice IDs. MP140-033 advances vendor-only→partial; prior English wording, complete consumer equivalence and rendered UI remain unverified. Current labels are79 vendor-only/54 bounded-static/155 partial/2 unresolved.


## Map-point smoothing has a bounded shape-payload candidate

The [HUD asset/code audit](original-modern-hud-layout.md#map-marker-smoothing-has-an-asset-level-candidate) links the unchanged140/150 marker draw chain to shape1555. The150 package adds HUD98; versus a pinned local backup, only its32×32 pixel payload differs, adding116 intermediate highest-byte pixels. This is consistent with softened alpha edges, but backup provenance, complete conversion/blending and visible police/player points remain unverified. MP150-014 advances to partial; current labels are78 vendor-only/54 bounded-static/156 partial/2 unresolved.


## Map-marker alpha interpretation corroborated by game code

The [pixel-format follow-up](original-modern-hud-layout.md#game-side-pixel-format-corroborates-the-alpha-interpretation) verifies type7Dh maps to32-bit pixels, a built-in producer writes that format with packed colour/high-byteff, and a separate compositor uses the high byte for transparency/blending. This strengthens the alpha-coverage interpretation of the HUD asset change without proving the actual map texture's complete renderer path or visible smoothing.


## HUD top-selector availability gains a historical mechanism

The [131/140 policy/asset comparison](original-modern-hud-settings-policy.md#hud-selector-policy-simplifies-at131-to140) verifies removal of the all-three-suppressed branch, local list publication on both session arms and removal of one legacy droplist. Selected retained-control fields and old list arrays remain unchanged. MP140-034 advances to partial; initial flags, other dispatch and visible availability remain unverified. That earlier catalog snapshot was77 vendor-only/54 bounded-static/157 partial/2 unresolved.


## Shared dropdown padding change identified at131-to140

The [two-routine comparison](original-modern-common-menu-buttons.md#shared-list-bounds-change-padding-and-special-width-admission-in140) accounts for all76 changed bytes in the selected bounds envelopes: additive width5→15, height5→2, and a shared predicate narrowing the35-unit allowance to track-list names in mode3. Widths can increase or decrease depending on that allowance, so this is not a blanket widening. MP140-026 advances to partial; all-list reachability and visual alignment remain untested. Current labels are76 vendor-only/54 bounded-static/158 partial/2 unresolved.


## Four-dialog layout claim has authored coordinate evidence

The [131/140 menu comparison](original-modern-common-menu-buttons.md#four-named-dialogs-have-authored-layout-edits-in140) records nine matched controls across Predefined Keys, Interior, IPX and Load; the Load list also changes maxvis8→10. This is independent of shared EXE padding arithmetic. MP140-028 advances vendor-only→partial; final pixels and every-language alignment remain untested. Current labels are75 vendor-only/54 bounded-static/159 partial/2 unresolved.


## Keyboard routing dated without conflating selection order

The [131/140 audit](original-modern-menu-input.md#tab-and-chat-bypass-routing-appears-at131-to140) dates Tab/Shift+Tab, multiplayer Tab/Escape bypass and named-arrow routing. Previous/next selectors and lobby handling remain byte-identical; the140 modifier helper's36 bytes match its relocated final counterpart. At that routing-only checkpoint, MP140-015 remained vendor-only; the template/asset follow-up below supplies the missing partial order-producing evidence.


## Keyboard-order mechanism found in template flags and menu records

The [131/140 data/consumer follow-up](original-modern-menu-input.md#keyboard-order-candidate-combines-template-eligibility-and-asset-order) verifies selectlist flags0200h→0, removes a bit in the retained navigation skip mask, and ties Load/IPX authored section reorders to the unchanged ordinal loader/selectors. MP140-015 advances to a partial candidate. Runtime eligibility, every-menu correctness and actual key traversal remain untested. Current labels are74 vendor-only/54 bounded-static/160 partial/2 unresolved.


## Keyboard eligibility revision covers three registered classes

The [complete32-class flag census](original-modern-menu-input.md#complete-registered-class-flag-census-finds-three-changes) finds exactly three131/140 changes: selectlist clears0200h, while performance and Compass set it. The retained navigation mask tests that bit. Other29 flag WORDs match; later flags and actual traversal remain unverified. This refines the existing partial keyboard-order mechanism without changing catalog counts.


## DX8 minimum-size and16-bit admission mechanisms verified

The [110/140/150 provider audit](original-modern-display-modes.md#dx8-early-size-filter-and-later16-bit-admission) verifies an early640×480 filter and dates removal of the32-only gate to140→150. A recognized640×480×16 record can then use slot1. SDK/object/output correspondence is pinned; successful API output, reserved-slot validity and device activation remain unverified. MP110-007/MP150-039 advance to partial; current labels are72 vendor-only/54 bounded-static/162 partial/2 unresolved.


## DX8 ordering policy documented without inventing a historical comparator

The [ordering follow-up](original-modern-display-modes.md#dx8-ordinary-mode-order-is-append-order-with-a-special-slot) verifies ordinary unique modes append in API order from slot2, with a four-field duplicate key excluding refresh rate, while slot1 is independently overwritten by the special mode. This is not a sorted-size catalog. MP110-008 stays vendor-only as a claimed comparative change; earlier ordering and actual visible modes remain unverified. Catalog counts are unchanged.


## DX8 catalog expansion reuses existing activation branches

The [140/150 activation comparison](original-modern-display-modes.md#dx8-activation-already-contains16-bit-requests-before150) verifies the complete mode export and worker unchanged. They already map adjusted16/32-bit depths into presentation-format requests and contain fallback/threaded paths.150 changes catalog admission, rather than adding these branches. Complete helpers, successful device activation and rendered depth remain unverified; catalog counts are unchanged.
