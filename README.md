# Proof of the geometric sum conjecture in Altizio's Remark 3(2)

**Authors:** Haobo Ma, Wenlin Zhang

We prove Altizio's conjecture (arXiv:2511.03847v1, §4.3, Remark 3(2), p. 19) that the modulus of the sum of the first n powers of z, starting with 1, is at least min(n, 2π) for |z−2| ≤ 1. The proof adds the squared radial and angular contributions to |zⁿ−1|² and uses the arithmetic-geometric mean inequality near the first full turn. The minimum equals n exactly for 1 ≤ n ≤ 11 and is 2π + 4π³/n + O(n⁻²) as n → ∞.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25699715](https://doi.org/10.5281/zenodo.25699715)
- Concept DOI: [https://doi.org/10.5281/zenodo.25699714](https://doi.org/10.5281/zenodo.25699714)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [altizio-2025-strong-geometric-sum-disk-bound](https://mathesis-omega-research.apps.chrono-ai.fun/papers/altizio-2025-strong-geometric-sum-disk-bound?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of the geometric sum conjecture in Altizio's Remark 3(2). Mathesis, version 2. https://doi.org/10.5281/zenodo.25699715

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4df6b4937b9bb97ca54014f7b17c21f9aa2d8005/D5/S3/Zeros/AltizioStrongDiskBound.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4df6b4937b9bb97ca54014f7b17c21f9aa2d8005/D5/S3/Zeros/AltizioStrongDiskBound.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4df6b4937b9bb97ca54014f7b17c21f9aa2d8005/D5/S3/Zeros/AltizioStrongDiskBound.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4df6b4937b9bb97ca54014f7b17c21f9aa2d8005/D5/S3/Zeros/AltizioStrongDiskBound.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
