# Release testing of pocl 1.3

Current blockers [here](https://github.com/pocl/pocl/milestones/1.3)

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

Note that only LLVM 7.0 and 8.0 are officially supported by this release (older may work, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.3 release candidate 3

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.3-RC3)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------
April 4    | Pekka  | Kubuntu 16.04 | Intel Core i7 | 8.0.0 | 5.4.0 | PASS | internal tests only


## 1.3 release candidate 2

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.3-RC2)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------


## 1.3 release candidate 1

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.3-RC1)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------
Mar 28     | franz  | Archlinux    | ARM64 / RPi3       | 8.0.0        | GCC 8.2.1         | PASS         | internal tests only
Mar 28     | franz  | Ubuntu 18.04 | ARM32 / ODROID XU3 | 8.0.0        | GCC 7.3.0         | 1 FAIL       | issue 683
Mar 28     | franz  | Archlinux    | ARM64 / RPi3       | 7.0.1        | GCC 8.2.1         | PASS         | internal tests only
Mar 28     | franz  | Ubuntu 18.04 | ARM32 / ODROID XU3 | 7.1.0        | GCC 7.3.0         | 1 FAIL       | issue 683
Mar 28     | franz  | Archlinux    | ARM64 / RPi3       | 6.0.1        | GCC 8.2.1         | PASS         | internal tests only
Mar 28     | franz  | Ubuntu 18.04 | ARM32 / ODROID XU3 | 6.0.0        | GCC 7.3.0         | PASS         | internal tests only
Mar 28     | franz  | Ubuntu 18.04 | Intel 4770         | 8.0.0        | GCC 7.3.0         | PASS         | internal only
Mar 28     | franz  | Arch Linux   | AMD 1700X          | 7.0.0        | GCC 8.2.1         | PASS         | internal only
Mar 28     | franz  | Arch Linux   | AMD 1700X          | 6.0.1        | GCC 8.2.1         | PASS         | internal only
Mar 28     | franz  | Debian       | AMD FX 8350        | 4.0.1        | GCC 6.3.0         | PASS         | internal only
Mar 28     | franz  | Arch Linux   | Intel 4770         | 5.0.0        | GCC 8.2.0         | PASS         | internal only
Mar 28     | franz  | Arch Linux   | Nvidia GT730       | 8.0.0        | GCC 8.2.0         | 1 FAIL       | issue 702, cuda tests only
Mar 28     | franz  | Arch Linux   | Nvidia GT730       | 7.0.0        | GCC 8.2.0         | PASS         | cuda tests only
Mar 29     | franz  | Ubuntu 18.04 | Intel 4770         | 6.0.0        | GCC 7.3.0         | PASS         | tier1 tests
Mar 29     | franz  | Arch Linux   | Intel 4770         | 7.0.0        | GCC 8.2.0         | PASS         | tier1 tests
Mar 29     | franz  | Arch Linux   | AMD 1700X          | 8.0.0        | GCC 8.2.1         | PASS         | tier1 tests
Apr 1      | isuruf | OSX          | Intel ?            | 6.0.1        | Clang 6.0.1       | PASS         | internal
Apr 1      | isuruf | CentOS 6     | Intel ?            | 6.0.1        | GCC 7.3.0         | PASS         | internal

##### Known Issues

[issue 702](https://github.com/pocl/pocl/issues/702) : pocl 1.2 RC1 + PyOpenCL segfault in test_coarse_grain_svm

[issue 683](https://github.com/pocl/pocl/issues/683) : workgroup/loop_with_two_paths_to_the_latch_LOOPS fails with llvm-7 on i386, armhf