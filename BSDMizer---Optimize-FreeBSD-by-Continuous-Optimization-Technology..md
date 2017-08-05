BSDMizer leverages existing building and testing infrastructure, along with DTrace to drive compilers trying variant flag sequences, and leads to optimal release image. As more time we invest, the image continuously becomes better and better, in execution time or in code size, depending on the direction of performance test cases. We have already accelerated /usr/bin/bzip2 to 55%, and we will soon apply bsdmizer on the other critical libraries and kernel, esp. network part. The resulting optimal compilation flag sequences will be available as a source build option. In our imagination, bsdmizer will create a new development cycle: Heroes write performance test cases first, bsdmizer feedbacks effective compiler flag sequences, and then all people gain performance improvement at the happy end.

# How it works
The high-level concept of BSDMizer is a kind of iterative compiler - that is, a compiler that optimizes target program by trying million combination of compiler flags. GCC has more than 250 optimizing passes, but users usually use only less than 50 of them. The exploration space of option combination is extremely large - 2^250 ~= 10^60 - and it is impossible to find the best compiler flags by exhaustively search.

BSDMizer leverages machine learning, high-performance computing and performance guide optimization to find the best compiler flags in a acceptable time. There are three kinds of servers and one tool in BSDMizer
  * compiler server (**knight**),
  * evaluation server (**dragon**),
  * machine learning server (**wizard**), and
  * a control tool (**princess**).

The conceptual metaphor comes from an old RPG vedio game - _Dragon Quest_.
Users use **princess** to initialize a project; **knight** and **wizard** responses the quest to optimize the project; **dragon** evaluates the results.

Users must tell princess two things
1. how to build the project
2. how to evaluate the project's performance.

Princess will submit these information to github, then our Knight machine is going to fetch these information and initialize a workspace to optimize the project. During Knight's optimization, it requests compiler flags from Wizard. Wizard will recommends the best compiler flags to knight. When knight completes a build, it sends the executable program to Dragon. Then the dragon server will run the program and evaluate its performance. Wizard will uses these evaluation results to adjust the recommendation for the next build.

# How to use Princess
The are some basic commands you must know it.

## Binding a toolchain
Before initializing a project, you have to tell princess the toolchain you are going to use. Princess must know the toolchain you are going to build the project, then it can tell all the other servers how to remember, modify and reproduce all compiler flags on the command line.
```
  $ sudo princess -add `which gcc` # binding the system gcc
```
Princess will move original gcc binary to `which gcc`.bin.skymizer and create a symbolic linkage from `which gcc` to a special tool `burglar`. burglar will remember all commands to the gcc.

If you want to unbind the toolchain, you can do that:
```
 $ sudo princess -remove `which gcc` #unbind the system gcc
```
## Initialization of a project
```
$ princess -init [directory of project]
```
This command creates an embedded database - cassette.db - to remember all following instructions on the project.

### Tell princess how to build the project
Telling princess how to build the project is easy. You can tell princess the build command or give princess the build script.

This tell princess the build command:
```
$ princess -build [commands]
```
For example, you can do like this:
```
$ princess -build make -j4
```
Then princess will do a trail build. It will call `make -j4` on the workspace. If the build success, then the command will be remembered in cassette database.

The other way is writing a script build the project and specify it to princess
```
$ princess -build-with ./build_script.sh
```
Princess will execute the build script and check it into the cassette database as well.

## Evaluate a project
To evaluate a project, you need to tell princess
 * how to run, and
 * how to evaluate the performance.

### How to evaluate a project
There are two important tools - like and dislike - to tell wizard your favor.
```
like [floating point number]
dislike [floating point number]
```
You can use them in a script. For example, if I want smaller the execution time of bzip2, then I can write a run script like this:
```
#!/bin/bash
SCORE=`{time bzip2 -z ./target.file > /dev/null; } 2>&1 | grep real | cut -f 2`
dislike $SCORE
```
Smaller execution time means faster and better. We can use dislike to tell wizard we favor a smaller one.

Then you can use `princess -run-with ./run_script.sh` to set up the run script.

## Optimize and submit
After you are setting up the workspace, you can start optimizing the project on your machine.
```
$ princess -start
```
This command will create local knight server and do the trail run. If every thing is settled well, you can submit it to github:
```
$ princess -submit
```

It will create a pull-request on github and we will accept it after review.

# Experimental Results
We optimize multiple critical libraries in FreeBSD. Here are some experimental results

## bzip2
55% improvement in compression/decompression

## msun

## Redis
7% improvement in LPUSH
18% improvement in MSET
## MySQL - InnoDB and MyISAM
18% in InnoDB mixmode
12% in MyISAM select operator

## PostgreSQL
17% in PostgreSQL mixmode

# BSD.TW
https://bsdtw.org/
comming soon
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