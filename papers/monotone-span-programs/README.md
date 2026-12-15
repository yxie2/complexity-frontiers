# Polynomial Monotone Span Programs That Require Near-Square-Root Monotone Circuit Exponents

**Ying Xie** · Kennesaw State University · [yxie2@kennesaw.edu](mailto:yxie2@kennesaw.edu)

[PDF](paper.pdf) · [Zenodo preprint](https://zenodo.org/records/25224353) · [Citation metadata](CITATION.cff) · [License](LICENSE.md)

## Results and scope

How large must a monotone circuit be for a function with a fast parallel
algorithm? The preprint constructs a total monotone language with polynomial-size,
logspace-uniform monotone span programs over $\mathbb F_2$. Membership lies in
$\oplus\mathrm{L}$ and hence in logspace-uniform $\mathrm{NC}^2$. For all
sufficiently large input lengths $n$, the stated lower bound on the number
of binary AND and OR gates is

$$
2^{\Omega\left(\frac{\sqrt n}{\log n\,\sqrt{\log\log n}}\right)}.
$$

The argument compares sparse algebraic inputs with independent noise. It
encodes the inputs with short labels so the decision procedure can avoid
enumerating the full alphabet. The bound reaches the scale discussed by
[Cavalar et al., §1.3](https://arxiv.org/pdf/2611.23109#page=9) while leaving their sunflower
conjecture open.

For a separate language, the same bound holds with $n$ replaced by
$x=n/2^v$ for circuits using at most $v$ NOT gates, whenever $x$ is
sufficiently large. The draft gives no lower bound for unrestricted Boolean
circuits. Independent human verification remains outstanding.

## Archived file

The 19-page PDF is the only file deposited in this Zenodo record.
Section 12 describes a separate supplement.zip that is absent from the deposit.

PDF SHA-256 `5a9894015d7aff3e180996c42b9cee8a0e18d71c307cdbd05e36cfa4bb56c88e`

## Cite this work

> Ying Xie. *Polynomial Monotone Span Programs That Require Near-Square-Root Monotone Circuit Exponents*.
> Zenodo, 2026. [DOI 10.5281/zenodo.25224353](https://doi.org/10.5281/zenodo.25224353).
