```
lwhsu@bsdmizer-1:~/bsdmizer/project/source/ws-O2 > sh -x run.sh
+ ITERATION=3
+ MEDIAN=2
+ realpath ../../../freebsd
+ SRCDIR=/usr/home/lwhsu/bsdmizer/freebsd
+ pwd
+ OBJDIR=/home/lwhsu/bsdmizer/project/source/ws-O2/obj
+ export 'MAKEOBJDIRPREFIX=/home/lwhsu/bsdmizer/project/source/ws-O2/obj'
+ cd /usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2
+ make -V CANONICALOBJDIR
+ BZIP2_BINDIR=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2
+ cd -
+ cd /usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2
+ make -V CANONICALOBJDIR
+ BZIP2_LIBDIR=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2
+ cd -
+ cp ../../../benchmark/bzip2/data ./
+ R=''
+ jot 3
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=1498333149
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='1498333149\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=1516639872
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='1498333149\n1516639872\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=1611540366
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='1498333149\n1516639872\n1611540366\n'
+ rm -f ./data
+ printf '1498333149\n1516639872\n1611540366\n'
+ sort -n
+ head -n 2
+ tail -n 1
1516639872
```

```
lwhsu@bsdmizer-1:~/bsdmizer/project/source/ws-O3 > sh -x run.sh
+ ITERATION=3
+ MEDIAN=2
+ realpath ../../../freebsd
+ SRCDIR=/usr/home/lwhsu/bsdmizer/freebsd
+ pwd
+ OBJDIR=/home/lwhsu/bsdmizer/project/source/ws-O3/obj
+ export 'MAKEOBJDIRPREFIX=/home/lwhsu/bsdmizer/project/source/ws-O3/obj'
+ cd /usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2
+ make -V CANONICALOBJDIR
+ BZIP2_BINDIR=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2
+ cd -
+ cd /usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2
+ make -V CANONICALOBJDIR
+ BZIP2_LIBDIR=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2
+ cd -
+ cp ../../../benchmark/bzip2/data ./
+ R=''
+ jot 3
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=1456437985
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='1456437985\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=1442151495
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='1456437985\n1442151495\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=1475135507
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='1456437985\n1442151495\n1475135507\n'
+ rm -f ./data
+ printf '1456437985\n1442151495\n1475135507\n'
+ sort -n
+ head -n 2
+ tail -n 1
1456437985
```