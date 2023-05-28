Calculates pairwise UniFrac for an input abundance table.

## Weighted / unweighted

`frcfrc` calculates unweighted UniFrac by default.
To use weighted UniFrac, add the `-w` flag.

## Input format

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

### Sparse abundance table

Similar to the regular abundance table, but with non-zero values only.
A sparse table has no header and rows can be of different lengths.
Each cell is of the format `species:abundance`.
When using `frcfrc` with a sparse table, use the `-s` flag.

For example (same table as previous example):

```
species_A:0.1    species_C:0.3
species_B:1.5    species_C:0.4
```

### Phylogenetic tree

A [Newick format][nwk] tree. Can be obtained with [TrickyTree][trtr] or from an external source.

[nwk]: https://en.wikipedia.org/wiki/Newick_format
[trtr]: https://github.com/fluhus/frackyfrac/wiki/TrickyTree-(trtr)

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