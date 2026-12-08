# Qwen4-35B-A3B on Arc Pro B70 (Xeon 676X rig), 2026-12-08

Rig: [`xeon-676x-4x-b70`](../../rigs/xeon-676x-4x-b70/) · intelinside.ai [/rigs/18](https://www.intelinside.ai/rigs/18)
Scope: **smoke**. Four single-request runs per configuration, one per realistic-chat prompt; no power or thermal
logging (see [METHODOLOGY](../../METHODOLOGY.md)).

Qwen4-35B-A3B is a mixture-of-experts model with about 3B parameters active per token. Both configurations ran with
the chat template's default thinking mode on.

## Results

| Configuration | Runtime | Weights | Cards | MTP | Context | Decode, 1 request (median of 4) | Range | TTFT (warm) | intelinside.ai |
|---|---|---|---|---|---|---|---|---|---|
| [`ollama-q4km-1c`](ollama-q4km-1c/) | Ollama 0.40.21, stock ([build](../../builds/ollama-sycl-v0.40.21/)) | q4_K_M GGUF (Ollama library) | 1 | off | 262,144 | **74.1 tok/s** | 54.9–75.8 | 202 ms | pending |
| [`sglang-bf16-tp4-mtp`](sglang-bf16-tp4-mtp/) | SGLang PR #55182 + patches, custom ([build](../../builds/sglang-xpu-pr55182-b69214f3-q4xpu2/)) | BF16 ([Qwen/Qwen4-35B-A3B @ 849378c8](https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/849378c8db0d4537b7c6731738147378729d8920)) | 4, tensor parallel | on (NEXTN, 4 draft tokens) | 65,536 | **67.4 tok/s** | 63.6–70.8 | 378 ms | pending |

**These two rows are not a like-for-like runtime comparison.** They differ in weights (4-bit vs 16-bit), number of
cards, speculative decoding and context size. Each is the fastest single-request setup we found for that runtime on
this rig:
- The 4-bit model fits on one card, and Ollama is fastest there with MTP off.
- The 16-bit model only fits across all four cards, and SGLang is fastest with MTP on.

Ollama's low end (54.9) is its first request after start-up, which also loaded the model. Its other three requests
were 74.0–75.8.

## How the numbers trace to the logs

- `logs/realdecode.log`, `c=1` lines: the four per-request decode speeds. The posted figure is their median. The
  posted TTFT is the median of requests 2–4.
- **ollama-q4km-1c:**
  - `logs/server-timings.log` holds the llama.cpp server's own eval speed per request (54.84 on request 1, then
    75.64 / 74.13 / 73.95).
  - `logs/server-startup.log` shows:
    - the card
    - the llama-server command line Ollama generated
    - all 42 layers on the GPU, with the per-layer token-embedding table (13,428 MiB) memory-mapped in system RAM
    - 262,144-token context
    - the line confirming speculative decoding was off
  - `Modelfile` is the one-line override that switches the MTP head off.
- **sglang-bf16-tp4-mtp:**
  - `logs/server-decode.log` holds SGLang's 1-second decode windows with MTP accept length (mean 2.36 accepted tokens
    per step over all 124 windows, which include the `c=4` part).
  - `logs/server-startup.log` shows weight loading per card (26.9 GB each), KV cache allocation and graph capture.

## Notes

- GPU firmware on this rig is no longer uniform: one card reports 31.1062, the other three 31.1058. By the per-address
  MEI firmware read it is very likely `0000:64:00.0`, which only the SGLang row uses. See the
  [rig page](../../rigs/xeon-676x-4x-b70/).
- Decode in the Ollama configuration slows as the context fills (attention cost grows with context length). These
  prompts are under 100 tokens.

## Not posted

- `c=4` lines in both logs. In the Ollama configuration (`OLLAMA_NUM_PARALLEL=1`) the four requests were queued, not
  concurrent. Kept as raw data.
