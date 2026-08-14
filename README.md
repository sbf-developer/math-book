# Mathematics: From Zero to the Mathematical Universe

A beginner-first introduction to the major fields of mathematics, written for readers starting with little or no mathematical background.

The book begins with numbers and arithmetic, then develops algebra, functions, geometry, proof, discrete mathematics, calculus, linear algebra, probability, statistics, differential equations, abstract algebra, analysis, topology, optimization, numerical methods, and mathematical modeling.

## Read the book

[Download the complete PDF](mathematics_from_zero.pdf)

## Contents

- Numbers and operations
- Fractions, decimals, percentages, and ratios
- Powers, roots, scientific notation, and algebra
- Functions, graphs, geometry, and trigonometry
- Logic, proof, sets, and discrete mathematics
- Calculus and linear algebra
- Probability, statistics, and data
- Differential equations and dynamical systems
- Number theory and abstract algebra
- Real and complex analysis
- Topology, geometry, and manifolds
- Optimization, numerical mathematics, and computation
- Mathematical modeling
- Exercises, selected answers, formula sheet, glossary, and study plan

## Build from source

The source is contained in `mathematics_from_zero.tex`.

With a full TeX Live installation and `latexmk` available:

```bash
latexmk -pdf -interaction=nonstopmode mathematics_from_zero.tex
```

Clean generated auxiliary files with:

```bash
latexmk -c
```

## Author

Scott Brodie Forsyth

## Status

First edition, 2026. The book is designed as a broad guided map of mathematics. Advanced chapters introduce the central objects and questions of each field and provide a foundation for specialized textbooks.
