# Original versus official Modern: loading artwork tiling and progress setup

## Scope and binaries

Static comparison of matched routine `00494cb0` in the supplied original and official Modern executable. The report records tile-grid arithmetic and progress-state writes. It does not establish final pixels or all behavior of downstream raster/text helpers.

- Original `nfs3_org.exe`: SHA-256 `b390be67925b2ad0857fc67dd6431ce68be597253eaa47c30789dc885a19d51b`.
- Official archive `nfs3.exe`: SHA-256 `240a083a78ac3b836f0bdf3fe643a1c6568c12eefa5a186a2f6edd808596dca6`.
- Existing paired function inventory records 748 bytes at this entry, with 480 differing bytes. The name `RenderTiledLoadingArtworkAndInitializeProgressBounds` comes from the maintained Modern database. Its same-VA comparison window is not a recovered original name or boundary: original autoanalysis body ends at `00494f9f` (752 bytes), Modern at `00494f9b` (748 bytes). The matched routines have materially different tile and progress calculations.

## Raster and tile grid

Both routines obtain four viewport bounds through `004beb20` and set `0079f288` to one (`00494cec`). The source rectangle record passed in EAX differs: original `007cdac0`, Modern `007a2740` (`00494cf6`). Modern uses the [centred 4:3 reference rectangle](original-modern-viewport-geometry.md); this is a destination/reference-space change, not evidence that the input image pointer itself differs.

| Property | Original | Official Modern |
|---|---|---|
| Scale factors | Bounds at `[EBP+0x4a]` and `[EBP+0x4e]` are multiplied by floats `0053bddc` and `0053bde0` (`00494d00–d2f`) | Same bounds multiplied by floats `0053bdcc` and `0053bdd0` (`00494d00–d2f`) |
| Live tile-allocation extent across `00431bc0` | `EDX=0x20`; `ECX=EBX=0x10` (`00494d1e–d32`) | `EDX=0x100`; `ECX=EBX=0x10` (`00494d1e–d32`) |
| Live grid-count values across raster selection `004eada0` | `ECX=0x14` (20), `EBX=0x0f` (15) (`00494d37–d4b`) | `ECX=3`, `EBX=2` (`00494d37–d4b`) |
| Per-tile source step | `ESI*32` and `EDI*32` (`00494dbb–dc5`) | `ESI*256` and `EDI*256` (`00494dbb–dc6`) |
| Last tile origin override | No special last-tile override; indices remain stepped by 32 | Last X-column origin is forced to `0x180` (384), last Y-row origin to `0xe0` (224) (`00494dc6–de9`) |

The Modern grid is explicitly three columns by two rows, with 256-unit steps and edge origins of 224 and 384. Those final origins make the last tile overlap the preceding tile in each axis when interpreted as tile origins. In the original, the 20-by-15 grid and 32-unit steps have no corresponding edge-origin override. This is an arithmetic difference; the renderer's coordinate orientation, source-resource dimensions and final crop are not fully established here, so it is not a universal claim about visible coverage.

`00431bc0` resets cached render state and preserves EDX; it is not a tile-size API. The following `MOV EAX,EDX` carries the chosen square tile extent to allocator `004ef190`. Likewise `004eada0` selects an active raster window; ECX/EBX are held grid counts, not arguments describing a grid to that helper. The source X origin is carried in EDX and Y in EBX to the tile/read and destination draw paths. This corroborates 20 X columns × 15 Y rows versus 3 X columns × 2 Y rows: **300 versus 6 tile iterations** on the ordinary loop path. It does not measure performance or successful allocation/rendering.

The inner loop calls `004f2cb0` to obtain per-tile data, then `004d4080` to prepare the tile. **Both versions** call floor helper `004f1c30` for positioned coordinates and ceiling helper `004f2d78` for scaled extents. Original uses a QWORD 32.0 step, spills the floor/ceil results through binary32 locals, then calls truncation helper `004dfd56` before integer stores. Modern uses its explicit selected origins/256 extent, spills products to double before floor/ceil, and converts those integral results directly with FISTP. Thus floor/ceiling is retained behavior, not an introduced replacement for simple truncation. For ordinary representable screen-size integers, the extra old truncation need not change the integral result; exceptional/large values and x87 status are not proven equivalent.

