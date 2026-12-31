# Changelog

All notable changes to `netcdf_cdf` (`Blood-Libs/netcdf-cdf`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Constants & Big-Endian Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `NetCdfError`, `NcVersion` (`Classic` CDF-1,
    `Offset64Bit` CDF-2), and `NcType` (`Byte`, `Char`, `Short`, `Int`, `Float`, `Double`).
  - Unidata NetCDF-3 wire constants (`NC_DIMENSION = 0x0A`, `NC_VARIABLE = 0x0B`,
    `NC_ATTRIBUTE = 0x0C`, `NC_STREAMING = 0xFFFFFFFF`, `NC_MAX_NAME_SIZE = 256`,
    `NC_MAX_DIM_SIZE = 2^31 - 4`, `NC_MAX_VAR_DIMS = 1024`) and exact Unidata default fill
    values (`NC_FILL_BYTE`, `NC_FILL_CHAR`, `NC_FILL_SHORT`, `NC_FILL_INT`, `NC_FILL_FLOAT_BITS`,
    `NC_FILL_DOUBLE_BITS`).
  - Checked `u64` arithmetic (`checked_add_u64`, `checked_mul_u64`, `align4_u64`, `pad4_len`),
    zero-alloc big-endian loaders, RFC 3629 UTF-8 validator, and NetCDF-3 `is_valid_name`.
- **Zero-Allocation Binary Header Parser & Views (`header.blood`):**
  - `@derive(Copy)` `NetCdfView.parse(buf)` supporting both CDF-1 Classic (`"CDF\x01"`, 32-bit
    offsets) and CDF-2 64-bit Offset (`"CDF\x02"`, 64-bit offsets), validating every header
    section, 4-byte zero padding, `UNLIMITED` dimension placement, `STREAMING` (`0xFFFFFFFF`)
    record count inference, `recsize` (including the Unidata NetCDF-3 §2.2 single-record-variable
    unpadded byte/char/short exception), and full fixed/record variable data bounds with 0 heap
    allocations.
  - Zero-allocation streaming iterators and views: `DimIter` / `DimView`, `AttrIter` / `AttrView`
    (with typed `get_*` and `read_*_into` across all 6 types), `VarIter` / `VarView`, and
    `DimIdIter`.
- **Zero-Allocation Variable Data Decoders (`data.blood`):**
  - Direct big-endian zero-alloc decoders (`read_i8_into`, `read_chars`, `read_i16_into`,
    `read_i32_into`, `read_f32_into`, `read_f64_into`), per-record readers (`read_record_*_into`),
    and zero-copy raw byte accessors (`raw_fixed_bytes`, `raw_record_bytes`, `chars_slice`) for
    both fixed and `UNLIMITED` record variables.
  - `@derive(Copy)` typed streaming iterators (`VarI8Iter`, `VarCharIter`, `VarI16Iter`,
    `VarI32Iter`, `VarF32Iter`, `VarF64Iter`) with O(1) division-free sequential stepping and
    random-access `get(index)` across fixed, multi-record, and single-unpadded-record variables.
- **Canonical NetCDF-3 Writer (`writer.blood`):**
  - `NetCdfWriter` (`classic()`, `offset64()`, `new(version)`) generating canonical CDF-1 and
    CDF-2 files with fixed & `UNLIMITED` dimensions, global and per-variable attributes across all
    6 types (4-byte zero-padded in header), fixed & record variables (full or per-record writes
    with automatic Unidata `NC_FILL_*` defaults and padding), optional `STREAMING` mode, and exact
    Unidata §2.2 single-record-variable unpadded layout.
- **Verification Suite (`header_tests.blood`, `data_writer_tests.blood`, `property_tests.blood`):**
  - 19 VM tests covering CDF-1 & CDF-2 round-trips, byte-for-byte FNV-1a parity against 7 Unidata
    `libnetcdf-c` reference files, all 6 `nc_type`, `UNLIMITED` single & multi-record variables,
    `STREAMING`, corruptions/overflows/truncations, `@budget(max_heap_allocs: 0)` proofs across
    all views/iterators/readers, `std.Tape` property tests, and zero-trap fuzzing.
