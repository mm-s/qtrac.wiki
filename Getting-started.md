# Qtrac - Getting Started

The "Qt Intrumentation Kit" (aka qik) is the core piece of Qtrac. Technically it is an
instrumentation patch to the [Qt Libraries](https://www.qt.io) source package
able to collect key information about the dynamics of the running
application, this information is delivered in real time (in parallel to the program execution) out to a file or to another process local or remote.

## TL;DR
 * check you have [quilt](https://en.wikipedia.org/wiki/Quilt_(software)) installed in your system. 
 * have ready your source package of qt (or download it from https://www.qt.io)
 * clone qtrac github repository
 * execute qtrac/bin/apply <path-to-Qt-package>
 * compile the patched Qt libraries
 * change in your application build system the location of your new patched version of the Qt Libraries

## Example:
```
$ quilt --version       
0.63
$ wget http://download.qt.io/official_releases/qt/5.7/5.7.0/single/qt-everywhere-opensource-src-5.7.0.tar.gz
$ tar -xzf qt-everywhere-opensource-src-5.7.0.tar.gz
$ git clone git@github.com:mm-s/qtrac.git
$ qtrac/bin/apply qt-everywhere-opensource-src-5.7.0
$ cd qt-everywhere-opensource-src-5.7.0-qtrac-1.0
$ ./configure
$ make
```

Once the compilation process is finished you have a debug build of the patched Qt libraries that can be used instead of your regular Qt build.
Switching to Qt-Qtrac build in your program build system and recompiling will produce an instrumented program.
Run your program and while tailf the log file written by qik.

Prerequisites
Linux 
    quilt


0 Have your copy of Qt libraries source package ready, e.g. download it

    wget http://download.qt.io/official_releases/qt/5.7/5.7.0/single/qt-everywhere-opensource-src-5.7.0.tar.gz


1 Download and unpack the latest QIT (Qt Intrumentation Kit)

    $> wget http://qtrac.com/downloads/qtrac-qit_1.0.tgz
    $> tar -xzf qtrac-qit_1.0.tgz

2 Patch your copy of Qt sources

    $> qtrac-qit_1.0/patch <qt source package>

3 After the process ends a patched copy of Qt sources will be put on your current directory

    e.g. qt-bla-qtrac_4.7.tar.gz

4 Proceed to compile and install following the regular Qt instruction
    Note that you should not use this instrumented build for other purposes but development and debug.
    For release builds of your build system you should use your regular copy of the Qt libraries.

Next: [[The Basics]]