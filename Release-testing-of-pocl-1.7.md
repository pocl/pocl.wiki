# Release testing of pocl 1.7

Current blockers [here](https://github.com/pocl/pocl/milestones/1.7)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_1_7/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_1_7/doc/sphinx/source/cuda.rst)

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

Note that only LLVM 11.0 and 12.0 are officially supported by this release (older may work up to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.7 release candidate 1

date       | tester | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---            | ------             | ------------ | ----------------- | ------------ | ------
May 14      | mbabej  | Debian 10 | ODROID C2 | 7.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Debian 10 | ODROID C2 | 11.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Debian 10 | ODROID C2 | 12.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Debian 10 | ODROID XU3 | 7.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Debian 10 | ODROID XU3 | 11.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Debian 10 | ODROID XU3 | 12.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Ubuntu/20.04 | GTX 1060 | 7.0 | GCC 9.3.0 | PASS | CUDA 
May 14      | mbabej  | Ubuntu/20.04 | GTX 1060 | 11.0 | GCC 9.3.0 | PASS | CUDA [1]
May 14      | mbabej  | Ubuntu/20.04 | GTX 1060 | 12.0 | GCC 9.3.0 | PASS | CUDA [1]
May 14      | mbabej  | Ubuntu 18.04 | Ryzen 5 | 12.0 | GCC 8.4.0 | 1 FAIL | internal + AMDSDK 3.0 + PyOpenCL + piglit + conformance micro [2]
May 14      | mbabej  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 6.0.0 | GCC 7.5.0 | PASS | internal tests only
May 14      | mbabej  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
May 14      | mbabej  | Drone.io/Ubuntu 20.04/ARM64 | Cavium ThunderX | 10.0 | GCC 9.3.0 | PASS | internal tests only
May 14      | mbabej  | Arch Linux | AMD Ryzen | 7.1.0 | GCC 8.2.1 | PASS | pthread / internal tests only
May 14      | mbabej  | Arch Linux | AMD Ryzen | 10.0.0 | GCC 10.2.0 | PASS | pthread / internal tests only
May 14      | mbabej  | Arch Linux | AMD Ryzen | 11.0.1 | GCC 10.2.0 | PASS | pthread / internal tests only
May 14      | mbabej  | Arch Linux | AMD Ryzen | 12.0.0 | GCC 9.2.1 | PASS | pthread / internal tests only
May 14      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 8.0.1 | GCC 7.4.0 | 1 FAIL | internal+tier1 [2]
May 14      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 10.0.1 | GCC 7.5.0 | 1 FAIL | internal+tier1 [2]
May 14      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 11.0.0 | GCC 7.5.0 | 1 FAIL | internal+tier1 [2]
May 14      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 12.0.0 | GCC 7.5.0 | 1 FAIL | internal+tier1 [2]

##### Known Issues

[1] https://github.com/pocl/pocl/issues/884

[2] PyOpenCL fails one test, which tries to use clCreateProgramWithIL, which returns an error unless PoCL is compiled with SPIR-V support (by default it isn't). Likely a consequence of PoCL changing platform version to 3.0