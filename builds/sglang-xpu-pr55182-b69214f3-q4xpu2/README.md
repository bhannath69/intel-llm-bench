# SGLang PR #55182 (Qwen4 support) + two XPU patches, Intel compute-runtime 26.44

**Custom runtime.** Released SGLang could not load Qwen4-35B-A3B on Intel GPUs when this was built. This build
combines:

1. Upstream pull request [sgl-project/sglang#55182](https://github.com/sgl-project/sglang/pull/55182) ("Qwen4
   day-0 support", open and not merged), taken at head
   [`b69214f35e86050e9e7663fefb0836c2b630b323`](https://github.com/sgl-project/sglang/commit/b69214f35e86050e9e7663fefb0836c2b630b323)
   (one squashed commit on main `d7fc792a`, 2026-11-26). The PR head has moved since (`87c7111d` on 2026-12-08).
   The result uses `b69214f3`.
2. Two patches of ours, published in [`patches/`](patches/):
   - [`qwen4-xpu-step1-qsa-sync-free.diff`](patches/qwen4-xpu-step1-qsa-sync-free.diff) replaces the sparse-attention
     top-k selection with a vectorised version that needs no host synchronisation, so the decode step can be captured
     as an XPU graph (`--cuda-graph-backend-decode full`). It is the change that makes graph decode work on XPU.
   - [`qwen4-xpu-step2-triton-gates.diff`](patches/qwen4-xpu-step2-triton-gates.diff) lets four of the PR's
     CUDA-only Triton fusions run on XPU, but **only** when an environment variable (`SGLANG_Q4XPU_GATE`, `_SIGMUL`,
     `_SHORTCONV`, `_NGRAM`) is set to 1. None was set for the posted result, so this patch is inactive there.
3. The Intel GPU user-space stack replaced with a newer one (below), leaving Python packages unchanged.

| | |
|---|---|
| SGLang | `1.0.1.dev554+gb69214f35` (read back from the image) + the two patches; image marker `qwen4-xpu steps [step1 step2] on b69214f35e86050e9e7663fefb0836c2b630b323` |
| Python stack | torch 2.14.0+xpu, sglang-kernel-xpu 0.6.0, triton 3.8.0 (XPU), transformers 5.19.0, Python 3.12 |
| Build base | `intel/deep-learning-essentials:2026.1.3-devel-ubuntu24.04` |
| Intel GPU user-space in image | compute-runtime (NEO) 26.44.40734.8, IGC 2.43.9, gmmlib 22.10.2, Level Zero loader 1.34.0 (from Intel's GitHub releases; the build first used NEO 26.27 and was then swapped to 26.44, a measured +5% single-request decode on this model) |
| Local image | `sglang-xpu:pr55182-b69214f3-q4xpu2-neo26.44`, image id `b6c9e7ce5bcd` (built 2026-12-04, not pushed to a registry) |

## Rebuild

1. Build SGLang's XPU image from `sgl-project/sglang` at `b69214f3`, fetched as `pull/55182/head`, on the base image above.
2. `git apply` the two patches in this folder, in order (step1, then step2), in the SGLang source tree.
3. Install the Intel GPU user-space packages listed above in place of the base image's.

## Known limits of this build on B70 (from bring-up, not from the posted run)

- Prefill chunks above 2048 tokens failed with device out-of-memory or device-lost errors at
  `--mem-fraction-static 0.90`, so the posted configuration uses `--chunked-prefill-size 2048`.
- `--mem-fraction-static` has very little margin: with the MTP draft weights loaded, the server needs at least about 0.873.

## Used by

- [`runs/2026-12-08_qwen4-35b-a3b_xeon-676x-4x-b70/sglang-bf16-tp4-mtp`](../../runs/2026-12-08_qwen4-35b-a3b_xeon-676x-4x-b70/sglang-bf16-tp4-mtp/)
