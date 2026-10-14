# Building and testing

## Build

```console
$ cargo build -p refal
```

A stable Rust toolchain (edition 2024) is the only prerequisite. The package is
`refal`; the crate directory is `crates/refal-cli`.

## The fast gate

Roughly a second, and the first thing to run after any change to the driver:

```console
$ ./target/debug/refal differential examples/differential-corpus.manifest --corpus
```

It compares each example's original and lowered-source runtime outputs over the
whole corpus.

## The full suite

```console
$ cargo test --all -j 2 -- --test-threads=1
```

**The flags are not optional.** The suite is serial by construction: four of its
tests compile the compiler *with the Refal-authored compiler*, and the workspace
does not tolerate them running concurrently — run in parallel, they exhaust memory
and abort with an allocation failure, which reads like a semantic regression and is
not one. Run in the background; it takes roughly 35–60 minutes.

## Formatting and lints

CI runs these before the tests, so they are worth running first locally:

```console
$ cargo fmt --check
$ cargo clippy --all-targets -- -D warnings
```

## The gates that matter

| Gate | What it proves |
|---|---|
| `refal_authored_residualize_driven_matches_the_rust_oracle` | The Refal-authored driver agrees with the Rust one byte for byte over the corpus |
| `the_pattern_partition_is_ported_to_the_refal_authored_driver` | The constructor-entering partition agrees with its Rust counterpart on every example the oracle drives |
| `compile_command_compiles_the_compiler_itself` | The compiler's own output equals the Rust driver's residue |
| `differential --corpus` | Original and lowered programs agree at run time |
| `cargo xtask sweep` | The README's generated diagrams are current (`git diff docs/images` is empty) |

## Tooling

Repository tasks run through `cargo xtask`:

| Task | What it does |
|---|---|
| `gen-readme-diagrams` | Regenerate the README's SVG panels |
| `sweep` | Check that the generated assets are current |
| `profile` / `perf` | Performance measurement |
| `package` | Packaging |
| `fetch-sources` | Retrieve the Turchin source PDFs |

**The README's diagrams are generated.** Edit `crates/xtask/src/diagrams.rs`, never
the SVGs, and check that regeneration leaves `git diff docs/images` empty.
