# Command reference

Every command takes a Refal source file. `refal` below is
`cargo run -p refal --`, or the built `target/debug/refal`.

```text
refal <command> <file.ref> [args...]
refal --version | --help
```

## Checking and lowering

| Command | What it does |
|---|---|
| `check` | Syntax and semantic errors. `--classic` (default) accepts exactly what Refal-5 accepts; `--strict` also fails on statically proven defects. Lint control: `-W lint` (warn), `-D lint` (fail), `-A lint` (suppress). Lints: `dead-sentence`, `recognition-impossible`, `builtin-domain`, `open-expression-complexity`, or `all`. A lint flag moves diagnostics only — a spec violation always fails. |
| `dump-ast` | Print the parsed AST. |
| `lower` | Lower checked source to normalized Core Refal. |

## The compiler

| Command | What it does |
|---|---|
| `compile` | Compile with the Refal-authored compiler — it **drives** (1980 §4.2). |
| `normalize` | Re-print source with the Refal-authored compiler, without driving. |
| `fixpoint` | Apply a source-to-source compiler twice and check byte stability. |

## Layer 0 — the machine

| Command | What it does |
|---|---|
| `run` | Run a file with the bootstrap interpreter. `--input-file <path>` passes a file's contents as one argument, for inputs too large for a command line. |
| `drive` | Execute the bounded ground graph driver. `[--steps N] [args…]` |

## Layer 1 — reflection

| Command | What it does |
|---|---|
| `reflect` | Freeze the entry configuration and inspect it as data (Turchin 1991 L1). `[--steps N]` |

## Layer 2 — the graph of states

| Command | What it does |
|---|---|
| `graph` | Print the deterministic seed graph of sentence states and calls. |
| `analyze` | Report bounded Tier-1 reachability, terminals and SCCs. |
| `overlap` | Report conservative sentence-pattern compatibility pairs. |
| `formats` | Report inferred function formats (argument → result). |
| `feasibility` | Decide each sentence's selectability with a witness, and each function's termination by structural descent (1980 §4.5). `[--certificate]` prints the machine-checkable certificate and re-checks every claim against the source. |
| `drive-symbolic` | Partially drive from an expression variable. `[--steps N] [--configurations] [--neighborhoods] [--strategy search\|compilative\|interpretive]` |
| `residualize` | Emit Refal for the supported symbolic residual subset. `[--steps N]` |
| `residualize-graph` | Emit structurally cleaned reachable Core Refal. |
| `residualize-driven` | Emit driven Core Refal with whistle evidence (Turchin 1988 §4). `[--steps N] [--strategy search\|compilative\|interpretive] [--split search\|sequence\|pattern]` |
| `residualize-generalized` | Emit the explicit generalized residual graph. `[--steps N]` |
| `clean` | Drive, residualize, then clean the residue of sentences no call site can select (1980 §4.3). `[--steps N]` |
| `perfect` | As `clean`, and report whether every walk is feasible (§4.5). `[--steps N]` |
| `supercompile` | Analyze, symbolically drive, whistle, and residualize. `[--steps N]` |
| `metasystem` | Drive an interpreter over a known program, emit the residue, and prove the transition is sound and cheaper. `[--steps N] [--inputs a,b]` |
| `differential` | Compare original and lowered-source runtime outputs. `--corpus` runs the whole manifest; `--compiled` compares against the Refal compiler's driven residue. |

## Layer 3 — the prover

| Command | What it does |
|---|---|
| `prove <file.ref> <Predicate>` | Prove a predicate by complete tree reduction (Turchin 1986 §6). `[--steps N]` |
| `prove <file.ref> --equiv <Left> <Right>` | Prove two functions equal over free variables, by folding a branch that reduces to the claim itself. `[--steps N]` |
| `invert <file.ref> <Function>` | Synthesise the inverse of a function by driving its forward definition (Glück & Turchin, ISSAC '90). `[--steps N]` |

## Layer 4 — projections

| Command | What it does |
|---|---|
| `project2 <interpreter.ref> <Function>` | Drive an interpreter with its object program **left open** and emit the residual (Turchin 1980, Aarhus). The interpreter is eliminated, but the residue is structurally the interpreter: with the program unknown there is nothing static to exploit. `[--steps N]` |

## The `--split` flag

`residualize-driven` and `drive-symbolic` accept `--split`:

- `sequence` — the compiler's own partition, `[] / s.H e.T / (e.B) e.T`, exhaustive
  and pairwise disjoint. **The default.**
- `pattern` — partition the component by the **callee's own sentence patterns**, so
  the split can enter a constructor. Deliberately incomplete: where the callee's
  patterns cannot name the component, the call stays residual.
- `search` — drive with both and keep the cheaper residue (the rule the compilation
  axis already uses). An opt-in, not the default.
