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
+ T=2412140021
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='2412140021\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=2322790765
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='2412140021\n2322790765\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=2327570529
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='2412140021\n2322790765\n2327570529\n'
+ rm -f ./data
+ printf '2412140021\n2322790765\n2327570529\n'
+ sort -n
+ head -n 2
+ tail -n 1
2327570529
```