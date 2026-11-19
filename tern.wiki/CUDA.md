# CUDA backend (planned, v2.0)

## Requirements
- NVIDIA GPU. The card model determines which compute capability and kernel features are available.
- NVIDIA driver and CUDA Toolkit, matched to each other.
- Windows: Visual Studio 2022 with C++ tools for the host compiler.

## Design
- Lives in the isolated `tern-cuda` crate, behind a C ABI.
- Int8 activation kernels first, then ternary weight kernels.
- Same correctness tests as the CPU path. Compare outputs to the CPU result before comparing speed.

## Testing
A GPU is required to test this path. CI may not have one, so GPU tests can run on a self-hosted runner or be marked as manual.
