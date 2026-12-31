# ydp-gen

`ydp-gen` is the offline, reproducible Rust generator used by `ydp` and custom
CDP-compatible protocol bindings. It accepts pinned JSON or PDL inputs, validates
their hashes and schema semantics, and emits deterministic Rust source files.

Generation performs no network access or online translation. Protocol
descriptions retain their source-language text, while optional reviewed Chinese
supplements can be supplied through the manifest.

This is a pre-1.0 release. Generator configuration and generated Rust APIs
may change before 1.0.0.

Licensed under the [MITNC-1.1](LICENSE).
