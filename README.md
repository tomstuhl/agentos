<p align="center">
  <img src="./assets/logo-wordmark.svg" alt="AgentOS" width="600">
</p>

# AgentOS is now Zero

Silicate released **Zero v0.1.0**, the first public source release of the AgentOS kernel, on June 19, 2026. On an AMD EPYC server the Rust kernel boots directly on the hardware, loads Qwen3-1.7B, and generates tokens on the CPU. The release includes the kernel, the Quarks language tools, and the SilicatePack model packer under the GNU AGPLv3 or later.

**[Explore the Zero repository](https://github.com/silicatetech/zero)** · [Get the v0.1.0 source release](https://github.com/silicatetech/zero/releases/tag/v0.1.0)

## Try Zero

A quick way to start is to test SilicatePack, the tool that converts model weights into Zero’s native `.smodel` format. This check uses Python 3 and creates its own small test inputs.

```sh
git clone --branch v0.1.0 --depth 1 https://github.com/silicatetech/zero.git
cd zero
python3 tools/test_silicatepack.py
```

To boot the kernel, follow the build instructions for x86-64 or ARM64. For an inference run you supply the model weights separately. The model guide explains how to package weights for your target CPU. [Kernel build instructions](https://github.com/silicatetech/zero/tree/v0.1.0#quick-start) · [SilicatePack guide](https://github.com/silicatetech/zero/blob/v0.1.0/docs/silicatepack-guide.md)

## What ran on hardware

The May 17 AgentOS report records **149.3 tokens per second** for a 32-token run of Qwen3-1.7B on a single AMD EPYC 9354P. In the June 3 run on the same CPU model, Zero loaded the weights in its native format and generated 32 tokens at **169.8 tokens per second**. [Original AgentOS benchmark](BENCHMARKS.md) · [Zero measurement and test conditions](https://github.com/silicatetech/zero/blob/v0.1.0/docs/benchmarks/qwen3-1-7b-zero-vs-linux-cpu-2026-06-03.md)

The project also checks a fixed input on x86-64 and ARM64. After 28 transformer layers, both inference paths return the same next-token ID, `25`. This gives contributors a specific result to check when they change the kernel. [Reference boot sequence](https://github.com/silicatetech/zero/tree/v0.1.0#boot-sequence)

## Project history and contact

The original AgentOS manifesto and May project overview explain why we built the kernel, how the agent runtime was designed, and the thinking behind the desktop mockups. Development continues in the Zero repository. [AgentOS manifesto](MANIFESTO.md) · [May 2026 overview and diagrams](https://github.com/tomstuhl/agentos/blob/e3005ae2547c2ec660eb0870150140459d5fe587/README.md) · [Contribute to Zero](https://github.com/silicatetech/zero/blob/main/CONTRIBUTING.md)

For hardware test results, technical questions, or partnerships, contact Tom Stuhl at [Tom.Stuhl@nefesh.ai](mailto:Tom.Stuhl@nefesh.ai).
