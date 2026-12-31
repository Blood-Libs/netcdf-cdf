# NOTICE

`netcdf_cdf` (`Blood-Libs/netcdf-cdf`) is an independent, clean-room pure Blood implementation
of the Unidata NetCDF-3 Classic (CDF-1 `"CDF\x01"`) and 64-bit Offset (CDF-2 `"CDF\x02"`)
scientific N-D array file format codec, featuring zero-allocation streaming views and a
canonical round-trip writer.

## Upstream Reference Studied

- **Project:** `julienbt/netcdf3` (crate `netcdf3` `0.6.1`)
  - **Repository:** <https://github.com/julienbt/netcdf3>
  - **Commit SHA studied:** `ba72c21` (tag `0.6.1`)
  - **Original Author:** Julien Bt
  - **Original License:** `MIT OR Apache-2.0`

## Specification Implemented

- **Unidata NetCDF-3 File Format Specifications (Classic CDF-1 & 64-bit Offset CDF-2):**
  - Big-endian binary header (`"CDF\x01"` 32-bit offsets / `"CDF\x02"` 64-bit offsets),
    `numrecs` including `STREAMING` (`0xFFFFFFFF`) file-size inference, `ABSENT` (`0, 0`),
    `NC_DIMENSION` (`0x0000000A`), `NC_VARIABLE` (`0x0000000B`), and `NC_ATTRIBUTE`
    (`0x0000000C`) sections with 4-byte zero-padded names and attribute values.
  - All 6 NetCDF-3 primitive types (`NC_BYTE = 1`, `NC_CHAR = 2`, `NC_SHORT = 3`,
    `NC_INT = 4`, `NC_FLOAT = 5`, `NC_DOUBLE = 6`) and Unidata default fill values
    (`NC_FILL_BYTE`, `NC_FILL_CHAR`, `NC_FILL_SHORT`, `NC_FILL_INT`, `NC_FILL_FLOAT`,
    `NC_FILL_DOUBLE`).
  - Fixed-size and `UNLIMITED` record variable data layout, including interleaved `recsize`
    strides and the Unidata NetCDF-3 §2.2 single-record-variable unpadded byte/char/short rule.

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
