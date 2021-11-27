Creates a phylogenetic tree for use with any UniFrac.
Uses min-hashing on k-mers to calculate the distances between samples.

## Input format

Input are fasta files, one per species, which may be gzipped. The given file
paths may include glob characters (`*`, `?`, `[]`) which will be expanded.

## Output format

Output is in [Newick format][nwk]. Leaf names are the base names of the input
fasta files. For example, `/path/to/species_1.fa` will have a leaf named
`species_1.fa`.

[nwk]: https://en.wikipedia.org/wiki/Newick_format

## Picking *K*'s value

*K* is the length of k-mers that are used for calculating the distances. A
low *K* brings the distances close to 0, and a high *K* brings the distances
close to 1. An optimal *K* creates a wide spectrum of distances, which makes the
tree informative.

TrickyTree prints out the entropy of distances at the end of its process.
It is recommended to use the *K* that maximizes that entropy.
