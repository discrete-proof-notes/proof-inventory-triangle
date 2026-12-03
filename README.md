# The row sums of the running inventory triangle have quadratic order

[Original question / 原题](https://oeis.org/A402613)

Proof note for Yifeng Zou, 2 December 2026.

Write S(n) for the sum of row n in the inventory triangle A032531, with rows starting at n=0. The entry in column k is the number of occurrences of the value k strictly before that cell in row-major order. The open growth question in A402613 contrasts a linear lower bound with a quadratic upper bound. For every n≥0,

    n(2n+1)/6 ≤ S(n) ≤ n(n+3)/2.

Thus the growth order is quadratic. These bounds leave open convergence and the possible value of S(n)/n². [Original question](https://oeis.org/A402613) · [Triangle](https://oeis.org/A032531)

**Proof.** Fix n≥1. Row r, for 0≤r<n, queries r+1 distinct values 0 through r. For every entry in this row exceeding n, its queried value has already occurred at least n+1 times by the end of row r. Those sets of occurrences are disjoint for different columns of this row. Through row r there are (r+1)(r+2)/2 cells. Thus at most (r+1)(r+2)/(2(n+1)) of the entries in row r exceed n. Summing from r=0 to n−1 gives at most n(n+2)/6 such entries among the n(n+1)/2 earlier cells.

Each earlier cell of value at most n contributes once to the query in row n at the column indexed by its value. Hence S(n)≥n(n+1)/2−n(n+2)/6. For the previously recorded upper bound, each earlier cell contributes at most once, and among the cells of row n only its first n can contribute to a later query of that row. This gives S(n)≤n(n+1)/2+n. Both bounds equal zero at n=0.

The argument is AI-assisted and is offered for independent review.
