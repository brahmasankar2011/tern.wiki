# Weight Format (draft)

This is a design draft for discussion. The authoritative spec will live in `spec/` in the main repository and in the tern-convert repository.

## Packing
- **Storage:** 5 trits per byte using base-3 (3^5 = 243, which fits in 8 bits). About 1.6 bits per weight.
- **Compute:** unpacking is slow in the hot loop, so the loader repacks at load time into a layout that matches the target SIMD width (for example, 2-bit or lookup-table friendly).

## Scales
One scale per tensor or per group. Group size is a field in the file header.

## Higher-precision tensors
Embeddings, norms, and the output head stay in fp16 or bf16.

## Container
The `.tern` container has a binary header, a JSON header, and 64-byte-aligned tensor data. Ordinary tensors keep their original bytes. See [Tern Convert](Tern-Convert) for the converter side.

## Versioning
Every file carries a format version. Readers must reject unknown major versions and load older minor versions.

## Test requirements
- Round-trip: pack then unpack returns the same trits.
- Golden files: fixed encoded examples checked into `spec/`.
- Reference logits: a load-and-run result must match the PyTorch reference within a set tolerance.