Both create a 640×480 staging raster: EDX is set to 480 at `00494d55`, retained across color-conversion helper `004ef760` and fill helper `004ef1b0`, then paired with EAX=640 at allocator call `00494d76`. `004ef760` converts an RGB value and saves/restores EDX; it does not set a raster height. The callsites/preservation establish requested dimensions, not allocation success or final screen size. Both paths fill/select staging storage, draw the source into it and later dispose of temporary objects; complete failure/ownership behavior remains separate.

The 1.0.0 disassembly locates these four direct integer stores at `00494e1c`, `00494e30`, `00494e44` and `00494e58`, immediately after the two floor and two ceiling calls. All four call-and-store pairs remain at those addresses in 1.6.1. The separate progress/text rewrite also already uses direct FISTP at `00494ecc` and `00494ee7` in 1.0.0. Together these account for two distinct parts of the first-release loading-screen rewrite: tile bounds keep explicit floor/ceiling before the store, while the new progress/text expressions store directly using the active rounding mode. The original’s earlier truncation addresses `00494c71` and `00494c7c` fall within the new label-formatting helper at `00494c60` in 1.0.0. They have no paired conversion at those addresses.

## Progress and text bounds

The progress setup differs after raster cleanup:

- **Modern (`00494ea8–4f50`):** clears `00561b3c` and sets `00561b34` to `-1`, formats the ellipsis label through `00494c5c`, and computes a vertical bound as `[EBP+0x46] + FISTP([EBP+0x76] * 448.0)`, storing it at `0079f284` (`00494ec0–ed5`). It computes a horizontal coordinate as `[EBP+0x42] + FISTP([EBP+0x72] * 10.0)` and calls `004d1000` (`00494edb–ef0`). It then computes `[EBP+0x42] + [EBP+0x4a] * 0.015625`, stores the FIST-converted value at `0079f280`, and stores the unconverted x87 result at `0053bddc` (`00494ef5–f11`). The source bounds and scales used here were set earlier in the routine; this code establishes the arithmetic, not the semantics or visible placement of the progress UI.
- **Original (`00494ecc–4f79`):** draws localized text ID `0x18c` through `004d1850` and `004df690`, with scale-derived values at `0053bdf0` and `0053bdf4` passed through truncation helper `004dfd56`, then calls `004d1000` with the resulting registers and stack argument (`00494edb–f41`). It derives `0079f284` and `0079f280` from an x87 sequence involving DWORD `007cdac8`, float constants `0053bdfc` and `0053bdf8`, and the truncated text coordinates (`00494f42–f73`). It does not use Modern's explicit `448.0` and `10.0` bound expressions or its `[EBP+0x4a] * 1/64` write.

The old x87 stack sequence is preserved in the capture, but the complete meaning of its two progress globals depends on the unverified contract of `004d1000` and associated renderer state. Accordingly, this comparison does not translate these globals into a progress-bar width, fill direction, or screen location.

