# The Wire Complexity of Approximating Parity with Constant-Depth Threshold Circuits

**Ying Xie** · Kennesaw State University · [yxie2@kennesaw.edu](mailto:yxie2@kennesaw.edu)

[PDF](paper.pdf) · [Zenodo preprint](https://zenodo.org/records/25245220) · [Citation metadata](CITATION.cff) · [License](LICENSE.md)

## Results and scope

How many wires does a threshold circuit need to approximate parity on uniform
inputs? For each fixed depth $d\ge 2$ and fixed error $0 < \varepsilon < 1/2$,
[Theorem 1](paper.pdf#page=2) gives the wire exponent $1+1/S_{d-1}$, where

$$
S_0=0,\qquad S_1=2,\qquad S_j=2+2S_{j-1}+S_{j-2}\quad(j\ge 2).
$$

| Depth | Wire exponent |
| --- | --- |
| 2 | 3/2 |
| 3 | 7/6 |
| 4 | 17/16 |
| 5 | 41/40 |

The upper and lower bounds agree up to constant factors at depth two and
up to logarithmic factors at greater fixed depths. The lower bound controls
average sensitivity for real threshold gates with unrestricted fan-out.
The construction computes block parities using comparisons near the center
of each weight distribution. [Figure 1](paper.pdf#page=14) shows how the
same recurrence appears in both arguments.

The construction permits errors. It gives no corresponding upper bound
for exact parity. The broader [average-case question of Zhou and Li, §9](https://arxiv.org/pdf/2612.00239v2#page=27)
allows other target functions. Independent human verification of this
preprint remains outstanding.

## Archived file

The 16-page PDF matches the sole file in the Zenodo deposit. Section 10
describes a separate supplement that is absent from that deposit.

PDF SHA-256 `f2c245d864f82dda28e2a70ffffc8853f4077be88c31dc25b7d6dc6a38eec6f6`

## Cite this work

> Ying Xie. *The Wire Complexity of Approximating Parity with Constant-Depth Threshold Circuits*.
> Zenodo, 2026. [DOI 10.5281/zenodo.25245220](https://doi.org/10.5281/zenodo.25245220).
