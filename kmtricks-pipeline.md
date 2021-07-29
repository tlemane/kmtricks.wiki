`kmtricks pipeline` is a pipeline of [kmtricks modules](). 

Note that it enables to run modules until a specific step using `--until <step>`.

### Complete usage
```
kmtricks pipeline v1.0.0

DESCRIPTION
  kmtricks pipeline (run all the steps, repart -> superk -> count -> merge -> format)

USAGE
  kmtricks pipeline --file <FILE> --run-dir <DIR> [--kmer-size <INT>] [--count-abundance-min <INT>] 
                    [--mode <MODE:FORMAT:OUT>] [--merge-abundance-min <INT>] 
                    [--recurrence-min <INT>] [--save-if <INT>] [--until <STR>] 
                    [--minimizer-size <INT>] [--minimizer-type <INT>] 
                    [--repartition-type <INT>] [--nb-partitions <INT>] 
                    [--restrict-to <FLOAT>] [--restrict-to-list <STR>] [--focus <FLOAT>] 
                    [--bloom-size <INT>] [--bf-format <STR>] [-t/--threads <INT>] 
                    [-v/--verbose <STR>] [--hist] [--kff-output] [--keep-tmp] [--skip-merge] 
                    [--cpr] [-h/--help] [--version] 

OPTIONS
  [global]
     --file                - kmtricks input file, see README.md. 
     --run-dir             - kmtricks runtime directory. 
     --kmer-size           - size of a k-mer. [8, 127]. {31}
     --count-abundance-min - min abundance to keep a k-mer. {2}
     --mode                - matrix mode <mode:format:out>, see README {kmer:count:bin}
     --hist                - compute k-mer histograms. [⚑]
     --kff-output          - output counted k-mers in kff format (only with --until count). [⚑]
     --keep-tmp            - keep tmp files. [⚑]

  [merge options]
     --merge-abundance-min - during merge, min abundance to keep a k-mer. {1}
     --recurrence-min      - min recurrence to keep a k-mer. {1}
     --save-if             - save a non-solid k-mer if it is solid in N other samples. {0}

  [pipeline control]
     --until      - run until [all|repart|superk|count|merge|format] {all}
     --skip-merge - skip merge step, only with --mode hash:bft:bin. [⚑]

  [advanced performance tweaks]
     --minimizer-size   - size of minimizers. [4, 15] {10}
     --minimizer-type   - minimizer type (0=lexi, 1=freq). {0}
     --repartition-type - minimizer repartition (0=unordered, 1=ordered). {0}
     --nb-partitions    - number of partitions (0=auto). {0}
     --restrict-to      - Process only a fraction of partitions. [0.05, 1.0] {1.0}
     --restrict-to-list - Process only some partitions, comma separated. 
     --focus            - 0: focus on disk usage, 1: focus on speed. [0.0, 1.0] {0.5}
     --cpr              - compression for kmtricks's tmp files. [⚑]

  [hash mode configuration]
     --bloom-size - bloom filter size {10000000}
     --bf-format  - bloom filter format. [howdesbt|sdsl] {howdesbt}

  [common]
    -t --threads - number of threads. {8}
    -h --help    - show this message and exit. [⚑]
       --version - show version and exit. [⚑]
    -v --verbose - verbosity level [debug|info|warning|error]. {info}
```

## Pipeline overview

