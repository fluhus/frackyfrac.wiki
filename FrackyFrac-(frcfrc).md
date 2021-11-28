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

One distance per line. The order is
(1,2),(1,3)...(1,n),(2,3),(2,4)...(2,n)...(n-1,n).

Example with 4 samples, the parentheses are not included in the output:

```
0.2  (1,2)
0.1  (1,3)
0.9  (1,4)
1    (2,3)
0.3  (2,4)
0.6  (3,4)
```
