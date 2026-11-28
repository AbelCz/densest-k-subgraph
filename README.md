# Densest k-Subgraph

**A Lean-checked proof of constant-factor NP-hardness**  
Ábel Czupor · Top 500 Problem #389 · Open for independent specialist review

[Read the paper](https://zenodo.org/records/24627778/files/problem-389-proof.pdf?download=1) · [Browse the research page](https://czupor.me/research/problem-389/) · [Download the verification release](https://github.com/AbelCz/densest-k-subgraph/releases/tag/v0.1.0-review)

[![Zenodo DOI: 10.5281/zenodo.24627778](https://zenodo.org/badge/DOI/10.5281/zenodo.24627778.svg)](https://doi.org/10.5281/zenodo.24627778)

## Result

Given a graph and an integer *k*, Densest k-Subgraph asks for an exactly-*k*-vertex set inducing as many edges as possible. The proof gives a fixed rational ε > 0 for which it is NP-hard to distinguish these two cases in a simple, unweighted graph:

- **YES:** Some exactly-*k* set induces at least *t* edges.
- **NO:** Every exactly-*k* set induces strictly fewer than *t*/(1 + ε) edges.

The reduction is deterministic and polynomial-time, with a positive integer threshold *t*. It assumes no additional complexity hypothesis.

## Check the proof

| Artifact | What it contains |
| --- | --- |
| [Manuscript, revision 2](https://zenodo.org/records/24627778) | The reduction, formal statement, and verification overview |
| [Lean source ZIP](https://github.com/AbelCz/densest-k-subgraph/releases/download/v0.1.0-review/dks389-verified-source.zip) | Pinned Lean projects, verification scripts, and build reports |
| [Checker export, 161 MiB](https://github.com/AbelCz/densest-k-subgraph/releases/download/v0.1.0-review/end-to-end-proof.ndjson.gz) | The exported proof for a separate `lean4lean` replay |

The end-to-end theorem is `GapDKS.Verification.np_hard_exact_gap` in `atlas-port/VerifyEndToEnd.lean` in the source ZIP. It was checked with Lean 4.36.0. A separate `lean4lean` replay checked 79,264 declarations. The theorem’s reported axioms are `propext`, `Classical.choice`, and `Quot.sound`.

With Python 3 and the pinned Lean toolchain on your `PATH`, extract the source ZIP and run from its root:

```sh
python3 verify_lean.py --logs logs/lean
```

For checker setup, exact checksums, and the export replay command, see the README inside the ZIP and the [release notes](https://github.com/AbelCz/densest-k-subgraph/releases/tag/v0.1.0-review).

## Citation and credit

Ábel Czupor. *Constant-factor NP-hardness for Densest k-Subgraph*. Revision 2, 28 November 2026. [doi:10.5281/zenodo.24627778](https://doi.org/10.5281/zenodo.24627778).

Developed with OpenAI Codex assistance. The reduction uses the calibrated-predicate construction from OpenAI’s September 2026 preprint on uniform sparsest cut. The original manuscript is CC BY 4.0; third-party software and materials retain their own licenses. Independent specialist review and priority verification are pending.
