# llama.cpp 94524527 (master, 2026-12-01), SYCL backend

Stock llama.cpp: upstream master built without code changes. It is not a release tag; the commit is pinned instead.

| | |
|---|---|
| Source | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) commit [`94524527648367390024e2b48d29cd7b1dd417db`](https://github.com/ggml-org/llama.cpp/commit/94524527648367390024e2b48d29cd7b1dd417db) (2026-12-01) |
| Build base | `intel/oneapi-toolkit:2026.2.1-devel-ubuntu26.04@sha256:902620439b1514a08cedbc7744c8ea6f3e73bd72c234e7f4d246b43aec4fd4a5` |
| CMake | `-DGGML_SYCL=ON -DGGML_SYCL_TARGET=INTEL -DGGML_SYCL_F16=ON -DGGML_SYCL_DNN=ON -DGGML_SYCL_GRAPH=ON -DGGML_SYCL_SUPPORT_LEVEL_ZERO_API=ON -DGGML_SYCL_SUPPORT_XMX=ON -DGGML_NATIVE=ON -DCMAKE_BUILD_TYPE=Release`, JIT (no AOT device list) |
| Runtime image | `ubuntu:26.04` with the oneAPI runtime libraries copied from the build stage |
| Intel GPU user-space in image | compute-runtime (NEO) 26.44.40734.8, IGC 2.43.9 (build 23453), gmmlib 22.10.2, Level Zero loader 1.36.0 |
| Local image | `llamacpp-sycl:9452452-oa2026.2.1-cr26.44`, image id `1577b240e6e5` (built 2026-12-01, not pushed to a registry) |

This is the same recipe and the same component versions as
[`llamacpp-prismml-sycl-ba8becbe`](../llamacpp-prismml-sycl-ba8becbe/); only the source tree differs. The Bonsai
results on the two builds are therefore a fork-vs-upstream comparison on otherwise identical images, but they use
different weight files (`Q2_0` here, because upstream cannot load `PTQ1_0`).

## Used by

- [`runs/2026-12-08_bonsai-2-5-27b_xeon-676x-4x-b70`](../../runs/2026-12-08_bonsai-2-5-27b_xeon-676x-4x-b70/) (`llamacpp-q2`, `llamacpp-q2-mtp8`)
- [`runs/2026-12-08_bonsai-2-2b_xeon-676x-4x-b70`](../../runs/2026-12-08_bonsai-2-2b_xeon-676x-4x-b70/) (`llamacpp-q2`)
