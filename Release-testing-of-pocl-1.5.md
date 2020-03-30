# Release testing of pocl 1.5

Current blockers [here](https://github.com/pocl/pocl/milestones/1.5)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_1_5/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_1_5/doc/sphinx/source/cuda.rst)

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

Note that only LLVM 9.0 and 10.0 are officially supported by this release (older may work up to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.5 release candidate 1

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.5-RC1)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------
Mar 27      | franz  | Ubuntu 18.04 | Ryzen 5 | 10.0.0 | GCC 7.5.0 | PASS | internal + PyOpenCL + piglit + conformance
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM32 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 6.0.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM32 | Cavium ThunderX | 6.0.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Travis.ci/Mac OS X | Intel IvyBridge | 6.0 | Apple LLVM version 9.1.0 | PASS | internal tests only


##### Known Issues

