# Texture loading: descriptor queries and progress milestones

## Scope and evidence

[The reproducible static audit](scripts/audit_texture_loading_followup.py) pins both executable hashes and compares three complete same-address function envelopes. [The manifest](evidence/audits/texture-loading-followup.json) records span hashes and retained disassembly locations. No game, renderer, allocation or instruction probes were executed.

| Entry / saved Modern label | Envelope, exclusive end | Bytes | Difference |
|---|---|---:|---|
| `0049c5c0` SelectSupportedDriverTextureType | `0049c5c0..0049c5f9` | 57 | About-query call replaced by descriptor-cache load |
| `004d3f50` CreateTextureFromShape | `004d3f50..004d4075` | 293 | About-query call and following TEST removed |
| `004d5370` LoadSharedSfxTextureDescriptors | `004d5370..004d56a3` | 819 | Four binary32 progress immediates changed |

Names are saved analysis labels. All bytes outside the changes described below are identical in each complete envelope.

## Texture-type selector reuses the cached descriptor

At `0049c5c5`, original calls `_THRASH_about@0` through `009ef980`; Modern substitutes NOP plus `MOV EAX,[007a3a5c]`. The [renderer loader](original-modern-renderer-loading.md) verifies that export binding and cache, while the [lifecycle report](original-modern-renderer-lifecycle.md) records cache refresh. This is another consumer of the cache policy also observed in [shape conversion](original-modern-shape-conversion.md).

Both versions immediately load the pointer at descriptor `+30`, test bit 0 of byte at its `+0c`, and return type 3 if set. Otherwise they test bit 0 at `+1c`; if set, return type 7. If neither bit is set, they call `00401010` with message pointer `0053c5f0`, then have a continuation returning 7 if that call returns. The diagnostic/fatal path must not be rewritten as an ordinary successful fallback merely because a return instruction follows it.

Neither version checks descriptor or nested pointer for null in this body. Modern's descriptor comes from prior cache setup rather than a fresh query. Validity, freshness and query side effects remain separate from the retained selection logic.

## Texture creator removes a locally discarded query

Original `004d3f63..004d3f6b` calls the same about export and executes `TEST EAX,EAX`. Modern replaces that eight-byte region with `JMP 004d3f6b` and six NOPs. The next original instruction reloads EAX from its saved input; there is no branch consuming the query's zero/nonzero result. This proves removal of that direct query, not that its external side effects or incidental register changes were irrelevant in all DLLs.

The 266-byte suffix `004d3f6b..004d4075` is byte-identical. Both still call converter `004d37a0` at `004d3f97`, allocate/update through renderer slots `009ef968/009ef964`, calculate output texture-coordinate fields and release the temporary buffer. The converter itself changed, as the linked shape-conversion report documents, so this identical suffix does not establish identical texture contents.

The full 293-byte texture creator at PE RVA `0xd3f50` matches the hosted original in all eleven retained Modern EXEs through 1.6.0. In 1.6.1 its only edit is the eight-byte query-and-test replacement. Compare the same 293-byte span after extracting each archived EXE. This dates the caller-side deletion to the release that replaced the converter's own query with a cached descriptor load. The texture creator still invokes that converter, so the two changes remove distinct queries along the same local call chain. External driver effects and texture output remain unmeasured.

The Modern saved body union omits the six NOP bytes and therefore reports 287 body bytes and two changed in-body bytes. The complete envelope has 293 bytes and eight changed bytes. This is a coverage-boundary distinction, not conflicting measurements.

## Shared effect textures receive lower progress milestones

Four PUSH-immediate arguments to retained progress routine `00495230` change:

| PUSH instruction | Original binary32 | Modern binary32 |
|---|---:|---:|
| `004d53a6` | 36.0 | 10.5 |
| `004d54cc` | 37.0 | 11.0 |
| `004d55cf` | 38.0 | 11.5 |
| `004d55e5` | 39.0 | 12.0 |

These four constants account for all eight changed bytes in the 819-byte loader. Its calls, asset-related instructions and output stores otherwise remain byte-identical. These are nominal progress inputs, not elapsed seconds or evidence of faster loading. The [indexed-texture progress report](original-modern-texture-progress.md) records another redistributed loading interval, and [loading timing](original-modern-loading-timing.md) explains downstream throttling/estimation; reuse those analyses before interpreting displayed progress.

## Reconstruction and limits

### Release-note correspondence: redundant about queries

MP161-005's full source bullet says that `thrash_about` is no longer called when unnecessary. The paired texture bodies above supply direct static support for that mechanism: original's query/TEST at `004d3f63` is bypassed, and the query at `0049c5c5` becomes a descriptor-cache read. The local-car archive consumer below provides another cache substitution. These changes reduce the inspected direct calls; they do not establish that every removed call was side-effect-free, that every renderer tolerates the same descriptor lifetime, or that loading is measurably faster. The altered progress values are a separate mechanism and cannot serve as a speed benchmark. Original-versus-final evidence also does not date the changes specifically to v1.6.1. The catalog therefore records partial support, with the exact executable mechanisms established and historical/performance consequences open.

**Bounded work status: done; confidence: verified static comparisons.** Preserve the selected version's descriptor source, removed/retained external calls and float-bit arguments. Do not add a null fallback or treat removed queries as provably pure without qualifying the renderer interface.

Still unverified are actual texture availability/allocation, descriptor lifetime across renderer resets, all DLL implementations, visible texture output and progress timing. Those affect runtime validation and external-interface reconstruction. No executable bytes, saved Ghidra state or maintained reconstruction sources were changed.

## Local car archive loader also reuses the descriptor cache

The expanded [same audit](scripts/audit_texture_loading_followup.py) now verifies complete `00488a80..0048923b` (1,979 bytes), saved as `LoadLocalCarArchiveShapeMetrics`. Its only difference is the six-byte instruction region `00488a8e..00488a94`: original calls `_THRASH_about@0` through `009ef980`; Modern uses NOP plus `MOV EAX,[007a3a5c]`. The following 1,959 bytes and initial 14 bytes are identical. The [manifest](evidence/audits/texture-loading-followup.json) retains full hashes and disassembly.

This establishes another concrete cache consumer. It does not establish a changed archive path, parser, dimensions or installed asset merely because the function is an asset loader. The retained code can still produce different results if the cached descriptor differs from a fresh query or if other callees/data differ. Cache initialization, freshness and query side effects retain the earlier limitations. **Bounded status: done; confidence: verified complete static body.** No asset or target execution was performed.

### The 1.6.1 cache change preserves both texture caller routes

The complete local car archive loader at `00488a80..0048923b` and texture-type selector at `0049c5c0..0049c5f9` each change by five bytes in 1.6.0→1.6.1. In both bodies the fresh about call becomes a NOP and a cached descriptor load. All remaining bytes, including the capability tests, match.

Both releases have the same decoded direct callers of the type selector at `0049c606` and `0049c62c`. The first forwards the returned type in the argument list to renderer slot `009ef968`. The second branches on type 3 versus 7 before choosing its upload path. The local caller window `0049c600..0049c66c` matches in both EXEs. Reproduce by comparing these half-open spans and filtering the decoded call operands for `0x49c5c0`. The descriptor source changes at this boundary. The local tests and their consumers still act on the returned fields as before, and runtime formats depend on those fields.
