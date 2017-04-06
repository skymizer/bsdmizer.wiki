Welcome to the bsdmizer wiki!

https://github.com/freebsd/freebsd-ci/blob/master/jobs/FreeBSD-head-amd64-gcc/build.sh#L18

gcc amd64-xtoolchain-gcc
會裝 /usr/local/share/toolchains/amd64-gcc.mk

Manual pages:
  * https://man.freebsd.org/build
  * https://man.freebsd.org/development
  * https://man.freebsd.org/hier

Get the latest good-to-build revision: (jq package needed)
```
curl -s https://ci.freebsd.org/job/FreeBSD-head-amd64-build/lastStableBuild/api/json | jq '.changeSet.revisions[0].revision'
```

performance
* msun
* libz
* libarchive

size
* https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=218206

notes:
* freebsd's msun is already using `-O2`
* for `make install` in src/lib/msun, should comment out these:
```
.if ${MK_TESTS} != "no"
SUBDIR+=	tests
.endif
```
in Makefile first.

Results:
* https://gist.github.com/anonymous/0498115cc9240616efa2d87325977f6b