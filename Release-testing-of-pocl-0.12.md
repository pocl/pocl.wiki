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