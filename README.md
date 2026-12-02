# rust-init

A minimal template for starting a new Rust project. It builds a small program that prints `hello from rust!`.

## Prerequisites

- **rustup**: installs and manages the Rust toolchain. Install it from [rustup.rs](https://rustup.rs). It also installs `rustc` (the compiler) and `cargo` (the build tool and package manager).
- **A C linker**: `gcc` or `clang`. On Arch/CachyOS, install `base-devel`. On Debian/Ubuntu, install `build-essential`.
- **VS Code extensions** (optional): [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) for completions and inline errors, and [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) for debugging.

`rust-toolchain.toml` pins the stable channel and installs `rustfmt`, `clippy` and `rust-analyzer` automatically the first time you run a cargo command in this folder.

## Quick start

```bash
cargo run
# hello from rust!
```

## Commands

| Command | Purpose |
|---|---|
| `cargo run` | Build and run the program. |
| `cargo build` | Debug build (fast to compile, slow to run). |
| `cargo build --release` | Optimized build. |
| `cargo check` | Type-check only. Much faster than a full build. |
| `cargo clippy` | Linter. It suggests more idiomatic Rust. |
| `cargo fmt` | Auto-format the code. |
| `cargo fmt --check` | Check formatting without changing files. |
| `cargo test` | Run tests. |
| `cargo add <crate>` | Add a dependency (for example `cargo add serde`). |
| `cargo update` | Update dependencies within the versions `Cargo.toml` allows. |
| `cargo doc --open` | Build and open documentation for your code and dependencies. |
| `cargo clean` | Delete build output. |

## Project layout

```
.
├── src/main.rs           # Program entry point
├── .vscode/settings.json # Editor settings (format on save)
├── Cargo.toml            # Package manifest: name, version, dependencies
├── Cargo.lock            # Exact dependency versions (commit this for applications)
├── rust-toolchain.toml   # Pinned toolchain and components
└── target/               # Build output (git-ignored)
```

## Build output

Cargo writes build output to `target/`, which is git-ignored:

- Debug: `target/debug/rust-init`
- Release: `target/release/rust-init`

`target/` also holds intermediate build files, not just the executable.

## Using this as a template

1. Copy or clone the repo, then delete `.git` and run `git init` for a fresh history.
2. Change `name` in `Cargo.toml`. The binary in `target/` takes that name.
3. Replace `src/main.rs` with your code.

## Learning resources

- [The Rust Book](https://doc.rust-lang.org/book/): the standard introduction.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/): learn through small runnable examples.
- [Rustlings](https://github.com/rust-lang/rustlings): small exercises you fix to make pass.
- [crates.io](https://crates.io) and [docs.rs](https://docs.rs): find libraries and read their docs.
