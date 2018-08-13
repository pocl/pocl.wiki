# Release testing of pocl 1.2

Current blockers [here](https://github.com/pocl/pocl/milestones/1.2)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/master/doc/sphinx/source/install.rst)

Note: Building pocl with HSA support is a bit more complicated, see [here](https://github.com/pocl/pocl/tree/master/doc/sphinx/source/hsa.rst)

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

Note that only LLVM 6.0 and 7.0 are officially supported by this release (older may work, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.2 release candidate 1

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.2-RC1)

date       | tester | OS           | target(s)        | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------           | ------------ | ----------------- | ------------ | ------
Aug 7     | franz  | Ubuntu 16.04 | ARM64 / ODROID C2 | 7.0.0 RC1    | GCC 5.4.0         | 54 FAIL      | 57% tests passed - issue 651
Aug 7     | franz  | Ubuntu 16.04 | ARM32 / ODROID XU3 | 7.0.0 RC1   | GCC 5.4.0         | 1 FAIL       | workgroup loop_with_two_paths_to_the_latch_LOOPS
Aug 7     | franz  | Ubuntu 16.04 | ARM64 / ODROID C2 | 6.0.0       | GCC 5.4.0         | PASS       | internal tests only
Aug 7     | franz  | Ubuntu 16.04 | ARM32 / ODROID XU3 | 6.0.0      | GCC 5.4.0         | PASS       | internal tests only
Aug 7     | franz  | Ubuntu 16.04 | ARM64 / ODROID C2 | 5.0.0       | GCC 5.4.0         | PASS       | internal tests only
Aug 7     | franz  | Ubuntu 16.04 | ARM32 / ODROID XU3 | 5.0.1      | GCC 5.4.0         | PASS       | internal tests only
Aug 7     | franz  | Arch Linux   | Intel 4770       | 5.0.0        | GCC 7.3.0         | PASS         | issue 656
Aug 7     | franz  | Debian       | AMD FX 8350      | 5.0.1        | GCC 6.3.0         | PASS         | issue 656
Aug 7     | franz  | Ubuntu 16.04 | Core2Quad 8200   | 5.0.1        | GCC 5.4.0         | PASS         | tier1+AMD
Aug 7     | franz  | Arch Linux   | Intel 4770       | 4.0.0        | GCC 7.3.0         | 1 FAIL       | issue 656
Aug 7     | franz  | Debian       | AMD FX 8350      | 4.0.1        | GCC 6.3.0         | 1 FAIL       | issue 656
Aug 7     | franz  | Ubuntu 16.04 | Core2Quad 8200   | 4.0.0        | GCC 5.4.0         | 1 FAIL       | tier1+AMD: PyOpenCL fail
 Aug 7     | franz  | Arch Linux   | Intel 4770       | 6.0.0        | GCC 7.3.0         | 1 FAIL       | issue 656
 Aug 7     | franz  | Debian       | AMD FX 8350      | 6.0.0        | GCC 6.3.0         | 1 FAIL       | issue 656
 Aug 7     | franz  | Arch Linux   | Intel 4770       | 7.0.0 RC1    | GCC 7.3.0         | 1 FAIL       | issue 656
 Aug 7     | franz  | Debian       | AMD FX 8350      | 7.0.0 RC1    | GCC 6.3.0         | 1 FAIL       | issue 656
 Aug 10    | franz  | Ubuntu 16.04 | Xeon Platinum 8124M (AVX512) | 6.0.1     | GCC 5             | PASS       | internal
 Aug 10    | franz  | TrueOS (FreeBSD) | Intel 4770       | 6.x          | Clang 6.x         | 1 FAIL     | internal



##### Known Issues

[issue 656](https://github.com/pocl/pocl/issues/656) : pocl 1.2 RC1 + PyOpenCL segfault in test_coarse_grain_svm

