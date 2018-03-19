Utilities for processing on multiple CPUs

# lbzip2

    tar cfv tdb.tar.bz2 --use-compress-program lbzip2 tdb

Unzip with `lbunzip2`.

# pigz

analog.

Unzip with `pigz -d`.

# par / par-stream

(par-stream is an extension of [par](https://github.com/jroes/par) by a colleague, currently not publicly available.)

    par "echo hello %line" < family.txt

par-stream takes a `--threads n` parameter for the number of parallel threads.

