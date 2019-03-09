Contributor and Maintainer: John J. Forrest (@jjhforrest)

Generates mixed integer rounding cuts.

Another mixed integer rounding cut generator, [CglMixedIntegerRounding](./CglMixedIntegerRounding), is very similar.
CglMixedIntegerRounding uses `CoinPackedVector` whereas CglMixedIntegerRounding2 uses `CoinIndexedVector`.
Depending on the size of the problem, one generator might be faster than the other.

References:
 * Marchand and L. A. Wolsey, Aggregation and Mixed Integer Rounding to Solve MIPs, Operations Research, 49 (3), 2001
