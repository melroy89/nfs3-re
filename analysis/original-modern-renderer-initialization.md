# Original versus Modern: renderer initialization dispatch

## Evidence and scope

Static comparison of the supplied original/backup and official Modern v1.6.1, with the exact fingerprints in the [renderer loader report](original-modern-renderer-loading.md). Reproduce using `python3 analysis/scripts/audit_renderer_selection_difference.py`; the [manifest](evidence/audits/original-modern-renderer-selection.json) retains complete selector spans, dispatch targets and file-backed strings/state pairs. No target, DLL or instruction probes were executed. Selector values below are observed code values, not authenticated original UI labels.

## Original: numeric selection before loading

Original `004b59c0` saves the EAX selector, clears `007a3a6c` and `007a3a70`, rejects unsigned values above 10, then dispatches through `004b5994`. The table and candidate-name table give:

| Selector | Candidate name | Branch target |
|---:|---|---|
| 0 | nulla.dll | `004b59ef` |
| 1, 2 | softtria.dll, softlina.dll | `004b5a28` |
| 3, 4 | voodooa.dll, voodoo2a.dll | `004b5ab8` |
| 5 | ragea.dll | `004b5bef` |
| 6 | d3da.dll | `004b5c76` |
| 7, 8 | powervra.dll, powervra.dll | `004b5d65` |
| 9, 10 | empty strings | `004b5e0a` |

Each of the six loading branches calls `004f87e0`, then `004f8830` and `004f8930`; each tests `00564364` and calls `004f2a7d` when zero. The wrapper's environment override can replace these candidates, so the name table does not prove which DLL actually loads. Branches 9/10 instead invoke the message path and `004f2a7d`. The out-of-range path invokes `004b5e50` and `004f2a7d`. The [shared terminal ExitProcess boundary](original-modern-startup-requirements.md#shared-termination-chain-reaches-exitprocess) is now verified for exit-wrapper paths; full diagnostic sinks and pre-exit hook completion remain unverified.

Branch 3/4 invokes `004f8b50` with `SST_SLIDETECT="0"` before loading. After loading it invokes the same helper with empty strings for `SST_RGAMMA`, `SST_GGAMMA`, `SST_BGAMMA`, `SST_GAMMA` and their four `SSTV2_` counterparts. EBX=1 requests replacement in these calls. In `004f8b50`, an empty supplied value with that flag becomes null before SetEnvironmentVariableA at `004f8ba1`; subsequent code also updates runtime environment bookkeeping. These are environment-removal requests, not numeric gamma values of zero. API success and actual driver effects remain untested.

Branch 6 calls GetDesktopWindow, GetWindowDC and GetDeviceCaps with property index 12, then takes its diagnostic path when the result is signed-less-than 8 (`004b5c76..004b5c92`). These API identities were read from the original import table. It then performs additional renderer calls before the shared-looking state sequence. These operations are absent from Modern's smaller type-dispatch body, but may have counterparts elsewhere or in the DLLs.

## Early Modern keeps the jump table but narrows startup selection

