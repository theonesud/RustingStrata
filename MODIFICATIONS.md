# Modifications

This is a modified version of RustingStrata. RustingStrata is created by Vasyl Trefilov. The original project is https://github.com/RustingStudio/RustingStrata. This version is distributed under the RustingStrata License 1.0 in `LICENSE.md`.

Base: upstream `origin/main` at `e145a23` (merged 2026-12-04, after tag `v1.4.6`).

## Changes

### CPU split for small single-request prefills

File: `src/gpu_model/prefill.rs`.

In a single-request prefill, upstream copies every missed expert of a chunk to VRAM over PCIe. With a model much larger than VRAM, a prefill of only a few hundred tokens touches most experts of every layer. Each agent turn then pays a near-fixed copy cost.

Two environment variables add a split. Both are off by default, so the default behaviour is unchanged.

| Variable | Default | Effect |
|---|---|---|
| `STRATA_CPU_PF_ROWS=R` | 0, off | The CPU runs each missed expert that has at most R rows in the chunk. It uses the existing batch-path code (`cpu_moe::expert_rows`). Busier missed experts still copy over PCIe. |
| `STRATA_CPU_PF_MAX_TOKENS=T` | 0, all chunks | Apply the split only to chunks of at most T tokens. Large prompts keep the upstream path. |

Measured with Qwen3.6-35B-A3B Q4_K_M on an RTX 3060 Ti 8 GB, i5-12400F, with a replay of recorded agent sessions: `R=8`, `T=1024` cut the replay time by 7.6% against the same flags without the split. Cold prefill at 4K and 32K was not slower.
