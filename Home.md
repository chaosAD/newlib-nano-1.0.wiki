# Status
I faced a number of hurdles. At the moment, it is still unsuccessful.

# Building Newlib Nano under MinGW32
You will need `arm-none-eabi-gcc` toolchain to cross-compile. To build, [type](https://balau82.wordpress.com/2010/12/16/using-newlib-in-arm-bare-metal-programs/):

    > ./configure --target arm-none-eabi --disable-newlib-supplied-syscalls
    > make

On my system, it fails running shell script in `./etc/Makefile`. On line 66, change `all: info` to `info` to avoid building the documents. Anyway, they are not important.

# Problem
At some point of building, it fails again presumably at some shell scripting once more :-(

The solution is perhaps to build it under Linux.