# Qtrac - Getting Started

The "Qt Intrumentation Kit" (aka qik) is the core piece of Qtrac. Technically it is an
instrumentation patch to the [Qt Libraries](https://www.qt.io) source package
able to collect key information about the dynamics of the running
application, this information is delivered in real time (in parallel to the program execution) out to a file or to another process local or remote.

## TL;DR
 * check you have [quilt](https://en.wikipedia.org/wiki/Quilt_(software)) installed in your system. 
 * have ready your source package of qt (or download it from https://www.qt.io)
      file qt-everywhere-[opensource|commercial]-src-5.7.0.tar.gz
 * git clone git@github.com:mm-s/qtrac.git #clone qtrac github repository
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
$ qtrac/bin/apply ./qt-everywhere-opensource-src-5.7.0
$ cd qt-everywhere-opensource-src-5.7.0-qtrac-1.0
$ less README
$ ./configure <your Qt options>
$ make
```

Once the compilation process is finished you have a debug build of the patched Qt libraries that can be used instead of your regular Qt build.
Switching to Qt-Qtrac build in your program build system and recompiling will produce an instrumented program.
Run your program and while tailf the log file written by qik.

    Important!!. You should not use this instrumented build
    for purposes other than development or debug. For release
    builds you should use your regular copy of the Qt libraries.

Next: [[The Basics]]