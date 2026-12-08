# PrismML llama.cpp fork prism-b12303-ba8becb, SYCL backend

[PrismML's fork of llama.cpp](https://github.com/PrismML-Eng/llama.cpp) adds the `PTQ1_0` ternary weight format
(1.75 bits per weight) used by the Ternary Bonsai models, with SYCL kernels for it, and the MTP draft-head support those
models ship with. Upstream llama.cpp cannot load `PTQ1_0` files.

The fork's tagged source was built without further changes. Because the fork itself carries code that is not in
upstream llama.cpp, intelinside.ai lists it as a custom build on the `llamacpp` runtime.

| | |
|---|---|
| Source | tag [`prism-b12303-ba8becb`](https://github.com/PrismML-Eng/llama.cpp/releases/tag/prism-b12303-ba8becb) = commit [`ba8becbe83fc7026ead9775f9f9696b576f64417`](https://github.com/PrismML-Eng/llama.cpp/commit/ba8becbe83fc7026ead9775f9f9696b576f64417) (2026-12-04, "sycl: port upstream XMX compatibility layer"; fork point upstream b12303) |
| Build base | `intel/oneapi-toolkit:2026.2.1-devel-ubuntu26.04@sha256:902620439b1514a08cedbc7744c8ea6f3e73bd72c234e7f4d246b43aec4fd4a5` |
| CMake | `-DGGML_SYCL=ON -DGGML_SYCL_TARGET=INTEL -DGGML_SYCL_F16=ON -DGGML_SYCL_DNN=ON -DGGML_SYCL_GRAPH=ON -DGGML_SYCL_SUPPORT_LEVEL_ZERO_API=ON -DGGML_SYCL_SUPPORT_XMX=ON -DGGML_NATIVE=ON -DCMAKE_BUILD_TYPE=Release`, JIT (no AOT device list) |
| Runtime image | `ubuntu:26.04` with the oneAPI runtime libraries copied from the build stage |
| Intel GPU user-space in image | from Intel's GitHub releases: compute-runtime (NEO) 26.44.40734.8, IGC 2.43.9 (build 23453), gmmlib 22.10.2, Level Zero loader 1.36.0 |
| Local image | `llama-prism-sycl:ba8becb-oa2026.2.1-cr26.44`, image id `5cc1a944532e` (built 2026-12-05, not pushed to a registry) |

The image prints its build provenance at start-up; the first lines of each run's `logs/server-startup.log` are that
block (source repo, commit, component versions).

## Runtime setting

`GGML_SYCL_PTQ1_T2=all` is a fork-specific environment variable. The model repository's SYCL preset (`mtp-sycl.json`)
recommends it. It switches the fork's PTQ1_0 SYCL kernels to a different implementation; what it changes inside is
not documented here. In a llama-bench check on this rig before these runs (3 repeats, same card), it raised `tg128`
for the 27B PTQ1_0 file from 44.3 to 57.1 tok/s and `pp2048` from 1343 to 2244 tok/s. It is set for every PTQ1_0
result here. The same preset also sets `GGML_SYCL_FA_DEC_DPAS=1`, which was **not** set.

## Rebuild

A standard multi-stage SYCL build: clone the fork at the commit above, configure with the CMake flags above inside the
oneAPI base image, then copy `build/bin` and the oneAPI runtime libraries into an `ubuntu:26.04` image together with the
listed Intel GPU user-space packages.

## Used by

- [`runs/2026-12-08_bonsai-2-5-27b_xeon-676x-4x-b70`](../../runs/2026-12-08_bonsai-2-5-27b_xeon-676x-4x-b70/) (`prismml-ptq1`, `prismml-ptq1-mtp3`)
- [`runs/2026-12-08_bonsai-2-2b_xeon-676x-4x-b70`](../../runs/2026-12-08_bonsai-2-2b_xeon-676x-4x-b70/) (`prismml-ptq1`)
