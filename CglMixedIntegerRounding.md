Contributor: Joao Goncalves, Laszlo Ladanyi

Maintainer: Joao Goncalves

Generates mixed integer rounding cuts.  

Another mixed integer rounding cut generator, [CglMixedIntegerRounding2](./CglMixedIntegerRounding2), is very similar.
CglMixedIntegerRounding uses `CoinPackedVector` whereas CglMixedIntegerRounding2 uses `CoinIndexedVector`.
Depending on the size of the problem, one generator might be faster than the other.

References:
 * [An Implementation of a Separation Procedure for Mixed Integer Rounding Inequalities](http://domino.watson.ibm.com/library/cyberdig.nsf/1e4115aea78b6e7c85256b360066f0d4/c5e6c94b9fe26ada85257052005b3f23?OpenDocument) by J. Goncalves and L. Ladanyi.
 * H. Marchand and L. A. Wolsey, Aggregation and Mixed Integer Rounding to Solve MIPs, Operations Research, 49 (3), 2001.
