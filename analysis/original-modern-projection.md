# Original versus Modern: automatic FOV and projection-angle interface

## Evidence boundary

Static supplied-original/official-Modern comparison; exact fingerprints are in the [baseline](original-modern-differences.md). Reproduce with `python3 analysis/scripts/audit_projection_difference.py`. The [manifest](evidence/audits/original-modern-projection.json) captures original/Modern angle helpers, three paired callers, Modern producer call, exact float constants and an asserted identical projection builder. No rendering, game or instruction probes were executed.

The later sections require their named companion audits as well: `audit_projection_callers_followup.py` covers temporary/ordinary caller dispatch; `audit_projection_centre_references.py` covers the complete literal-centre inventory; `audit_viewport_geometry_difference.py` generates the original/Modern rectangle examples; and `audit_frame_setting_difference.py` establishes option labels and selection storage. Run each with `python3 analysis/scripts/<name>` from the repository root. The first script alone does not reproduce the whole expanded chapter.

## Current horizon-claim status

**MP160-003: partial static support, runtime outcome unverified.** The [historical origin-to-centre linkage](#historical-fulldefault-origin-change-reaches-projection-centre) identifies a153→160 Full/default centring mechanism. Earlier unresolved sections below preserve the investigation sequence; they are not the current catalogue classification. Projection-source capture/lifetime, other contexts/orientation and actual visible output remain unresolved. The [integer-rounding examples](#default-centring-retains-half-pixel-integer-rounding) further limit exact midpoint claims.

## The 1.5.0 wide-angle edge glitch remains unattributed

**MP150-007.** The retained 1.4.0 and 1.5.0 builds keep the same two weather calls to the fixed-angle projection wrapper, at `004ded7a` and `004dee36`. The two complete caller envelopes `004dece0..004dedea` and `004dedf0..004dee71`, wrapper `004dbda0..004dbddf`, adapter `004bed20..004bed8c`, projection wrapper `004dbcc0..004dbd97`, and centre builder `004bf260..004bf370` match byte for byte. The rectangle-adjustment helper `004bea40..004beaf7` and derived-geometry builder `004be3d0..004be570` also match.

The main covering rectangle at `007cdb88` still gets the same initial inputs in the selected constructor path. In both builds the first setter writes the physical group, then the second writes the covering group with width W and height `S = (3 * W) >> 2`. For ordinary dimensions with no overflow, both set the covering Y to `D + (D >> 1)`, where `D = (H - S) >> 1`. If `006fbc4c != 0` and `006fd3b0 != 1`, both subtract `((H - (W >> 1)) >> 1) >> 1` from that Y and use physical height `W >> 1`. Compare `004be608..004be67a` in 1.4.0 with `004be60a..004be67c` in 1.5.0, including the relocated setters. The independently verified [mirror rectangle rewrite](original-modern-viewport-pose.md) concerns a different record.

For reproduction, extract `nfs3.exe` from the two `nfs3_modern_patch_v*.7z` members under `analysis/captures/modern-differences/upstream/history/`. The EXE SHA-256 values are `7cfecaac5e78dcbd8de059ea4e25bee1922c37df867e4d794c9b05960984d80d` (1.4.0) and `d9db8ead63a9697c4c6c3933e720cd93565f67bd4b264e8bbc0d98d03c236dae` (1.5.0). Compare the half-open PE VA ranges via the `.code` mapping and disassemble the constructor with `objdump -d -Mintel`.

These matches rule out a rewrite of the inspected projection routines and initial covering-rectangle formulas at this release boundary. The advertised visual fix remains unverified. The [projected strip offset](original-modern-environment-grid.md#150-reduces-an-offset-used-to-build-the-projected-strips) changes at this boundary and reaches a horizon-configured draw pass. Which screen pixels it affects remains unverified. The archive listing also shows changed CRCs for the existing DX5, DX6, DX8 and Glide renderer DLLs, so a follow-up should hold the backend and settings fixed when comparing frames, then isolate any backend-specific behaviour. No frames were captured.

A whole-file comparison narrows those renderer candidates. The shipped `drivers/dx5/dx5a.dll` is 72,704 bytes in both archives and differs at just four file offsets. Offset `0xd8` lies in the COFF timestamp. The other three are in the version resource: numeric version component `4→5` at `0x11690`, copyright year `2015→2016` at `0x1185e`, and the version string `1.4.0→1.5.0` at `0x11934`. The DLL's executable bytes are identical. Its SHA-256 values are `ad46a5b43871be8cc187da11f55b6f4a13b2ba4750baf3649324f12a0127ebb6` and `785c2eaaec2490d80e3becc7efca5f78fb98645e3cbda45539192c186b73b864`. Compare the extracted members with `cmp -l` (which reports one-based offsets) and read the PE header and version resource.

The existing [DX6 mode-list audit](original-modern-display-modes.md#dx6-public-mode-count-gains-its-leading-slot-in150) attributes that renderer's only eight changed code bytes to its public mode count. The [SoftTri comparison](original-modern-software-reference-pair.md) identifies changed pixel-format admission. The [DX8 executable-byte comparison](original-modern-display-modes.md#the-mode-builder-accounts-for-the-dx8-executable-byte-changes-in-150) isolates its changes to mode enumeration. The [Glide comparison](original-modern-glide-reference-identity.md#the-bundled-glide-providers-retain-their-import-and-export-names) verifies that the four tested nGlide clip and draw routines retain their instructions after relocation. Their upstream inputs and downstream callees, and the packed dgVoodoo implementation, remain candidates. A same-mode DX5 reproduction would be especially useful because it could isolate whether the effect can occur with identical renderer code. The shipped DX5 `thrash.ini` only drops `LightBeams=1`. The [EXE changes the interpretation at the same boundary](original-modern-renderer-loading.md#150-replaces-the-lightbeams-setting-with-a-contextual-fog-gate), so compare effective state-14 requests if the frames differ despite matching renderer code.

### Wide supplies 105 degrees to the main view in both releases

In the exact 1.4.0 and 1.5.0 archives, the option list at `005591ec` contains WORDs `175, 274, 275, 0`. Each release's own `fedata/text/text.eng` decodes the first three IDs as Normal, Wide and Narrow. To reproduce, read the little-endian offset at `4 * ID` in that member and decode its NUL-terminated text. The English member hashes are `00901c5300c0926ad4cb9ad9f8d8514b410500cf434d48ca075df01f72021a24` and `a459b030d364b1a257525a8656e5a499dc18f2661162f6186141e4bb09f510f3`, respectively.

The unchanged main-view branch `004dbe3b..004dbe52` calls the integer chooser at `004dbe41`, copies its return to EDX, and passes it with the covering rectangle at `007cdb88` to `004bed20`. With Wide's ordinal 1 in `006fbc40`, the chooser returns 105 in both builds. The separate weather wrapper supplies a hard-coded 120 and is not a substitute for this main-view setting. The 1.5.0 default/reset store can select ordinal 0 (Normal), so record the active ordinal when comparing frames. The matching Wide label, selector and main-view call do not establish the rendered fix.

### The game sends the physical viewport to the renderer clip call

In both historical EXEs, the loader resolves `_THRASH_clip@16` at `004f83f9` and stores the result in `009ef92c` at `004f840c`. The only decoded direct call through that slot in each EXE is `004bec65`. The unchanged main-view call at `004bc149..004bc153` passes `007cdb88` to adapter `004bed70`; its loads at `004bed76..004bed82` take the physical group at offsets `+10h..+1ch`. The projection path discussed above uses the covering group at offsets `+0..+0ch`.

The complete clip wrapper `004bebe0..004becca` is byte-identical across the two releases. For positive target dimensions, it clamps signed X and Y to the target's last valid origin, caps each requested extent by the remaining target span, and calls the renderer with `(x, y, x + width, y + height)`. It does not impose a lower bound on the requested extents. Target width and height come from `007cda68/6c`, written by the unchanged setter at `004bebb0`. This distinguishes the renderer's clip endpoints from the projection inputs. Reproduce using the pinned EXEs above and `objdump -d -Mintel`, then search for indirect calls through `0x9ef92c`. The comparison establishes equal local clip rules. It leaves live rectangle values, indirect aliases and rendered output open.

The clip target dimensions are copied from the selected driver's mode record in both releases. The complete mode-application routine `004bef50..004bf10f` is byte-identical across 1.4.0 and 1.5.0. It obtains the renderer descriptor via `[009ef980]`, copies a 40-byte mode entry from the table at descriptor offset `+40h` to `007cdae0`, then reads its first two DWORDs as width and height. Both the already-selected path (`004befb1`) and the mode-change path (`004bf0cb`) pass zero origins and those dimensions to `004bebb0`. Both copy the resulting eight-DWORD viewport state to `007cdac0`.

Thus an identical selected mode record yields the same target bounds at these writes. A comparison based on a menu index alone can still select different records. The [display-mode audit](original-modern-display-modes.md) documents enumeration changes at the same release boundary. A controlled frame comparison should match the actual width, height, depth and refresh, then record the physical viewport and emitted clip endpoints. This comparison does not establish runtime mode selection or exhaust writes through aliases.

### Track sky assets and loader at the 1.5.0 boundary

Neither patch archive ships a `SKY.FSH` member or a track data directory. The only 1.5.0 `gamedata/` file is `dashhud/hud98.fsh`; 1.4.0 has no files under `gamedata/`. This can be checked with `7z l -slt` against the pinned archives. The nine installed track sky files `TRK000..TRK008/SKY.FSH` also match their corresponding local `gamedata_org/Tracks` backup copies byte for byte. That local backup comparison does not establish retail provenance.

The loader envelope `0047ac30..0047ae10` and procedural grid initializer `0047ae10..0047b347` match across the two EXEs. The caller at `004789cf` still reaches the loader, and the same format string at `0053b340` requests the selected track's `sky.fsh` under the configured path. The patch therefore does not supply replacement track sky files, and these local loading/initialization bodies are unchanged. Runtime condition selection, downstream rendering, and the separate [mirror grid admission change](original-modern-environment-grid.md#mirror-admission-dates-to-modern-150) still matter.

## Automatic angle producer and selection

Modern helper **`004dbc48`** loads signed DWORD width/height from `006fd1e4/006fd1e8`, divides width by height on x87, multiplies by file-backed float 0.75, applies FPATAN with 1, doubles and multiplies by float `57.295780181884766`. Ordered comparisons clamp the result to file-backed float limits **90** and **107**, then store binary32 at **`0055fecc`**.

For ordinary positive dimensions and finite arithmetic, its mathematical summary is:

`automatic_degrees = clamp(2 * atan(0.75 * width / height) * radians_to_degrees, 90, 107)`

This yields approximately 90 degrees at 4:3 and 106.26 at 16:9, before accounting for exact x87 rounding. These are formula illustrations, not rendered/probed results. Zero height, trapping exceptions and arbitrary malformed settings still require machine-level treatment. The conditional unordered clamp path is now traced below; the mathematical summary is not a substitute for that contract.

Using the stored degree factor in that formula, the lower clamp
transition is at width/height ≈ 1.33333331 and the upper transition
is at ≈ 1.80189654. For example, 1920×1200 gives about 100.39°,
1920×1080 gives about 106.26°, and 2560×1080 hits the 107° cap.
These estimates apply to the dimensions entering the producer.
They provide comparison cases for the clamp and show where a
wider mode ceases to increase the requested angle. The thresholds
are formula estimates and do not specify the last bit of an x87
comparison or the eventual on-screen coverage.

The selected-dimension producer is traced in the [HUD](original-modern-hud-layout.md) and [resolution-default](original-modern-resolution-defaults.md) reports. A direct call at `004be748` computes the cached automatic angle in the viewport-initialization neighborhood. Later dimension changes must reach an appropriate update path for that cache to remain current; this chapter does not establish every reset/caller.

In the final executable, the mode publisher at `00448400`
takes the selected mode record in EAX. With clear DF it copies
record DWORDs at +4 and +8 into `006fd1e4` and `006fd1e8` via
STOSD at `00448411` and `00448418`. Its conditional direct call
at `0044841e` targets the HUD scaler. The Automatic angle
calculation instead runs at `004be748` in viewport initialization,
immediately after the rectangle store to `007a2740`. It reads
the published mode dimensions and does not read that rectangle.
This establishes distinct publication and calculation steps.
Actual ordering for each mode change still requires caller
or runtime evidence.

On the final renderer startup path, `004a3e8d` calls
`004b5c00`. Within that routine, the viewport initialization call
at `004b5c91` recomputes Automatic before the fixed-90 projection
call at `004b5ca2` and before the configuration loader call at
`004b5d21`. A graphics-default publication reached through that
later load is therefore too late to supply the earlier calculation
on the same invocation. The two dimension cells are in the PE's
zero-filled .bss, so their values at the earlier call depend on
what has already published them. This orders these three call
sites. It does not establish the first dimension write across all
startup branches or renderer callbacks.

A literal reference scan alone cannot identify every publisher.
The two width/height DWORDs are at offsets `16a4h` and `16a8h`
from the configuration block destination `006fbb40`. The
loader's bulk copy at `00472a94..00472aa3` reaches both on
ordinary return with clear DF. The size-match gate sets EDI to
`20f0h`, then `00472a6d` copies it to ECX. The allocation, read
and close wrappers at `004e1620`, `004e2de0` and `004e2da0`
save and restore ECX before the copy. The configured count is
therefore `20f0h` bytes, independent of the read helper's return.
The sequence from `00472a68` through the copy and the inspected
wrapper bytes match the supplied original. The startup ordering
above is established for final Modern. Actual read success and
the loaded field values remain unverified.

The cache at `0055fecc` is file-backed and starts at binary32
90.0 (`42b40000h`) in both 1.6.0 and 1.6.1. In the final
executable, linear disassembly and the HIGHLOW relocation list
identify only the store at `004dbc8a` and the chooser read at
`004dbca6` as literal references to this address. The scan finds
one direct call to the producer, at `004be748`. Before a runtime
write to the cache, Automatic therefore reads the initialized
90.0 value. Computed references and actual initialization order
are outside this static check.

The final executable's [held-action frame resize](original-modern-frame-resize.md)
at `004be970` does not refresh the cache within its own call tree.
The three calls to `004bea40` adjust rectangle records, then
`004be3d0` updates derived geometry. Those two helpers have no
further calls. The additional overlay refresh at `004be85c`
only calls the field setter at `004be89c`. None of these inspected
bodies references `0055fecc` or calls the angle producer. Thus a
frame-size adjustment has a different local update path from
viewport initialization. Later work by the enclosing race loop
or other display-mode changes remains outside this check.

Modern chooser **`004dbc94`** returns binary32 bits in EAX according to `[006fbc40]`: 1→75.0, 2→90.0, 3→105.0, zero or other values→cached automatic value. Original chooser **`004dbcc0`** instead returns an integer: setting 1→75, every other value→90. These are corresponding choice roles at different addresses, not matching same-address bodies.

The retained archives show an intermediate integer chooser. Through
1.3.1, its bytes match the original. In 1.4.0–1.5.3 it reads only the
low byte of `006fbc40` and returns integer 105 for 1, 75 for 2 and
90 otherwise. In 1.6.0, the three ordinary chooser calls at
`004dbdff`, `004dbe24` and `004dbe41` switch to `004dbc94`.
The automatic producer at `004dbc48`, its initializer call at
`004be748` and the new chooser match between 1.6.0 and 1.6.1.
For reconstruction, the same stored byte can select a different
angle across these boundaries. This establishes the chooser
contract, while saved-file admission and menu labels have their
own evidence.

## Projection wrapper moves and changes its argument representation

Original projection wrapper **`004dbce0`** corresponds to Modern **`004dbcc0`**. Three paired calls change target accordingly: **`004becf7`, `004bed34`, `004bed61`**. These callers obtain four integer rectangle fields and push two additional arguments. Their direct linkage establishes the moved-wrapper correspondence; disassembling original at Modern's entry would instead find the old chooser.

Both wrappers convert incoming EAX/EDX/EBX/ECX rectangle values with signed FILD and pass them as floats to **`004bf260`**, along with two angles and the second stack argument. Both finish with `RET 8`. However, their first stack argument changes:

| Property | Original `004dbce0` | Modern `004dbcc0` |
|---|---|---|
| Incoming angle | Signed integer | Binary32 bit pattern |
| Horizontal half-angle | Signed truncation toward zero of input/2 | Input × float 0.5; stored binary32 |
| Vertical half-angle | Signed truncation of 13×horizontal-half/16, for ordinary fitting integers | `atan(tan(horizontal-half * degree_constant) * 0.75) * radian_constant`, stored binary32 |
| Extra local setup | Calls `004fd280` and `004fd3f0` before builder | No corresponding calls in this wrapper |

Modern's exact constants are retained: 0.5, degree factor **0.017453279346227646**, inverse factor **57.295780181884766**, and 0.75. The conversion factors are stored binary32 approximations, not exact π/180 and 180/π. The vertical calculation uses the extended x87 horizontal intermediate before its tangent operation, even though FST also writes a binary32 local. Reloading only that local prematurely can change low bits.

The 0.75 relationship is a reference aspect factor; this wrapper itself does not load live width/height to compute the vertical angle. Actual projection depends on the dimensions passed to the builder and other camera/state consumers. Do not claim that this one helper proves every widescreen effect is correct.

The renderer startup caller dates this interface change to the
checked 1.5.3 → 1.6.0 boundary. In 1.5.3, `004b5c17` loads EDX
with integer 90 (`0000005a`) and `004b5c23` calls `004bed50`.
In 1.6.0, `004b5c08` loads the binary32 representation of 90
(`42b40000`) and `004b5c14` calls the same adapter. The adapter
pushes EDX at `004bed58` before replacing EDX with a rectangle
field. Its call at `004bed61` changes from the integer wrapper
at `004dbce0` to the binary32 wrapper at `004dbcc0`. Final 1.6.1
retains the binary32 startup argument. This particular startup
path supplies a fixed 90° in both releases. The change is in its
representation and downstream projection calculation.

The same cutover applies to all three adapter call sites
(`004becf7`, `004bed34`, `004bed61`). Across the 11 retained
archives, each targets `004dbce0` through 1.5.3 and `004dbcc0`
from 1.6.0. The original's 183-byte span starting at `004dbce0`
matches every retained build through 1.5.3. The 117-byte span
starting at `004dbcc0` matches between 1.6.0 and final 1.6.1.
The 272-byte builder span at `004bf260` matches
the original in every archive. This dates the argument handling
and projection arithmetic change while preserving the distinction
between the wrapper and the builder it calls.

## The downstream builder is retained

Complete **`004bf260..004bf36f`**, 272 bytes, is byte-identical in both executables. Its seven stack inputs include four rectangle floats, horizontal/vertical half-angles and a final field. It uses the same degree constant and FPTAN-based projection arithmetic, storing globals near `0056009c`.

Equal body bytes do not imply equal results: the angle producers, argument representation, control word and source dimensions differ. Conversely, the changed wrapper is not evidence that this complete builder was rewritten.

## Removed integer projection-state implementation

The two calls absent from Modern's wrapper have concrete side effects in original:

- **`004fd280..004fd2a7`**, 40 bytes: EAX/EDX become origin DWORDs `0056442c/30`. Adding existing half-extents `00564424/28` produces centre values `00564434/38`. ECX is explicitly preserved; EAX/EDX are modified.
- **`004fd3f0..004fd41f`**, 48 bytes: converts EAX and EDX from degree-like units to low-32-bit `value*1024/360`, with signed division, then calls `004fd2b0`.
- **`004fd2b0..004fd3ea`**, 315 bytes: stores those angle inputs at `00564448/4c`, arithmetic-shifts EBX/ECX right by one into `00564424/28`, updates centre values from the stored origin, then derives scales at `0056443c/40` using signed arithmetic and lookup table `005672ac`. Its zero-second-angle path uses `00564450` and helper `004e8f28`. Complete lookup-table interpretation remains outside this chapter.

The evidence script verifies that **every byte of all three ranges is NOP (`90`) in Modern**, rather than treating them as still-callable retained functions. This establishes removal of these implementations at those addresses and their calls from the matched wrapper. It does not exclude reimplemented behavior elsewhere.

Original's wrapper supplies integer half-angles to these helpers before calling the separate float builder. Modern omits those integer-state updates and uses the float route. A port must not preserve obsolete address-based calls simply because original used them, or silently assume the old global block still has active projection semantics.

The shared float builder itself computes centre coordinates from rectangle origin plus half width/height in both binaries. That retained formula does not locate every horizon/camera shift: all origin producers, downstream consumers and renderer behavior still matter. This narrows **MP160-003** without claiming its complete explanation or a visual test.

## Reconstruction and catalog limits

**MP160-001**, automatic FOV/H+ mode: the dimension-based producer, clamp, cached selection and changed projection route provide static support for the mechanism. Retained 1.5.3 and 1.6.0 executables establish the cutover, and the packaged English option list identifies Automatic. Rendered horizontal coverage remains untested.

**MP160-002**, more accurate vertical angle: the paired wrapper replaces the original truncated integer approximation with the tangent/arctangent calculation above. For an ordinary90-degree horizontal input, original computes half-angle45 then truncates `13*45/16` to36; Modern's reference-aspect formula gives approximately36.87 degrees before its binary32 store. This concrete calculation change supports the claim partially. It is not a visual or whole-camera accuracy measurement: reference/live aspect, exact constants, downstream dimensions and x87 execution remain dependencies. The catalog therefore records partial support rather than leaving this mechanism vendor-only or declaring complete accuracy verified.

**MP160-003**, horizon/camera shift: the removed integer-state setup is traced above, but it is not a verified explanation of the entire advertised fix. Remaining origin/camera/renderer consumers must be compared first. **MP140-033**'s setting rename likewise needs UI/string mapping.

## Legacy centre references and removed integer point projector

The extended projection audit inventories every overlapping four-byte little-endian occurrence of `00564434` and `00564438` in each complete pinned executable. Original has four occurrences per address: viewport-finalizer stores, origin-helper stores, angle/extent-helper stores, and loads in `004fd420`. Modern has **zero occurrences** of either literal. The manifest records file offsets and mapped operand addresses, not fabricated instruction entries. This rules out retained direct absolute references using those literal encodings in the final EXE; computed addresses, aliases, external modules and generated code remain outside that search.

The audit additionally captures complete original **`004fd420..004fd482`**,98 bytes, and verifies every byte of that span is NOP in Modern. Original takes ESI pointing to three signed DWORD components and EDI to two output DWORDs. For component2 greater than0, it computes each output as a signed division of the wrapped32-bit product of component0/1 and scale `0056443c/40`, then adds centre `00564434/38` with32-bit wrapping. The product is truncated to32 bits before sign extension and IDIV; it is not a64-bit product divided before truncation. EBX/ECX/EBP are preserved locally; EAX/EDX are working state.

For component2 less/equal0, it writes `80000000h` to both outputs and ORs bit0 into byte `00564444`. A successful projection does not clear that byte here. This is an integer point-projection/status contract with unchecked input/output pointers, not an established universal camera or renderer ABI. Its complete caller reachability is not newly proven.

These results narrow the horizon investigation: following the old centre literals through retained Modern direct instructions is no longer a useful next step. Follow Modern's float rectangle-origin/centre producers and their renderer consumers instead. Removal of this legacy projector and its direct address literals does not by itself explain the advertised horizon position or prove every alternate projection path disappeared. No projection, renderer or game code was executed.

## Retained float centre producer reaches a retained projection consumer

The audit now includes complete paired geometry-consumer envelope **`0041bc90..0041bf26`**,662 bytes, and verifies exact equality. Combined with the already identical272-byte builder `004bf260..004bf370`, it establishes a concrete retained float-centre chain in both executables.

The builder's first four stack floats are rectangle originX/originY/width/height. It multiplies width/height by the same binary32 constant **0.5** at `005401c0`, stores half-extents at `005600ac/b0`, then stores **originX+halfWidth** to `005600a4` and **originY+halfHeight** to `005600a8`. The instruction order matters: halfWidth is reloaded from its binary32 store before addition; halfHeight is FST-stored but remains live in x87 for addition. These are shared original/Modern instructions, not a newly introduced Modern centre formula.

Within the consumer, **`0041be02..0041be39`** uses float scales `0056009c/a0`, a binary32 inverse-Z value and input component0/1, adds centre `005600a4/a8`, and writes the two projected coordinates. It also copies input component2 and the inverse-Z bits into the output record. Earlier processing/validation and later clipping remain part of the enclosing helper; this local expression is not a complete standalone projection ABI.

This establishes that the new analysis should focus on changed rectangle/camera inputs and other centre writers, rather than attributing the horizon claim to a changed centre-addition or this unchanged downstream projection body. The existing viewport-finalizer path is another writer of these float globals, so the builder is not a proven sole owner. Data/state, x87 precision, output ordering and actual camera/horizon remain unverified across runs; **MP160-003 stays unresolved**.

## Frame Size covering rectangle reaches the projection centre

Three existing audits close a specific Modern input chain: [Frame Size labels/storage](original-modern-frame-setting.md), [covering-rectangle construction](original-modern-viewport-geometry.md#source-groups-covering-frame-versus-physicalfitted-rectangles), and [wide-angle caller](scripts/audit_projection_callers_followup.py). This caller is used by the weather command builders, as established below; it is not by itself the ordinary scene-camera route. In the non-two-player branch, `004dbda0` supplies rectangle `007cdb88` to `004bed20` at `004dbdd6`. That helper passes the first four DWORDs as EAX/EDX/EBX/ECX to projection wrapper `004dbcc0` at `004bed34`; their FILD-to-float conversion reaches the retained centre builder above. The later +10h rectangle group is passed to a separate helper and must not be substituted for these projection inputs.

For ordinary nonoverflowing positive dimensions with Frame Size bit1 clear, constructor height is `S=(3*W)>>2` and base origin is `D=(H-S)>>1`. Full/Centered uses Y=D; Full/Shifted (bit0 set) uses Y=D+(D>>1). Session1 overrides the constructor flags to0 and the wide-angle wrapper chooses a different per-view rectangle, so this derivation deliberately excludes that branch.

For **1920x1080**, the resulting static input/centre examples are:

| Frame Size | Rectangle Y / height | Derived centreY stored at `005600a8` |
|---|---|---:|
| Full, Centered | -180 /1440 | 540 |
| Full, Shifted | -270 /1440 | 450 |

These are exact arithmetic illustrations for this initialization route, not captured frames or a proof that this wide-angle caller is the active path in every camera. Odd dimensions retain arithmetic-shift rounding; later resize/finalizer writes can change the inputs/state. The path establishes how the labelled setting can change the projection centre independently of changing the centre-addition formula. It supports the existing partial MP160-004 mechanism, while camera orientation, final horizon location and MP160-003's universal visible claim remain unresolved. No game or instruction probe was executed.

## Original rectangle counterpart: numeric setting values are not interchangeable

The viewport audit now retains explicit mathematical examples from both initializers/setters. In original's non-two-player branch, setting0 gives the first rectangle the physical height H and originY0. Nonzero setting instead computes letterbox offset `L=truncate((H-truncate(W/2))/2)` and uses first-group originY=`truncate(-L/2)` with height H; its second group uses originY=L and height `truncate(W/2)`. These signed truncations must not be replaced by Modern's arithmetic shifts for arbitrary negative intermediates.

The verified setters `004beb00` and `004beb40` write the first and second groups respectively. Thus, for **1920x1080**, the initial covering-group centre values are:

| Version / setting | OriginY / covering height | Derived centreY |
|---|---|---:|
| Original0 | 0 /1080 | 540 |
| Original1 | -30 /1080 | 510 |
| Modern0, Full Centered | -180 /1440 | 540 |
| Modern1, Full Shifted | -270 /1440 | 450 |
| Modern2, 2:1 Centered | -180 /1440 | 540 |
| Modern3, 2:1 Shifted | -300 /1440 | 420 |

The source dimensions, physical/fitted group and projection angles differ as well; matching centre540 is not matching projection. Reusing original ordinal1 as Modern ordinal1 also does not preserve its old framing. At640x480, original1 and Modern3 both derive centre200, but that equality is a scoped arithmetic example, not a general migration rule. The [Frame Size report](original-modern-frame-setting.md) retains the paired option IDs and official-label provenance limits.

These before/after values narrow the camera-shift investigation without claiming a complete horizon explanation. The examples assume the inspected initial non-two-player route, ordinary fitting dimensions and no intervening rectangle writes. They were generated from static formulas in the viewport audit, not by running either game.

## Wide-angle caller scope: temporary weather projection

The caller follow-up audit now retains complete paired envelopes `004dece0..004dedea` and `004dedf0..004dee71`, both byte-identical across versions. Existing analysis labels them weather-particle and weather-overlay command builders. Their explicit wide-angle calls are **`004ded7a`** and **`004dee36`**; each reaches `004dbda0` with its context pointer. The audit scans every E8/rel32 target candidate in each first code section and finds only these two, corroborated in the retained caller instructions. This is bounded direct-call coverage, not exclusion of indirect callers or jumps.

Both builders later call `004dbde0` with context, at `004dedd2` and `004dee58`, after their command-building work. That routine reselects a projection based on context/session and the configured-angle chooser. The temporary weather setup therefore must not be described as the universal active camera or proof of the scene's final horizon. Its shared wrapper still requires the verified original integer120 versus Modern binary32-120 ABI adjustment.

The following section compares the context-dependent ordinary selector at `004dbde0`. The temporary-path examples do not establish global projection ownership or rendered output.

## Ordinary projection selector: retained dispatch with changed angle ABI

The caller audit now includes complete paired **`004dbde0..004dbee6`**,262 bytes. Exactly three bytes differ, at `004dbe00`, `004dbe25`, `004dbe42`: the three CALL displacements retarget original integer-angle chooser `004dbcc0` to Modern float-bit chooser `004dbc94`. All remaining body bytes are identical. Both retain this rectangle dispatch:

| Condition | Rectangle supplied to `004bed20` |
|---|---|
| Context DWORD0==1 | `007cdb48`, the separately initialized mirror rectangle |
| Other context, session `006fd3b0==1` | `007cda80 + wrap32(context[+4] << 5)` |
| Other context, other session | `007cdb88`, the covering rectangle |

The mirror branch chooses EBX as the logical inverse of nonzero `006fd4c4`; the other branches forward that global directly. Each obtains its angle through the version-specific chooser, moves its EAX result into EDX and calls the retained rectangle/projection adapter. The caller's source instructions match, but angle representation and downstream wrapper differ as already documented.

On the non-mirror path, the tail resolves a per-view pointer through `005e10b8`, falling back to `005e10b0`, and tests object DWORD+54h with mask`7fffffffh`. A nonzero magnitude replaces **scale** `0056009c` with halfWidth times that binary32 field and scale `005600a0` with negative halfHeight times the field times retained binary64 **1.34834** at `0054972c`. A nonzero `006fd4c4` then toggles the horizontal scale sign bit. This tail does **not** write centre `005600a4/a8`. Pointer/index validity, field identity and complete writers remain unresolved; signed zero skips the override while NaN bit patterns can enter it if execution proceeds.

This closes the ordinary non-two-player covering-rectangle input link, independently of the temporary weather path. The earlier Frame Size centre examples therefore also apply to this selector's covering-rectangle branch under the same initialization/state premises. The selector preserves EBX/ECX/EDX/ESI/EBP and has no stack arguments; EAX is working state, not an asserted status result.

The static difference here is changed angle selection/interface, not a rewritten context dispatch or an added centre-offset formula. Other centre writers and camera orientation still prevent a complete MP160-003 horizon claim. No projection, camera or instruction probe was executed.

## Complete literal-reference inventory of the float centres

Run `python3 analysis/scripts/audit_projection_centre_references.py`. The [manifest](evidence/audits/projection-centre-references.json) binds both executable hashes, searches every overlapping four-byte encoding of `005600a4/a8` across each complete file, and corroborates each containing six-byte instruction in fresh `objdump` output. All matches are absolute x87 memory operands; no unmatched literal was silently dropped. This is linear-disassembly/literal coverage, not control-flow reachability or general alias recovery.

Each binary contains **40 references per centre**, including **two stores per centre**. The horizontal centre has25 FLD,9 FADD and4 FSUB reads; the vertical centre has29 FLD,5 FADD and4 FSUB reads. The four stores are:

| Writer | Original centreX / centreY stores | Modern centreX / centreY stores |
|---|---|---|
| Rectangle/angle builder `004bf260` | `004bf2a0` / `004bf2a6` | Same |
| Conditional viewport finalizer `004213b0` | `00421415` / `00421425` | `004213e6` / `004213f2` |

Both writer contracts are already paired above: the builder computes origin plus half extent; the finalizer conditionally copies selected cached float values, with changed load/store scheduling. No additional direct literal centre writer was found. Matching reference counts do not establish equal execution, inputs or results.

The horizon investigation can now stop searching for an unidentified direct absolute centre store in these EXEs. Remaining ownership questions concern which of these two writers executes last, cached-value producers, computed aliases/external code and camera orientation. The catalogue's unresolved horizon claim is retained; this audit provides no rendering or runtime-order proof.

## Conditional finalizer sources: storage known, producers unresolved

The projection audit now records the storage boundary and complete literal occurrences for `005e1020`, `005e102c`, `005e1030` and `005e1038`, copied by the type8 finalizer path. All lie within the declared `.bss` extent in both executables. Its header has uninitialized-data attributes `c0000080`, raw offset0 and noncanonical size fields (VirtualSize0 with the declared extent in SizeOfRawData). There are no established file-backed initial values for these cells. As already qualified in the [readiness audit](recompilation-readiness.md), loader zero-fill is an **inferred expected contract**, not a measured Windows/Wine initialization result; file offset0 must not be read as these floats.

For `005e1020`, `005e102c` and `005e1030`, each full executable contains only the one literal address operand in that finalizer. The literal search therefore reveals no direct absolute producer for those three source cells. `005e1038` additionally occurs in two indexed stores at instructions `00423a7c` and `00423a89`; their effective destination depends on EAX, so these do not establish unconditional initialization of this exact cell. That fourth source feeds the vertical scale, not the centre pair. Bulk copies, computed addresses and aliases remain possible and have not been excluded.

Accordingly, earlier references to these values as “cached” describe their conditional restoration role only; a capture/cache writer has **not** been recovered. The precise follow-up is to find a bulk/alias producer, or establish that the type8 path is inactive in the relevant camera configuration, then qualify its ordering against the ordinary builder. Do not assume zero source centres, successful capture or permanent ownership from the section attributes alone. This is a genuine bounded unknown, not a reason to defer unrelated executable comparisons. No loader, camera or game code was run.

The indexed-store candidate is now narrowed further by the hash-pinned projection audit. The complete `00423a60..00423aab` body is identical in both baselines. On normal entry, `00423a79` clears EAX and `00423a7b` increments it before the first store. The loop fills indices1 through25, hence DWORD addresses `005e103c..005e109c` inclusive. Neither of the two literal `005e1038` indexed stores initializes that base cell, nor either centre source, on this path. This removes that initial fill as a candidate producer; it does **not** establish that the source cells have no writers. A subsequent store at `00423a9d` uses `005e103c+4*EDX`, with EDX derived from `00423a20` results; its admissible indices and alternate interior entries remain unqualified. The next producer search must follow those results or bulk/computed aliases rather than treating the literal base address as a write to index0.

The follow-up pins the complete retained iterator `00423a20..00423a5e`, also byte-identical. Nonzero input EAX resets its cursor; it returns successive nonzero DWORDs from `006fbbc0..006fbbcc`, or0 at exhaustion, saving the cursor at `005e10c0`. The inspected initializer calls this reset first, so the four-cell scan is bounded absent intervening mutation. Crucially, the iterator bounds the **number of table entries**, not the numeric values returned. Those values become the later store's EDX index (with fallback2 if the first result is0). A producer/value invariant for the table is therefore still required before excluding writes outside the intended array.

With wrapped 32-bit x86 address arithmetic, reaching `005e1038` from `005e103c+4*EDX` requires EDX congruent to `3fffffff` modulo `40000000`; the corresponding residues for source cells `005e1020`, `005e102c` and `005e1030` are `3ffffff9`, `3ffffffc` and `3ffffffd`. The audit records all four 32-bit representatives for each. These are conditional alias calculations, **not observed table values or evidence of corruption**. Assuming small positive identifiers would exclude these aliases, but that assumption has not yet been established. No original/Modern difference was found in either of these complete bodies.

Existing [camera-contract research](ccm-camera-contract.md#four-camera-setting-sources) supplies the relevant producer, now rechecked against both hash-pinned executables: `00472300..00472355` is identical and publishes the four table values from settings `006fbba8..006fbbb4`. Each is a signed WORD lookup at `0055629e+2*index`, implemented by a DWORD load at `0055629c+2*index` followed by arithmetic shift16. The seven verified indices0..6 yield `[0,1,4,3,2,5,6]` in both versions. Thus **for that index domain, after this producer and without intervening mutation**, the successor construction cannot write any of the four projection source cells. This closes the suspected path under an explicit configuration invariant, not globally: the mapper has no local index validation, and accepted menu extent, alternate writes and call order remain separate questions. Following this retained camera-successor mechanism further is not needed merely to explain a Modern-only projection change; the actual type8 capture/alias producer remains the next relevant projection gap.

A native translation must preserve the integer-versus-float ABI change, binary32 spills, x87 transcendental operations/control-word assumptions, wrapping integer intermediates and exceptional-input behavior. Ordinary C `double` plus libm is not proven bit-equivalent. No runtime FOV, replay or multiplayer claim is made here.

## Viewport finalizer drops legacy projection updates

The audit now retains complete paired envelope **`004213b0..00421441` (145 bytes)**, exclusive end. All changes lie in **`004213d4..00421430`**. Modern’s saved body union excludes the42-byte NOP gap`00421406..00421430`, so its103-byte saved-function size is not the complete paired envelope size. The unchanged prefix calls`004dbde0`, indexes the pointer table`005e10b0` using context DWORD+4, and enters the changed block only when the pointer is nonzero and its first DWORD equals8. The shared suffix clears the corresponding DWORD in table`00552ff4` and returns. Index bounds and the initial callee’s contract remain dependencies.

Both versions retain these binary32 FLD/FSTP mappings:

| Source | Destination |
|---|---|
| `005e1020` | `0056009c` |
| `005e102c` | `005600a4` |
| `005e1030` | `005600a8` |
| `005e1038` | `005600a0` |

Original additionally performs direct DWORD copies **`005e10a0→0056443c`**, **`005e1034→00564440`**, **`005e1024→00564434`**, **`005e1028→00564438`**. Modern removes all four on this path. The earlier legacy projection analysis identifies these destinations as scale/centre cells used by the old helper family; their other writers/users and live values are not fully inventoried here. This is a concrete removal of updates, not proof that the cells never change elsewhere.

Original loads all four floats before storing, with FXCH-based ordering and temporary x87 depth4. Modern pairs each load/store at depth1, stores in a different order, then jumps over NOPs to the shared suffix. For ordinary accessible finite inputs the destination mapping matches; x87 overflow, signaling NaNs, unmasked exceptions, interrupted/shared data and status bits can distinguish the sequences. Do not replace them with an assumed full machine-state-equivalent memory copy or treat this as a new80-bit storage format.

The bounded difference is removal of legacy projection-cell updates plus changed x87 sequencing under the type8 condition. Full viewport type meaning, renderer visual effect and historical release attribution remain unresolved. No viewport or floating-point instructions were executed.

## Fixed wide-angle caller follows the new angle representation

The complete same-address wrapper `004dbda0..004dbddf` (63 bytes, exclusive end), saved as `ApplyWideAngleViewGeometry`, differs in only six bytes. The two immediate EDX assignments at `004dbdb1` and `004dbdc6` change from DWORD `00000078` (integer 120) to `42f00000` (binary32 120.0). The selected branch still depends on `006fd3b0 == 1`, selects either `007cda80 + 32 * incoming_object[+4]` or fixed record `007cdb88`, loads EBX from `006fd4c4`, then calls `004bed20` at `004dbdd6`.

As established above, `004bed20` pushes EDX as an angle stack argument before calling original `004dbce0` or Modern `004dbcc0`. This wrapper's changed immediate is therefore an interface adaptation, **not a change from 120 degrees to a different numeric angle**. The changed downstream half-angle calculation can still change projection output. Reconstructing Modern's immediate as integer 120 would supply the wrong floating-point bit pattern.

## Four-point scaling constants move without changing their values

The full `00495190..00495223` helper (147 bytes), saved as `ScaleFourFloat2PointsByViewportFactors`, differs in only four bytes, all in two FMUL address operands:

| Instruction | Original constant address | Modern constant address | Identical little-endian bytes | Binary32 value |
|---|---|---|---|---:|
| `004951c2` | `0053be28` | `0053bdd4` | `cdcccc3a` | 0.0015625000232830644 |
| `004951d5` | `0053be2c` | `0053bdd8` | `8988083b` | 0.0020833334419876337 |

These are binary32 approximations to 1/640 and 1/480. The source signed DWORDs are obtained through retained call `004beb20` on record `007cdac0`, converted with FILD and multiplied by the respective constants. The helper scales four incoming float pairs supplied through EAX/EDX/EBX/ECX, using the retained x87 sequence and binary32 output stores. It does not establish that every caller supplies disjoint writable pairs or that the selected viewport record is identical at runtime.

The byte comparison proves that this helper's changed operands are constant relocation with **no changed numeric constant**. It does not prove all x87 machine state or rendered results are identical under different inputs/control words. Aliased destination pairs can also make operation order significant, so a reconstruction should preserve access order until caller aliasing is qualified.

Both follow-ups are reproduced by [the projection-caller audit](scripts/audit_projection_callers_followup.py), with full body hashes, retained disassembly locations and exact constant bytes in [its manifest](evidence/audits/projection-callers-followup.json). **Bounded work status: done; confidence: verified static evidence.** No rendering, instruction probes or Ghidra writes were performed. All broader projection and runtime limitations above remain applicable.

## Automatic FOV unordered clamp and machine outputs

The expanded projection audit checks the exact FCOM/FNSTSW/SAHF/branch/FXCH/FSTP sequences at `004dbc6e..004dbc8a`, both stored bound constants and the final binary32 store. This closes a local unordered-branch gap in the earlier finite-value summary. It is a **symbolic instruction/stack trace**, not a new NaN, zero-height or game probe.

Immediately before the lower comparison, ST0=90 and ST1=candidate. For a comparison reporting unordered, C0/C2/C3 are1; FNSTSW AX / SAHF makes CF=ZF=1. The lower **JBE** at `004dbc73` is taken, so FSTP ST0 discards90 and leaves the unordered candidate. The upper pass loads107; its **JAE** at `004dbc84` is not taken with CF1, so FXCH followed by FSTP discards the candidate and retains107. The final store at `004dbc8a` therefore writes exact binary32 **107.0** if both comparisons report unordered and execution continues without trapping.

| Candidate classification at clamp entry | Normal local outcome |
|---|---|
| Ordered below90 | 90 |
| Ordered90..107 | Candidate, with final binary32 store |
| Ordered above107 | 107 |
| Both comparisons unordered, non-trapping continuation | 107 |

Do not replace this with a generic NaN-preserving clamp or assume a different bound is chosen for unordered input. This analysis does not establish which malformed dimension combinations reach that state, how unmasked exceptions are delivered, or a safe contract for every width/height. The helper contains no local FINIT/FLDCW; ambient precision/rounding/exception state remains material.

Its useful output is the store to **`0055fecc`**. No ordinary scalar return is constructed: FNSTSW writes AX twice, and the second snapshot remains in low16 EAX while high16 EAX retains the entry value. SAHF also changes integer flags. Later floating instructions can alter x87 status, so that captured AX is not asserted equal to the final status word. A C interface must not treat this residue as a reliable angle or success Boolean, nor silently claim full register/flag/state equivalence from a matching stored float.

The two Modern-only observer-index sites `004dbc70/004dbc81` are therefore explained by this existing automatic-FOV mechanism, rather than two independent patch features. Same-address original code belongs to a different function envelope; the earlier paired producer/chooser/projection evidence supplies the version context. Caller EAX/flag liveness, actual cache-update frequency, rendering and historical introduction remain unverified. Executable bytes, Ghidra, raw exports and maintained C are unchanged.

## View Angle option list and release-note correspondence

The projection audit now pins descriptor `00556758`: both versions name `viewangle` and store its ordinal at `006fbc40`, the exact cell consumed by the paired choosers. Original points to the terminated WORD list at `005561e8`, IDs274/275; final Modern points to `005591ec`, IDs1947..1950. Official final-package English decodes these as follows; original retail text provenance is not established.

| Build | Ordinal | Label from official final English | Verified chooser result |
|---|---:|---|---|
| Original | 0 | Wide | integer90 |
| Original | 1 | Narrow | integer75 |
| Final Modern | 0 | Automatic | cached binary32 angle |
| Final Modern | 1 | Narrow (75°) | binary32 75 |
| Final Modern | 2 | Normal (90°) | binary32 90 |
| Final Modern | 3 | Wide (105°) | binary32 105 |

This provides partial static support for MP140-063: the retained narrow angle is75, original's90-degree option corresponds numerically to final Normal, and final Wide supplies105. The source bullet describes an intermediate three-option list; the inspected final build has four entries including Automatic, consistent with its later automatic-angle mechanism. Original-versus-final cannot verify the exact v1.4.0 list or introduction date. Persisted ordinal0 also changes meaning from fixed90 to automatic; equivalence of configuration files requires explicit migration policy rather than copying indices and assuming identical behavior. Actual accepted UI writes, saved-setting migration, all camera callers and rendered output remain separate; descriptor/chooser linkage alone does not prove those paths.

### Default/reset path explicitly selects Automatic

All 11 retained executable descriptors keep the same storage cell,
but the label list changes alongside the chooser:

| Retained releases | List address | Ordered text IDs |
|---|---|---|
| 1.1.0–1.3.1 | `005561e8` | 274, 275 |
| 1.4.0–1.5.3 | `005591ec` | 175, 274, 275 |
| 1.6.0–1.6.1 | `005591ec` | 1947, 1948, 1949, 1950 |

The English assets extracted from 1.4.0 and 1.5.3 both decode
the middle list as Normal, Wide, Narrow, in that order. Their
integer chooser returns 90, 105 and 75 respectively. The 1.6.0
English asset decodes to the same labels as the final list
above. These checks use the text offsets in each package's
own `fedata/text/text.eng`. Other languages and runtime menu
selection remain outside this comparison.

The paired graphics-default envelopes retained in the [display-mode report](original-modern-display-modes.md) resolve a concrete producer beyond the option descriptor. Modern `00472d92` clears EDX, then `00472d9a` writes that zero into `006fbc40`, selecting Automatic through the verified chooser. The projection audit asserts the14-byte sequence and hashes the complete original `00472d10..00472f18` and Modern `00472d10..00472e1c` envelopes. The complete original envelope contains no literal operand for this selector, so the Modern direct reset write is additional within this bounded comparison; computed or transitive original writes are not excluded.

The explicit zero store at `00472d9a` first appears in 1.5.0
and the 14-byte clearing/store sequence matches through 1.6.1.
The checked default routine window in 1.1.0–1.4.0 contains no
literal operand for `006fbc40`. When the store executes, zero
selects fixed 90° in 1.5.0–1.5.3, then Automatic starting in
1.6.0. The default write stays the same across that boundary.
Its result changes because the chooser changes. Whether a saved
file reaches the defaults path follows the separate
[configuration admission rules](original-modern-config-loading.md).


The [configuration-load report](original-modern-config-loading.md) identifies the invalid-size/version route into this default routine. Consequently this is an explicit reset/default policy, not evidence that every startup discards a saved View Angle. Full serialization/migration and later menu writes remain unresolved. In a reconstruction, keep that reset policy distinct from merely interpreting a loaded ordinal: both can select0, but their causes and compatibility implications differ. No settings file or running game was changed.

### View Angle on the ordinary 1.5.3 to 1.6.0 upgrade path

The [header gate comparison](original-modern-config-loading.md#later-header-revisions-also-reset-the-packed-resolution)
shows that 1.6.0 rejects an otherwise admitted version-5 header
and calls display defaults at `00472ad7`. That call writes zero
to `006fbc40`. For a successfully loaded size-`20f0h` configuration
saved with the ordinary 1.5.3 header, this yields Automatic for
each of the three old choices. If a block instead arrives with
an accepted version-6 header and its old ordinal intact, it skips
this defaults call. The chooser then interprets the retained value
under the new mapping:

| 1.5.3 choice | Ordinal | 1.6.0 with version-5 header | 1.6.0 with accepted version-6 header |
|---|---:|---|---|
| Normal | 0 | Automatic | Automatic |
| Wide | 1 | Automatic | Narrow (75°) |
| Narrow | 2 | Automatic | Normal (90°) |

This traces the local loader and chooser decisions. The version-6
column models a preserved payload with an accepted header. No
actual migration, rewrite or later menu override was observed.

The reverse direction is asymmetric. For the same successful read
and post-copy size, 1.5.3 accepts a version-6 header and takes the
sound-only path, leaving the ordinal to its integer chooser. The
four canonical 1.6.0 values then select these angles:

| Ordinal | 1.6.0 choice | 1.5.3 interpretation |
|---:|---|---|
| 0 | Automatic | Normal (90°) |
| 1 | Narrow (75°) | Wide (105°) |
| 2 | Normal (90°) | Narrow (75°) |
| 3 | Wide (105°) | Normal (90°) |

A subsequent successful 1.5.3 save through the ordinary header
refresh stamps version 5. That stamp touches the first 12 bytes,
while the View Angle field is at offset `100h`. A subsequent 1.6.0
load of the resulting version-5 block reaches the default path above.
This is derived from the checked code with no intervening overrides
or file I/O failures. No downgrade or round trip was executed.

## Indexed viewport-slot initialization is another bounded non-producer

The source search now checks a computed-address candidate that a literal-cell scan alone misses. Paired initializer witnesses `00422cf0..00422d9b` and loop tail `00423845..0042386b` are byte-identical and retained by the projection audit. EBX starts0; the saved upper bound is1 when session `006fd3b0==1`, otherwise0. The normal loop increments EBX at `00423865`. Its two clear stores at `00422d78/00422d86` target `005e1010+8*EBX` and `005e1014+8*EBX`.

For that ordinary index domain, those stores cover only DWORD cells `005e1010..005e101c`; they do not initialize the type8 sources `005e1020/2c/30/38`. This exclusion assumes intervening callees preserve the loop state; it does not establish a whole-program bound for other indexed writers using the same bases. In particular, merely noticing that index2 would numerically reach `005e1020` is not evidence that this initializer runs index2.

The separately recovered [Modern scene snapshot helpers](original-modern-viewport-pose.md#extractionblend-identity-and-fixed-descriptor-producers) write the disjoint fixed descriptor at `00661220`, so that established copy is not itself a write to these source cells either. The actual type8 producer/admission and ordering remain unresolved. The useful remaining search is other bulk/computed writers or the type8 selection route, rather than repeating direct-cell scans or treating unrelated scene snapshots as the missing cache capture. No scene initialization or projection code was run.

## Type8 cannot be dismissed as an absent descriptor

The paired file-backed mode-table row at `00552f08` (`00552ec8+8*8`) contains two nonzero pointers, `005de578` and `005de6ac`, in both executables. The expanded initializer witnesses include the common type store `00422dd8` and mode-loop tail `0042383f..0042386b`: ordinary iteration visits modes1..24 and stores the current mode number at descriptor+0. Slot initialization is0, or0/1 for session1, under the previously stated loop-state/callee assumptions.

Consequently, a null row or absence of ordinary mode8 initialization cannot establish that the finalizer's type8 branch is dormant. The table's descriptor addresses are also distinct from projection source cells `005e1020/2c/30/38`; table existence supplies no missing capture writer. Actual publication into primary table `005e10b0`, selection gates and call order must still be followed before claiming that the finalizer executes with those descriptors. This closes an exclusion hypothesis, not runtime reachability or source initialization. The remaining horizon claim therefore stays unresolved. No constructor or camera code was executed.

## Retained CCM fallback can publish the type8 descriptor

The audit now compares complete selection helper `004238b0..00423959` and caller prefix `004251f0..00425232`, both byte-identical in original and official Modern. The caller invokes CCM selector `00423d90` with the context's slot at+0ch. On result`ffffffff`, it requests mode8 through `004238b0` at `00425218`, then dispatches mode8 at `00425228`. Existing [CCM fallback research](ccm-camera-contract.md#empty-count-selector-fallback) establishes one selector-failure condition; actual track/session occurrence remains unmeasured.

For requested mode8, the selector helper bypasses its special callback cases3/4/5/6, indexes `00552ec8+8*8+4*slot`, and publishes the resulting pointer into `005e10b0[slot]` at `0042394d`. With ordinary initialized slot0/1 state and no intervening table mutation, this is the type8 descriptor established above. Thus there is a concrete conditional publication path into the same primary table read by finalizer `004213b0`; its branch cannot be dismissed solely as an unused static descriptor.

This narrows admission but does not establish finalizer call order after that fallback, pointer stability, or projection source initialization. The fallback itself does not directly capture the four source cells. The next decisive static question is the intervening update/finalization chain or another computed producer; runtime observation would be a separate acceptance layer. The publication mechanism is retained between binaries, while the type8 finalizer's changed stores/sequencing remain the already documented difference. No selector, camera or game code was executed.

## Finalizer is stage2 after the scene-render call

The audit now pins complete paired stage dispatcher `00421450..00421471`, preparation wrapper `00421380..004213a1` and viewport wrapper `004bc470..004bc529`; all are byte-identical. The viewport wrapper uses shared context `007a3d14`, publishing incoming viewport tag and slot before calling the dispatcher with EDX0 at `004bc4a4`. That stage runs the pose wrapper `004228e0`, then ordinary projection selection `004dbde0`.

For admitted viewport tags0/1, the wrapper next calls `0041bb50` at `004bc4f3` and scene renderer `004bc160` at `004bc4fa`, then calls the dispatcher again with EDX2 at `004bc509`. Stage2 invokes finalizer `004213b0`; the finalizer first recomputes ordinary projection through `004dbde0`, then tests the primary descriptor and conditionally restores the type8 source cells. Other dispatcher values do not imply that finalizer call.

This establishes local order and narrows the source search to state established before or during those stages, including the intervening callees. It does not prove that the descriptor published by a prior CCM fallback survives unchanged until stage2, or that the source cells were captured. Nor should a post-scene-call centre restoration be presented as proof of the earlier scene's rendered horizon: command buffering, later consumers and transitive rendering effects require their own evidence. The [night-lighting viewport context](original-modern-night-lighting.md) independently establishes tag/slot roles and optional-pass admission. No stage or renderer code was run.

## Scene pointer layout places the unresolved cells beyond the regular pairs

The projection manifest now retains all24 two-pointer rows for modes1..24 at `00552ec8`, verified identical in both executables. Their slot0-to-slot1 spacings vary from`110h` to`13ch`; type8 uses`134h`, while type1 uses`11ch`. The placement is incompatible with treating the observed pairs as consecutive elements of one common-stride array. It does not by itself prove every complete C structure size or exclude a shared base type with mode-specific extensions.

A useful packing model follows from those pointers: if each pair's spacing is used as its individual record extent, the24 pair blocks form an exactly contiguous range `005dda10..005e1010`, with no gaps or overlaps. **Verified:** the pointers, differing spacings and arithmetic adjacency. **Inferred:** that each spacing is the complete allocated structure size; field access/alias evidence is still required to establish that as a layout contract. The known type1 snapshot's11ch-byte copy independently matches one spacing, not every mode's schema.

In that model, projection source cells `005e1020/2c/30/38` lie beyond the regular scene pairs, following indexed viewport state beginning `005e1010`. This rejects the unsupported shortcut of treating the source cells as ordinary fields of the fixed type1 snapshot. It does not rule out out-of-domain indexed writes, a larger trailing object, bulk capture or other aliases. The actual source producer remains unresolved, and no memory allocation or structure boundary was observed at runtime. For reconstruction, keep verified pointer placement, inferred extents and unknown fields explicitly distinct.

## Nearby literal-base search finds no hidden data-held capture pointer

The projection audit now searches both complete executable files for all16 DWORD-aligned address values `005e1000..005e103c`, retaining every overlapping literal match and file offset. All matches map into the code-address range; no initialized-data-held literal of these exact values was found. In particular, nearby values `005e1018/1c` do not reveal an otherwise missed immediate or data pointer to the projection-source neighborhood. Original-only `005e1024/28/34` matches belong to the legacy finalizer loads removed in Modern; they are not producers.

This is a broader but still bounded negative search. It excludes a direct literal/data-pointer lead within that16-value domain, not arithmetic derivation from another base, unaligned address values, byte-offset aliases, encoded pointers or external code. It therefore leaves the actual writer unresolved and changes the next search toward computed stores or source-capture lifetime rather than repeating exact-address scans. No source-cell values or writes were observed at runtime.

## Complete type8 update handler is retained

The resumed audit pins all399 bytes of handler `00425060..004251ef`, through RET at `004251ee`, and asserts original/official-Modern equality. The [paired dispatcher mapping](original-modern-view-offset.md#complete-24-selector-dispatch-mapping) identifies this as selector8's target. Thus the inspected local update body is retained while the finalizer's legacy projection stores and sequencing differ. This is stronger than comparing a few call sites, but not whole-camera equivalence: the handler uses mutable context, other helpers and ambient floating-point state. Its mode label must not be treated as evidence that it captures the four projection-source cells. Required follow-up remains computed/bulk writer and capture-lifetime analysis, followed by finalizer ordering under actual state. No target code was executed.

## Interstage viewport flag helper is not the capture writer

Complete `004349a0..004349c1` (33 bytes) is now pinned and byte-identical in both EXEs. The viewport wrapper calls it at `004bc4ae`, between stage0 and the scene calls. It computes `(context DWORD0 == 1 ? 1 : 0) XOR raw DWORD[006fd4c4]`, stores that result at `00554e4c`, restores EDX/EBP and returns. This is a raw bitwise XOR, not a general Boolean normalization of arbitrary configuration values.

The exact body contains no calls and only this one data store. It therefore cannot capture the missing projection-source values on its ordinary path. This eliminates one concrete intervening callee from the writer search; it does not exclude the larger scene callees or establish every use of the resulting flag. The helper's retained instructions also cannot alone explain a Modern-only mirror-orientation change: input producers and downstream consumers remain relevant. No function was executed.

## Camera dispatch wrapper changes around the retained type8 handler

Following another indexed state-setting route exposes a distinct paired mechanism, without recovering the missing projection-source writer. The [camera-dispatch audit](scripts/audit_camera_dispatch_wrapper.py), run with `python3 analysis/scripts/audit_camera_dispatch_wrapper.py`, pins both complete wrappers at `00426450`, resolves24 table routes and retains the preparer/type8 bodies in [its manifest](evidence/audits/camera-dispatch-wrapper.json). Original ends exclusively at `0042655a` (266 bytes), Modern at `0042649a` (74 bytes); table data at `004263f0..00426450` is separate from either body.

Both take mode in EAX and slot in EDX, index descriptor table `00552ec8 + mode*8 + slot*4`, then call preparer `00426370`. The complete127-byte preparer is identical. Importantly, this lookup and preparer run **before** the unsigned `mode-1 <= 23` handler-range check. The later check therefore does not establish safe handling of arbitrary modes, slots or null descriptors.

Original uses a jump table whose targets are local stubs: each supplies EAX=descriptor, calls its handler and returns through the wrapper epilogue. Modern's table holds handler addresses directly; it supplies EAX=descriptor and EDX0 and performs an indirect CALL. Resolving old stub CALL operands establishes22 routes lead to the same handler addresses in both binaries. Modes15/22 instead change from direct wrapper return to the one-byte RET stub `00426290`. This is a representation/control-flow change, not24 new camera features.

| Selected mode | Original table target and handler | Modern target |
|---|---|---|
|8 | Stub `004264be`, CALL at `004264c0` to `00425060` | Direct `00425060` |
|15 /22 | Return epilogue `00426555` | RET stub `00426290` |
|20 | Stub `0042652a`, CALL to `00426290` | Direct `00426290` |

The399-byte type8 body is identical, but its wrapper contracts differ. Original explicitly saves EBX/ECX/ESI/EBP and supplies EDX=mode−1 at handler entry; Modern uses PUSHAD/POPAD and supplies EDX0. Thus Modern restores entry EAX and all general registers on ordinary return, while the original does not provide the same preservation contract. Neither should be invented as a common scalar-returning C interface without checking caller liveness and each handler's inputs.

After an admitted Modern handler returns, a new block tests `006fd3b0 != 1` and `006fd1cc != 0`. When both hold, it calls `004240c0` with EAX=`00661220` and EDX1 before restoring registers. That fixed descriptor is the same storage followed in the [viewport-pose report](original-modern-viewport-pose.md#extractionblend-identity-and-fixed-descriptor-producers). Original's stubs return without this post-handler block. The new block also follows the RET-stub modes; it does not run after an out-of-range mode takes the wrapper epilogue.

This supplies a concrete changed caller around the retained type8 code and another use of the fixed descriptor. It does **not** establish that `004240c0` captures projection cells `005e1020/2c/30/38`, that the descriptor aliases those cells, or that the horizon moves correctly. The projection source capture/lifetime and visible result remain unresolved. Next work on this branch must trace the fixed-descriptor handler's actual fields/callees or establish a producer alias; repeating literal-cell searches or treating handler-byte equality as whole-wrapper equivalence would miss the observed difference. No game, instruction, callback or Ghidra execution was used.

## Fixed-descriptor handler: changed control input and bounded write set

The camera-dispatch audit now retains complete paired handler `004240c0..00424252` (402 bytes), complete vector-add helper `004dffb0..004dfff3` (67 bytes), and complete orientation helper `00421570..004215b7` (71 bytes). Both callees are identical between original and Modern. Handler changes are confined to `00424101..0042416b`; its prefix and suffix outside that envelope are identical. This resolves the specific next step above for the fixed661220 call.

Original overwrites EDX with global `007922fc` at `00424101` before using it in the local branch. Modern first tests **incoming EDX** at `00424104` and later `0042413c`, and reads that global through EAX instead. Consequently the new dispatcher’s EDX1 is a meaningful added control input, not merely a redundant zero/nonzero convention inferred from the wrapper.

The handler begins with a three-DWORD local offset from descriptor+110h and a base vector from `[descriptor+4]+98h..a0h`. In the ordinary EDX0 path, zero global `007922fc` selects descriptor+50h=`3ca3d70a` (approximately0.02), first local component0, and a scaled object+11ch value for the third local component. Other paths set descriptor+50h=0. Under Modern EDX1, the first local component is also forced0 and the old availability/state-dependent branch is bypassed. In the EDX0/nonzero-global path, object+9a8h states0/1 select raw binary32−0.4/+0.4, while other states select0 in Modern; original specifically zeroes state2 and otherwise can retain the copied component. State-domain invariants and physical meanings remain unverified; preserve the machine branches rather than assuming all inputs fall in0..2.

The common suffix scales the second local component through `[descriptor+8]+10ch`, conditionally flips the third component's sign bit using the indexed flag at `0079c4a0`, transforms the vector with the object matrix at+0c0h, and adds it to the base vector via `004dffb0` with count1 and destination descriptor+14h. It then writes nine orientation DWORDs at descriptor+2ch, using either a forward36-byte copy or `00421570`. The latter negates binary32 elements0/1/2/6/7/8 with x87 FCHS and copies elements3/4/5 as DWORDs. Its floating stores are not a universal bit-preserving sign-XOR promise for exceptional values.

For the actual new wrapper arguments EAX=`00661220`, EDX1, the ordinary write set is:

| Destination | Mechanism |
|---|---|
| `00661270` | Descriptor+50h zero store |
| `00661234..00661240` | Three position DWORDs via vector-add helper |
| `0066124c..00661270` | Nine orientation DWORDs via copy/sign helper |

Ranges in this table have exclusive ends. Remaining writes are to stack locals. With valid source pointers, the verified helper contracts and forward string direction, these destinations do not alias the unresolved projection source cells `005e1020/2c/30/38`. There are no additional indirect/callback calls inside this handler. Thus this **specific fixed-descriptor branch is excluded as their capture writer**; no such exclusion is claimed for arbitrary descriptor pointers or other handlers.

The result still matters to the original/Modern comparison: an added caller uses a changed control input to update shared position/orientation data. It does not recover the projection-cache producer or establish a visible horizon correction. Those remain open, while this branch’s local effects no longer need to be guessed.

## Type1 initializer bulk copies stop before the projection sources

A computed/bulk candidate can now be excluded without repeating the literal-address search. The [focused audit](scripts/audit_projection_initializer_bulk_boundary.py), run with `python3 analysis/scripts/audit_projection_initializer_bulk_boundary.py`, pins both EXEs and retains the identical local block `00422da2..00422f11`, relevant mode/type tables and explicit destination ranges in [its manifest](evidence/audits/projection-initializer-bulk-boundary.json).

Across all24 two-pointer mode rows, the largest descriptor pointer is type1 slot1 at `005e0ef4`; slot0 is `005e0dd8`. These are the last pair in address order, although mode1 is not last in mode-number order. The common initializer uses EAX as descriptor base. For ordinary mode1, its `mode−1` table index0 at `00422c88` selects case `00422ebb` before the existing loop tail. The table target and local instructions are identical in both binaries.

| Initializer write | Record-relative destination, exclusive end |
|---|---|
| Matrix copy:9 DWORDs | `+2ch..+50h` |
| Byte-clear loop:25 bytes | `+58h..+71h` |
| Local template copy:30 DWORDs | `+74h..+ech` |
| Common scalar fields | Captured explicit DWORD offsets through `+10ch` |
| Type1 extension | DWORDs at `+110h`, `+114h`, `+118h`; extra byte at `+69h` and repeated scalar stores remain within the prior bounds |

The manifest enumerates scalar fields, including object/slot fields written before the copies. The type1 extension's last DWORD ends at descriptor+11ch. Thus slot0 writes stop no later than `005e0ef4`, and slot1 writes stop no later than **`005e1010`**, while the unresolved source cells begin at `005e1020`. The bulk-copy instructions do not silently fill the apparent following gap. The separately conditional primary-table publication uses `005e10b0 + 4*slot`, also disjoint under slot0/1.

This establishes bounds for these actual writes, with forward string direction and ordinary initialized mode/slot state. It does **not** infer a universal C structure size from pointer spacing, prove DF for all possible callers, exclude other type cases or earlier/later callees, or establish that the four source cells lack writers. The source pointer to the local template and object matrix affects copied values, not these fixed destination ranges, assuming the ordinary pointer/callee contracts.

The common block and selected type1 tail contain no calls; other initializer calls outside this block retain their prior scope. This closes the specific hypothesis that the highest-address pair's common/type1 initialization spills or copies into the projection sources. The source producer, capture lifetime, finalizer state and rendered horizon remain unresolved. MP160-003 is unchanged; no game or target instructions were run.

## Indexed camera marker/counter writers retain their slot index

The [indexed-state audit](scripts/audit_projection_indexed_state.py), run with `python3 analysis/scripts/audit_projection_indexed_state.py`, searches both complete EXEs for every overlapping literal encoding of bases `005e1010` and `005e1014`, verifies all containing instructions and compares five complete/explicitly bounded envelopes. [Manifest](evidence/audits/projection-indexed-camera-state.json). It accounts for11 references per EXE: eight writer sites and three comparisons. This is exact-base coverage, not a general computed-alias search.

| Base | Writer sites | Observed use |
|---|---|---|
| `005e1010 + 8*slot` | `00422d78`, `00423928/38`, `004239e7/f7` | Initialization clears it; selection helpers temporarily set1 and clear0 around particular mode3/4/5/6 updates |
| `005e1014 + 8*slot` | `00422d86`, `004263bf/ca` | Initialization clears it; preparer conditionally increments it or clears0 |

Complete primary selector `004238b0..00423959`, secondary selector `00423960..00423a18`, preparer `00426370..004263ef` and track-test envelope `00420bf0..00420d56` are byte-identical across original/final EXEs. The track-test envelope includes the two-byte zeroing instruction between saved function ranges; it is not silently dropped. The known Modern dispatcher changes around these retained bodies remain a separate finding above.

The primary selector's marker toggle applies to requested modes3/4/5/6 when the previous selected mode is not19; its mode19 branch dispatches without this toggle. The secondary selector has the corresponding requested-mode toggle. They publish primary/secondary descriptor pointers separately at `005e10b0/005e10b8 + 4*slot`. A marker store is therefore not a capture of projection floats merely because it uses a nearby address.

The preparer takes its counter index from incoming **EDX**. It calls `00420bf0` up to twice before the indexed counter write. This callee saves EDX on entry and restores it in all five normal `RET 10h` epilogues; each also restores EBX/ECX/ESI/EBP. Therefore its internal track-index/vector computations do not replace the caller's EDX slot on ordinary return. This is a verified register contract, not an inference from a conventional C calling convention. Exceptions, invalid pointers, corrupted stack state and complete transitive side effects remain outside that contract.

With a nonnull descriptor object, two nonzero track-test results increment the counter; a zero result clears it. A null object skips those counter writes. The separately captured consumer `004247a9..004247b9` compares this cell with32 at `004247af`, followed by signed JLE at `004247b7`. The machine increment wraps32 bits; a reconstruction should not introduce signed-overflow undefined behaviour or silently replace the signed consumer test with an unsigned test. Actual counter lifetime and admissible duration are unverified.

For ordinary slot0/1, the only indexed destinations here are `005e1010/18` and `005e1014/1c`, excluding the four projection-source cells. The helpers themselves do not validate that slot domain. The manifest therefore retains all wrapped-address alias residues rather than declaring universal non-aliasing: from base1010h, the smallest indices2/4/5 reach source1020h/1030h/1038h; from base1014h, index3 reaches source102ch. Each solution repeats modulo20000000h in32-bit index space. These are arithmetic possibilities, **not observed slot values or evidence of corruption**.

This closes the hidden-EDX-clobber hypothesis for the inspected counter writer and identifies all exact-base marker/counter references. It does not recover the projection-source capture writer or prove every caller stays in0/1. Other computed bases, bulk copies, transitive writes and capture lifetime remain unresolved. No new Modern-only change is attributed to these retained bodies, and MP160-003 remains unresolved.

## Positive loose CCM counts are insufficient to dismiss fallback

The [CCM admission follow-up](ccm-camera-contract.md#positive-file-counts-do-not-exclude-the-type8-fallback) rechecks all eight current loose-file identities/extents and the retained complete selector/helper chain. Positive count still permits distance rejection and a selected-candidate orientation rejection without retry. The orientation gate consumes a binary32 dot-result store but compares its raw DWORD with signed integer threshold3ecccccdh; ordinary floating comparison is not a universal replacement for exceptional bit patterns.

This prevents an unsupported inactivity shortcut: nonempty supplied CCM files do not by themselves exclude the fallback that publishes type8. Loaded geometry keys, actual selection and upstream/x87 state remain unverified. The capture-source producer/lifetime and visible horizon remain unresolved; no runtime or instruction probes were used. Reuse the detailed CCM contract rather than duplicating its arithmetic here.


## Historical153 to160 restore removes integer stores, not float centre mapping

The [historical restore audit](evidence/audits/projection-restore-history.json), reproduced with `python3 analysis/scripts/audit_projection_restore_history.py`, reuses the pinned153/160 archive/EXE identities from the language and official-baseline manifests. Complete type8 restore `004213b0..00421441` differs in75 bytes, all inside `004213d4..00421430`. The prior type8 admission and following bookkeeping are retained in this span.

|Retained float source |Destination in both153/160 |
|---|---|
|`005e1020` |`0056009c` |
|`005e1038` |`005600a0` |
|`005e102c` |`005600a4` |
|`005e1030` |`005600a8` |

153 batches four FLDs and uses FXCH/pop scheduling;160 interleaves each load/store. Both have the same selected source/destination mapping. This is not full machine-state equivalence for exceptional x87 values, exception timing or flags.

160 removes the accompanying legacy integer stores: `005e10a0→0056443c`, `005e1034→00564440`, `005e1024→00564434` and `005e1028→00564438`. At `00421404`, a jump skips42 NOP bytes to the retained bookkeeping at `00421430`. Thus the previously documented original/final removal can now be dated to153→160 for this local path.

The complete272-byte float projection builder `004bf260..004bf370` and662-byte consumer `0041bc90..0041bf26` are byte-identical153/160. Their unchanged centre formula and reads are not the new horizon-offset mechanism. Different dimensions, angle interfaces, camera orientation and other state can still change output.

**MP160-003 remains unresolved:** this dates a concrete local implementation removal, but does not recover the float-source capture writer/lifetime or establish the advertised centred horizon. Do not interpret an unmodified local float mapping as proof that all camera inputs, call ordering or rendered results match. Next follow capture provenance and orientation changes; repeating these exact builder/consumer comparisons will not resolve that gap. No target instructions or game/Ghidra writes were performed.


### The fixed-descriptor camera branch already exists in153

The expanded [153/160 audit](evidence/audits/projection-restore-history.json) compares additional complete boundaries:402-byte fixed-descriptor handler `004240c0..00424252`,74-byte dispatch wrapper `00426450..0042649a`,96-byte table `004263f0..00426450` (retained as data), and399-byte type8 handler `00425060..004251ef`. **All four match exactly153/160.**

Consequently the previously documented original/final added fixed-descriptor call and incoming-EDX contract already exist in153. They are not newly introduced implementation bodies at153→160 and cannot alone identify the release160 horizon fix. Equal bodies can still receive changed inputs or execute in a changed surrounding lifetime; this does not exclude their participation in rendering.

This closes another historical-attribution candidate without claiming the horizon issue resolved. For that claim, prioritize changes outside these retained boundaries and provenance of the projection-source cells. No new whole-program equivalence, source capture writer, runtime order or visible result is established. The exact first introduction of these pre160 camera changes remains unverified.


### Complete bounded camera-region partition153 to160

The expanded [historical audit](evidence/audits/projection-restore-history.json) compares **all28,672 bytes at `00420000..00427000`** in the pinned153/160 EXEs. Exactly91 bytes differ;28,581 match. Every difference is accounted for by the following two regions:

|Region |Changed bytes |Meaning |
|---|---:|---|
|Type8 restore `004213b0..00421441` |75 |Float load/store rescheduling and four removed legacy integer stores, documented above |
|`00421480..00421490` |16 |153 empty frame/return stub plus alignment replaced by160 NOPs |

The153 stub begins PUSH EBP; MOV EBP,ESP; POP EBP; RET, followed by alignment instructions.160 fills all16 bytes with90h. This is an implementation removal; it is not proof of universal machine-state equivalence or that callers can safely execute the new NOP region as a standalone function. Its live reachability is not established here.

Both complete-region hashes and the exact partition assertion are retained in the manifest. **Every byte outside those two regions within this address range is identical.** This is stronger than checking only selected camera bodies, while still an address-bounded statement: data tables elsewhere, external callees, other camera code, changed arguments, call ordering and runtime-generated code are outside it.

No additional camera-body edit in this region can be newly attributed to the160 horizon claim. The investigation should follow changed projection interfaces/dimensions and data/orientation provenance outside the region. The unresolved source capture and visible horizon remain open; this partition does not establish an absence of behavioural change. No target code was executed.


### Historical Full/default origin change reaches projection centre

The [153/160 audit](evidence/audits/projection-restore-history.json) now connects the existing [historical constructor policy](original-modern-frame-setting.md#historical-constructor-changes-boolean-policy-to-two-independent-bits) to the ordinary projection selector. Its complete262-byte `004dbde0..004dbee6` bodies differ only in three chooser-call operand bytes:153 chooser `004dbcc0`→160 chooser `004dbc94`. All rectangle-dispatch instructions remain identical. The153/160 adapter envelope `004becd0..004bed69` likewise differs only in three wrapper-call operands, `004dbce0`→`004dbcc0`.

Thus for non-mirror context and session`006fd3b0 != 1`, both selectors supply the covering rectangle `007cdb88` through the retained adapter. The separately verified153/160 constructor changes its initial Y: old unconditional `D+(D>>1)` versus newD when setting0 clears the shift bit. Both use synthetic heightS. The retained centre builder computes originY+halfHeight. These facts link a historical geometry-policy change to the projection centre, rather than merely noting renamed options.

|Scoped example:1920×1080, Frame Size ordinal0 |153 Full |160 Full, Centered |
|---|---:|---:|
|S=(3×W)>>2 |1440 |1440 |
|D=(H−S)>>1 |−180 |−180 |
|Covering Y |−270 |−180 |
|Derived projection centreY |450 |540 |

540 is the physical display midpoint in this example. These are derived values under ordinary fitting integer dimensions, initialized matching rectangles, the selected non-mirror/non-session1 route and no intervening rectangle writes. The audit records the constructor-evidence hash but does not regenerate that companion audit. Different angles/scales and camera orientation remain separate; this is not a captured horizon or a bit-exact all-input equivalence assertion.

**MP160-003 advances unresolved→partial static support:** a153→160 change removes the unconditional default covering-origin shift and its selected projection path reaches the midpoint. The universal advertised horizon outcome remains unverified because source-cache restoration, initialization/order, later rectangle writes, other contexts and orientation can matter. Full machine/runtime validation is still required before calling it a complete horizon repair. This supersedes the earlier lack of a historically linked default-origin mechanism, without resolving those separate lifetime questions. No target instructions, game or saved database were changed/executed.


### Default centring retains half-pixel integer rounding

The [historical audit](evidence/audits/projection-restore-history.json) now calculates four explicit Full/default examples using the verified constructor formulas. This is host-side formula evaluation, not instruction execution or captured frames. It assumes non-mirror context, session≠1, ordinal0, initialized matching rectangles, no intervening writes and ordinary finite arithmetic.

|Dimensions |S /D |153 centreY |160 centreY |Physical midpoint |160 error |
|---|---|---:|---:|---:|---:|
|640×480 |480 /0 |240 |240 |240 |0 |
|1920×1080 |1440 /−180 |450 |540 |540 |0 |
|1280×1024 |960 /32 |528 |512 |512 |0 |
|1919×1080 |1439 /−180 |449.5 |539.5 |540 |−0.5 |

For nonoverflowing integer W/H, `D=floor((H−S)/2)` makes the160 centre `D+S/2`: exactly H/2 when H−S is even, and H/2−0.5 when odd. These small half-integer examples are exactly representable in binary32; they do not establish every x87 state or extreme integer input. The old unconditional extra shift affects both wide and tall examples. Thus “centred” describes the changed policy, not an exact physical midpoint for every odd dimension or proof of the final visible horizon.

### Both direct routes to the integer projection helpers disappear in 1.6.0

The 1.5.3 executable has two decoded direct calls to each old helper. The projection wrapper calls the origin updater `004fd280` at `004dbd26` and the angle updater `004fd3f0` at `004dbd33`. The [renderer startup wrapper](original-modern-renderer-lifecycle.md#startup-call-sites-for-the-140160-renderer-wrapper) also calls the angle updater at `004f8b38` and the origin updater at `004f8b41`. It passes the renderer's dimensions and fixed angle arguments on that path.

In 1.6.0 none of those four direct transfers remains. The rewritten projection wrapper still calls the float builder `004bf260` at `004dbd2a`, while the renderer wrapper returns before its old projection tail. The complete 528-byte old helper range `004fd280..004fd490` is already all NOPs in 1.6.0. Reproduce with PE RVA `0xfd280` and a linear disassembly search for direct calls or jumps to the two helper entries. This dates the removal at both identified callers and at the old bodies. It does not establish all reads or writes of the old state fields.

The direct operand census also captures removal of the old state block from the type-8 restore path. For the twelve aligned DWORD addresses `00564424..00564450` (inclusive), linear disassembly of 1.5.3 finds 35 instructions naming one of those addresses. Thirty-one occur in the old helper range. The other four are stores at `004213f9`, `0042140b`, `0042141b` and `0042142b` in the type-8 finalizer. The 1.6.0 and 1.6.1 scans yield no decoded direct operands naming those twelve addresses. The finalizer retains its separate float restores.

Reproduce with `objdump -d -Mintel` and match the exact twelve aligned address operands. This census covers direct instruction operands. Computed addresses, pointers stored in data, overlapping access and external modules remain outside its scope.

The 35 decoded operand sites match from the hosted original through every retained release up to 1.5.3. The 528-byte helper range also matches across those builds. The retired state itself remains file-backed in 1.6.0, after those decoded operands and helpers disappear. Reading twelve little-endian DWORDs from PE RVA `0x164424` produces the same values from the original through 1.6.0: `160, 100, 0, 0, 160, 100, 0, 0, 0, 0, 0, 65536`. In 1.6.1 the same 48 raw bytes are all zero. The range lies inside the raw data extent in both versions, so these are file-backed zeros. This dates code and initializer-data changes separately. It leaves later writes and indirect accesses outside the comparison.

In the 288-byte file-backed window `00564380..005644a0`, the only DWORDs that differ from 1.6.0 to 1.6.1 are the five previously nonzero integer projection values at `00564424`, `00564428`, `00564434`, `00564438` and `00564450`. The surrounding bytes in that window match. The separate floating-point projection block at `0056009c..005600b4` also matches across the original and all twelve retained Modern executables. Its six file-backed binary32 values are `1, 1, 0, 0, 320, 240` in scale-X, scale-Y, centre-X, centre-Y, half-width, half-height order. Reproduce by reading PE RVAs `0x164380` and `0x16009c` for 288 and 24 bytes. These are file defaults. The builder and viewport finalizer supply later writes.

The six floating-point state addresses also retain the same number of decoded references. A linear disassembly scan finds 182 matching instructions in each of 1.5.3 and 1.6.0. The only four changes in the matching rows are the type-8 finalizer stores. The old X-scale, Y-scale, X-centre and Y-centre stores at `004213f3`, `00421405`, `00421415` and `00421425` move to `004213da`, `004213fe`, `004213e6` and `004213f2` respectively. Thus the direct-reference delta at this boundary is the rescheduling of those four existing float stores. The other 178 matched instruction rows are identical. The decoded address/operand census matches 1.5.3 in the original through 1.5.2 and matches 1.6.0 in 1.6.1.

Reproduce by comparing the disassembly rows naming `0056009c`, `005600a0`, `005600a4`, `005600a8`, `005600ac` or `005600b0`. This does not compare the full enclosing routines or the values reaching the stores and consumers.

A whole-file literal scan also checked every address in the 48-byte range `00564424..00564454`, including unaligned interior addresses. It found 35 occurrences in 1.5.3, all aligned targets and all at PE HIGHLOW relocation sites. These are the same operands counted above. Both 1.6.0 and 1.6.1 contain zero occurrences. Reproduce by scanning for each overlapping little-endian four-byte address encoding, mapping each matching file offset to an RVA and checking the PE relocation directory. This extends the absence check to literal pointers in file-backed data as well as decoded operands. Relative offsets, computed addresses and other modules are outside the scan.
