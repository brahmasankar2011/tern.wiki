# FAQ

**Is Tern a fork of llama.cpp or bitnet.cpp?**
No. Tern is written from scratch. Other engines are used only as benchmark baselines.

**Can it run Llama, Qwen, or other ordinary models?**
Not with ternary speedups. It runs models trained as ternary. Ordinary models can be converted with tern-convert, but quality usually drops.

**Does it need an account or internet access?**
No account and no telemetry. Internet is only needed to download models.

**Why Rust?**
Memory safety for a server that handles untrusted input, simple cross-platform builds, and SIMD intrinsics for kernels. CUDA lives in a small C++ crate.

**Will it work with tools built for the Anthropic API?**
Planned for v2.0, as a wire-protocol layer. See [Anthropic API](Anthropic-API).

**How do I convert a model?**
That will be the job of tern-convert. See [Tern Convert](Tern-Convert).
