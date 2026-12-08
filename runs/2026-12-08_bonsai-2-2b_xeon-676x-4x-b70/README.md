# Ternary Bonsai 2 2B on one Arc Pro B70 (Xeon 676X rig), 2026-12-08

Rig: [`xeon-676x-4x-b70`](../../rigs/xeon-676x-4x-b70/) · intelinside.ai [/rigs/18](https://www.intelinside.ai/rigs/18)
Scope: **smoke**. Two single-request runs per configuration; no power or thermal logging (see
[METHODOLOGY](../../METHODOLOGY.md)).

Model: [prism-ml/Ternary-Bonsai-2-2B-gguf @ a6032a50](https://huggingface.co/prism-ml/Ternary-Bonsai-2-2B-gguf/tree/a6032a5089ac27e96be3a80c7b42d1ad0bd89887),
a 2B dense model with ternary weights. One card (PCI `0000:a6:00.0`), f16 KV cache, no speculative decoding.

## Results

| Configuration | Runtime | Weights | Decode, 1 request (mean of 2) | TTFT | Prompt tok/s (llama-bench pp512) | intelinside.ai |
|---|---|---|---|---|---|---|
| [`prismml-ptq1`](prismml-ptq1/) | PrismML llama.cpp fork ([build](../../builds/llamacpp-prismml-sycl-ba8becbe/)) | PTQ1_0 (0.43 GB) | **327.3 tok/s** | 41 ms | 20,488 | pending |
| [`llamacpp-q2`](llamacpp-q2/) | llama.cpp 94524527, stock ([build](../../builds/llamacpp-sycl-94524527/)) | Q2_0 (0.55 GB) | **286.1 tok/s** | 59 ms | 11,993 | pending |

Measured with the forced-length synthetic test (`perf.py`: 420-token prompt, exactly 256 output tokens, greedy). A
model this small decodes fast enough that fixed per-token overhead matters, so the forced-length test, which is
independent of content, is used here.

## How the numbers trace to the logs

- `logs/perf.log`, `c=1` lines: the two posted runs (fork 331.57 and 323.09; stock 285.98 and 286.22 tok/s).
- They come from a **second pass** of `perf.py` on the same running server. The first pass is kept in
  `logs/perf-warmup.log`, and an earlier server session in `logs/perf-first-session.log`. In both, the first request
  is much slower (37.4 tok/s on the stock build, 224 on the fork) because SYCL kernels compile on first use. Every
  later request matches the posted numbers.
- `logs/server-timings.log`: the server's own per-request timing, covering both passes.
- `logs/llama-bench.log`: `pp512` and `tg128`, 5 repeats.

## Not posted

- `c=4` lines in `perf.log`: several requests at once, kept as raw data.
