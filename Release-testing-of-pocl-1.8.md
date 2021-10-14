# Release testing of pocl 1.8

Current blockers [here](https://github.com/pocl/pocl/milestones/1.8)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_1_8/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_1_8/doc/sphinx/source/cuda.rst)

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

**NOTE** some tests (`conformance_compiler, conformance_relationals_shuffle, conformance_math_*`) from the conformance testsuite may fail. Details on known issues in CTS are [here](https://github.com/pocl/pocl/tree/release_1_8/doc/sphinx/source/conformance.rst)

To build the PyOpenCL testsuite, you will need python 3.x + virtualenv + python mako + numpy installed.

Note that only LLVM 13.0 and 12.0 are officially supported by this release (older may work up to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.8 release candidate 1

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 7.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 8.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 9.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 10.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 11.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 12.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID XU3 | 13.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 7.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 8.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 9.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 10.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 11.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 12.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Debian 10      | ODROID C2 | 13.0 | GCC 8.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 7.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 8.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 9.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 10.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 11.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 12.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu/20.04 | Quadro P600 | 13.0 | GCC 9.3.0 | PASS | CUDA 
Oct 1      | mbabej  | Ubuntu 20.04 | Ryzen 3500U | 13.0 | GCC 9.3.0 | PASS | tier1
Oct 1      | mbabej  | Ubuntu 18.04 | TCE 1.22-r4086 | 11.0 | GCC 8.4.0  | PASS | TCE tests
Oct 1      | mbabej  | Ubuntu 18.04 | TCE 1.24-pre-r4120 | 12.0 | GCC 8.4.0  | PASS | TCE tests
Oct 1      | mbabej  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 6.0 | GCC 7.5.0 | PASS | internal tests only
Oct 1      | mbabej  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
Oct 1      | mbabej  | Drone.io/Ubuntu 20.04/ARM64 | Cavium ThunderX | 10.0 | GCC 9.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Drone.io/Ubuntu 20.04/ARM64 | Cavium ThunderX | 12.0 | GCC 9.3.0 | PASS | internal tests only
Oct 1      | mbabej  | Drone.io/Ubuntu 18.04/ARM32 | Cavium ThunderX | 9.0 | GCC 7.5.0 | 1 FAIL | internal tests only
Oct 1      | mbabej  | Ubuntu/20.04 | AMD Ryzen (znver1) | 7.0 | GCC 9.3.0 | PASS | tier1 
Oct 1      | mbabej  | Ubuntu/20.04 | AMD Ryzen (znver1) | 8.0 | GCC 9.3.0 | PASS | tier1 
Oct 1      | mbabej  | Ubuntu/20.04 | AMD Ryzen (znver1) | 9.0 | GCC 9.3.0 | PASS | tier1 
Oct 1      | mbabej  | Ubuntu/20.04 | Intel Skylake | 10.0 | GCC 9.3.0 | PASS | tier1 
Oct 1      | mbabej  | Ubuntu/20.04 | Intel Skylake | 11.0 | GCC 9.3.0 | PASS | tier1 
Oct 1      | mbabej  | Ubuntu/20.04 | AMD Ryzen (znver1) | 12.0 | GCC 9.3.0 | PASS | tier1 
Oct 1      | mbabej  | Ubuntu/20.04 | AMD Ryzen (znver1) | 13.0 | GCC 9.3.0 | PASS | tier1 
Oct 11     | jansol  | macOS 11.6 | Intel Skylake | 13.0 | CLANG 13.0 | FAIL | Does not build, see #991
Oct 12     | jansol  | Ubuntu/20.04 | AMD Threadripper (znver1) | 12.0 | GCC 9.3.0 | PASS | make check_tier1; intermittent failures when running tests in parallel
Oct 12     | jansol  | macOS 11.6 | Intel Skylake | 13.0 | CLANG 13.0 | PASS | internal tests only
Oct 14     | Jianbin  | Linux 4.19.46/ARM64 | Huawei Kunpeng920 | 13.0 | GCC 8.3 | 2 FAIL | internal tests only
Oct 14     | Jianbin  | Linux 4.19.46/ARM64 | Cavium ThunderX2 | 13.0 | GCC 8.2.1 | 2 FAIL | internal tests only
Oct 14     | Jianbin  | Linux 5.4.0/ARM64 | Phytium 2000+ | 13.0 | GCC 9.3.0 | 2 FAIL | internal tests only




##### Known Issues

[1] test_issue_757 seems to fail on Cavium but works on ODROID 32bit ARM

[2] test_dlopen_[libpocl | device_basic | device_pthread] failed on the three ARM64 processors.