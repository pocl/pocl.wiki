# Release testing of pocl 0.12

Current blockers: https://github.com/pocl/pocl/milestones/0.12

Steps for testing with autotools:
  1. Download the latest release candidate tar ball from [downloads](https://sourceforge.net/projects/pocl/files/) and unpack it.
  2. Configure pocl (from **source** directory or a separate **build** directory). Use --prefix to point to the desired installation directory.
  3. Build and install pocl (make && make install)
  4. Run the test suite (make check)
  5. Build and run your favourite OpenCL application with pocl.
  6. If any issues (especially regressions) are found. Create Github issues of them and link them to the 'notes' entry of the test log.

Steps for testing with cmake:
  1. same as autotools
  2. `mkdir build; cd build; cmake .. ` optionally, `cmake -DWITH_LLVM_CONFIG=<path-to-llvm-config>`
  3. `make -j<jobs>; sudo make install `
  4. `ctest -j<jobs>` to run the tests in parallel
  5. & 6. same as autotools

Add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel)

Note: Building pocl with HSA support is a bit more complicated, see [here](http://portablecl.org/docs/html/hsa.html)

## 0.12 release candidate 1 ( [git commit ef7e7f810498..](https://github.com/pocl/pocl/commit/ef7e7f810498b5c56997c4543eb05733392c9a99) )


date | tester | OS | System | LLVM version | pocl built with | autoconf results | cmake results | notes
--- | --- | --- | ------ | ------------ | ----------------- | ----------------- | ------------ | ------
Oct 09 2015 | mogu | Archlinux | AMD A10-7800 | 3.7+HSAIL | gcc 5.2.0 | x | x |
Oct 14 2015 | dsandersimgtec | Debian Jessie (mipsel) | Creator CI20 | patched 3.7.0(*1) | patched clang 3.7.0(*1) | x | N | New target for this release. One known and one unexpected failure.
Oct 15 2015 | sprock | FreeBSD 10.2 | Dell x86_64 | 3.7.0 | clang 3.7.0 | Y | N | Test 92 fails
##### Known Issues

1. The patched clang is 3.7.0 with two MIPS-specific OpenCL bugs fixed. These fixes will be properly released in LLVM 3.7.1


## 0.12 release candidate 2 ( [git commit cfd82c4..](https://github.com/pocl/pocl/commit/cfd82c4a356c3d95a604f1e472a4ffddc325180a) )

date | tester | OS | System | LLVM version | pocl built with | autoconf results | cmake results | notes
--- | --- | --- | ------ | ------------ | ----------------- | ----------------- | ------------ | ------
Oct 20 2015 | mogu | Debian 8 | Core2duo | 3.7+HSAIL | gcc 4.9.2 | Y (*1) | Y (*1) | HSA untested
Oct 20 2015 | mogu | Debian 8 | Core2duo | 3.6.2 | gcc 4.9.2 | - | Y (*1) |
Oct 20 2015 | mogu | Debian 8 | Core2duo | 3.5.2 | gcc 4.9.2 | - | Y (*1) |
Oct 20 2015 | mogu | Debian 8 | Core2duo | 3.7+HSAIL | clang 3.7 | - | Y (*1) | HSA untested
Oct 20 2015 | mogu | Debian 8 | Core2duo | 3.6.2 | clang 3.6.2 | - | Y (*1) |
Oct 20 2015 | mogu | Debian 8 | Core2duo | 3.5.2 | clang 3.5.2 | - | Y (*1) |
Oct 21 2015 | Pekka | KUbuntu 14.04 | Kaveri | 3.7+HSAIL | gcc 4.8.4 | Y (src tree) | - | HSA tested
Oct 21 2015 | Pekka | KUbuntu 14.04 | Kaveri | 3.7 | gcc 4.8.4 | Y (src tree) | - | TCE tested
Oct 21 2015 | Pekka | KUbuntu 14.04 | Core i5 | 3.7 | gcc 4.8.4 | Y (build tree) | - | 
Oct 21 2015 | Pekka | Ubuntu 14.04 | ARM big.LITTLE | 3.6 | gcc 4.8.4 | Y (build tree) | - | Odroid XU3
Oct 23 2015 | Kalle | Ubuntu 14.04 | ARM CortexA9 | 3.7 | clang 3.7 | Y (src tree) | - | -
Oct 23 2015 | mogu | Ubuntu 14.04 | ODROID XU3 | 3.7 | clang 3.7 | - | Y |
Oct 23 2015 | mogu | Mac OS X 10.8 | Core2 | 3.7macports | apple compiler | - | Y(*2) |
Oct 23 2015 | mogu | PC-BSD 10.2 | Core2 | clang37 | default | - | Y |
Oct 24 2015 | dsandersimgtec | Debian Jessie (mipsel) | Creator CI20 | patched 3.7.0(*3) | patched clang 3.7.0(*3) | x | Y(*4) | New target for this release. One known failure.


1. the clSubDevices test fails due to a bug in the test.
2. the example1-spir64 test fails on stack protector (reason unknown).
3. The patched clang is 3.7.0 with two MIPS-specific OpenCL bugs fixed. These fixes will be properly released in LLVM 3.7.1
4. kernel/test_hadd_loops fails due to an infinite loop (reason unknown)