The original formats localized string ID `0x18c` with `%s` (format at `0053bdd8`). The 1.0.0 formatter at `00494c60` instead fetches ID `0x1e0` and applies `%s...` from `00538c24` without checking whether the returned string is empty. An empty translation therefore yields the three dots on this path. Version 1.2.0 adds the destination clear at `00494c62` and skips formatting on an empty translation at `00494c71..00494c76`. Version 1.4.0 moves that already-guarded helper to `00494c5c`, and the final build retains the branch and format. See the [paired formatter and overlay comparison](original-modern-pending-overlay.md#the-overlay-and-adjacent-label-formatter-changed-at-different-releases). This separates the first-release label change from the later suppression of a bare ellipsis. In the local backup `fedata_org/text/TEXT.ENG` (SHA-256 `fb27fe75c9f8f6ee3d65058db0b2732ed14e1dd7aef9f1c5e5481d4078a74bcc`), ID `0x18c` reads “Press Escape Key To Abort” and `0x1e0` reads “Loading”. The official 1.4.0 and 1.6.1 archive members `fedata/text/text.eng` contain the same two strings. Read each little-endian offset at `4 * ID`, then the NUL-terminated string at that offset. The lowercase copy in the local backup matches the 1.6.1 archive member byte for byte and therefore gives no independent original asset evidence. The original and 1.0.0 retained reference archives do not ship this member. The executable changes the selected message from the abort prompt to “Loading...” for these English inputs. Actual asset selection and pixel output remain untested. All seven retained packages from 1.4.0 through 1.6.1 include six `fedata/text/text.*` members. Across the 42 entries checked for ID `0x1e0`, every value is nonempty and each language’s value is byte-identical across releases. German includes a trailing space, which the formatter preserves before appending the ellipsis. The five retained 1.0.0–1.3.1 packages lack those members. The blank-label branch therefore has no witness among the checked shipped translations. Other local assets or lookup outcomes remain outside this comparison.

The label change does not remove the loading sequence’s Escape polling. The original and 1.0.0 retain direct calls to the key/abort helper `004a33d0` at `004a348b`, `004a34b2`, `004a34db`, `004a3528` and `004a357f`. The final build still reaches that helper through its progress-update path at `004955be`. See the [loading input and timing trace](original-modern-loading-timing.md#consumer-and-input-cancellation) for the latch contract. The frequency and user-visible effect of cancellation were not tested.



Run `python3 analysis/scripts/audit_loading_artwork_difference.py` (Python `pefile`, GNU `objdump`). The [manifest](evidence/audits/original-modern-loading-artwork.json) records full matched initializer spans, helper preservation/rounding witnesses, binary identities and exact float constants. Raw assembly remains ignored under `analysis/captures/modern-differences/loading-artwork/`.

## Limits and evidence

The address spans above were checked in raw `objdump -d -Mintel` captures made from the two hash-pinned executables. The Modern-only prior notes at [detailed analysis](detailed-analysis-notes.md#tiled-loading-artwork-and-progress-bounds) report the same staging-raster size and Modern tile origins, but that earlier note describes a different installed Modern hash; the claims in this report are rechecked against the official archive binary named above.

The callers in the existing Ghidra notes invoke this routine from `LoadAndRenderRaceLoadingArtwork` at `0049512d` and `0049513e`; this report does not re-identify or validate their runtime reachability. Tile object layout, whether the helper inputs represent texels or another unit, the loaded image dimensions, clipping, renderer behavior, allocation failures and final display are unresolved. No game, graphics backend, probe, or test was run; no executable or Ghidra project was modified.

## Early Modern already has the six-tile loading-artwork path

**Verified static historical correspondence; image quality untested.** The [early/final audit](evidence/audits/loading-tile-history.json), reproduced with `python3 analysis/scripts/audit_loading_tile_history.py`, pins author-hosted1.1.0 and official final EXEs. Both request square extent256 at`00494d23` and grid counts3/2 at`00494d3e/00494d43`. The retained 1.0.0 EXE already has this setup. All five
retained EXEs from 1.0.0 through 1.3.1 match the 748-byte early window
(SHA-256 `68ea56baf641768ca62f8ab1fbf7b7042cb807c74589a0b69fa6348bc9b4f1b3`).
All seven retained EXEs from 1.4.0 through 1.6.1 match the final window
(SHA-256 `1acb94808f1eee324abac9660275ea67210be728c7a86e2ad2d1bec82c56e616`).
Compare 748 bytes at PE RVA `94cb0h` in each archived `nfs3.exe`.

The transition from 1.3.1 to 1.4.0 changes exactly nine bytes in `00494cb0..00494f9c`. This is an explicit envelope, potentially including padding, not a new assertion about RET/function boundaries:

| Differing byte locations | Classification |
|---|---|
|`00494d11`, `00494d1a` |Two scale-read operands relocate; paired binary32 values match |
|`00494ebc` |Relative-call displacement changes target`00494c60`→`00494c5c` |
|`00494f0d/22/37/4c/61/70` |Six absolute progress-state store operands relocate |

The latter stores and changed callee are not transitively proven equivalent by this check. Their relocation does not itself imply a new image algorithm. The original/final grid, origins, floor/ceiling conversion and staging-raster comparison above remains the evidence for300 small-tile versus6 larger-tile iterations, rather than an inferred performance measurement.

**MP100-016 advances to partial support:** early Modern already contains the concrete loading-image tiling change retained in final. “Better rendering” remains a visual judgment requiring actual image/raster/provider evidence. No measured quality, successful uploads, speedup or universal loading path is claimed.

**MP100-017 remains vendor-only.** This loading-artwork mechanism is not evidence that sprite-edge glitch lines are fixed. The separately checked [dashboard tile builder](original-modern-view-overlay.md#complete-dashboard-tile-builder-is-retained) is byte-identical in the original/final pair, and the [shape-conversion comparison](original-modern-shape-conversion.md) primarily changes descriptor acquisition/fallback. Neither establishes a newly introduced sprite UV inset or edge-padding mechanism. Asset/atlas dimensions, sampling state and specific sprite submission paths remain the required follow-up; unchanged code can still consume changed data. No game, raster, driver, new instruction probe or Ghidra write occurred.

### The progress code follows all six relocated stores

The 1.3.1→1.4.0 initializer shifts its six binary32 destinations down by four bytes. A paired instruction check against the final layout finds the corresponding readers: the two multiplies at `004951c2` and `004951d5` follow `0053bdd8/0053bddc` to `0053bdd4/0053bdd8`. Two x87 loads follow `0053bde0/0053bde8` to `0053bddc/0053bde4`, and two DWORD loads follow `0053bde4/0053bdec` to `0053bde0/0053bde8`. The last four readers move from `00495275/0049527b/0049529c/004952a2` to `00495284/0049528a/004952ab/004952b1`. Thus these checked consumers use the relocated values. Final also reads the vacated `0053bdec` address at `0049527e`. The follow-up below identifies its historical counterpart. Reproduce by scanning the two executables with `objdump -d -Mintel` for operands in this data range.

The multiply at `0049527e` uses the same binary32 value as the earlier multiply at `0049526f` in 1.3.1. Its file-backed operand moves from `0053bdf0` to `0053bdec` and keeps bytes `0a d7 23 3c` (approximately 0.01). The following scale of 240.0 also keeps its bits and shifts from `0053bdf4` to `0053bdf0`. The 1.4.0 archive already contains both relocated values and reads the first at `00495282`. Thus the reused address reflects the data shift. The surrounding input and floating-point control flow still differ and require separate comparison.

The input and control-word changes land at separate boundaries. In 1.3.1 the calculation loads control word `0079f3f4` at `00495262` and reads the incoming float from `[EBP+0x1c]`. In 1.4.0 it instead reads the estimator result from `[EBP-0x10]`, stored at `00495261`, but still loads the same control word at `00495275`. Version 1.5.0 keeps that estimator input and drops the local control-word load before the multiply. This persists through 1.6.1. The arithmetic in those later builds depends on the x87 state on arrival at the calculation. The missing local load alone does not determine that precision. [Estimator and caller comparison](original-modern-loading-timing.md)

In 1.4.0 the ordinary progress-draw completion at `00495589..004955af` resets x87, saves the reset control word, clears precision and rounding bits with mask `0xfffff0ff`, and loads the masked word before returning. A completion branch can loop back for another draw first. In 1.5.0 the progress body has neither the entry reset/load nor that inline completion sequence. The same reset/save/mask pattern appears in the separate helper at `004955d4`, whose callers are covered by the [x87 history](og-modern-x87-precision.md). The 1.5.0 change therefore removes both local transitions on this path. It leaves inherited precision and the transitive effects of renderer calls open.

### The progress geometry retains its viewport scaling helper

In final, the progress draw path calls `00495190` at `00495332`, with EAX, EDX, EBX and ECX pointing to four 32-byte-spaced records starting at `0055e4c4`. The helper reads two viewport-derived integers via `004beb20`, multiplies them by the two relocated binary32 scales, and applies the resulting factors to the first two floats in each record in place. The complete 147-byte helper at `00495190..00495223` differs between the supplied original and final only in the absolute scale operands at `004951c2` and `004951d5`. The retained 1.3.1 helper has the same instructions and uses the intermediate addresses documented above. Therefore the viewport scaling operation survives the loading-progress rewrite while its input factors and upstream geometry can differ. This establishes the local record writes, with final projection and pixels still unverified.

The next 573 bytes, `00495332..0049556f`, also match between the original and final EXEs. This span starts at the scaling call, applies bounds and clipping tests, and contains quad submission through `004c12e0` at `00495549`, followed on that path by flush and page flip at `00495563` and `00495569`. The later completion branches differ, as recorded in the [page-flip history](original-modern-lockwindow-history.md#executable-page-flip-slot-and-direct-call-sites). To reproduce the bounded comparison, read 573 file-backed bytes at PE RVA `0x95332` in each baseline. The retained span establishes shared local submission code. Its inputs, driver calls and pixel output can still differ. [Quad submission](original-modern-dialog-input.md)

All twelve retained Modern EXEs match the original in both the 573-byte submission span and the 351-byte quad helper at `004c12e0..004c143f`. The viewport scale operands use the early addresses through 1.3.1 and the relocated addresses starting in 1.4.0. This places the 1.4.0 progress changes in the input, state storage and completion paths already traced above. Reproduce by extracting each `nfs3.exe` and comparing file-backed bytes at PE RVAs `0x95332` (573 bytes) and `0xc12e0` (351 bytes), then checking the operand DWORDs at RVAs `0x951c4` and `0x951d7`.
