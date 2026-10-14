# Conformance — what "100% complete" means

This project does not measure itself against another Refal implementation. Its
oracle is **Turchin's own body of work**, computer-scientific and philosophical
alike. The specification lives in the repository:

| Question | File |
|---|---|
| What does 100% mean? | [`docs/TURCHIN-ECOSYSTEM-CONFORMANCE.md`](https://github.com/Abhinav-Rust/REFAL-SUPERSYSTEM/blob/main/docs/TURCHIN-ECOSYSTEM-CONFORMANCE.md) — rows `E-1 … E-26` |
| What are the compiler-construction objectives? | [`docs/TURCHIN-OBJECTIVES.md`](https://github.com/Abhinav-Rust/REFAL-SUPERSYSTEM/blob/main/docs/TURCHIN-OBJECTIVES.md) — `T-1 … T-12` |
| What is the completion figure, and its method? | `README.md` §Project status, and `PLAN.md` §5 |
| What has shipped? | `CHANGELOG.md` |

## The rule that governs the figure

> **One figure, one method, from one table.** No completion number is raised
> without a gate that demonstrates the work, and a new workstream carries zero
> credit until a gate behind it is green. A claim without a test is not a claim.

The published figure is the **sum of the table's credits**, and it must always
equal that sum. There is never a second percentage for the same question.

## The rows

`E-1 … E-26` cover the four layers plus cross-cutting concerns. Each row names the
Turchin document it is checked against; the mapping is in the
[Turchin source index](Turchin-Source-Index).

A row is **closed** only when its conformance rows are green in the repository's
own suite. A row that is *partly* built carries partial credit and says, in the
table, exactly what is withheld and why.

## The honest limit, and why it is not a wall

Theorem 5.1 (1980 §5.8) is a **computability** bound: it forbids a *universal
decision procedure*, not a *sound, incomplete* one. So the Tier-1 row withholds
credit for a **sound, incomplete, certificate-carrying** feasibility analysis —
prove what you can, emit a witness a third party can check, and name the walks you
could not settle. That is achievable today, and it is strictly stronger than "no
termination analysis".

The figure is unchanged by this reading; the *target* is sharpened rather than
lowered.

## Where the work is tracked

[`docs/PROGRESS.md`](https://github.com/Abhinav-Rust/REFAL-SUPERSYSTEM/blob/main/docs/PROGRESS.md)
is the handoff mechanism: its `NEXT ACTION` is the authoritative ordered list, and
it is corrected in the same commit as the work, so it is never stale by more than
one commit.
