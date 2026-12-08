# Ollama 0.40.21, SYCL backend (bundled llama.cpp b12973)

Stock Ollama: the upstream release, built with llama.cpp's SYCL backend for Intel GPUs. No code changes. Ollama's
build applies its own llama.cpp compatibility patches (`llama/compat/*.patch`) as part of its normal source build,
and those are part of the release.

| | |
|---|---|
| Source | [ollama/ollama v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) = commit `e0e730131950d51c7a75b4381237212d9d1652e1` (read back from the image) |
| llama.cpp | b12973, Ollama's own pin for this release (it carries the `qwen4exp` architecture) |
| Backend | SYCL, `GGML_SYCL_F16=ON`, JIT; oneAPI 2026.1 compiler runtime |
| Intel GPU user-space in image | compute-runtime (NEO) 26.31.39395.13, IGC 2.40.13, gmmlib 22.10.0, Level Zero loader 1.32.0 |
| Local image | `ollama-b70-sycl:v0.40.21-b12973`, image id `0824b86cd163` (built 2026-12-05, not pushed to a registry) |

The Ollama registry refuses `qwen4` manifests to Ollama versions before 0.40.21, so the model was pulled with this
build.

## Settings that matter for the result

- `OLLAMA_FLASH_ATTENTION=1`. Without it, long prompts crash the llama.cpp server on this GPU.
- The library model `qwen4:35b-a3b-q4_K_M` includes an MTP draft head, and Ollama uses it by default. On this card MTP
  was slower at every context depth tried, so the posted result switches it off with a one-line Modelfile
  (`PARAMETER draft_num_predict -1`, kept next to the run's `launch.yml`). The server log line
  `no implementations specified for speculative decoding` confirms it was off.

## Used by

- [`runs/2026-12-08_qwen4-35b-a3b_xeon-676x-4x-b70/ollama-q4km-1c`](../../runs/2026-12-08_qwen4-35b-a3b_xeon-676x-4x-b70/ollama-q4km-1c/)
