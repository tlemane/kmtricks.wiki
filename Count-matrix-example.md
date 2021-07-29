This example shows how to build a k-mer count matrix from 2 samples, D1 and D2.

```bash
data
├── 1.fasta
├── 2.fasta
└── kmtricks.fof
```

```bash
> cat data/kmtricks.fof
D1: data/1.fasta
D2: data/2.fasta
```

### Build matrix
```bash
kmtricks pipeline --file ./data/kmtricks.fof \
                  --run-dir ./matrix_example \
                  --mode kmer:count:bin      \
                  --count-abundance-min 1    \
                  --merge-abundance-min 3    \
                  --save-if 1                \
                  --lz4
```

* `--count-abundance-min 1` -> During partition counting, all k-mers are kept.
* `--merge-abundance-min 3` -> During merging, a k-mer in a sample with an abundance less than 3 will be kept only if it is solid in other sample.
* `--save-if 1`             -> Keep a non-solid k-mer in a sample if it is solid in one other sample.

### Exploit matrix
Each sub-matrix can then be processed thanks to [kmtricks API](https://github.com/tlemane/kmtricks/wiki/kmtricks-API) or they can be aggregated using [kmtricks aggregate](https://github.com/tlemane/kmtricks/wiki/aggregate):

```bash
kmtricks aggregate --matrix kmer --format text --lz4-in > final_matrix.txt # Concatenate sorted partitions
kmtricks aggregate --matrix kmer --format text --lz4-in --sorted > final_matrix.txt # whole matrix is sorted
```

Sub-matrices can also be directly dumped into text by replacing `--mode kmer:count:bin` by `--mode kmer:count:text`.