# Changelog

All notable changes to `thrift_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core types & error taxonomy (`error.blood`, `types.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `ThriftError` and `IdlErrorKind`.
  - Complete `TType`, `MessageType`, `Limits`, zero-copy `MessageHeaderView`, `FieldHeader`,
    `ListHeader`, `SetHeader`, `MapHeader`, 128-bit big-endian `Uuid`, and branchless ZigZag codecs
    for `i16`/`i32`/`i64`.
- **Apache Thrift Binary Protocol (`binary.blood`):**
  - Zero-copy `@derive(Copy)` `BinaryReader` with strict (`0x8001_0000`) & non-strict message
    headers, BE integer and IEEE-754 `f64` reads, 16-byte UUID, UTF-8 validation, safety limits, and
    zero-allocation `skip_field` with O(1) fixed-width container skipping.
  - Single-pass reusable `BinaryWriter` over `std.bytes.Bytes`.
- **Apache Thrift Compact Protocol (`compact.blood`):**
  - Zero-copy `CompactReader` with inline `[i16; 64]` struct stack (0 heap allocations), ULEB128
    varint32/varint64 fast paths, ZigZag signed integers, delta `1..=15` and long field-ID decoding,
    inline boolean fields and collection booleans, short/long list & set headers, empty/non-empty
    map headers, IEEE-754 little-endian `f64`, 16-byte UUID, and zero-allocation `skip_field`.
  - Single-pass reusable `CompactWriter` over `std.bytes.Bytes` with inline `[i16; 64]` stack and
    both 2-step (`write_field_begin(.Bool, id)` + `write_bool`) and 1-step (`write_bool_field`)
    boolean field emission.
- **Framed Transport (`framed.blood`):**
  - Zero-copy `@derive(Copy)` `FrameReader`, `read_single_frame`, `write_frame`, `encode_frame`, and
    in-place framing (`begin_frame_in_place` / `finish_frame_in_place`) with `max_frame_size` guards.
- **Dynamic Values, Transcoding & `TApplicationException` (`value.blood`):**
  - Lossless `ThriftValue` & `ThriftMessage` Binary/Compact codecs with `MAX_PREALLOC = 1024`
    anti-DoS cap.
  - Direct zero-AST streaming transcoders `transcode_message_binary_to_compact` /
    `transcode_message_compact_to_binary` and `binary_to_compact` / `compact_to_binary`.
  - Full `ApplicationException` & `ApplicationExceptionType` (`0..=10`) Binary & Compact codecs.
- **`.thrift` IDL Parser (`idl.blood`):**
  - Full lexer (`#`, `//`, `/* ... */` comments, single/double-quoted escaped strings, hex/decimal
    ints, scientific floats, dotted identifiers) and recursive-descent parser for `include`,
    `cpp_include`, `namespace`, `const`, `typedef`, `enum`, `senum`, `struct`, `union`, `exception`,
    `service` (`extends`, `oneway`/`async`, `throws`), `cpp_type`, XSD legacy options, defaults, and
    type/definition annotations.
- **Verification suite:**
  - 26 tests across `binary_tests.blood`, `compact_tests.blood`, `framed_value_tests.blood`,
    `idl_tests.blood`, and `property_tests.blood` (`std.Tape` property & zero-trap fuzz tests, plus
    `@budget(max_heap_allocs: 0)` proofs for `BinaryReader` and `CompactReader`).
