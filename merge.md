## kmtricks merge

`kmtricks merge` allows to merge equivalent counted k-mers/hashes partition(s) between samples in order to obtain matrices. It can be run only after run `kmtricks pipeline --until count`.

* `--from kmer`: build matrix from counted k-mers.
* `--from hash`: build matrix from counted hashes.

* `--mode count`: output count matrix.
* `--mode pa`: output membership matrix.
* `--mode bf`: output column-major bloom filters matrix (only with `--from hash`).
* `--mode bft`: output row-major bloom filters (only with `--from hash`).

* `--out-format text`: human readable output (only with `--mode count` or `--mode pa`).
* `--out-format bin`: kmtricks format output.

## Usage
```
kmtricks merge v1.0.0

DESCRIPTION
  Merge partitions.

USAGE
  kmtricks merge --run-dir <DIR> [--partition-id <INT>] [--abundance-min <INT>] [--recurrence-min <INT>] 
                 [--save-if <INT>] [--from <STR>] [--mode <STR>] [--out-format <STR>] 
                 [-t/--threads <INT>] [-v/--verbose <STR>] [--clear] [--lz4] [-h/--help] 
                 [--version] 

OPTIONS
  [global]
     --run-dir        - kmtricks runtime directory. 
     --partition-id   - partition id (-1 = all partitions are processed). {-1}
     --abundance-min  - min abundance to keep a k-mer/hash. {2}
     --recurrence-min - min abundance to keep a k-mer/hash. {1}
     --save-if        - save a non-solid k-mer if it occurs in N other samples. {0}
     --from           - from k-mers or hashes. [kmer|hash] {kmer}
     --mode           - matrix type. [count|pa|bf|bft] {count}
     --out-format     - output format. [text|bin] {bin}
     --clear          - clear k-mer/hash files. [⚑]
     --lz4            - lz4 compression. [⚑]

  [common]
    -t --threads - number of threads. {8}
    -h --help    - show this message and exit. [⚑]
       --version - show version and exit. [⚑]
    -v --verbose - verbosity level [debug|info|warning|error]. {info}
```