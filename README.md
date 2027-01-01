# `netcdf_cdf` — Pure Blood Zero-Alloc Unidata NetCDF-3 (CDF-1 & CDF-2) Scientific N-D Array Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/netcdf-cdf/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/netcdf-cdf/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/netcdf-cdf@v0.1.0 --name netcdf_cdf`
> **Docs & Benchmarks:** [blood-libs.github.io/netcdf-cdf/](https://blood-libs.github.io/netcdf-cdf/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.061 ms | 0.088 ms | **Blood 1.45× faster** |
| WASM32 `Oz` gz | 5.9 KiB | 30.8 KiB | -81% |
| Native ELF / RSS | 157.3 KiB / 1864 KiB | 365.3 KiB / 2516 KiB | -57% ELF |
| LLVM Tests | 19/19 passed (1.11s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for **Unidata NetCDF-3 Classic (`CDF\x01`, 32-bit offsets)**
and **64-bit Offset (`CDF\x02`, 64-bit offsets)** scientific N-D array datasets in pure **Blood
`v0.0.26`**, inspired by `julienbt/netcdf3` (`netcdf3 0.6.1`).

Supported format features:

- **Header Binary Codec (`header.blood`):**
  - Magic `"CDF\x01"` (CDF-1 Classic, 32-bit `begin` offsets) and `"CDF\x02"` (CDF-2 64-bit Offset,
    64-bit `begin` offsets), plus `numrecs` including `STREAMING` (`0xFFFFFFFF`) file-length
    resolution.
  - Zero-allocation `@derive(Copy)` streaming iterators & views: `NetCdfView`, `DimIter` /
    `DimView` (fixed + `UNLIMITED` `len == 0`), `AttrIter` / `AttrView` (global & per-variable
    across all 6 NetCDF-3 types with strict 4-byte zero padding), `VarIter` / `VarView`, and
    `DimIdIter`.
  - Automatic `recsize` computation and full support for the **Unidata NetCDF-3 §2.2
    single-record-variable unpadded byte/char/short exception**.
- **Zero-Allocation Data Decoders & Iterators (`data.blood`):**
  - Direct big-endian decoders (`read_i8_into`, `read_chars`, `read_i16_into`, `read_i32_into`,
    `read_f32_into`, `read_f64_into`), per-record decoders (`read_record_*_into`), and zero-copy
    raw slices (`raw_fixed_bytes`, `raw_record_bytes`, `chars_slice`).
  - Typed `@derive(Copy)` streaming iterators (`VarI8Iter`, `VarCharIter`, `VarI16Iter`,
    `VarI32Iter`, `VarF32Iter`, `VarF64Iter`) supporting fixed-size, multi-variable interleaved
    record, and single-unpadded-record variables transparently with O(1) division-free stepping and
    random-access `get(index)`.
- **Canonical Writer (`writer.blood`):**
  - `NetCdfWriter` emitting spec-compliant CDF-1 and CDF-2 files with fixed & `UNLIMITED`
    dimensions, global & variable attributes in all 6 types (`NC_BYTE`, `NC_CHAR`, `NC_SHORT`,
    `NC_INT`, `NC_FLOAT`, `NC_DOUBLE`), full and per-record writes, canonical Unidata `NC_FILL_*`
    fill values & padding, optional `STREAMING` header flag, and exact byte-for-byte parity with
    Unidata `libnetcdf-c` reference datasets and `netcdf3 0.6.1`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation reads:** `NetCdfView`, `DimIter`, `AttrIter`, `VarIter`, `DimIdIter`,
  `VarI8Iter`..`VarF64Iter`, and all `read_*_into` decoders perform **0 heap allocations** —
  proven by `@budget(max_heap_allocs: 0)` unit tests and across the full 248.38 KiB / 76,760-element
  dual-dataset (CDF-1 + CDF-2) benchmark fixture in the Blood BIR VM.
- **Overflow-safe & fuzz-hardened:** All dimension products, `vsize` / `recsize` calculations,
  4-byte padding checks, `STREAMING` divisions, and variable/record bounds use checked `u64`
  arithmetic with zero traps on arbitrary or mutated bytes.

## Installation

Add `netcdf_cdf` to your `package.blood`:

```blood
Package {
    name: "my_climate_reader"
    src: "."
    deps: [
        Dep { name: "netcdf_cdf", git: "https://github.com/Blood-Libs/netcdf-cdf", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc NetCDF-3 Parsing (CDF-1 & CDF-2)

```blood
let view: netcdf_cdf.NetCdfView = netcdf_cdf.NetCdfView.parse(nc_bytes)?

// Inspect dimensions
let dit: netcdf_cdf.DimIter = view.dims()
loop {
    let .Some(dim) = dit.next() else { break }
    let _ = (dim.id, dim.name, dim.len, dim.is_unlimited)
}

// Inspect global attributes across all 6 types
if view.find_global_attr("title") is .Some(title) {
    let _ = title.as_chars()?
}

// Stream fixed or UNLIMITED record variables with 0 heap allocations
if view.find_var("temperature") is .Some(temp) {
    let it: netcdf_cdf.VarF32Iter = temp.iter_f32()?
    loop {
        let .Some(val) = it.next() else { break }
        let _ = val
    }
}
```

### Canonical CDF-1 / CDF-2 Writing

```blood
let w: netcdf_cdf.NetCdfWriter = netcdf_cdf.NetCdfWriter.offset64()
let d_lat: u32 = w.add_dim("lat", 2u32)?
let d_time: u32 = w.add_unlimited_dim("time", 2u32)?
w.add_global_attr_char("Conventions", "CF-1.8")?

let v_time: u32 = w.add_var("time", .Double, [d_time])?
let v_temp: u32 = w.add_var("temperature", .Float, [d_time, d_lat])?
w.add_var_attr_char(v_temp, "units", "degC")?

w.set_var_f64(v_time, [0.0f64, 6.0f64])?
w.set_var_f32(v_temp, [18.5f32, 19.25f32, 20.0f32, 21.5f32])?

let bytes: Vec<u8> = w.finish()?
```

## Verification & Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `19/19` passing (including 7 byte-exact Unidata `libnetcdf-c` parity
  vectors, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property tests, and
  zero-trap fuzzing).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `netcdf3` 0.6.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`8584639912353786597`), ABBA interleaving, and `5×` liveness gates. Full harness and all 189 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 186-netcdf-cdf Benchmark Workload (Unidata NetCDF-3 Classic CDF-1 & 64-bit Offset CDF-2)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.061 ms/call | 0.088 ms/call | **Blood 1.45× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1864 KiB | 2516 KiB | -26% |
| **Native ELF binary** (stripped release) | 157.3 KiB | 365.3 KiB | -57% |
| **Release build time** (cold) | 1.7s | 6.8s | 4.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.073 ms/call | 0.097 ms/call | **Blood 1.33× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 18.1 KiB / **7.5 KiB** | 87.6 KiB / 30.5 KiB | -76% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.0 KiB / **5.9 KiB** | 73.4 KiB / 30.8 KiB | -81% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=19 executed=19 passed=19 failed=0 skipped=0 refused=0` (1.11s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.45× faster natively** (`0.061 ms` vs `0.088 ms`) and **Blood is 1.33× faster in WASM32** (-81% `Oz` gz), with `0 unsafe`, `caps: []`, -57% native ELF, and -26% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