The eleven DWORD targets at `004b5994` match in the hosted original and all five retained Modern EXEs from 1.0.0 through 1.3.1. From 1.1.0 through 1.3.1, however, the [name classifier](original-modern-environment-grid.md#where-the-horizon-off-payload-comes-from) supplies only indices 0, 1, 4 and 6 to the startup call at `004b60d6`.

| Original index omitted by the classifier | Effect on this startup route |
|---|---|
| 2 | The software setup arm still runs for index 1. |
| 3 | The Voodoo setup arm still runs for index 4. |
| 5 | The dedicated Rage setup arm at `004b5bef` is no longer selected. |
| 7, 8 | The dedicated PowerVR setup arm at `004b5d65` is no longer selected. |
| 9, 10 | The explicit diagnostic arm at `004b5e0a` is no longer selected. |

The index now selects setup policy for a configured driver, whose name is resolved separately. This verifies the loss of distinct startup arms through the ordinary classifier. It leaves runtime compatibility with external DLLs open. Reproduce by reading 44 file-backed bytes at PE RVA `0xb5994` in each archived EXE and checking the classifier stores and call described in the linked evidence.

### What the dedicated Rage setup did

In the hosted original, selector 5 sets `007a3a6c=1` at `004b5bfa` before invoking the loader wrapper. If setup proceeds, it sends ordered selector/payload pairs `(10,2)`, `(4,1)`, `(6,1)` and `(2,0)` through slot `009ef96c`, with a call through `009ef970` between the first two requests. It sets `007a3a68` and `007a3a60` to 1 before the selector-6 request, then clears `007a3a64` and sets the [display-mode budget input](original-modern-display-modes.md) `0055fed0` to 2 MiB.

The entire 135-byte arm at `004b5bef..004b5c76` matches in the hosted original and 1.0.0. In 1.1.0 the arm changes its name-loading setup but retains the identical request and store tail at `004b5c1d..004b5c76`. In 1.2.0 through 1.3.1 the arm skips the local loader call at `004b5c00` and the clear at `004b5c62`, while preserving the requests and 2 MiB store. These later instructions remain outside the ordinary startup selector's output range. Compare those file-backed spans in the archived EXEs, then disassemble the changed arm from `004b5bef`. This records the original setup recipe and dates which parts remain in the executable. Actual device state and whether another setup path issues equivalent requests are separate questions.

### The Rage setup flag controls three pixel conversion branches

The original selector-5 store at `004b5bfa` enables three local behaviours through DWORD `007a3a6c`.

| Read | Effect when set to 1 |
|---|---|
| `0049ce6c` | Replaces a just-written WORD of exactly `0x8000` with `0x8001`. This site tests bit 0. |
| `004d1edb` | Selects the WORD resampling path that remaps `0x8000` to `0x8001`. That path bypasses the zero-mode flag update for samples with bit 15 clear. |
| `004d28a3` | Enables a 4444 conversion adjustment that can set bit 0 when the high nibble is nonzero and the lower three nibbles are zero. |

The reader windows at `0049ce59..0049ce79`, `004d1edb..004d1f13` and `004d28a3..004d28bc` match byte for byte in all 13 retained EXEs. The selector-5 store survives through 1.3.1, after ordinary startup stops selecting that arm in 1.1.0. From 1.4.0 through 1.6.1 the decoded direct stores only clear the cell. Reproduce by comparing those half-open PE VA spans and filtering `objdump -d -Mintel` output for `0x7a3a6c`. This links the original producer to surviving conversion code. Indirect writers and visible pixel effects remain unverified. [Resampler contracts](detailed-analysis-notes.md#conditional-word-resampling-remap-004d1e60)

## Modern: load configured driver, then dispatch by type

Modern `004b5a58` first invokes configuration `004b5844`, optional DirectDraw compatibility dispatch, and loader `004f84a8`, then clears `007a3a68`, `007a3a60` and `007a3a6c`, and calls `00517620`. Failures route through diagnostic helper `004b570c`; this audit does not assume that helper returns or terminates in every context.

The type parser documented in the loader report supplies nonzero masks: generic=1, s=2, v=16 and d=64. `004b5ab6` uses BSF to select the **lowest set bit**, rejects indices above 6, and jumps through `004b5a3c`:

| Lowest bit index | Mask example | Target | Local setup |
|---:|---:|---|---|
| 0, 5 | 1, 32 | `004b5bfb` | Immediate return after prior common initialization |
| 1, 2 | 2, 4 | `004b5acd` | Software-like state sequence, then `00431c50` |
| 3, 4 | 8, 16 | `004b5b78` | Set both `007a3a68/60` to 1; common hardware-like state sequence |
| 6 | 64 | `004b5b0f` | Same two flags, five table-driven state calls, then hardware-like state sequence |

Only the parser's four normal masks are established configuration outputs. The other table cases are not evidence of selectable supported drivers. BSF with zero input has no defined destination value; do not invent a safe zero-mask contract from the normal nonzero parser outputs.

## Retained sequences and important differences

All state calls below use retained `_THRASH_setstate@8` slot `009ef96c`; pairs are **selector, value**, inferred from the observed push order. Slot `009ef970` is called between setup groups; its implementation is outside this audit.

- Original software branches and Modern `004b5acd` both issue `(10,2)`, `(3,0)`, call slot `009ef970`, then `(4,0)`, `(6,0)`, `(2,0)` and call `00431c50`.
- Modern d-type emits five pairs from file-backed table `0055fd94`: `(13,1)`, `(13,0)`, `(4,2)`, `(206,1)`, `(104,1)`. It then emits `(10,2)`, `(104,0)`, calls slot `009ef970`, then `(4,1)`, `(6,1)`, `(2,0)`. This is not equivalent to merely loading a different DLL.
- Modern v-type emits `(10,2)`, calls slot `009ef970`, then `(4,1)`, `(2,0)`. It does not issue the explicit `(6,1)` present in the Modern d-type branch. Original Voodoo setup also omits selector 6 in its inspected branch.
- Modern software/d/v paths reach the fog check at `004b5bb0`. If configured fog is nonzero, `(21,4)` is tried; a zero result clears `007a3a54`. Then `(21,0)` is issued unconditionally. This proves a query/result gate, not the undocumented selector's full semantics or visible fog correctness.
- Those paths next read descriptor fields `+0x14/+0x20`, take their unsigned minimum and reduce the configured texture extent until it fits. See the [texture comparison](original-modern-texture-limits.md). The software branch jumps to the same common block at `004b5b0a`; the generic target returns directly and skips it.

Original branches also write `0055fed0` with fixed values 4 MiB, 8 MiB or 2 MiB, plus distinct flags at `007a3a64/68/60/70`. Modern does not perform those same stores in this initializer, and `0055fed0` has a different documented role in Modern's border code. Do not carry original global meanings into Modern just because the address matches.

## Limits and remaining work

The tables and instruction sequences are verified static evidence. Driver category names are interpretation from candidate names/configuration letters; state-selector meanings remain opaque unless independently established. The [lifecycle comparison](original-modern-renderer-lifecycle.md) now traces original callback installation, the actual original `00517610` counterpart and Modern’s direct `00517620` mode path. Complete error-helper and descriptor-consumer contracts remain pending. The [registry/selector follow-up](original-modern-registry.md#original-selector-precedence-and-call-chain) now traces registry names, fixed command-line priority and the direct setup-to-initializer chain. Higher-level callers, alternate selector writes, DLL implementations and actual renderer behavior still need comparison. Historical release introduction cannot be dated from original versus final alone.

## DX5 common-route trial consequence

The [DX5 cross-component comparison](original-modern-dx5-reference-pair.md#exe-fog-trial-connects-to-the-rejected-dx5-selector) now resolves the final DX5 handler used by the common `(21,4)` trial: selector15h returns0, so this route clears a nonzero FogSupport flag. Its bundled INI omits the opt-in key. This conditional result must not be transferred to the generic initialization path, other DLLs or unobserved later state. The existing DX7 mapping remains a separate backend case.
