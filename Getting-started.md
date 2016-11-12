# Qtrac - Getting Started

The "Qt Intrumentation Kit" (aka QIT) is 

0 Have your copy of Qt libraries source package ready 

    e.g. ~/qt-bla_4.7.tar.gz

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

