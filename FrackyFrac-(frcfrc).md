Calculates pairwise UniFrac for an input abundance table.

## Input format

### Phylogenetic tree

A [Newick format][nwk] tree. Can be obtained with [TrickyTree][trtr] or from an external source.

[nwk]: https://en.wikipedia.org/wiki/Newick_format
[trtr]: https://github.com/fluhus/frackyfrac/wiki/TrickyTree-(trtr)

### Abundance table

A whitespace-separated table (spaces or tabs). Rows are samples, columns are
species. The first row should contain species names, which should match the
names in the phylogenetic tree. Currently species names with spaces are not
allowed. The next rows should contain floating-point values for each species.
The values don't need to sum up to 1.

Example with 3 species and 2 samples:

```
species_A species_B species_C
0.1       0         0.3
0         1.5       0.4
```

## Output format

One distance per line. The order is:

```
(1,2), (1,3), (2,3), (1,4), (2,4), (3,4)...
```

Visually:

```
   A B C D
A
B  1
C  2 3
D  4 5 6
```