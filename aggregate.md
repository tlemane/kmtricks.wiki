`kmtricks aggregate` allows to aggregate equivalent files, i.e.:
* All counted partitions of a sample
* All count sub-matrices (one matrix per partition)
* All presence/absence sub-matrices (one matrix per partition)

### Usage
```
kmtricks aggregate v1.0.0

DESCRIPTION
  Aggregate partition files.

USAGE
  kmtricks aggregate --run-dir <DIR> [--count <ID:TYPE>] [--matrix <TYPE>] [--pa-matrix <TYPE:P>] [--format <STR>] 
                     [--output <FILE>] [-t/--threads <INT>] [-v/--verbose <STR>] [--sorted] 
                     [--cpr-in] [--cpr-out] [-h/--help] [--version] 

OPTIONS
  [global]
     --run-dir - kmtricks runtime directory. 

  [file type]
     --count     - aggregate counted k-mers/hashes. [id:kmer|hash] 
     --matrix    - aggregate count matrices. [kmer|hash] 
     --pa-matrix - aggregate presence/absence matrices. [kmer|hash] 

  [I/O options]
     --format  - dump in human readable format. [text|bin] {text}
     --sorted  - sorted output (A < C < T < G). [⚑]
     --cpr-in  - compressed inputs. [⚑]
     --cpr-out - compressed output (ignored with --format text). [⚑]
     --output  - output path. {stdout}

  [common]
    -t --threads - number of threads. {8}
    -h --help    - show this message and exit. [⚑]
       --version - show version and exit. [⚑]
    -v --verbose - verbosity level [debug|info|warning|error]. {info}
```

kmtricks use compressed binary files much more efficient than text files. It is therefore advisable to build the matrices in binary format (`--mode kmer:count:bin --until merge`) and simply stream them using this module and a [named pipe](https://man7.org/linux/man-pages/man3/mkfifo.3.html).

```bash
mkfifo sorted_matrix
kmtricks aggregate --run-dir ./km_dir --matrix kmer --format text --lz4-in --sorted > sorted_matrix
```

Then the whole sorted matrix can be read as a regular file:
```py
with open("./sorted_matrix", "r") as matrix_in:
    for line in matrix_in:
        line = line.rstrip().split(' ')
        kmer = line[0]
        counts = list(map(int, line[1:]))
```

