# Why Tern

## The idea
Ternary models store each weight as -1, 0, or +1. A matrix multiply then becomes adds, subtracts, and skips. That cuts memory traffic and energy per token, which matters most on CPUs and edge devices, where decoding is limited by memory bandwidth.

## What Tern does differently
- **Ternary-first.** Weight storage, kernels, and the loader all assume ternary. Ternary is not one more quantization type bolted on.
- **KV cache as a first-class problem.** Once weights are small, the KV cache dominates memory at long context. Quantized and paged KV cache are core features.
- **Swappable backends.** The runtime talks to a backend interface, not to one kernel library.
- **Open by design.** Apache-2.0, no CLA, DCO sign-off, and community governance.

## Non-goals (for now)
- Beating vLLM on large multi-GPU clusters with big batches. There ternary's advantage over int8 shrinks, because decoding becomes compute-bound.
- Running ordinary (non-ternary) models at ternary speed. Ternary gains require models trained as ternary.
- A GUI app. Tern is an engine first.

## Honest caveat
Efficiency gains depend on having natively trained ternary models. Converting an ordinary model after training loses quality.
