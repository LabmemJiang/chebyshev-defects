# Defects of Chebyshev hypersurfaces and branched double solids

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/chebyshev-defects)

A discrete sine basis turns the node evaluation problem into a calculation with commuting reflections. Grouping the coordinates by the displacement of a reflection gives a closed defect formula in terms of Catalan numbers.

Sections 4 and 5 apply the formula to Conjectures 3.3 and 4.4(i)–(ii) of [Dimca and Sticlaru](https://arxiv.org/abs/1111.1533v2) and Conjectures 5.3 and 5.4 of [Werner](https://arxiv.org/abs/2208.01383).

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
