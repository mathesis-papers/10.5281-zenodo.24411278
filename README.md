# Catalan formula corrections and short proofs of Groux's and Staunton's conjectures

**Authors:** Haobo Ma, Wenlin Zhang

Applying Pieter Mostert's finite-sum identity (OEIS A119951, October 12, 2012) and the minimal-exponent theorem of Cação, Falcão and Malonek (2017, Theorem 6), we give short proofs of Groux Roland's denominator conjecture and Alexander Staunton's linked exponent conjecture in the FORMULA section of OEIS A120069 (December 11, 2010 and February 28, 2026, respectively). For every positive index, the reduced denominator of the partial sum of scaled Catalan numbers equals that of its last summand; we also give its binary-digit form. We correct an index in the companion numerator entry and a minimum expression in the exponent entry.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24411279](https://doi.org/10.5281/zenodo.24411279)
- Concept DOI: [https://doi.org/10.5281/zenodo.24411278](https://doi.org/10.5281/zenodo.24411278)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [groux-catalan-denominators](https://mathesis-omega-research.apps.chrono-ai.fun/papers/groux-catalan-denominators?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Catalan formula corrections and short proofs of Groux's and Staunton's conjectures. Mathesis, version 2. https://doi.org/10.5281/zenodo.24411279

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3378450a2176909e857354ab064dde6ec7679b71/D5/S3/ArithSums/GrouxA120069Denominator.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3378450a2176909e857354ab064dde6ec7679b71/D5/S3/ArithSums/GrouxA120069Denominator.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
