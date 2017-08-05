BSDMizer leverages existing building and testing infrastructure, along with DTrace to drive compilers trying variant flag sequences, and leads to optimal release image. As more time we invest, the image continuously becomes better and better, in execution time or in code size, depending on the direction of performance test cases. We have already accelerated /usr/bin/bzip2 to 55%, and we will soon apply bsdmizer on the other critical libraries and kernel, esp. network part. The resulting optimal compilation flag sequences will be available as a source build option. In our imagination, bsdmizer will create a new development cycle: Heroes write performance test cases first, bsdmizer feedbacks effective compiler flag sequences, and then all people gain performance improvement at the happy end.

# How it works
The high-level concept of BSDMizer is a kind of iterative compiler - that is, a compiler that optimizes target program by trying million combination of compiler flags. GCC has more than 250 optimizing passes, but users usually use only less than 50 of them. The exploration space of option combination is extremely large - 2^250 ~= 10^60 - and it is impossible to find the best compiler flags by exhaustively search.

BSDMizer leverages machine learning, high-performance computing and performance guide optimization to find the best compiler flags in a acceptable time. There are three kinds of servers and one tool in BSDMizer
  * compiler server (**knight**),
  * evaluation server (**dragon**),
  * machine learning server (**wizard**), and
  * a control tool (**princess**).

The conceptual metaphor comes from an old RPG vedio game - _Dragon Quest_.
Users use **princess** to initialize a project. Users must tell princess two things
1. how to build the project
2. how to evaluate the project's performance.

Princess will submit these information to github, then our Knight machine is going to fetch these information and initialize a workspace to optimize the project. During Knight's optimization, it requests compiler flags from Wizard. Wizard will recommends the best compiler flags to knight. When knight completes a build, it sends the executable program to Dragon. Then the dragon server will run the program and evaluate its performance. Wizard will uses these evaluation results to adjust the recommendation for the next build.

# How to use Princess
The are some basic commands you must know it.

## Binding a toolchain
Before initializing a project, you have to tell princess the toolchain you are going to use. Princess must know the toolchain you are going to build the project, then it can tell all the other servers how to remember, modify and reproduce all compiler flags on the command line.

  $ sudo princess -add `which gcc` # binding the system gcc

Princess will move original gcc binary to `which gcc`.bin.skymizer and create a symbolic linkage from `which gcc` to a special tool `burglar`. burglar will remember all commands to the gcc.

If you want to unbind the toolchain, you can do that:
```
 $ sudo princess -remove `which gcc` #unbind the system gcc
```
## Initialization of a project
$ princess -init [directory of project]

## Build the project

# Rest Staffs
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
# Target libraries for run-time tuning
* msun
* libz
* libarchive

size
* https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=218206

notes:
* freebsd's msun is already using `-O2`

Results:
* https://gist.github.com/anonymous/0498115cc9240616efa2d87325977f6b