# `clasp`

A modular, dual-system (static & dynamic), zero-dependency, formally verified CLI argument parser for **Rattle**.

> [!WARNING]
> **Experimental:** `clasp` is early-stage software built against an evolving Rattle toolchain. APIs, DSL syntax, and crate layouts may change without notice.

`clasp` is considerate of what ends up in your binaries. Features live in separate crates so you link only what you need, from a `#![total]`, zero-allocation core parser up to ANSI-aware help layout, typo suggestions, shell completions, and lazy plugin-driven CLIs.

## Choosing an Approach

| Approach | When to use it | Why |
|---|---|---|
| **`clasp_core`** | `no_std` / ultra-minimal binaries | `#![total]`, zero heap allocation, smallest footprint |
| **Static (`clasp!`)** | Fixed command trees known at compile time (`rg`, `rzip`) | Strongly typed structs & enums, zero runtime schema building, smallest `std` binaries |
| **Dynamic (`clasp_dyn`)** | Runtime schemas, plugin ecosystems, or pass-through wrappers (`kubectl`) | Build commands at runtime or load them lazily via `CommandLoader` without bloating startup |
| **Hybrid (`DynRouter`)** | Large multi-service CLIs (`aws`, `rcloud`) | Keep fast typed static parsing for root globals & built-ins while scaling to lazy-loaded services |

## Quick Examples

### Static (`clasp!`)

```rust
use clasp::{clasp, clasp_enum, finish_with_hint};
use clasp_suggest::suggest_for_error;
use std::path::PathBuf;

clasp_enum! {
    pub enum Algo {
        Deflate ("deflate") "Standard RFC 1951 deflate",
        Stored  ("stored")  "Uncompressed stored blocks",
    }
}

clasp! {
    pub app Rzip ("rzip", version = "0.1.0", about = "Compress verified streams") {
        global count  verbose (-v, --verbose): u8 "Increase verbosity";
        global flag   quiet   (-q, --quiet)       "Suppress output";
        global toggle color   (--color / --no-color) = true, env = "RZIP_COLOR" "Colored output";

        rules {
            conflicts(quiet, verbose);
        }

        subcommand cmd: RzipCmd {
            cmd Compress ("compress", alias = "c") "Compress a file" {
                opt algo (-a, --algo): Algo = Algo::Deflate, choices = Algo::VALUES "Algorithm";
                pos input: PathBuf "Input file";
            }
        }
    }
}

#[unconfined]
fn main() {
    let cli = finish_with_hint(Rzip::try_parse_env(), suggest_for_error);
    let _ = cli;
}
```

### Dynamic & Lazy Plugins (`clasp_dyn`)

Root `--help` reads only lightweight `CommandSummary` entries; `load_command` runs only when a service is actually invoked.

```rust
use clasp::bytes_eq;
use clasp_dyn::{CommandLoader, CommandSummary, DynArg, DynCommand, DynRule};

#[derive(Drop)]
struct ServiceLoader;

impl CommandLoader for ServiceLoader {
    fn list_commands(&self) -> Vec<CommandSummary> {
        vec![CommandSummary::new("s3", "Object storage service").alias("storage")]
    }

    fn load_command(&self, name: &str) -> Option<DynCommand> {
        if bytes_eq(name.as_bytes(), b"s3") {
            return Some(
                DynCommand::new("s3")
                    .about("Object storage service")
                    .arg(DynArg::opt("endpoint").long("endpoint-url").global(true))
                    .arg(DynArg::pos("uri").help("Bucket or object URI")),
            );
        }
        None
    }
}

#[unconfined]
fn main() {
    let app = DynCommand::new("cloud")
        .version("1.0.0")
        .subcommand_heading("SERVICES")
        .arg(DynArg::count("verbose").short(b'v').long("verbose").global(true))
        .arg(DynArg::flag("quiet").short(b'q').long("quiet").global(true))
        .rule(DynRule::conflict("quiet", "verbose"))
        .loader(ServiceLoader);

    let matches = app.parse();
    let _ = matches;
}
```

### Hybrid (`clasp!` + `DynRouter`)

Mount lazy `clasp_dyn` services onto a static `clasp!` root. Globals, rules, `--help`, `help <subcommand>`, suggestions, and completions work across both.

```rust
use clasp_dyn::DynRouter;

#[unconfined]
fn main() {
    let mut router = DynRouter::for_static(&Rcloud::SPEC, &Rcloud::ANCESTOR)
        .subcommand_heading("SERVICES & PLUGINS")
        .loader(BuiltinServices)
        .loader(PluginRegistry::builtin_demo());

    let (root, dyn_match) = router.parse_env::<Rcloud>();
    let _ = (root, dyn_match);
}
```

## Crates

Pick only the crates your CLI needs:

| Crate | Bazel Target | Guarantee | Purpose |
|---|---|---|---|
| `clasp_core` | `//core:clasp_core` | `#![total]`, zero alloc | Lexer (`-vvv`, `-x=val`, `--`, hyphen/negative-number policies), `FromBytes`, `SplitByte`, static `AppSpec`, plain help & errors |
| `clasp_fmt` | `//fmt:clasp_fmt` | `#![total]`, zero alloc | ANSI/OSC 8/UTF-8 width measurement, style-preserving word wrapping, responsive two-column help & errors |
| `clasp` | `//std:clasp` | Verified `std` | `clasp!` & `clasp_enum!` DSL macros, env fallbacks, Linux `TIOCGWINSZ` / `NO_COLOR` / `CLICOLOR` auto terminal layout, `Clasp` runners |
| `clasp_suggest` | `//suggest:clasp_suggest` | `#![total]`, stack-only | Case-insensitive Damerau-Levenshtein "did you mean?" tips across flags, toggles, aliases, inherited globals, and subcommands |
| `clasp_complete` | `//complete:clasp_complete` | `#![total]`, zero alloc | Shell-escaped Bash, Zsh, and Fish completion script generation |
| `clasp_dyn` | `//dyn:clasp_dyn` | Verified `std` | Runtime builder (`DynCommand`, `DynArg`, `DynRule`), lazy `CommandLoader` plugins, external pass-through subcommands, hybrid `DynRouter` |

