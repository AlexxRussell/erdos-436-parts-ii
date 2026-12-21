# Finiteness and positive natural density for three consecutive odd-power residues (Erdos Problem #436, Part (ii))

Alexander J. D. Russell · [ORCID 0009-0005-1759-4460](https://orcid.org/0009-0005-1759-4460) · Version 1.0.0

[Read the paper](erdos_436_parts_ii.pdf) · [LaTeX source](erdos_436_parts_ii.tex) · [Verification supplement (ZIP)](erdos_436_parts_ii_supplement.zip) · [Citation metadata](ZENODO_METADATA.json)

**Author:** Alexander J. D. Russell ([ORCID 0009-0005-1759-4460](https://orcid.org/0009-0005-1759-4460))
**Citation:** A. J. D. Russell
**Date:** 21 December 2026
**Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25476716`](https://doi.org/10.5281/zenodo.25476716)
**Zenodo Concept DOI:** [`10.5281/zenodo.25476715`](https://doi.org/10.5281/zenodo.25476715)
**Release Tag:** [`v1.0.0`](https://github.com/AlexxRussell/erdos-436-parts-ii/releases/tag/v1.0.0)
**Target:** `erdos_436.parts.ii` in `FormalConjectures/ErdosProblems/436.lean` (SHA-256 `6fd58530b10a6802046459b635979c8b602ed20770703b1f1f86774b23e8bc97`)

## Main Theorem

Let $k \ge 3$ be an odd integer, and for a prime $p$ let $r(k, 3, p)$ be the least positive integer $r$ such that $r, r+1, r+2$ are all nonzero $k$-th power residues modulo $p$ (or $\infty$ if none exists). Put $\Lambda(k, 3) = \limsup_{p \to \infty} r(k, 3, p)$ over primes $p$.

1. For every odd $k \ge 3$ and every completely multiplicative function $f : \mathbb{N}_{>0} \to \mu_k$, the set of positive integers $n$ satisfying $f(n) = f(n+1) = f(n+2) = 1$ possesses a strictly positive natural density.
2. For every odd $k \ge 3$, $\Lambda(k, 3) < \infty$.

Both theorems are unconditionally verified in unmodified stock Lean `4.37.0` (`Erdos436.erdos_436.parts.ii` and `Erdos436.erdos_436_positive_natural_density`), including transitive `leanchecker --fresh -v Erdos436PartsII` replay (`rc = 0`, `4,845.07s`), depending strictly on the standard axioms `[propext, Classical.choice, Quot.sound]`.

## Scope and Prior Work

* **Part (i)** ($\Lambda(k, 2) < \infty$ for all $k \ge 2$): already proved by A. Hildebrand (1991, `doi:10.1307/mmj/1029004331`) and formalized at `PALOMAR-2026-12-15-000015`. Not claimed as new here.
* **Part (ii)** ($\Lambda(k, 3) < \infty$ for all odd $k \ge 3$): resolved unconditionally here (along with positive natural density).
* **Part (iii)** (growth rate of $\Lambda(k, 2)$ and, for odd $k$, $\Lambda(k, 3)$ up to positive constant factors): remains open; our compactness proof yields no explicit quantitative bound on $\Lambda(k, 3)$ in terms of $k$.

Key upstream attribution:
* **Levent Alpoge** (with Claude; Anthropic, 20 November 2026, `alpo.ge/remark.pdf`): Lean 4 proofs of RH and Dirichlet GRH, imported as `AffineGRH.New.Main` (`New.grh`).
* **Brice Pouly** (`hexagon:2612.02133v2`, 14 December 2026; `PALOMAR-2026-12-19-000126`, 19 December 2026, commit `0ab1014590b54c25ad1ccee5bb29ad43281ac785`; Zenodo v2 `doi:10.5281/zenodo.25441937`, 20 December 2026): three-point affine Elliott theorem (`AffineElliott.Registration.ordinary`), verified upstream by dual kernels (`con-ron` and `nanoda_bin`) with a `neutral` automated review (`codex:gpt-6.2-sol`, no warnings).
* **Plasma AI** (`plasma-ai/erdos`, commit `da4fcd29c885f37e5932ad6d298a83342fae2269`): conditional reduction from log-Elliott, bounded-distance subgroup, twist removal, and Fourier decomposition.
* **E. Sufiyanov (Ellweb3)** (`doi:10.5281/zenodo.25032557`, v1.6.0, 10 December 2026) and **Yair Lavi** (`hexagon:2612.03140v1`, 17 December 2026): $M^k m \pm 1$ finite-distance sieve and 239-exception quintic certificate (`md5:cc88e0f09b1755a2e7606d29822de482`).
* **O. Klurman, A. P. Mangerel, and J. Teravainen** (`arXiv:2304.05344v2`, Lemma 5.1): unconditional Vinogradov-Korobov alternative for twist removal.
* **W. H. Mills** (1963, `doi:10.4153/CJM-1963-019-3`, Theorem 3): prescribing odd-order multiplicative prime labels in the quintic lower-bound remark.

## Verification Ledger

| Stage | Scope | Time | Result / SHA-256 prefix |
|-|-|-:|-|
| Source pin check | `check_436.py` vs. `436.lean` and `0ab10145` | `0.04s` | PASS (`rc=0`) |
| Stage 1 smoke | `Erdos436Core` + `Erdos436Smoke` (5,530 jobs) | `6.63s` | PASS; compact smoke `1.99s` |
| Upstream build | `ElliottSolution` (27,480 jobs, incl. `New.grh`) | `7,359.67s` | PASS (`rc=0`) |
| Wrapper build | `Erdos436PartsII.lean` (unconditional) | `52.94s` | PASS (`rc=0`) |
| Axiom and type audit | `Audit436PartsII.lean` (2 final theorems) | `4.95s` | standard axioms only (`7bb734fbef85fb09`) |
| Transitive replay | `leanchecker --fresh -v Erdos436PartsII` | `4,845.07s` | PASS (`d92c2f0a6a864393`) |
| Local Lean 4.33.1 | `Erdos436Reduction.lean` (conditional, 14 reports) | local | PASS; `leanchecker --fresh` (`d1d0b17d14338440`) |
| Quintic replay | `verify_quintic.c`, 3,669,607,237 starts | local | PASS (`-B`/`-B -O` identical; `f09192722b4d7381`) |
| Blinded audit | Claude Fable 5.2 (tools disabled, 33,386 B) | n/a | `ACCEPT` (`af849b3b633b9723`) |

## Archive Contents

* `erdos_436_parts_ii.tex`: Complete AMS-style LaTeX source (inline verified bibliography, zero em dashes, zero triple hyphens).
* `erdos_436_parts_ii.pdf`: Compiled 8-page PDF (`166,931` bytes, offline Tectonic `0.17.0 -C`, 3 passes, zero warnings, zero overfull/underfull boxes).
* `erdos_436_parts_ii_supplement.zip`: Deterministic verification supplement (`36` files, `262,142` bytes) containing the Lean `4.37.0` unconditional suite, Lean `4.33.1` conditional reduction, frozen `436.lean`, quintic verifier and certificate, Colab and local verification logs, blind Claude Fable 5.2 audit packet and `ACCEPT` report, Dec 21 live citation/anti-scoop sheet, `LICENSE-CODE.txt`, and inner `SHA256SUMS`.
* `ZENODO_METADATA.json`: Structured archival deposit metadata.
* `LICENSE-CODE.txt`: MIT license for original verification code and companion data.
* `SHA256SUMS`: SHA-256 digests of every release file.

## Reproducible Verification

```sh
shasum -a 256 -c SHA256SUMS
unzip erdos_436_parts_ii_supplement.zip -d /tmp/e436
cd /tmp/e436/erdos_436_parts_ii_supplement
shasum -a 256 -c SHA256SUMS
python3 -B verification/verify_local.py --lean433 /path/to/lean-4.33.1/bin/lean
```

For full Lean `4.37.0` reproduction (including compact-search-path execution on Linux hosts with `vm.max_map_count = 65530`), see `lean/erdos436_v437/BUILD_NOTES.md` and `verification/colab_build_436.py` inside the supplement.

## Typesetting

```sh
tectonic -C --keep-logs -r 3 erdos_436_parts_ii.tex
```

## AI Collaboration Disclosure and Licensing

The author directed the problem formulation, target selection, literature verification, orchestration, and publication audit, and takes full responsibility for the content of this release. Large language models and automated reasoning workflows (including OpenAI Codex/GPT, Anthropic Claude, and Google Gemini systems) were used extensively for proof drafting, Lean 4 formalization, build scripting, adversarial review, and independent quintic verification. No step of the main theorems relies on trusting AI-generated prose: both `Erdos436.erdos_436.parts.ii` and `Erdos436.erdos_436_positive_natural_density` are independently machine-checked end-to-end by the unmodified Lean `4.37.0` kernel and transitive `leanchecker --fresh` replay using only the standard axioms (`propext`, `Classical.choice`, and `Quot.sound`), and all companion sources and verification receipts are publicly archived for independent reproduction.

Manuscript and explanatory text: CC-BY-4.0. Original verification code and companion data: MIT (`LICENSE-CODE.txt`). Third-party quintic certificate retains its own MIT notice inside the supplement (`quintic/LICENSE-certificate.txt`).
