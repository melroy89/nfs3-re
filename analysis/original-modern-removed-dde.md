# Original DDE browser code and Modern address reuse

## Evidence and boundary

The [outside-function inventory](original-modern-outside-function-index.md) lists a 621-byte Modern NOP run at `004901c3..00490430`, containing 619 changed bytes. The [focused static audit](scripts/audit_removed_dde_region.py) identifies the original instructions beneath that run and captures complete surrounding original routines. The [manifest](evidence/audits/removed-dde-region.json) pins both executable hashes, span hashes, import bindings and strings. No game, browser or instruction probe was run.

The run starts **inside** the original six-byte conditional branch at `004901c0`, not at a function entry. Original autoanalysis having no function entry overlapping this run does not make its contents padding: an unrecognized original routine begins earlier at `00490140`, and a callback begins at `004902f0`.

## Original mechanism

| Original extent, end exclusive | Verified mechanism |
|---|---|
| `004900b0..00490106` | Tests instance DWORD `0055e358`; existing nonzero value returns 1. Otherwise passes callback `004902f0`, the instance address and two zero arguments to imported `DdeInitializeA`. Its zero-result path returns 1; failure paths clear the instance and return 0. |
| `00490110..00490133` | If instance `0055e358` is nonzero, calls imported `DdeUninitialize`; then clears the DWORD. |
| `00490140..004902ee` | Saves incoming EAX string pointer. If the instance is zero, exits returning 0. EDX=1 selects string `NETSCAPE`; other values select `IExplore`. It creates service/topic handles, with topic `WWW_OpenURL`, then calls `DdeConnect`. A nonzero connection leads to string construction and `DdeClientTransaction`; all local exit paths return EAX=0 regardless of the transaction result. |
| `004902f0..0049042c` | Callback ends with `RET 32`. It branches on several numeric transaction selectors, calls `DdeQueryStringA` with buffer limit 200 and code-page argument 1004, and compares one queried string against `NETREPORT` through `004ee310`. Exact event meanings and callback outputs need a full contract review. |

The import names are established by decoding original six-byte indirect-jump thunks `00533eb6..00533ee0` and resolving their IAT operands. This is stronger than finding DDE names in unrelated string data.

On the successful connection branch, the URL routine starts its local buffer with a quote, copies the caller-supplied bytes while prefixing each quote with a backslash, appends a quote, then appends the exact string `,,0xFFFFFFFF,0,,,NETREPORT`. The transaction call includes constants `0x20b0` and 1000. These are observed arguments; this report does not assign an independently verified timeout unit or transaction-selector name. The local buffer reserves 0x108 stack bytes in total, including saved locals; no input-length bound is apparent in the retained copy loop. This is an original behavior to preserve or deliberately address in a future port, not a newly tested failure.

## Modern difference and limits

Modern uses this address neighborhood for [overlay helpers](original-modern-view-overlay.md) and the [loading-progress estimator](original-modern-loading-timing.md). The latter ends at `004901c3`; the following 621 bytes through `00490430` are all NOPs. Consequently, same-address calls into `004900b0` in Modern must not be interpreted as calls to the old DDE initializer.

Both executables still statically import the same seven DDE functions: `DdeClientTransaction`, `DdeConnect`, `DdeCreateStringHandleA`, `DdeGetLastError`, `DdeInitializeA`, `DdeQueryStringA`, and `DdeUninitialize`. The audit explicitly verifies this. Import retention is not evidence that Modern still invokes the removed code, nor does this local removal prove that every DDE route is gone.

The separate [ShellExecute wrapper](original-modern-shell-open.md) exists in both executables with its documented owner-argument change. Thus “browser launching removed” would exceed the evidence. Original callers, callback registration reachability from actual startup, and whether this path was already inactive in the supplied original remain unresolved. No connection to multiplayer protocol, race simulation or replay precision is established.

## Bounded caller and pointer search

The audit additionally scans every executable section for E8/E9 rel32 byte candidates targeting the four original entries (`004900b0`, `00490110`, `00490140`, `004902f0`), and every file byte for their absolute little-endian DWORD encodings. In the original it finds **no rel32 candidate for any of the four**, and only one absolute encoding: callback operand `004900cb`, in the initializer's `PUSH 004902f0` at `004900ca`. No absolute encoding of the initializer, cleanup or URL routine entry was found.

Modern has two rel32 candidates to reused address `004900b0`, at `004900f4` and `0049012b`; those belong to the separately documented overlay code. It has no candidate to the other three addresses and none of the four absolute encodings. The manifest retains the search scope and exact results.

This makes **retained legacy code with no identified direct caller** a supported description of the supplied original. Dormancy is an inference, not proven unreachability: these byte searches exclude interior entry points, computed/table-relative aliases, external callers and runtime-generated addresses. They also do not establish instruction boundaries for positive candidates. Therefore removing this block is not evidence of a user-visible browser regression or improvement. Further caller work should require a concrete pointer/control-flow lead rather than assuming that an original code body must have been active.

**Bounded status: done; confidence: verified static bodies, NOP replacement, named imports and strings.** Remaining work is original caller/registration tracing and any specifically authorized runtime validation. No executable, Ghidra database, raw reference export or maintained reconstruction source was modified.

## The browser command strings are cleared in 1.4.0

The 120-byte initialized-data window `0055e358..0055e3d0` contains 79 nonzero bytes in every retained Modern release from 1.0.0 through 1.3.1. They belong to five strings: `WWW_BeginProgress`, `WWW_Alert`, `WWW_MakingProgress`, `WWW_SetProgressRange`, and `WWW_EndProgress`. The entire window is zero from 1.4.0 through 1.6.1.

A whole-file exact ASCII scan finds one copy of each string in every earlier build and zero copies in every later build. Extract the root executable from each archive, read 120 bytes at PE RVA `0x15e358`, and count the five byte strings to reproduce. This dates the string removal to the same boundary as the retired browser code. It covers these literal encodings in the examined executables.

Across 1.3.1, 1.4.0 and 1.6.1, all seven USER32 DDE imports retain the same IAT slots and six-byte jump thunks. A decoded CALL/JMP scan of the seven thunk entries and their IAT operands finds 14 callers in 1.3.1, all in `004900b0..00490430`. In 1.4.0 and 1.6.1 it finds only the thunk bodies themselves referencing the IAT slots. The executable therefore retains the static bindings after removing the observed direct call paths. Computed transfers and calls in other modules are outside the scan.
