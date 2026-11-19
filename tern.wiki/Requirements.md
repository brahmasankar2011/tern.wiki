# Requirements

## To run Tern (planned)
| Item | Minimum | Recommended |
|---|---|---|
| OS | Linux, macOS 12+, Windows 10/11 (64-bit) | Linux or macOS |
| CPU | x86-64 with AVX2, or ARM64 with NEON | AVX-512 or Apple Silicon |
| RAM | 4 GB free for ~2B ternary models | 8 GB+ |
| Disk | ~2 GB per model | SSD |
| GPU | Not required | NVIDIA CUDA GPU (v2.0) |

## To build Tern
- Git
- Rust (stable, via rustup) and Cargo
- A C/C++ compiler (Clang or GCC; MSVC on Windows)
- Python 3.10+ with PyTorch, safetensors, and numpy (converters and reference model)
- CUDA Toolkit and NVIDIA driver (v2.0 only)
- Profilers: perf (Linux), Instruments (macOS), VTune or uProf (x86), Nsight (CUDA)

### Windows notes
- Git for Windows; run `git --version` in a new terminal after install.
- Visual Studio 2022 with C++ tools if you build native code or CUDA.

## To maintain the project
- A GitHub organization, so the project outlives any one person
- CI on Linux, macOS, and Windows
- Code-signing certificates for release installers
- License notices for every dependency and model
