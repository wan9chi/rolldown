# Binary Size — Design & Principles

## Summary

The published `.node` is mostly machine code (76% on Linux x64), and `[profile.release]` compiles all of it for speed. Code that takes no measurable time in a build is compiled for size instead, in two ways:

- `#[optimize(size)]` on single functions, in crates that also contain hot code.
- `[profile.release.package.<crate>] opt-level = "z"` in the root `Cargo.toml`, for crates that are cold as a whole. This also covers what the attribute cannot reach: derived code, `#[napi]` glue and dependencies.

Speed wins over size. Compiling everything with `opt-level = "z"` saves 19% and makes bundling about 50% slower.

## Principles

1. **Measure before marking code cold.** Every annotated function had no samples in CPU profiles of five workloads: a large single chunk, a large app, both with `minify` and `sourcemap`, code splitting with shared chunks, and `strictExecutionOrder`. Code that runs once per module or per plugin call stays compiled for speed even without samples, because those workloads do not cover every plugin.
2. **Keep only annotations that pay off.** `#[optimize(size)]` applies to a function, its closures and its `async` body. It does not apply to the generic code the function calls, so a cold function shrinks by about 18%, and some grow. An annotation that saved less than 400 bytes was removed.
3. **Never lower `opt-level` for `rolldown_binding`.** Rust compiles a generic function in the crate that instantiates it. `rolldown_binding` instantiates `ModuleLoader<OsFileSystem>` and `ModuleTask<OsFileSystem>`, so the override also slows down module loading: 5% to 36% more instructions per build. Check the same thing before adding any other crate.

## Checking a change

Timing is too noisy for changes this small. Compare instruction counts of the same build under `valgrind --tool=callgrind`, with `RAYON_NUM_THREADS=1` and `TOKIO_WORKER_THREADS=1`.
