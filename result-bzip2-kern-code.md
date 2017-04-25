```
lwhsu@bsdmizer-2:~/bsdmizer/project/source/ws-O2 > sh -x run.sh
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
+ T=790690729
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='790690729\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=823425490
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='790690729\n823425490\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=822234776
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='790690729\n823425490\n822234776\n'
+ rm -f ./data
+ printf '790690729\n823425490\n822234776\n'
+ sort -n
+ head -n 2
+ tail -n 1
822234776
```

```
lwhsu@bsdmizer-2:~/bsdmizer/project/source/ws-O3 > sh -x run.sh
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
+ T=780466263
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='780466263\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=734234012
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='780466263\n734234012\n'
+ sudo 'LD_PRELOAD=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/libbz2/libbz2.so.4' dtrace -s bzip2-bench.d -c '/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/usr.bin/bzip2/bzip2 -k -9 ./data'
+ T=777598738
+ diff ../../../benchmark/bzip2/data.bz2.orig data.bz2
+ [ 0 -ne 0 ]
+ rm -f data.bz2
+ R='780466263\n734234012\n777598738\n'
+ rm -f ./data
+ printf '780466263\n734234012\n777598738\n'
+ sort -n
+ head -n 2
+ tail -n 1
777598738
```