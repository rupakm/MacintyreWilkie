# Deciding the reals with exponentiation

LaTeX sources and PDFs of three papers by Toghrul Karimov, Rupak Majumdar,
Joël Ouaknine and James B. Worrell. The papers study the first-order theory
of the real field with exponentiation and related structures.

| Paper | PDF | Sources |
|---|---|---|
| The Theory of Reals with Exponentials and Computable Coefficients | [decidable/main.pdf](decidable/main.pdf) | [decidable/](decidable/) |
| The complexity of deciding ℝ<sub>exp</sub>, Part I: Reductions | [bounds/bounds.pdf](bounds/bounds.pdf) | [bounds/](bounds/) |
| The complexity of deciding ℝ<sub>exp</sub>, Part II: Separation bounds | [separation/separation.pdf](separation/separation.pdf) | [separation/](separation/) |

## The Theory of Reals with Exponentials and Computable Coefficients

The paper gives algorithms that decide first-order sentences over three structures:

- the real field with exponential, sine and cosine restricted to [−1, 1];
- the real field with unrestricted exponentiation;
- the complex field with exponential restricted to the closed unit disk.

The algorithms reduce the truth of a sentence to exact equality tests at
regular solutions of systems of exponential equations. The complex Schanuel
inequality from OpenAI's December 2026 preprint ensures that each such test
terminates.

The paper also lets sentences name coefficients from a computably presented
subfield of the reals:

- In every presentation, truth has the Turing degree of a computably
  enumerable set, and every such degree occurs.
- Truth remains decidable for each fixed presentation of finite
  transcendence degree.

Finally, it studies bounded zero and nonnegativity tests for solutions of
linear differential equations, including on the half-line.

## Part I: Reductions

The paper reduces the question "how much precision suffices to decide a
formula?" to a lower bound for nonzero values at regular roots of bounded
systems. Part II proves such a bound. With it, the paper gives
primitive-recursive bit-time decision procedures for all three structures
above. It also converts formulas to existential form in primitive-recursive
time.

The same bound decides whether an expression vanishes at a certified
complex exponential root. For a fixed formula and rational data, the paper
proves two bounds:

- singly exponential time with restricted functions;
- elementary time with global exponentiation.

## Part II: Separation bounds

The paper proves a separation bound for polynomials evaluated at regular
zeros of square systems in the coordinates, their exponentials, sines and
cosines. On a fixed box, with fixed dimension and degree and rational
coefficients of height at most H, a nonzero value is at least exp(−H^C). The
exponent C does not depend on the coefficients.

The argument builds on the arithmetic comparison results of the December 2026
preprints on monodromy, adelic comparison and Schanuel's conjecture. It
extends those arguments to moving points and moving equations. A separate
real-analytic argument treats singularities of the limiting equations.

The paper also bounds the exponent C primitive recursively in the dimension,
degree and box radius. These bounds give the primitive-recursive decision
procedures used in Part I. The argument shows that these time bounds exist,
but it does not compute all of their absolute constants. An appendix gives
explicit values for the constants it does compute.

## Building

Each directory builds on its own with `pdflatex` and the ACM class file
`acmart.cls` in that directory. Run `bibtex` for `decidable/main.tex` and
`bounds/bounds.tex`. `separation/separation.tex` has its own bibliography,
so it needs no `bibtex` run.

```sh
(cd decidable  && pdflatex main && bibtex main && pdflatex main && pdflatex main)
(cd bounds     && pdflatex bounds && bibtex bounds && pdflatex bounds && pdflatex bounds)
(cd separation && pdflatex separation && pdflatex separation)
```
