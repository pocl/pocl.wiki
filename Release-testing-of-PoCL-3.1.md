# Release testing of PoCL 3.1

Current blockers [here](https://github.com/pocl/pocl/milestone/18)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_3_1/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_3_1/doc/sphinx/source/cuda.rst)

Short build & install & test guide:

  * `mkdir build; cd build; cmake <OPTIONS> <pocl-source-dir> -DCMAKE_INSTALL_PREFIX=/YOUR/INST/PREFIX`
  * `make -j<jobs>;`
  * `ctest -j<jobs> -L internal` to run the build tree pocl tests in parallel
  * `make install`
  * test your favourite OpenCL app against the installed libpocl.so

build for more thorough tests (tier1):

  * `mkdir build; cd build; cmake '-DENABLE_TESTSUITES=piglit;PyOpenCL;conformance' <OPTIONS> <pocl-source-dir> -DCMAKE_INSTALL_PREFIX=/YOUR/INST/PREFIX`
  * `make -j<jobs>`
  * `make -j<jobs> prepare_examples`
  * `ctest -j<jobs> -L 'internal|piglit|PyOpenCL|conformance_suite_micro|CLBlast|shoc'` to run the tests in parallel
  * `make install`
  * test your favourite OpenCL app against the installed libpocl.so

**NOTE** some tests (`conformance_compiler, conformance_relationals_shuffle, conformance_math_*`) from the conformance testsuite may fail. Details on known issues in CTS are [here](https://github.com/pocl/pocl/tree/release_3_1/doc/sphinx/source/conformance.rst)

To build the PyOpenCL testsuite, you will need python 3.x + virtualenv + python mako + numpy installed. To build the CLBlast test suite, you will need some other BLAS library installed, such as libopenblas.

Note that only LLVM 15.0 and 14.0 are officially supported by this release (older may work down to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via Issues or the pocl-devel mailing list). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 3.1 [release candidate 1](https://github.com/pocl/pocl/releases/tag/v3.1-RC1)

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
Nov 22      | jansol  | Ubuntu 22.10   | AMD Ryzen (znver1) | 15.0.2       | GCC 12.2.0-3ubuntu1 | 2 FAIL | internal tests only, see ~~[#1130](../issues/1130)~~
Nov 23      | jansol  | Ubuntu 22.10   | AMD Ryzen (znver1) | 15.0.2       | GCC 12.2.0-3ubuntu1 | PASS | internal tests only
Nov 25      | jansol  | Ubuntu 22.10   | AMD Ryzen (znver1) | 15.0.2       | GCC 12.2.0-3ubuntu1 | PASS | tier1 with ENABLE_CONFORMANCE=1 

##### Known Issues

* Shoc tests can be flaky. If they fail, try repeating the ctest command with `--rerun-failed` and only a single thread (-j1).
* Conformance test suite might fail to build in Release mode