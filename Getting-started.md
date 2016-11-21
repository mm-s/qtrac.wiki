# Qtrac - Getting Started

The "Qt Intrumentation Kit" (aka QIK) is the core piece of Qtrac. Technically it is a patch to Qt 
sources that injects an spy able to collect key information about the dynamics of the running
application, this information is sent out to a file or to another process in the same compute or
in a remote machine which can post-process the raw information in real time and show valuable
information for debugging.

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
