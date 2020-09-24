At first,
set up [scripts](https://github.com/leorge/scripts/wiki) and [data](https://github.com/leorge/data/wiki).

How to download this project.

    $ git clone https://github.com/leorge/cSort.git
    $ cd cSort
How to [estimate](https://sites.google.com/site/qmisort/qmisort/csort?pageMoved=QMI%20sort).

    $ ./estimate 15  # test
    ./estimate Sun Dec 10 23:23:05 JST 2017 1/1
     12 13 14 15
    1
    log2(N)       12   13   14   15
    qsort(3)      3230 4692 7514 12722
    hole_qsort()  2765 2741 4650 10107
    asymm_qsort() 1064 7162 4994 11301
    $ ./estimate 26
Show help.

    $ Release/cSort -?
    Usage : cSort [options] [filename]
            -u : Not Sort.
            -3 : qsort(3) in GNU C library.
            -h : Simplest new quickSort with a pivot Hole.
            -a : Asymmetric quickSort.

            -N : Number of members. (Default : 31)
Run.

    $ N=16; random.awk $N | Release/cSort -aN $N | xargs echo
    asymm_qsort() 11
    00 02 03 03 04 06 06 06 07 07 10 11 12 14 15 15

   Function name and consumed CPU time in milliseconds in the first line are output to the /dev/stderr.