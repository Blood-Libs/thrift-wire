# `thrift_wire` — Pure Blood Apache Thrift Wire Protocols & IDL Parser

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/thrift-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/thrift-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/thrift-wire@v0.1.0 --name thrift_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/thrift-wire/](https://blood-libs.github.io/thrift-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.255 ms | 0.439 ms | **Blood 1.72× faster** |
| WASM32 `Oz` gz | 14.0 KiB | 26.3 KiB | -47% |
| Native ELF / RSS | 210.6 KiB / 2136 KiB | 355.5 KiB / 2188 KiB | -41% ELF |
| LLVM Tests | 26/26 passed (2.04s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Complete, clean-room implementation of **Apache Thrift Binary Protocol (`TBinaryProtocol`)**,
**Apache Thrift Compact Protocol (`TCompactProtocol`)**, **Framed Transport (`TFramedTransport`)**,
**`TApplicationException`**, **Dynamic `ThriftValue` & Zero-AST Binary ↔ Compact Transcoding**, and
a full **`.thrift` IDL parser** in pure **Blood `v0.0.26`**.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (stdlib only), zero disk/network I/O — works identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation readers:** `BinaryReader` (`@derive(Copy)`) and `CompactReader` (inline
  `[i16; 64]` field-ID stack) read primitives, strings/bytes views, UUIDs, nested structs, and
  `skip_field` with **0 heap allocations** (verified by `@budget(max_heap_allocs: 0)` tests).
- **Single-pass writers:** `BinaryWriter` and `CompactWriter` write directly into reusable
  `std.bytes.Bytes` buffers with `.clear()`, inline varint fast paths, and no temporary buffers.
- **Byte-for-byte wire compatibility:** Verified against canonical Apache Thrift specs
  (`thrift-binary-protocol.md`, `thrift-compact-protocol.md`, `idl.md`) and official test vectors
  from `apache/thrift/lib/rs`.

## Installation

Add `thrift_wire` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "thrift_wire", git: "https://github.com/Blood-Libs/thrift-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Encode & Decode with Compact Protocol

```blood
let w: thrift_wire.CompactWriter = thrift_wire.CompactWriter.with_capacity(128u64)
w.write_message_begin("getUser", .Call, 42i32)?
w.write_struct_begin()?
w.write_field_begin(.I64, 1i16)?
w.write_i64(9001i64)
w.write_bool_field(2i16, true)?
w.write_field_begin(.String, 3i16)?
w.write_string("alice")?
w.write_field_stop()?
w.write_struct_end()?
w.write_message_end()?

let r: thrift_wire.CompactReader = thrift_wire.CompactReader.new(w.as_bytes())
let hdr: thrift_wire.MessageHeader = r.read_message_begin()?
r.read_struct_begin()?
loop {
    let fh: thrift_wire.FieldHeader = r.read_field_begin()?
    if fh.is_stop() { break }
    if fh.id == 1i16 {
        let uid: i64 = r.read_i64()?
    } else if fh.id == 2i16 {
        let active: bool = r.read_bool()?
    } else if fh.id == 3i16 {
        let name: str = r.read_string()?
    } else {
        r.skip_field(fh.field_type)?
    }
}
r.read_struct_end()?
```

### Zero-AST Direct Transcoding (Binary ↔ Compact)

```blood
let compact_bytes: Vec<u8> = thrift_wire.binary_to_compact(binary_wire_msg)?
let binary_bytes: Vec<u8> = thrift_wire.compact_to_binary(compact_bytes.view_of())?
```

### Framed Transport

```blood
let framed: Vec<u8> = thrift_wire.encode_frame(payload)?
let fr: thrift_wire.FrameReader = thrift_wire.FrameReader.new(framed.view_of())
let .Some(slice) = fr.read_frame()? else { return }
```

### Parsing `.thrift` IDL Files

```blood
let doc: thrift_wire.IdlDocument = thrift_wire.parse_idl("""
namespace * example.rpc
struct Ping {
  1: required i64 ts,
  2: optional string tag = "default",
}
service Echo {
  Ping ping(1: Ping req),
}
""")?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `ThriftError` & `IdlErrorKind` (zero-alloc errors) |
| `types.blood` | `TType`, `MessageType`, `Limits`, headers, `Uuid`, branchless ZigZag codecs |
| `binary.blood` | `BinaryReader` (zero-copy `@derive(Copy)`) & `BinaryWriter` (`TBinaryProtocol`) |
| `compact.blood` | `CompactReader` (inline `[i16; 64]` stack) & `CompactWriter` (`TCompactProtocol`) |
| `framed.blood` | `FrameReader`, `write_frame`, `encode_frame`, in-place framing helpers |
| `value.blood` | `ThriftValue`, `ThriftMessage`, `ApplicationException`, streaming Binary ↔ Compact transcoder |
| `idl.blood` | Full `.thrift` IDL lexer & recursive-descent AST parser |

## Feature Parity vs Apache Thrift (`apache/thrift` `lib/rs` + specs)

| Feature | Status | Notes |
|---|---|---|
| Binary Protocol strict (`0x8001_0000`) & non-strict headers | Full | Matches `thrift-binary-protocol.md` |
| Binary Protocol all wire types (`Bool`..`Uuid`, BE `f64`) | Full | Zero-copy views + O(1) fixed-width skip |
| Compact Protocol (`0x82`, v1, non-ZigZag `seq_id`) | Full | Matches `thrift-compact-protocol.md` |
| Compact ZigZag + ULEB128 varints (`i16`/`i32`/`i64`, `u32`/`u64`) | Full | 1-byte fast path + overflow detection |
| Compact field-ID delta `1..=15` & long ZigZag `i16` | Full | Inline `[i16; 64]` struct stack, 0 alloc |
| Compact inline bool fields (`1`/`2`) & collection bools | Full | Reader accepts `0`/`1`/`2` and element tags `1`/`2` |
| Compact IEEE-754 little-endian `f64` | Full | Spec-compliant LE (vs BE in Binary) |
| Compact List/Set short (`0..=14`) & long (`0xF` + varint) | Full | Anti-DoS container & depth limits |
| Compact empty (`0x00`) & non-empty Map headers | Full | Spec-compliant |
| `skip_field` anti-DoS depth limit & non-UTF-8 binary skip | Full | Zero heap allocations; handles THRIFT-5928 |
| Framed Transport (4B BE length prefix + `max_frame_size`) | Full | Zero-copy `FrameReader` + in-place writer |
| `TApplicationException` (types `0..=10`) | Full | Binary & Compact codecs + unknown-field skip |
| Dynamic `ThriftValue` & direct Binary ↔ Compact transcoding | Full | Zero-AST streaming transcoders included |
| `.thrift` IDL parser (`include`, `namespace`, `const`, `typedef`, `enum`, `senum`, `struct`, `union`, `exception`, `service`, annotations, comments) | Full | Covers `ThriftTest.thrift` & `AnnotationTest.thrift` syntax |
| TCP/TLS sockets & multi-threaded RPC server | Out of scope | Pure `caps: []` wire & IDL library by design |
| JSON Protocol (`TJSONProtocol`) & Multiplexed protocol | Phase 2 | Not yet implemented |

## Known Limitations

- The inline struct field-ID stack in `CompactReader` and `CompactWriter` holds up to `64` nested
  structs (`DEFAULT_MAX_DEPTH = 64`), matching Apache Thrift's default recursion depth limit.
- `TJSONProtocol` and `TMultiplexedProtocol` are not included in `v0.1.0`.
- Network I/O transports (`TTcpChannel`, TLS, server thread pools) are intentionally excluded so the
  library stays `caps: []` and freestanding `wasm32-unknown-unknown` compatible.
- `CompactWriter` follows the official Apache Thrift spec (`delta 1..=15` uses the 1-byte short
  field header, matching Java/C++/Go/Python). Note that `apache/thrift/lib/rs` (`0.25.0`/`0.26.0`)
  uses `delta < 15` (`1..=14`) on write while accepting `1..=15` on read.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `thrift` 0.25.0 + `uuid` 1 using identical fixtures, identical FNV-1a 64-bit output checksums (`11314485558240098071`), ABBA interleaving, and `5×` liveness gates. Full harness and all 116 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 114-thrift-wire Benchmark Workload (Apache Thrift Binary & Compact Decode + Cross-Protocol Re-encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.255 ms/call | 0.439 ms/call | **Blood 1.72× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2136 KiB | 2188 KiB | -2% |
| **Native ELF binary** (stripped release) | 210.6 KiB | 355.5 KiB | -41% |
| **Release build time** (cold) | 2.2s | 6.8s | 3.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.419 ms/call | 0.755 ms/call | **Blood 1.80× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 123.0 KiB / **26.4 KiB** | 96.0 KiB / 30.8 KiB | -14% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 47.3 KiB / **14.0 KiB** | 71.9 KiB / 26.3 KiB | -47% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (2.04s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.72× faster natively** (`0.255 ms` vs `0.439 ms`) and **Blood is 1.80× faster in WASM32** (-47% `Oz` gz), with `0 unsafe`, `caps: []`, -41% native ELF, and -2% Peak RSS.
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

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).
Independent Blood implementation referencing the Apache Thrift specifications and `apache/thrift`
(`3b165d77279a56e752e980a547a06828c86bed74`).
