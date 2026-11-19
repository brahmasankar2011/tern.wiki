# Architecture

```
clients (CLI, HTTP API, Python, C API)
            |
     runtime core (scheduler, KV cache, sampler, model graph)
            |
     backend interface
        /        \
   CPU kernels   CUDA kernels   (plugin backends later)

model loader <-> weight format (Tern format / GGUF ternary types)
tern-convert <-> GGUF and safetensors checkpoints -> .tern files
```

## Rules
1. The runtime talks only to the backend interface.
2. The loader talks only to the weight-format spec.
3. Every kernel has a scalar reference implementation. Optimized kernels must match it before their speed counts.

## Planned crates
- `tern-core`: scheduler, KV cache, sampler, model graph
- `tern-format`: weight reader/writer and spec tests
- `tern-kernels`: CPU SIMD kernels and scalar reference
- `tern-cuda`: CUDA kernels behind a C ABI (optional)
- `tern-server`: HTTP server
- `tern-cli`: `tern` command
- `tern-capi`: C API

## Separate projects
- [tern-convert](Tern-Convert): the converter, in its own repository, so the engine stays small.

## Languages
Rust for the core and CPU kernels, CUDA C++ for GPU kernels, Python for converters and training. See the README for the reasoning.
