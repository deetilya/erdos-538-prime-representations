# An Explicit Asymptotic Formula for Erdős Problem #538 via Finite Hypergraph Layer Densities

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25177732.svg)](https://doi.org/10.5281/zenodo.25177732)
[![Lean 4](https://img.shields.io/badge/Lean%204-Verified%20(0%20sorry)-brightgreen)](lean/Erdos538.erdos_538.lean)
[![CI Check](https://img.shields.io/badge/LeftToSolve-check%20SUCCESS-brightgreen)](https://github.com/lefttosolve2/open-math-agents/pull/281816)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

A complete, formally verified proof in Lean 4 resolving the asymptotic formulation of **Erdős Problem #538**, giving an explicit purely combinatorial asymptotic equivalent for the maximum reciprocal sum $\sum_{n \in A} 1/n$ over subsets $A \subseteq \{1,\ldots,N\}$ with at most $r$ representations $m = pa$ ($p$ prime, $a \in A$).

## Main Theorem

For each integer $r \ge 2$, let $d_{r,q,k}$ denote the maximum fraction of $k$-subsets of $\{0,\ldots,q-1\}$ in a $k$-uniform family such that every $(k+1)$-subset contains at most $r$ edges. With $h = \log N$, $t = \lfloor \log h \rfloor$, $q = t^3$, $K = 2t$, and $F_r(t) = \sum_{k=0}^{K} e^{-t}\frac{t^k}{k!} d_{r,q,k}$,

$$M_r(N) = \bigl(1 + O(1/\log t)\bigr)\, h F_r(t) \qquad (N \to \infty),$$

uniformly in $r \ge 2$.

## Repository Contents

- **Paper (PDF):** [`paper/Erdos538_paper.pdf`](paper/Erdos538_paper.pdf) — 5-page AMS-formatted paper authored by **Raditya Muhyidin Wijaya**, synchronized with the Lean 4 proof.
- **LaTeX Source:** [`paper/Erdos538_paper.tex`](paper/Erdos538_paper.tex) — standalone `amsart` LaTeX source.
- **Lean 4 Proof:** [`lean/Erdos538.erdos_538.lean`](lean/Erdos538.erdos_538.lean) — self-contained Lean 4 / Mathlib formal proof (`95,014` bytes, `1,941` lines, `0` `sorry`, `0` errors, `0` warnings).

## Formal Verification Details

- **Target Statement:** `Erdos538.erdos_538` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures) (Apache-2.0).
- **Upstream PR:** [`lefttosolve2/open-math-agents#281816`](https://github.com/lefttosolve2/open-math-agents/pull/281816) — official GitHub Actions `check: SUCCESS`.
- **LeftToSolve API Receipt:** [`seq=92721`](https://lefttosolve.com/r/92721) (SHA-256: `3ac09f28eb241e3591aab6cf8d12e79df516d60f302eb54babc9780741f2a580`).
- **Axioms Used:** Standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`); no `sorry`, no `native_decide`, no custom axioms.

## Methodology & Attribution

Discovered and formalized independently from scratch using a structured two-phase human-orchestrated AI reasoning workflow (`GPT-6.3 Astra` via multi-hop context-bounded proof discovery and Lean 4 formalization), with every step independently machine-checked by the Lean 4 kernel against `google-deepmind/formal-conjectures`.

## Prior & Independent Work

Prior work (formalized in `erdos_538.matching_order` by William Blair) established the matching order $\Theta_r(\log N / \log\log N)$. The present proof is completely self-contained, does not depend on `erdos_538.matching_order` or the prime number theorem, and determines an explicit asymptotic equivalent with uniform relative error $O(1/\log\log\log N)$.

## Citation

```bibtex
@misc{wijaya2026erdos538,
  title        = {An Explicit Asymptotic Formula for Erdős Problem #538 via Finite Hypergraph Layer Densities: A Formally Verified Proof in Lean 4},
  author       = {Wijaya, Raditya Muhyidin},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25177732},
  url          = {https://doi.org/10.5281/zenodo.25177732},
  note         = {Lean 4 formal verification against google-deepmind/formal-conjectures (PR lefttosolve2/open-math-agents\#281816)}
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE), consistent with `google-deepmind/formal-conjectures` and `lefttosolve2/open-math-agents`.
