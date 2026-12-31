# `netcdf_cdf` — Pure Blood Zero-Alloc Unidata NetCDF-3 (CDF-1 & CDF-2) Scientific N-D Array Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/netcdf-cdf@v0.1.0 --name netcdf_cdf` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
