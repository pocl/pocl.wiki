# Release testing of pocl 0.14

Current blockers: https://github.com/pocl/pocl/milestones/0.14

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/master/doc/sphinx/source/install.rst)

Note: Building pocl with HSA support is a bit more complicated, see [here](https://github.com/pocl/pocl/tree/master/doc/sphinx/source/hsa.rst)

Short build & install guide:

Steps for testing with autotools:
  1. Download the latest release candidate tar ball from [downloads](https://sourceforge.net/projects/pocl/files/) and unpack it.
  2. Configure pocl (from **source** directory or a separate **build** directory). Use --prefix to point to the desired installation directory.
  3. Build and install pocl (make && make install)
  4. Run the test suite (make check)
  5. Build and run your favourite OpenCL application with pocl.
  6. If any issues (especially regressions) are found. Create Github issues of them and link them to the 'notes' entry of the test log.

Steps for testing with cmake:
  1. same as autotools
  2. `mkdir build; cd build; cmake <OPTIONS> .. `
  3. `make -j<jobs>; sudo make install `
  4. `ctest -j<jobs>` to run the tests in parallel
  5. & 6. same as autotools

Add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel)



## 0.13 release candidate 4

date | tester | OS | System | LLVM version | pocl built with | autoconf results | cmake results | notes
--- | --- | --- | ------ | ------------ | ----------------- | ----------------- | ------------ | ------
2016 April 4 | Pekka | Ubuntu 14.04 | AMD A10-7800 | 3.7+HSAIL, 3.8+TCE | gcc 4.8.4 | all OK | mostly OK | [#317](/pocl/pocl/issues/317)

## 0.13 release candidate 1 ( [git commit f68ffcc9ffa..](https://github.com/pocl/pocl/commit/f68ffcc9ffa48d3463b08b2890f96485a4b49c86) )


date | tester | OS | System | LLVM version | pocl built with | autoconf results | cmake results | notes
--- | --- | --- | ------ | ------------ | ----------------- | ----------------- | ------------ | ------
2016 Feb 16 | mogu | Archlinux | AMD A10-7800 | 3.7+HSAIL | gcc 5.3.0 | all OK | all OK | *1

## 0.13 release candidate 2 ( [git commit 88938a165786cbd..](https://github.com/pocl/pocl/commit/88938a165786cbd87853dccd6d4ba03ae4937956) )

date | tester | OS | System | LLVM version | pocl built with | autoconf results | cmake results | notes
--- | --- | --- | ------ | ------------ | ----------------- | ----------------- | ------------ | ------
2016 Mar 3 | mogu | Archlinux | AMD A10-7800 | 3.7+HSAIL | gcc 5.3.0 | all OK | all OK | *1
2016 Mar 3 | mogu | Archlinux | AMD A10-7800 | 3.8.0 rc2 | gcc 5.3.0 | all OK | all OK | *1
2016 Mar 3 | mogu | Ubuntu 15.04 | AMD A10-7800 | 3.7+HSAIL | gcc 4.9.2 | all OK | all OK | *1
2016 Mar 3 | mogu | Ubuntu 15.04 | AMD A10-7800 | 3.8 | gcc 4.9.2 | all OK | all OK | *1
2016 Mar 3 | mogu | Ubuntu 15.04 | AMD A10-7800 | 3.7+TCE | gcc 4.9.2 | all OK | all OK | *1
2016 Mar 14 | Pekka | Ubuntu 14.04 | AMD A10-7800 | 3.8+TCE | gcc 4.8.4 | - | - | [#306](/pocl/pocl/issues/306) [#307](/pocl/pocl/issues/307)

## 0.13 release candidate 3 ( [git commit 8441427b0f07ff9..](https://github.com/pocl/pocl/commit/8441427b0f07ff966dcef2aef00fdac419a9633e) )

date | tester | OS | System | LLVM version | pocl built with | autoconf results | cmake results | notes
--- | --- | --- | ------ | ------------ | ----------------- | ----------------- | ------------ | ------
2016 Mar 29 | mogu | Archlinux | AMD A10-7800 | 3.8.0 rc2 + TCE 1.14-pre | gcc 5.3.0 | FAIL *2 | all OK | 6 TCE tests run, 2 expected fails
2016 Mar 29 | mogu | Archlinux | AMD A10-7800 | 3.8.0 rc2 | gcc 5.3.0 | all OK | all OK |
2016 Mar 29 | mogu | Archlinux | AMD A10-7800 | 3.7       | gcc 5.3.0 | all OK | all OK |
2016 Mar 29 | mogu | Archlinux | AMD A10-7800 | 3.7 HSA   | gcc 5.3.0 | OK | OK | built only, not run
2016 Mar 29 | mogu | Ubuntu 15.04 | AMD A10-7800 | 3.7 HSA   | gcc 4.9.2 | all OK | all OK |
2016 Mar 29 | mogu | Ubuntu 15.04 | AMD A10-7800 | 3.7.0 + TCE 1.13-pre | gcc 4.9.2 | 1 failure | all OK | *3

##### Known Issues

1. test_local_structs_array fails in CMake builds, when the LLVM is built with asserts. This is a shortcoming of CMake (*this should be solved in RC3*)
2. Fails to build, reason unknown
3. one of the half tests - has always failed AFAICT, but it's not XFAILed or skipped, for some reason