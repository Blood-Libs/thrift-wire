# NOTICE

`thrift_wire` (`Blood-Libs/thrift-wire`) is an independent, clean-room pure Blood
implementation of the Apache Thrift Binary Protocol, Apache Thrift Compact Protocol,
Framed Transport, `TApplicationException`, dynamic value/transcoding codecs, and
`.thrift` IDL parser.

## Upstream Reference Studied

- **Project:** Apache Thrift (`apache/thrift`)
- **Repository:** <https://github.com/apache/thrift>
- **Commit SHA studied:** `3b165d77279a56e752e980a547a06828c86bed74` (2026-12-30)
- **Rust crate reference:** `thrift` `0.25.0` (crates.io) / `0.26.0` (`lib/rs/`)
- **Specifications studied:**
  - `doc/specs/thrift-binary-protocol.md`
  - `doc/specs/thrift-compact-protocol.md`
  - `doc/specs/idl.md`
  - `lib/rs/src/protocol/{mod.rs,binary.rs,compact.rs}`
  - `lib/rs/src/transport/framed.rs`
  - `lib/rs/src/errors.rs`
  - `test/ThriftTest.thrift` & `test/AnnotationTest.thrift`
- **Original Copyright:** The Apache Software Foundation
- **Original License:** Apache License, Version 2.0

This repository contains no code copied verbatim from Apache Thrift; all Blood
source files are original implementations written to conform byte-for-byte with
the Apache Thrift wire specifications and are licensed under the Apache License,
Version 2.0 (see `LICENSE`).
