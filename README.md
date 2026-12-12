# permanents-pm-1
Proofs of some problems left open in my Ph.D. thesis. Right now I'm just uploading drafts for the sake of visibility, but I do plan to write these results up properly and submit to arXiv within the next day or two.

Proof of the Rademacher case of the permanent anticoncentration conjecture:

Let A_n be an nxn matrix of independent uniform signs, and let n>=3. There exist absolute constants c,C,\alpha>0 such that, for every n>=1 and ε<=0,
\[
\sup_{z\in\mathbb R}
\Pr\!\left(
|\operatorname{per}(A_n)-z|
\le\varepsilon\sqrt{n!}
\right)
\le Cn^C\varepsilon^\alpha+Ce^{-cn}.
\]

Also confirms that the cardinality of the range of n\times n \pm1 matrices up to n=10 are as follows: 2,3,4,9,15,31,72,315,1011,3685. The lower bound on cardinality implied by this result does not improve upon that of Hunter, Kwan, and Sauermann. I believe that the true lower bound should be superexponential, so this is not the end of the story. I have also verified Krauter's minimum positive value conjecture up to n=41. There is an exact formula for the cardinality of the range that uses Hankel determinants, and there's also a combinatorial description using binary linear codes.

Lastly, for n=11, there exists an nxn \pm1 matrix such that its permanent is not realized by any  "upper triangular" (i.e. -1 can only appear on or above the main diagonal) matrix:
Take the 11\times11 matrix A with negative entries precisely at {(i,i):1<=i<=11}. All other entries are equal to \pm1. Then per(A) = 2029568. There does not exist an upper triangular\pm11\times11 matrix that attains this value.

Lean verification / scripts for enumerating permanents: will upload soon.

Shield: [![CC BY 4.0][cc-by-shield]][cc-by]

This work is licensed under a
[Creative Commons Attribution 4.0 International License][cc-by].

[![CC BY 4.0][cc-by-image]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg
