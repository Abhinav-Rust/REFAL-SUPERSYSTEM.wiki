# Turchin source index

Every capability in this repository is bound to the paper it implements. The
conformance matrix (`E-1 … E-26`) and the objectives (`T-1 … T-12`) are in the
repository; this page is the inverse map — each row, and the work that fixes it.

The repository's own index is
[`docs/turchin/README.md`](https://github.com/Abhinav-Rust/REFAL-SUPERSYSTEM/blob/main/docs/turchin/README.md).

## Layer 0 — the substrate

| Row | Work |
|---|---|
| **E-1** Refal-5 is the substrate | *A Metalanguage for the Description of Formal Systems and Translation* (1968); *Basic Refal and Its Implementation on Computers* (1974); *Refal-5 Programming Guide and Reference Manual* (1989) |
| **E-2** Refal is meta-algorithmic | *A Meta-Algorithmic Language* (1968) |

## Layer 1 — the reflection engine

| Row | Work |
|---|---|
| **E-3** Freeze / inspect / thaw | *A Supersystem of Language Refal* (1991); the Refal-5 manual (freezers, `Mu`) |
| **E-4** AST extraction, frozen calls, symbolic graphs as a service | *A Supersystem of Language Refal* (1991) |

## Layer 2 — the supercompiler core

| Row | Work |
|---|---|
| **E-5** Driving | *Equivalent Program Transformations in Refal* (1971); *A Supercompiler System Based on the Language Refal* (1979); *The Language Refal: Theory of Compilation and Metasystem Analysis* (1980) §4.2; *The Concept of a Supercompiler* (1986) §3 |
| **E-6** Cleaning (§4.3) and perfection (§4.5) | *The Language Refal* (1980) §4.3, §4.5 |
| **E-7** Perfection by transformation (§4.4) | *The Language Refal* (1980) §4.4, p. 115 |
| **E-8** Generalization and the whistle | *The Language Refal* (1980) §4.6; *The Algorithm of Generalization in the Supercompiler* (1988); *On Generalization of Lists and Strings in Supercompilation* (1996) |
| **E-9** Residual program synthesis | *The Concept of a Supercompiler* (1986) §5; *The Supercompiler SCP4: General Outline* (1999) |
| **E-10** Deforestation and algorithmic invention | *A Supercompiler System…* (1979) §4; *Experiments with a Supercompiler* (1982); *The Concept of a Supercompiler* (1986) §6 |
| **E-11** Positive and negative information, stack configurations | *The Supercompiler SCP4: General Outline* (1999) |

## Layer 3 — the meta-prover

| Row | Work |
|---|---|
| **E-12** The prover as a layer; the `'True'` criterion | *A Supersystem of Language Refal* (1991); *The Concept of a Supercompiler* (1986) §6; *Supercompilation: Techniques and Results* (1996) §3.5; *SCP4: General Outline* (1999) §4 |
| **E-13** Proof is supercompilation | *The Cybernetic Foundation of Mathematics I: The Concept of Truth* (1983); *…II: Interpretation of Set Theory* (1983); *A Cybernetic Approach to the Foundations of Mathematics* (1987) |

SCP4 §4 names three theorem-shaped examples the prover is measured against —
associativity of `Append`, correctness of binary tree reversals, and equality of
sorting algorithms. Associativity of `Append` is gated in the repository; the other
two are the measured boundary.

## Layer 4 — self-application and compiler generation

| Row | Work |
|---|---|
| **E-14** The three projections | *Semantics Definitions in Refal and Automatic Production of Compilers* (1980, Aarhus) |
| **E-15** Function inversion | *Application of Metasystem Transition to Function Inversion* (Glück & Turchin, ISSAC '90); *A Meta-Algorithmic Language* (1968) §5; *Program Transformation with Metasystem Transitions* (1993) §4 |
| **E-16** Self-application by construction | *A Self-Applicable Supercompiler* (CCNY TR, 1995); *A Self-Applicable Supercompiler* (Dagstuhl, 1996) |
| **E-17** Metavariable stratification | *Metavariables: Their Implementation and Use in Program Transformation* (1995) |
| **E-18** Control asymmetry | *A Dialogue on Metasystem Transition* (1995) |
| **E-19** The honest limit (Theorem 5.1) | *The Language Refal* (1980) §5.8 |

## Philosophy and cybernetics

The project's oracle is not only the compiler papers. The metasystem transition,
the cybernetic foundations of mathematics, and *Principia Cybernetica* are the
frame the four layers sit in — see the *philosophy_and_cybernetics* section of the
source collection, and the `T-` objectives in
[`docs/TURCHIN-OBJECTIVES.md`](https://github.com/Abhinav-Rust/REFAL-SUPERSYSTEM/blob/main/docs/TURCHIN-OBJECTIVES.md).

## Primary sources

The scanned PDFs are retrieved by `cargo xtask fetch-sources` and live in
`docs/turchin/pdf/`. Where a claim turns on the exact wording of a paper, it is
checked against the primary text there rather than against a summary.
