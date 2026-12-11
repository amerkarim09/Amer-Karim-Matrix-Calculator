# Amer Karim - Matrix Calculator

2x2 and 3x3 matrices for Thanawiya algebra and for statics and circuit work: determinant, inverse,
product, sum, transpose, trace, and Cramer's rule for two or three unknowns. Every number on the page
comes from `lib.js`, the file the test suite runs.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Matrix-Calculator/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Matrix-Calculator

## Worked examples the tests assert

- **Determinants:** [[1,2],[3,4]] gives **−2**; [[4,7],[2,6]] gives **10**;
  [[6,1,1],[4,−2,5],[2,8,7]] gives **−306**.
- **Inverse of [[4,7],[2,6]]** is [[0.6, −0.7], [−0.2, 0.4]], and multiplying it back by the original
  gives the identity.
- **Inverse of [[1,2,3],[0,1,4],[5,6,0]]**: multiplied both ways it gives the identity to 1e-9, which
  is the real test of a 3x3 inverse.
- **Product:** [[1,2],[3,4]] times [[5,6],[7,8]] is [[19,22],[43,50]]; a 1x3 times a 3x1 is the scalar
  **6**.
- **Cramer:** 2x + y = 5, x + 3y = 10 gives x = **1**, y = **3**; the 3x3 system
  2x + y − z = 8, −3x − y + 2z = −11, −2x + y + 2z = −3 gives x = **2**, y = **3**, z = **−1**.
- **Trace of [[1,2],[3,4]]** is **5**; the transpose of a 2x3 is a 3x2.

## What the tests also check

- **Singular matrices are refused**, for both sizes, with the Arabic message that the determinant is
  zero, instead of an inverse full of huge numbers.
- Shape and type errors are refused: a 2x3 passed as 2x2, a 2x2 passed as 3x3, a non-number entry, and
  a right-hand side of the wrong length.
- 200 seeded random 3x3 matrices: the determinant agrees with the cofactor expansion, and for the
  invertible ones (more than 150) A·A⁻¹ and A⁻¹·A are both the identity to 1e-7.

This repo needed no bug fix in the library: the suite passed against the shipped code.

## Tests

```bash
npm test          # node --test, 9 groups
```

## Layout

```
index.html   the page: the operations, one panel each
lib.js       the library (browser global MatrixCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- 2x2 and 3x3 only, as the curriculum needs; multiplication accepts any compatible shapes.
- Real numbers only.
- A determinant below 1e-12 counts as zero, so a near-singular matrix is refused rather than inverted
  to noise.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).