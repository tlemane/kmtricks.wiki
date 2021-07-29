This example shows how to build a k-mer index from 2 samples, D1 and D2.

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

### Build Bloom filters
```bash
kmtricks pipeline --file ./data/kmtricks.fof \
                  --run-dir ./index_example  \
                  --kmer-size 31             \
                  --mode hash:bft:bin        \
                  --count-abundance-min 2    \
                  --merge-abundance-min 3    \
                  --save-if 1                \
                  --bloom-size 100000        \
                  --bf-format howde          \
                  --lz4
```

* `--count-abundance-min 2` -> All k-mers with an abundance >= 2 are kept.
* `--merge-abundance-min 3` -> During merging, a k-mer in a sample with an abundance less than 3 will be kept only if it is solid in other sample.
* `--save-if 1`             -> Keep a non-solid k-mer in a sample if it is solid in one other sample.
* `--bloom-size 100000`     -> Requested Bloom filter size, final size = ROUND_UP(size/nb_parts, 8) * nb_parts
* `--bf-format howde`       -> Dump Bloom filters in HowDeSBT format.

If the [rescue](https://github.com/tlemane/kmtricks/wiki/k-mers-hashes-rescue) is not necessary, the parameter `--skip-merge` can used to save space and time. In this case, hashes are represented by bit-vector from the counting stage.

### Build HowDeSBT index
```bash
kmtricks index --run-dir ./index_example --howde
```

* `--howde` -> Build a determined brief tree, see [kmtricks index](https://github.com/tlemane/kmtricks/wiki/index) for other options.

### Query index
```bash
kmtricks query --run-dir ./index_example --query query.fasta --threshold 0.8 --sort > results.txt
```

* `--query query.fasta` -> a set of queries.
* `--threshold 0.8` -> 80% of query kmers must be present in a leaf top consider a match.
* `--sort` -> sorted results with additonal informations.