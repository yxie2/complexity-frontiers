# Principal hafnian varieties and cofactor fibers

**Ying Xie** - Kennesaw State University - [yxie2@kennesaw.edu](mailto:yxie2@kennesaw.edu)

[PDF](hafnian_geometry.pdf) - [LaTeX](main.tex) - [Source package](hafnian_geometry_source.zip)
- [Zenodo record](https://zenodo.org/records/23285465)

## Results

This fourteen-page manuscript studies principal hafnian varieties and the
fibers of the odd-order cofactor map. Over fields of characteristic different
from two and three, it proves uniform dimension bounds and determines the
critical-locus codimension of the hafnian on $2n$ vertices as $4n-2$ for $n\ge2$.
Its strength and border strength both equal $2n-1$, counting products.

For odd $N=2h+1$, the cofactor map is faithfully flat, and every geometric
fiber is a reduced, connected complete intersection of dimension $N(N-3)/2$
and degree $h^N$. In characteristic zero, fibers with at least three nonzero
target coordinates are normal, irreducible, and rational. The paper also
classifies the smooth fibers and gives characteristic-three counterexamples
to extensions of the stated results.

The PDF is identical to the file deposited in the linked Zenodo record.
The manuscript retains its acknowledgment. The paper is a research preprint;
the repository's draft-status statement applies.

## Build the manuscript

From this directory, with pdfLaTeX installed:

```sh
pdflatex -interaction=nonstopmode -halt-on-error -no-shell-escape main.tex
pdflatex -interaction=nonstopmode -halt-on-error -no-shell-escape main.tex
```

The bibliography is included in `main.tex`, which loads `dimensions.tex`,
`fibers.tex`, `smoothness.tex`, and `characteristic.tex`. No BibTeX run is needed.
The source ZIP contains these five LaTeX files, the PDF, and `READ_ME.txt`.

## Cite this work

> Ying Xie. *Principal hafnian varieties and cofactor fibers*. Zenodo, 2026.
> DOI: [10.5281/zenodo.23285465](https://doi.org/10.5281/zenodo.23285465).

[Citation metadata](CITATION.cff) - [License information](LICENSE.md)
