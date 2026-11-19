# Benchmarks

Benchmarks are part of the product. Every published number must be reproducible.

## Metrics
| Metric | Method |
|---|---|
| Decode tokens/sec | Fixed prompt and output length, batch 1 |
| Prefill tokens/sec | Long prompt, batch 1 |
| Throughput | Concurrent requests with continuous batching |
| Memory | Peak RSS including KV cache at several context lengths |
| Energy | Tokens per joule (RAPL, powermetrics, or NVML where available) |
| Quality | Perplexity and logit agreement versus a PyTorch reference |

## Rules
- Same hardware, same model, same settings for every comparison.
- Include the exact command, machine details, and OS version.
- Correctness before speed: a kernel change must pass the reference check first.
- Results go in `bench/results/`.

## Comparison points
llama.cpp and other ternary engines, used only as baselines. The Microsoft BitNet (bitnet.cpp) run is a useful reference point for tokens/sec on the same machine.
