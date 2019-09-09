# Release testing of pocl 1.4

Current blockers [here](https://github.com/pocl/pocl/milestones/1.4)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/master/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/blob/master/doc/sphinx/source/cuda.rst)

Short build & install & test guide:

  * `mkdir build; cd build; cmake <OPTIONS> <pocl-source-dir> -DCMAKE_INSTALL_PREFIX=/YOUR/INST/PREFIX`
  * `make -j<jobs>;`
  * `ctest -j<jobs> -L internal` to run the build tree pocl tests in parallel
  * `make install`
  * test your favourite OpenCL app against the installed libpocl.so

build for more thorough tests (tier1 minus AMDSDK3):

  * `mkdir build; cd build; cmake '-DENABLE_TESTSUITES=piglit;PyOpenCL;conformance' <OPTIONS> <pocl-source-dir> -DCMAKE_INSTALL_PREFIX=/YOUR/INST/PREFIX`
  * `make -j<jobs>`
  * `make -j<jobs> prepare_examples`
  * `ctest -j<jobs> -L 'internal|PyOpenCL|piglit|conformance_suite_micro'` to run the tests in parallel
  * `make install`
  * test your favourite OpenCL app against the installed libpocl.so

To build the PyOpenCL testsuite, you will need python 3.x + virtualenv + python mako + numpy installed.

Note that only LLVM 8.0 and 9.0 are officially supported by this release (older may work up to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.4 release candidate 1

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.4-RC1)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------
Sep 6      | franz  | Docker/Debian Stretch | Intel i7 6700 | 6.0 | GCC 6.3.0 | PASS | internal tests only
Sep 6      | franz  | Docker/Debian Buster | Intel i7 6700 | 7.0 | GCC 8.3.0 | PASS | internal tests only
Sep 6      | franz  | Docker/Debian Testing | Intel i7 6700 | 7.0 | GCC 9.2.1 | PASS | internal tests only
Sep 6      | franz  | Docker/Fedora | Intel i7 6700 | 8.0.0 | GCC 9.2.1 | PASS | internal tests only
Sep 6      | franz  | Docker/Archlinux | Intel i7 6700 | 8.0.1 | GCC 9.1.0 | PASS | internal tests only
Sep 6      | franz  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 6.0.0 | GCC 7.4.0 | PASS | internal tests only
Sep 6      | franz  | Drone.io/Ubuntu 18.04/ARM32 | Cavium ThunderX | 6.0.0 | GCC 7.4.0 | PASS | internal tests only
Sep 6      | franz  | Travis.ci/Mac OS X | Intel IvyBridge | 6.0 | Apple LLVM version 9.1.0 | PASS | internal tests only
Sep 8      | isuruf | Conda/CentOS6 | Xeon E5-2673 | 8.0.1 | GCC 7.3.0 | PASS | internal tests only
Sep 8      | isuruf | Conda/Mac OSX | VirtualBox | 8.0.1 | Clang 8.0.1 | PASS | internal tests only, Need https://github.com/pocl/pocl/pull/761
Sep 9      | isuruf | Docker/CentOS5 | Xeon E5-2673 | 8.0.1 | Clang 8.0.1 | PASS | internal tests only, Need https://github.com/pocl/pocl/pull/764

## 1.4 release candidate 2

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.4-RC2)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------

##### Known Issues