![](https://github.com/tlemane/kmtricks/blob/main/doc/kmtricks_pipeline_v2.png)

### 1 - Compute configuration and minimizer repartition (see [kmtricks repart](https://github.com/tlemane/kmtricks/wiki/repart))

**Parameters influencing this stage**:
* `--kmer-size <INT>`: size of k-mers.
* `--minimizer-size <0|1>`: size of minimizers, must be lower than k-mer size.
* `--minimizer-type` and `--repartition-type`: Fine control of repartition, for very specific purposes. Badly used it can result in a really sub-optimal partitioning (performance impacts in k-mer mode, impacts also result quality in hash mode). Should be left as default.
* `--nb-partitions <INT>`: number of partitions, automatic by default.
* `--bloom-size <INT>`: size of bloom filters (ignored in k-mer mode)

**Outputs**: 
* configuration at `kmtricks_dir/config_gatb`
* minimizer repartition at `kmtricks_dir/repartition_gatb`

### 2 - Compute super-k-mers partitions (see [kmtricks superk](https://github.com/tlemane/kmtricks/wiki/superk))

**Parameters influencing this stage**:
* `--restrict-to <FLOAT>`: compute only a fraction of partitions, in [0.0, 1.0].
* `--restrict-to-list <LIST[INT]>`: compute only some partitions, comma separated.

**Outputs**: 
* partitioned super-k-mers at `kmtricks_dir/superkmers`
* partition informations at `kmtricks_dir/partition_infos`

### 3 - Count partitions (see [kmtricks count](https://github.com/tlemane/kmtricks/wiki/count))
#### 3.a - k-mer mode
#### 3.b - hash mode

**Parameters influencing this stage**:
* `--count-abundance-min <INT>`: All k-mers with an abundance less than this parameter are discarded.
* `--mode <mode:format:out>`
* `--hist`: Compute k-mers histograms
* `--kff-output`: Output counting k-mers in [kff format](https://github.com/Kmer-File-Format/kff-reference), supported only with --until count in k-mer mode because the next stage doesn't support this format.

**Outputs**:
* k-mer histograms at `kmtricks_dir/histograms`
* counted k-mers/hashes at `kmtricks_dir/counts`

### 4 - Merge partitions (see [kmtricks merge](https://github.com/tlemane/kmtricks/wiki/merge))

#### 4.a - k-mer mode
#### 4.b - hash mode

**Parameters influencing this stage**:
* `--merge-abundance-min <INT/STR/FLOAT>`:
  * All k-mers with an abundance between `count-abundance-min` and `merge-abundance-min` are considering rescue-able. See [kmtricks rescue](https://github.com/tlemane/kmtricks/wiki/k-mers-hashes-rescue).
  * `<STR>`: a path of a file containing one threshold per line, with the same order as in the input fof
  * `<FLOAT>`: one specific threshold T per sample is computed such that the number of k-mers occurring T times is smaller than VALUE x nb_kmers.
  * `<INT>`: same threshold for all samples.
* `--recurrence-min <INT>`: All k-mers/hashes that do not occur in at least recurrence-min sample(s) are discarded.
* `--save-if <INT>`: If a k-mer/hash is rescue-able, it is keep if it is solid (with an abundance greater than merge-abundance-min) in at least save-if other sample(s).

**Outputs**: 
* matrices at `kmtricks_dir/matrices`
* merge statistics at `kmtricks_dir/merge_infos`
* merge thresholds at `kmtricks_dir/merge_amin.txt`

### 5 - Only in hash mode: Format Bloom filters (see [kmtricks format](https://github.com/tlemane/kmtricks/wiki/format))
**Parameters influencing this stage**:
* `--skip-merge`
* `--bf-format <STR>`

**Outputs**: 
* bloom filters at `kmtricks_dir/filters


### Outputs

Depending on parameters, kmtricks can output a lot of different files, a complete description is provided [here](https://github.com/tlemane/kmtricks/wiki/Outputs). To work with kmtricks's output files see [kmtricks dump](https://github.com/tlemane/kmtricks/wiki/dump), [kmtricks aggregate](https://github.com/tlemane/kmtricks/wiki/aggregate) and [API](https://github.com/tlemane/kmtricks/wiki/kmtricks-API).

* `--mode <mode:format:out>`:
  * `kmer:count:bin` -> k-mer count matrix
  * `kmer:count:text`
  * `kmer:pa:bin` -> k-mer presence/absence matrix
  * `kmer:pa:text`
  * `hash:count:bin` -> hash count matrix
  * `hash:count:text`
  * `hash:pa:text` -> hash presence/absence matrix
  * `hash:pa:bin`
  * `hash:bf:bin` -> Bloom filter matrix (column-major)
  * `hash:bft:bin` -> Bloom filter matrix (row-major)

* `--kff-output`: Supported only with `--until count` in k-mer mode.

* `--skip-merge`: Skip merge step when using `--mode hash:bft:bin` and that the [rescue]() is not needed.