## Performance vs `clap`

Measured on identical CLI workloads in the same x86-64 Linux container (`clasp` built with Rattle `o3 = True, const_eval = True`; `clap 4.6.10` + `clap_complete 4.6.12` built with `x86_64-unknown-linux-musl`, `opt-level = 3`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, features `derive, env, wrap_help, color, suggestions`):

| Angle | Workload | `clasp` | `clap 4.6.10` | Delta |
|---|---|---|---|---|
| **Static Binary Size** | `rzip`-equivalent CLI (`env`, `color`, `wrap_help`, `suggestions`, Bash/Zsh/Fish completions), static musl ELF | **316.7 KiB** stripped<br>(336.4 KiB raw) | **856.9 KiB** stripped<br>(1,002.5 KiB raw) | **2.7x smaller** stripped<br>(3.0x raw) |
| **Static Parse Latency** | In-process parse of a 10-arg nested command (`-vv remote --no-verify add -v --no-color -p prod origin <url>`), median of 5 runs | **175 ns / parse** | **108,170 ns / parse**<br>(49,262 ns prebuilt `Command`) | **618x faster**<br>(281x vs prebuilt) |
| **Styled Help Rendering** | In-process 80/78-col wrapped two-column `--help` render for `rzip`, median of 5 runs | **4.46 µs / render** | **46.73 µs / render**<br>(18.46 µs prebuilt `Command`) | **10.5x faster**<br>(4.1x vs prebuilt) |
| **100-Service Scaling** | 100 services × 5 subcommands × 4 args (500 subcommands, 2,000 args); lazy `clasp_dyn::CommandLoader` vs eager `clap::Command` | **3.90 µs / parse** | **992.79 µs / parse** | **255x faster** |
| **Peak Memory (RSS)** | Clean `posix_spawn` + `wait4` `ru_maxrss` (median of 30 runs): static CLI total and 100-service incremental delta | **265,480 KiB** total<br>(**+404 KiB** for 100-svc) | **3,776 KiB** total<br>(**+2,412 KiB** for 100-svc) | **70x lower total RSS** (`clap`)<br>**6.0x lower 100-svc delta** (`clasp`) |

- **Why parsing and help are faster:** `clasp!` compiles the CLI schema into direct stack-allocated state machines and byte comparisons with zero runtime schema construction and zero `HashMap`/`AnyValue` boxing. In `clasp_dyn`, `CommandLoader` constructs only the single invoked service rather than all 100.
- **Why total Peak RSS is higher in `clasp`:** Rattle's `std` runtime statically reserves a fixed 256 MiB `.bss` heap arena in every `std` binary. The parser's own incremental memory for the 100-service CLI is `+404 KiB` vs `+2,412 KiB` in `clap`.
- **Example binary sizes (`o3 = True`, raw static ELF):** `//examples/rzip:rzip` is **337 KiB** (316.7 KiB stripped); `//examples/rcloud:rcloud` (hybrid static root + lazy `clasp_dyn` services & plugins) is **761 KiB**.

## What Is Formally Verified

All crates pass Rattle and AnTT verification with **zero `unsafe`**, **zero axioms**, and **zero `proved = False` bypasses**.

**What cannot happen on any input:**
- **No out-of-bounds access or parser panics:** Every slice index, UTF-8 decode, ANSI/OSC 8 scan, and edit-distance lookup is statically proved in-bounds, even on malformed UTF-8, raw non-UTF-8 OS `argv` bytes, or broken escapes.
- **No integer overflow, underflow, division-by-zero, or invalid casts:** Repeated counts (`-vvvv...`), zero/tiny terminal widths, and oversized inputs are handled safely.
- **No infinite loops or hangs in `#![total]` crates:** `clasp_core`, `clasp_fmt`, `clasp_suggest`, and `clasp_complete` are proved to terminate on all inputs.
- **No heap allocation or OOM crashes in core crates:** `clasp_core`, `clasp_fmt`, `clasp_suggest`, and `clasp_complete` run strictly on stack buffers and borrowed slices.
- **Verified primitive parsing:** Integer (`u8..u128`, `i8..i128`, `usize`, `isize`), float (`f32`, `f64`), and `char` conversions use Rattle `core`'s verified `FromStr`, and `bytes_eq` carries an AnTT postcondition (`result ≡ true ↔ a.now ≡ b.now`).

**Scope:** `clasp` (`std`) and `clasp_dyn` use `std` collections (`Vec`, `String`, `HashMap`) and isolate OS I/O and process exit in `#[unconfined]` runners (`parse()`, `finish()`, `terminal_width()`). Functional CLI semantics and edge cases are verified by 29 unit tests across all 6 test suites.

## Building & Testing

```sh
bazel test --test_output=all //...
```

See `examples/rzip` (static CLI) and `examples/rcloud` (hybrid static + lazy-plugin CLI) for complete runnable examples.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
