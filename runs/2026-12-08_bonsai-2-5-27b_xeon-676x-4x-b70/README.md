# Ternary Bonsai 2.5 27B on one Arc Pro B70 (Xeon 676X rig), 2026-12-08

Rig: [`xeon-676x-4x-b70`](../../rigs/xeon-676x-4x-b70/) · intelinside.ai [/rigs/18](https://www.intelinside.ai/rigs/18)
Scope: **smoke**. Four single-request runs per configuration, one per realistic-chat prompt; no power or thermal
logging (see [METHODOLOGY](../../METHODOLOGY.md)).

Model: [prism-ml/Ternary-Bonsai-2.5-27B-GGUF @ 28a7093c](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/tree/28a7093cc25bc151cc2b284c5570f12ce343fdcf),
a 27B dense model with ternary weights and a built-in MTP draft head. Every configuration runs on **one** card
(PCI `0000:a6:00.0`), with f16 KV cache and the chat template's default thinking mode.

## Results

| Configuration | Runtime | Weights | MTP | Decode, 1 request (median of 4) | Range | TTFT (warm) | Prompt tok/s (llama-bench pp512) | intelinside.ai |
|---|---|---|---|---|---|---|---|---|
| [`prismml-ptq1-mtp3`](prismml-ptq1-mtp3/) | PrismML llama.cpp fork ([build](../../builds/llamacpp-prismml-sycl-ba8becbe/)) | PTQ1_0 (6.2 GB) | on, ≤3 drafts | **101.1 tok/s** | 94.6–119.1 | 248 ms | 2,259 | pending |
| [`prismml-ptq1`](prismml-ptq1/) | PrismML llama.cpp fork | PTQ1_0 | off | **55.1 tok/s** | 55.1–55.3 | 193 ms | 2,259 | pending |
| [`llamacpp-q2-mtp8`](llamacpp-q2-mtp8/) | llama.cpp 94524527, stock ([build](../../builds/llamacpp-sycl-94524527/)) | Q2_0 (7.9 GB) | on, ≤8 drafts | **41.3 tok/s** | 36.2–49.8 | 493 ms | 1,043 | pending |
| [`llamacpp-q2`](llamacpp-q2/) | llama.cpp 94524527, stock | Q2_0 | off | **38.8 tok/s** | 38.7–38.9 | 404 ms | 1,043 | pending |

- With MTP on, speed depends on the content being generated. The four prompts span a 1.26× (fork) and 1.38× (stock)
  range, so those rows are posted with the range.
- The fork and stock rows use different weight files (`PTQ1_0` needs the fork). Both builds share the same base image,
  compiler and GPU driver stack, so the build is otherwise held constant. The two MTP rows use different draft
  settings. In an earlier check on this card, the fork was tried at ≤8 drafts / p-min 0.6 and ≤3 / 0.1 (faster, used
  here); the stock build was tried only at ≤8 / 0.6.
- Each MTP-on server ran with one slot (`-np 1`); MTP-off servers had four slots. All posted numbers are
  one request at a time.

## How the numbers trace to the logs

Each configuration folder has `launch.yml`, the harness it ran (`harness/`), its raw output (`logs/`) and the draft
`result.json`.

- `logs/realdecode.log`, `c=1` lines: the four per-request decode speeds. The posted figure is their median. Request 1
  is the first after the server started; its TTFT is high (SYCL kernels compile on first use). The posted TTFT is the
  median of requests 2–4.
- `logs/server-timings.log`: the server's own per-request timing (`eval time … tokens per second`). With MTP on, it
  also has the draft acceptance per request. Example (fork + MTP, request 1): client 97.5 tok/s, server 97.46 tok/s.
- `logs/llama-bench.log` (MTP-off folders): `pp512` and `tg128`, 5 repeats. llama-bench runs without MTP.
- `logs/server-startup.log`: the image's build provenance block and the server's load lines (slots, context,
  speculative decoding on or off).

## Not posted

- `c=4` lines in `realdecode.log`: several requests at once. Kept as raw data.
- `logs/perf.log` (forced-length synthetic test, MTP-off folders): only two requests, and the first one ran cold
  (for example 20.4 vs 39.0 tok/s on the stock build), so these are not used. The realistic-chat runs above have four
  requests each.
