# Qwen4 Native LoRA V4 — NVIDIA Jetson AGX Orin (SM87)

TideBreaker34 — edge inference engineering.

This is an optimized **inference-runtime source release**, not newly trained or merged Qwen weights. Native fused/parallel CUDA LoRA delta execution targets the NVIDIA Jetson AGX Orin's SM87 architecture. It preserves the original quantized base and FP16 adapter; third-party weights and adapter files are not redistributed.

## Verified matched-task results

| Configuration | Correctness | Mean task wall time | Adapter overhead |
|---|---:|---:|---:|
| Adapter off | 10/10 | 1.332 s | — |
| V3 | 10/10 | 1.449 s | 8.78% |
| V4 | 10/10 | 1.371 s | 2.93% |

Five tasks, two runs per configuration; 30 runs total. V4 reduced adapter overhead by approximately 66.6% relative to V3. No matched raw decode throughput baseline was captured, so no tokens-per-second improvement is claimed. Configured context is 262,144 tokens; retrieval was validated at 24,065 prompt tokens, not at full configured context. The published source is the reviewed source-only release, not a claim of binary parity to the private test runtime. The focused server suite recorded 53 passes and two unresolved environment-dependent chat-template failures.

## Reproduce

- [Reviewed V4 source archive](torch-v4-source.tar.gz), from the public reproduction source listed below, with generic example role labels and a normalized documentation path; extract and follow RELEASE-V4.md and the original README.
- [Release notes](RELEASE-V4.md)
- [Matched-task benchmark methodology](BENCHMARK.md)
- [Raw sanitized benchmark data](benchmark.json)
- [Public reproduction source](https://github.com/TideBreaker34/torch/commit/89312dc6c00da94dd5d8e474d6ccecf4ccb43b99)
- [Public benchmark reference](https://github.com/TideBreaker34/torch-orin-bench/commit/d8544eaf52218039abaee152fe542c944593b1bf)

The evaluated base was Qwen4-35B-A3B, UD-Q6_K_XL GGUF, with an FP16 LoRA adapter. Obtain compatible weights and adapters separately from their respective authors under their own licenses. The runtime neither replaces nor claims ownership of those weights.

## License and attribution

Derivative of [skipauthenticate/torch](https://github.com/skipauthenticate/torch) at commit 8aad1bdb8182f167c8c4a7ef4d6129039ca7cce1, licensed MIT. See LICENSE and NOTICE. V4 engineering and benchmark publication by TideBreaker34. No production configuration, credentials, original model weights or private project source included.
