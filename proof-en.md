# Excluding exchanges of at most five blocks in a fixed 58-point packing

Let \(\mathcal B\) be the 99 weight-six supports in [Brouwer's public 58-coordinate code](https://aeb.win.tue.nl/codes/cwc/d10/a58.10.6.99H). Distinct blocks meet in at most one point. We certify the following local property: for any removal of one through five original blocks, there is no replacement by at least as many entirely new blocks preserving this intersection condition. The result concerns this one labelled seed. The minimum ground-set size for 100 blocks remains undetermined by the calculation. The source of the packing question is [MathOverflow 349545](https://mathoverflow.net/questions/349545).

For each six-set \(C\notin\mathcal B\), let its support be the set of old blocks meeting \(C\) in at least two points. For each prospective exchange, the union \(U\) of these supports is contained in the removed set. Old blocks outside \(U\) can be put back. An exchange replacing at least as many blocks as it removes must therefore give at least \(|U|\) pairwise compatible candidates whose supports are contained in \(U\). We test the latter necessary condition for each possible nonempty union of size at most five. We separately check that no candidate has empty support.

Enumerate the six-subsets by increasing point labels. On extending a prefix by one point, mark every old block that now contains a pair from the prefix. Such marks never disappear, so at six marks the entire branch may be discarded. At a terminal node, discard old blocks and store remaining six-sets under their exact supports. Next enumerate the unions formed from these supports whose size is at most five. For each union \(U\), collect all candidates with support contained in \(U\). Build the graph in which two candidates are adjacent precisely when their intersection has size at most one. A clique search exhausts the sets of \(|U|\) compatible candidates. Larger exchanges would also give such a clique.

| Union size | Distinct exact supports | Distinct unions | Unions with at least this many candidates | Unions with a clique of the required size |
|---:|---:|---:|---:|---:|
| 0, 1, 2 | 0 | 0 | 0 | 0 |
| 3 | 72 | 72 | 0 | 0 |
| 4 | 3864 | 3864 | 12 | 0 |
| 5 | 24102 | 32886 | 864 | 0 |

The supplied Python and C source implements the enumeration. The seed reader verifies its 99 blocks and all 4851 pairwise intersection bounds. The supplied project README includes build and reproduction commands. The [constant-weight code tables](https://aeb.win.tue.nl/codes/Andw.html) provide the context of this specific construction.
