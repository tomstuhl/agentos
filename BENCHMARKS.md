# AgentOS Server Benchmarks

> This page records the May 2026 AgentOS server run. Silicate now develops the kernel as **Zero**. [Read the June CPU benchmark and test conditions](https://github.com/silicatetech/zero/blob/v0.1.0/docs/benchmarks/qwen3-1-7b-zero-vs-linux-cpu-2026-06-03.md).

Last updated: May 17, 2026

This page tracks public-facing AgentOS benchmark milestones and external comparison points. The goal is to compare cautiously: text-generation/decode throughput is not the same as prompt-processing/prefill throughput, and GPU-serving benchmarks are not directly equivalent to CPU-only bare-metal inference.

## Current AgentOS Server Result

| System | Runtime | Model | Mode | Result |
|---|---|---|---|---:|
| AgentOS Server on AMD EPYC 9354P | Native Ring-0, no host OS | Qwen3-1.7B Q4_K_M | CPU-only, 32 generated tokens | 149.3 tok/s |

Validation context:

- Hardware: AMD EPYC 9354P, 32 physical cores / 64 logical CPUs.
- Kernel: AgentOS bare-metal x86_64.
- Model: Qwen3-1.7B Q4_K_M GGUF-derived Boot-LLM.
- Accelerator: none.
- GPU: none.
- Host OS: none.
- Result type: first server validation run, 32 generated tokens.

This is not yet a final `tg128`/`tg256` benchmark suite. The next benchmark protocol should repeat the run with longer generation windows, warmup, repeated trials, and byte/logit validation.

## External Reference Points

| Source | System / Runtime | Model | Mode | Reported Result |
|---|---|---|---|---:|
| AgentOS internal server validation | AMD EPYC 9354P / AgentOS Ring-0 | Qwen3-1.7B Q4_K_M | CPU-only, 32 generated tokens | 149.3 tok/s |
| LLMHardware.io CPU-only guide | Fast desktop CPU / llama.cpp or Ollama class runtime | Qwen3-1.7B Q4_K_M | CPU-only | 10-15 tok/s |
| RunAIatHome Qwen3-1.7B guide | Intel i7-13700K / llama.cpp Q4 | Qwen3-1.7B | CPU-only | 35 tok/s |
| RunAIatHome Qwen3-1.7B guide | Consumer GPU, 6 GB VRAM | Qwen3-1.7B | GPU | up to ~126 tok/s |
| Qwen official speed benchmark | SGLang, 1 GPU | Qwen3-1.7B BF16 | GPU serving, input length 1 | 227.80 tok/s |
| Qwen official speed benchmark | SGLang, 1 GPU | Qwen3-1.7B FP8 | GPU serving, input length 1 | 333.90 tok/s |

Interpretation:

- AgentOS is already far ahead of commonly published CPU-only Qwen3-1.7B figures.
- AgentOS CPU-only is now in the same broad interaction range as some small-model GPU references.
- GPU-serving figures, especially SGLang results, are not apples-to-apples with bare-metal CPU decode, but they show where accelerator-backed AgentOS can go next.
- The most important next public benchmark is a repeatable AgentOS `tg128`/`tg256`-style decode run.

## Methodology Notes

For llama.cpp-style comparisons:

- `pp` means prompt processing/prefill.
- `tg` means text generation/decode.
- `tg128` is a better comparison target for AgentOS Boot-LLM decode than a prompt-processing-only number.
- A benchmark that reports prompt throughput can be much larger than decode throughput and must not be compared directly to generated-token speed.

AgentOS currently reports the generated-token path directly from the Boot-LLM benchmark screen. For public comparison, the benchmark suite should add:

- 128-token and 256-token decode windows.
- At least three repeated trials.
- Active-core count and CPU topology snapshot.
- Exact model hash and quantization.
- Byte/logit accuracy validation result.
- Whether the run is CPU-only, GPU-assisted, or mixed.

## Sources

- llama.cpp `llama-bench` defines prompt processing (`pp`) and text generation (`tg`): https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md
- Qwen3-1.7B Q4_K_M GGUF model details: https://huggingface.co/jc-builds/Qwen3-1.7B-Q4_K_M-GGUF
- LLMHardware.io CPU-only inference guide: https://llmhardware.io/guides/cpu-only-llm-inference
- RunAIatHome Qwen3-1.7B guide: https://www.runaiathome.com/model/qwen3-1.7b/
- Qwen official speed benchmark: https://qwen.readthedocs.io/en/stable/getting_started/speed_benchmark.html
