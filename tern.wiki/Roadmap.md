# Roadmap

## v0.x: Pre-alpha (now)
- [x] Project scaffold, licensing, governance, CI
- [ ] Ternary weight format spec
- [ ] tern-convert v0.1: GGUF and safetensors readers, exact and quantize modes ([details](Tern-Convert))
- [ ] Scalar reference implementation that loads a model and generates text

## v1.0: CPU engine
- [ ] Packed-weight CPU kernels (AVX2, AVX-512, ARM NEON)
- [ ] Paged KV cache and continuous batching
- [ ] OpenAI-compatible server
- [ ] Benchmarks against llama.cpp on identical hardware

## v2.0: Beta: Anthropic API and CUDA
- [ ] Anthropic Messages API compatibility
- [ ] Streaming in Anthropic's event format
- [ ] CUDA backend (int8 and ternary kernels)
- [ ] Quantized int8 KV cache
- [ ] Multi-GPU tensor parallelism
- [ ] Tool use

Dates are not committed. Priorities may change based on what works.
