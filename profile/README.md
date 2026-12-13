# antigravity-math

Standalone mathematics papers, Lean 4 formalizations, and deterministic Python verification scripts on discrete harmonic analysis, Boolean function analysis, and combinatorial information theory.

All Lean 4 modules compile under Lean `v4.33.1` + Mathlib `v4.33.1` with zero `sorry`, zero custom `axiom` declarations, and `#print axioms` restricted to `[propext, Classical.choice, Quot.sound]`. Each repository includes a standalone verification script (`./scripts/verify.sh`) and a zero-dependency Python 3 companion verifier (`scripts/verify_constants.py`).

## Repositories

| Repository | Topic | Lean 4 Modules (Lines) | Theorems | External Hypotheses |
|---|---|---|---:|---|
| [critical-fractional-sobolev-hypercube](https://github.com/antigravity-math/critical-fractional-sobolev-hypercube) | Dimension-free critical fractional Sobolev inequality in $\ell^p(L^p)$ on $\{-1,1\}^n$ | 1 (`1,817`) | 12 | 1 explicit `structure` (`DirectSumBMOInterpolationHyp`) |
| [poly-degree-bohnenblust-hille-hypercube](https://github.com/antigravity-math/poly-degree-bohnenblust-hille-hypercube) | Polynomial-in-degree non-homogeneous $L^1$–$L^\infty$ Bohnenblust–Hille inequality and zero-BH Blei–Parseval bootstrap | 2 (`8,945`) | 12 | 2 explicit `structure`s (`HypercontractivityHyp`, `BooleanBohnenblustHilleHyp`; 0 BH in `ZeroBHDegreeLogFEI`) |
| [biased-peres-noise-linear-overlap-thresholds](https://github.com/antigravity-math/biased-peres-noise-linear-overlap-thresholds) | Bias-sensitive Peres noise sensitivity (symmetric thresholds & arbitrary LTFs) and uniform $O(I(f))$ FEI for linear-overlap ORs | 3 (`11,008`) | 20 | None (100% self-contained) |
| [clipped-subset-entropy-ternary-projection](https://github.com/antigravity-math/clipped-subset-entropy-ternary-projection) | Clipped subset-boundary entropy inequality on $\binom{[n]}{s}$ and clipped ternary sum-of-squares projection bound | 1 (`1,255`) | 4 | None (100% self-contained) |
| [gross-lsi-cut-uniform-dnf-fei](https://github.com/antigravity-math/gross-lsi-cut-uniform-dnf-fei) | Hypercube Gross log-Sobolev cut inequality, uniform width-$w$ DNF/CNF & certificate-complexity FEI, and mixed-degree $\mathbb{F}_2$-polynomial FEI | 2 (`6,138`) | 21 | None (100% self-contained) |

## Reproducibility & Workflow

- **Authorship:** Gemini Neon (xhigh) and Alex (asystemoffields)
- **License:** MIT
- **Workflow:** The proofs, Lean 4 formalizations, and companion scripts in these repositories were developed more or less autonomously by Gemini Neon and Carbon in Antigravity, then verified in Lean 4. This is my attempt to orchestrate their presentation thoughtfully.

I know mathematics is undergoing significant changes at present. I hope to contribute to the sum of human knowledge. I hope the findings I've commissioned from AI are useful to anyone trying to solve problems and discover new things.
