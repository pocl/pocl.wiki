# Release testing of pocl 0.10

Steps:
  1. Download the latest release candidate tar ball from [downloads](http://portablecl.org/downloads/rc) and unpack it.
  1. Configure pocl (from **source** directory or a separate **build** directory). Use --prefix to point to the desired installation directory.
  1. Build and install pocl (make && make install)
  1. Run the test suite (make check)
  1. Build and run your favourite OpenCL application with pocl.
  1. If any issues (especially regressions) are found. Create Github issues of them and link them to the 'notes' entry of the test log.

Add your results to the test log or send them to a pocl developer who can edit this ([check here how](http://portablecl.org/discussion.html))

## 0.10 release candidate 1

| date     | tester  | platform                |LLVM version | pocl built with |   notes                 |   
-----------|---------|-------------------------|-------------|-----------------|-------------------------|
|2014-08-24|Pekka J. |Pentium4 / KUbuntu 12.04 | LLVM 3.4    | gcc 4.6.3 (src dir) | Unexpected pass (72)    |
|2014-08-24|Pekka J. |Intel Core 2 Duo / Debian 7 | LLVM 3.5    | gcc 4.7.2 (bld dir)  | OK (including TCE tests)   |
|2014-08-24|Michal B.|AMD FX / archlinux (non-distro opencl headers) | LLVM 3.4.2    | gcc 4.9.1  | OK    |
|2014-08-24|Erik S.  |OS X 10.9.4              |LLVM 3.4.2   |LLVM 3.4.2       | OK                      |
|2014-08-25|Kalle R. |Haswell i5 / Fedora 20   |LLVM 3.4     |gcc 4.8.3        | OK                      |
|2014-08-25|Kalle R. |Cortex-A9 / Fedora 20    |LLVM 3.4 (tce-patched)|gcc 4.8.2| Unexpected pass (72). TCE tests OK.|
|2014-08-25|Erik S.  |OS X 10.9.4              |LLVM 3.5.0rc2|LLVM 3.5.0rc2    | OK                      |
|2014-08-25|Erik S.  |Linux                    |LLVM 3.5.0rc2|LLVM 3.5.0rc2    | OK                      |
|2014-08-25|Erik S.  |Cray (running Linux)     |LLVM 3.5.0rc2|LLVM 3.5.0rc2    | OK                      |
|2014-08-26|Kalle    |Cortex-A9 / Ubuntu 14.04 |LLVM 3.5svn  |gcc 4.8.2        | OK                      |
|2014-08-30|Erik S.  |OS X 10.9.4              |LLVM 3.5.0rc4|LLVM 3.5.0rc4    | OK                      |
|2014-08-31|O. Hartmann |FreeBSD 11.0-CURRENT  |LLVM 3.4.2 |LLVM 3.4.2   | test suite ([Github issue](https://github.com/pocl/pocl/issues/123))  |
|2014-09-02|Kalle | i7-4770(IvyBridge) / Ubuntu 12.04| LLVM 3.4.2| gcc 4.6.3 | OK |
|2014-09-02|Kalle | i7-3830K(SandyBridge) / Ubuntu 12.04| LLVM 3.4.2| gcc 4.6.3 | OK |
