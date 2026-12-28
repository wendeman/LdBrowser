LdBrowser


LdBrowser is a fork of the Ladybird browser for old PCs whose processors lack newer CPU instructions.




[!IMPORTANT]
LdBrowser is experimental, alpha-stage software. Some websites won’t work, and it will crash sometimes.


LdBrowser is an independent fork and is not affiliated with the Ladybird project. Please report problems with LdBrowser here, not to Ladybird.




Supported processors


LdBrowser is meant for old x86-64 processors. The target machine has an Intel Core 2 Duo E6600:


Supported instruction sets: x86-64, MMX, SSE, SSE2, SSE3 and SSSE3
Not supported: SSE4.1, SSE4.2, POPCNT, AVX and AVX2

Features


For features, see Ladybird.


Building


See the build instructions. A standard build targets the CPU of the machine that builds it, so use the compiler target above for C, C++, Rust and the vcpkg libraries. The toolchain’s startup files must also target baseline x86-64.


Documentation


Code documentation is in the Documentation folder.


Contributing


Bug reports and pull requests are welcome in this repository. Ladybird’s getting started guide is a useful introduction to the codebase.


License


LdBrowser is licensed under the 2-clause BSD license, like Ladybird.
