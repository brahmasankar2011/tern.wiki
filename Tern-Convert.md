# tern-convert

**tern-convert** is a standalone tool, in its own repository, that converts model weights into Tern's `.tern` format so the Tern engine can load them.

> **Status: planned.** Nothing on this page is released yet. It describes the design that the first version will follow. Details may change before v0.1.

## What it does

tern-convert reads a model from one of two sources and writes a single `.tern` file:

| Input | Notes |
|---|---|
| Hugging Face **safetensors** (one file or a folder of shards) | Also picks up `config.json` and `tokenizer.json` if present |
| **GGUF** files | F32, F16, and BF16 tensors are read directly. Other GGUF types need an optional extra |

It is a separate project so the engine stays small, and so anyone can use the converter without building Tern.

## The important idea: lossless vs lossy

Ternary means every weight is -1, 0, or +1, multiplied by a scale. Whether a conversion loses information depends on the model you start with.

| Starting point | What conversion does | Quality |
|---|---|---|
| A weight tensor that is **already ternary** (values are only 0 or plus/minus one scale per group) | Packs it exactly | **Lossless** |
| A model **trained with ternary quantization** (QAT), stored as latent full-precision weights | Applies the same rounding rule the model uses in its own forward pass | Matches the model's intended behavior |
| An **ordinary model** (Llama-style, Qwen-style, and so on) | Rounds every weight to -1, 0, or +1 | **Lossy**, often badly for small models |

tern-convert never changes weights silently. The two modes make the difference explicit.

## Modes

**`--mode exact`**
Every target tensor must already be ternary. If any tensor is not, conversion stops and names the tensor and how far it is from ternary. The dequantized result equals the source values exactly.

**`--mode quantize`**
Applies the absmean rule from the BitNet b1.58 paper, per group:

```
scale = mean(|w|) + eps
q     = clip(round(w / scale), -1, 1)
```

This prints a warning, because for ordinary models it is plain post-training quantization.

Every run can write a JSON report with, per tensor: shape, group size, relative error, fraction of zeros, and source dtype. Use `--max-rel-error` to make the run fail if any tensor is too damaged.

## Which tensors become ternary

By default, only the 2-D weight matrices inside transformer blocks:

- Attention: q, k, v, and output projections
- MLP: gate, up, and down projections

Embeddings, normalization layers, the output head, and biases keep their original dtype and bytes. You can override the choice with `--ternary-regex` and `--keep-regex`.

## Commands (planned)

```bash
# Convert
tern-convert convert ./my-model -o model.tern --mode exact
tern-convert convert ./my-model -o model.tern --mode quantize --group-size 128 --report report.json

# Look inside a file (.tern, .gguf, or .safetensors)
tern-convert inspect model.tern

# Check a .tern file is well formed
tern-convert verify model.tern
```

`verify` checks that every packed byte is valid, every decoded value is -1, 0, or +1, scale counts match, and offsets are aligned and in range. With `--source` it can also confirm that an exact-mode conversion matches the original.

## The `.tern` format in short

- A small binary header (magic bytes `TERN`, version, header length), followed by a JSON header, followed by 64-byte-aligned tensor data.
- **Ordinary tensors** keep their original bytes, so nothing is lost.
- **Ternary tensors** store 5 trits per byte (base 3, about 1.6 bits per weight), plus one f32 scale per group.
- Group size 0 means one scale for the whole tensor.

The full draft lives in the converter repository under `spec/FORMAT.md`, and the weight-format ideas are discussed on the [Weight Format](Weight-Format) page.

## Limitations

- Efficiency gains only appear for models that work well as ternary. Converting an ordinary model usually hurts quality.
- GGUF quantized types such as Q4_K need the optional `gguf` extra. That path will be less tested than the built-in readers.
- Native GGUF ternary types are not supported in v0.1.
- Check every model's license before converting or sharing the result. A converted model is usually a derivative of the original.

## Design rules

- No code from other inference projects is copied. The safetensors and GGUF readers are written from the public format descriptions.
- The only required dependency is NumPy.
- Apache-2.0 license, with DCO sign-off for contributions.

## Roadmap

- [ ] v0.1: safetensors and GGUF readers, packing, `exact` and `quantize` modes, `inspect` and `verify`
- [ ] Round-trip tests against synthetic models
- [ ] Real-model testing and published error reports
- [ ] Native GGUF ternary type support
- [ ] A loader in the Tern engine that reads `.tern` files

## Related pages

- [Weight Format](Weight-Format)
- [Architecture](Architecture)
- [Roadmap](Roadmap)
- [Contributing](Contributing)
