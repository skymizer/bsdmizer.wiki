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
-Ofast -fno-auto-inc-dec -fno-ipa-profile -fno-ipa-reference -fno-split-wide-types -fno-tree-builtin-call-dce -fno-tree-ch -fno-tree-copyrename -fno-tree-dominator-opts -fno-tree-dse -fno-tree-fre -fno-tree-slsr -fno-tree-ter -fno-unit-at-a-time -fno-forward-propagate -fno-align-jumps -fno-cse-skip-blocks -fno-devirtualize -fno-devirtualize-speculatively -fno-expensive-optimizations -fno-inline-small-functions -fno-indirect-inlining -fno-optimize-sibling-calls -fno-reorder-functions -fno-rerun-cse-after-loop -fno-sched-interblock -fno-schedule-insns -fno-strict-overflow -fno-inline-functions -fno-unswitch-loops -fno-predictive-commoning -fno-tree-slp-vectorize -fno-vect-cost-model -fno-ipa-cp-clone -fbranch-target-load-optimize2 -fbtr-bb-exclusive -fconserve-stack -fcx-fortran-rules -fcx-limited-range -fdata-sections -fipa-pta -fira-loop-pressure -fisolate-erroneous-paths-attribute -flive-range-shrinkage -fmerge-all-constants -fnon-call-exceptions -fpeel-loops -freorder-blocks-and-partition -freschedule-modulo-scheduled-loops -fsched-stalled-insns=23 -fsched2-use-superblocks -fsel-sched-reschedule-pipelined -fselective-scheduling -fselective-scheduling2 -fshort-wchar -ftree-loop-distribution -ftree-loop-if-convert-stores -ftree-slp-vectorize -ftree-vectorize -funroll-all-loops -funroll-loops -funswitch-loops -fvariable-expansion-in-unroller -fwrapv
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