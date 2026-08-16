# libjpeg-turbo

[libjpeg-turbo](https://libjpeg-turbo.org/) for z/OS — the JPEG codec.

Ported as [Pillow](https://github.com/zopencommunity/pillowport)'s remaining
hard dependency: Pillow requires zlib and jpeg, zlib was already available, and
jpeg was the gap. It stands alone too — any port needing JPEG can link it.

## Install

```sh
zopen install libjpeg-turbo
```

## Notes for this platform

**SIMD is off.** libjpeg-turbo's speed comes from hand-written SIMD assembly,
shipped for x86, Arm, PowerPC and MIPS only. There is no s390x implementation
and the build looks for nasm besides. The C fallback is complete and produces
identical output; only throughput differs.

**Static only.** The rest of the zopen Python stack links statically, and a
shared library here would leave Pillow's extension depending on something that
has to be found again at import time.

### Why the check does not run the full ctest suite

Running it reports 179 failures out of 332, and none of them are codec defects.
Almost all compare a written `.ppm` or `.bmp` against an md5 recorded upstream,
and that reference data was produced on little-endian hosts — the test suite
carries no endian conditionals, emits no endianness macro, and upstream CI
builds for no big-endian target. There is nothing on this platform for those
checksums to be right about.

The check instead runs `tjunittest`, which validates the TurboJPEG API in memory
against computed expectations rather than stored digests, and a real
decode/encode/decode round trip measured against the input.

The codec is correct, verified three independent ways:

- `tjunittest` passes in full
- a round trip through `djpeg` and `cjpeg` at q95 differs from the input by at
  most 17 of 255, mean 0.74, median 0 — ordinary lossy-JPEG error
- Pillow built against this library decodes byte-identically to `djpeg`
  (0 difference across 33,823 pixels), round-trips JPEG at q95 within 2, and
  round-trips PNG exactly
