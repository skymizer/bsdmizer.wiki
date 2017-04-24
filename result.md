```
lwhsu@bsdmizer-1:~/bsdmizer/project/source/ws-O0 > sh -x run.sh
+ realpath ../../../freebsd
+ SRCDIR=/usr/home/lwhsu/bsdmizer/freebsd
+ pwd
+ OBJDIR=/home/lwhsu/bsdmizer/project/source/ws-O0/obj
+ export 'MAKEOBJDIRPREFIX=/home/lwhsu/bsdmizer/project/source/ws-O0/obj'
+ cd /usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ make -V .OBJDIR
+ LIBPATH=/home/lwhsu/bsdmizer/project/source/ws-O0/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ cd -
+ ../../../benchmark/msun-bench.sh pow /home/lwhsu/bsdmizer/project/source/ws-O0/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun/libm.so.5
3286374981
```

```
lwhsu@bsdmizer-1:~/bsdmizer/project/source/ws-O2 > sh -x run.sh
+ realpath ../../../freebsd
+ SRCDIR=/usr/home/lwhsu/bsdmizer/freebsd
+ pwd
+ OBJDIR=/home/lwhsu/bsdmizer/project/source/ws-O2/obj
+ export 'MAKEOBJDIRPREFIX=/home/lwhsu/bsdmizer/project/source/ws-O2/obj'
+ cd /usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ make -V .OBJDIR
+ LIBPATH=/home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ cd -
+ ../../../benchmark/msun-bench.sh pow /home/lwhsu/bsdmizer/project/source/ws-O2/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun/libm.so.5
1415963549
```

```
lwhsu@bsdmizer-1:~/bsdmizer/project/source/ws-O3 > sh -x run.sh
+ realpath ../../../freebsd
+ SRCDIR=/usr/home/lwhsu/bsdmizer/freebsd
+ pwd
+ OBJDIR=/home/lwhsu/bsdmizer/project/source/ws-O3/obj
+ export 'MAKEOBJDIRPREFIX=/home/lwhsu/bsdmizer/project/source/ws-O3/obj'
+ cd /usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ make -V .OBJDIR
+ LIBPATH=/home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ cd -
+ ../../../benchmark/msun-bench.sh pow /home/lwhsu/bsdmizer/project/source/ws-O3/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun/libm.so.5
1388469971
```

```
lwhsu@bsdmizer-1:~/bsdmizer/project/source/ws > sh -x run.sh
+ realpath ../../../freebsd
+ SRCDIR=/usr/home/lwhsu/bsdmizer/freebsd
+ pwd
+ OBJDIR=/home/lwhsu/bsdmizer/project/source/ws/obj
+ export 'MAKEOBJDIRPREFIX=/home/lwhsu/bsdmizer/project/source/ws/obj'
+ cd /usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ make -V .OBJDIR
+ LIBPATH=/home/lwhsu/bsdmizer/project/source/ws/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun
+ cd -
+ ../../../benchmark/msun-bench.sh pow /home/lwhsu/bsdmizer/project/source/ws/obj/usr/home/lwhsu/bsdmizer/freebsd/lib/msun/libm.so.5
1191958073
```