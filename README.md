# static-files - the library to help automate static resource collection

## Legal

Dual-licensed under `MIT` or the [UNLICENSE](http://unlicense.org/).

## Features

- Embed static resources in executable
- Install dependencies with [npm](https://npmjs.org) package manager
- Run custom `npm` run commands (such as [webpack](https://webpack.js.org/))
- Support for npm-like package managers ([yarn](https://yarnpkg.com/))
- Change detection support to reduce compilation time

## Usage

Create folder with static resources in your project (for example `static`):

```bash
cd project_dir
mkdir static
echo "Hello, world" > static/hello
```

Add to `Cargo.toml` dependency to `static-files`:

```toml
[dependencies]
static-files = "0.3"

[build-dependencies]
static-files = "0.3"
```

Add `build.rs` with call to bundle resources:

```rust, no_run
use static_files::resource_dir;

fn main() -> std::io::Result<()> {
    resource_dir("./static").build()
}
```

Include generated code in `main.rs`:

```rust, no_run
include!(concat!(env!("OUT_DIR"), "/generated.rs"));

fn main() -> std::io::Result<()> {
    let generated = generate(); // <-- this function is defined in generated.rs
    // ...
    Ok(())
}
```

By default, 'static-files' collects all files in operation system defined order, but you can change it by activating 'sort' feature in `Cargo.toml`:

```toml
[dependencies]
static-files = { version = "0.3", features = ["sort"] }

[build-dependencies]
static-files = { version = "0.3", features = ["sort"] }
```

## Framework integrations

Framework crates are versioned independently and track the framework line in their crate version:

| Framework | Crate | Version line |
|---|---|---|
| Actix Web 4 | `actix-web-static-files` | `4.x` |
| Actix Web 4 (reserved alias) | `static-files-actix-web` | `4.x` |
| Axum 0.8 | `static-files-axum` | `0.8.x` |
| Rocket 0.5 | `static-files-rocket` | `0.5.x` |
| Tide 0.16 | `static-files-tide` | `0.16.x` |
| Tower 0.5 | `static-files-tower` | `0.5.x` |
| Warp 0.4 | `static-files-warp` | `0.4.x` |
| Poem 3.1 | `static-files-poem` | `3.1.x` |
| Salvo 1.3 | `static-files-salvo` | `1.3.x` |
| Ntex 4.13 | `static-files-ntex` | `4.13.x` |

## Version compatibility

Incompatible `static-files` API lines are represented explicitly in integration crates:

- Each supported `static-files` line has a Cargo feature: `static-files-02`, `static-files-03`, ... .
- New framework integrations default to `static-files-03`, with `static-files-02` available as an optional legacy feature (`--no-default-features --features static-files-02`).
- `actix-web-static-files` keeps its legacy `static-files-02` default for backwards compatibility and enables `static-files-03` optionally.
- Adding support for a new incompatible `static-files` line is an additive optional feature. Changing the default line or removing a supported line is a breaking crate version change.
- Framework API incompatibilities are handled by the integration crate version line (for example `static-files-axum` `0.8.x` for `axum` `0.8.x`).

Each framework integration repository includes a self-contained runnable demo with `build.rs`, embedded assets, conditional request handling, and SPA fallback under `examples/demo`.
