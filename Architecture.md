# Architecture

Turchin's supersystem is **four layers over one shared expression space**. The
layers are not a call stack; they are levels of control over the same data, and
each one can inspect and transform the one below it.

```text
L3  the meta-prover          decides a predicate or an equation
L2  the supercompiler core   driving, cleaning, generalization, residualization
L1  the reflection engine    freeze a configuration, inspect it, thaw it
L0  the Refal-5 machine      matching, term splicing, arithmetic, I/O
```

## L0 — the Refal-5 machine

The substrate, and the only layer that runs programs. It implements the Refal-5
language as the 1989 reference manual defines it: pattern matching with the
projecting matcher (§2.2), the view field in all three shapes, and Chapter 6
metacode including §6.4's `unknown` values. Every builtin section of the reference
is bound to a fixture.

The machine has no fixed call-depth limit, and its resource use is bounded by an
explicit step budget rather than by the host's stack.

## L1 — the reflection engine

`refal reflect` freezes the entry configuration and returns it **as data** — terms
the program itself can inspect — with addressable successors and an explicit
completeness verdict. This is Turchin's *freezer* (`Mu`) turned into a service.

## L2 — the supercompiler core

The layer that makes the project a supersystem rather than an interpreter:

- **Driving** (1980 §4.2) — unfold the configuration one step at a time, splitting
  on an unknown component so that both branches are explored.
- **Generalization and the whistle** (§4.6, 1988) — detect a configuration that is
  a homeomorphic embedding of an ancestor, and generalize instead of diverging.
- **Cleaning** (§4.3) — remove sentences no call site can select.
- **Perfection** (§4.5) — decide whether every remaining walk is feasible, and say
  "not proven" rather than guess.
- **Residualization** (1986 §5) — emit the residual program.
- **The strategy search** (§4.4) — drive the compilative and the interpretive ends
  and keep the cheaper residue.

Two partitions of a blocked configuration are available, and the choice is
selectable: the **sequence** split (`[] / s.H e.T / (e.B) e.T`, the compiler's own,
and the default) and the **constructor-entering** split, which partitions a
component by the callee's own sentence patterns. `--split search` drives both and
keeps the cheaper residue; it is an opt-in, because cost alone does not capture
every property that matters (see the README's L2 row).

## L3 — the meta-prover

`refal prove` drives a predicate to Turchin's single terminal node `'True'`.
`refal prove --equiv` decides an **equation** between two reductions over free
variables by folding a branch whose sides have reduced to a renaming of the claim —
the loop edge of the graph of states. Proof *is* supercompilation, which is
Turchin's own claim (1986 §6, and the cybernetic-foundations papers).

## L4 — self-application

The headline capability: the system applied to itself.

- `refal compile examples/compiler.ref` specialises the Refal-authored
  supercompiler with respect to **itself**, emitting a standalone compiler.
- That artifact is not inspected but **run**: it compiles every example the
  compiler accepts, and its output must equal `refal compile`'s.
- The **second projection** (`refal run examples/compiler.ref SPECIALISE …`) emits
  target code for a program from its interpreter.
- `refal invert` synthesises `f⁻¹` by driving the forward definition of `f`
  (Glück & Turchin, ISSAC '90).

## What is shared

One expression space, and one representation of a program. The compiler is written
in Refal, so the Refal-authored compiler and the Rust bootstrap operate on the same
terms, and their agreement is a **differential gate** rather than an assumption:
`RESIDUALIZE-DRIVEN`, `RESIDUALIZE-DRIVEN-PATTERN` and the rest must agree with
their Rust counterparts byte for byte over the corpus.

That is the design decision the whole repository turns on — *the oracle is
Turchin's own body of work*, and every claim lands behind a gate that a third party
can re-run.
