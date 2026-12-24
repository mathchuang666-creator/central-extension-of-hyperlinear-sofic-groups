# central-extension-of-hyperlinear-sofic-groups
this github project records my working notes for the problems of central extension of hyperlinear/sofic groups, working in progress
# Nonhyperlinear Finite Central Extensions of Residually Finite Groups
**Author:** Kai Zeng (曾凯)
email:mathchuang666@gmail.com

This repository contains the LaTeX source of a working manuscript on cohomological obstructions to matrix approximation. The paper constructs finitely generated groups that are not hyperlinear, although they are central extensions of residually finite groups by finite cyclic groups. The construction includes a central kernel of order two.

## Related manuscripts

- Volume I: [Central Extensions and Matrix Approximation](https://github.com/mathchuang666-creator/central-extensions-matrix-approximation)
- Volume II: [Matrix Approximations of Higher-Rank Deligne Extensions](https://github.com/mathchuang666-creator/higher-rank-deligne-extensions)

## Main results

- **One integral cocycle obstructs all nontrivial scalar twists.** The manuscript constructs a finitely generated, perfect, residually finite group $P$ and a primitive integral $2$-cocycle $c$. For every finite-index subgroup $P_0\leq P$ and every $\lambda\in\mathbb T\setminus\{1\}$, the restriction of $\lambda^c$ to $P_0$ admits no projective unitary representation in a tracial matrix ultraproduct. No injectivity or prescribed trace is assumed.
- **The central kernel is precisely what hyperlinear targets cannot detect.** Reducing $c$ modulo $n$ gives an extension $1\to C_n\to E_n\to P\to 1$ for each $n\geq2$. Every homomorphism from $E_n$ to a hyperlinear group kills $C_n$, while finite quotients of $P$ separate all elements outside the kernel. Thus $E_n$ is neither hyperlinear nor sofic.
- **The obstruction has an operator-algebraic form.** For the constructed base and its finite-index subgroups, the twisted group von Neumann algebra associated with $\lambda^c$ is Connes embeddable (equivalently, QWEP) exactly when $\lambda=1$.

## How to read the proof

Start with the main results in the introduction. For the construction, follow the integral matrix-trace transfer and the Bézout step that removes its rank factor. For the analytic argument, follow the property (T) and normalizer factorization steps: a projective matrix model would force a cocycle on the kernel of the fibre-product construction to extend to the ambient group, contradicting the cohomological obstruction.

## Build the manuscript

Compile the main `.tex` file from its own directory, or set it as the main document in Overleaf. If the source uses `fontspec`, select XeLaTeX or LuaLaTeX rather than pdfLaTeX. For example, with `latexmk` and XeLaTeX installed:

```sh
latexmk -xelatex main.tex
```

Replace `main.tex` with the actual entry filename. Keep any bibliography, figures, and custom style files at the relative paths used by the source.

## Status

Working manuscript. The mathematical arguments are in the manuscript; compiling the LaTeX produces the paper and does not formally verify its proofs.
