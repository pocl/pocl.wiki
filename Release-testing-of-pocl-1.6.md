# Release testing of pocl 1.6

Current blockers [here](https://github.com/pocl/pocl/milestones/1.6)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_1_6/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_1_6/doc/sphinx/source/cuda.rst)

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

Note that only LLVM 10.0 and 11.0 are officially supported by this release (older may work up to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.6 release candidate 1

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.6-RC1)

date       | tester | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---            | ------             | ------------ | ----------------- | ------------ | ------
Dec 2      | mbabej  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 6.0.0 | GCC 7.5.0 | PASS | internal tests only
Dec 2      | mbabej  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
Dec 2      | mbabej  | Drone.io/Ubuntu 20.04/ARM64 | Cavium ThunderX | 10.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID C2 | 6.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID C2 | 8.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID C2 | 10.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID C2 | 11.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID XU3 | 6.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID XU3 | 8.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID XU3 | 10.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Debian 10 | ODROID XU3 | 11.0 | GCC 9.3.0 | PASS | internal tests only
Dec 3      | mbabej  | Ubuntu 18.04 | Ryzen 5 | 11.0.0 | GCC 8.4.0 | PASS | internal + AMDSDK 3.0 + PyOpenCL + piglit + conformance micro
Dec 4      | mbabej  | Ubuntu/18.04 | Quadro P600 | 8.0.1 | GCC 7.5.0 | PASS | CUDA 
Dec 4      | mbabej  | Ubuntu/18.04 | Quadro P600 | 10.0.1 | GCC 7.5.0 | PASS | CUDA
Dec 4      | mbabej  | Ubuntu/18.04 | Quadro P600 | 11.0.0 | GCC 7.5.0 | 1 FAIL | CUDA [1]
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 6.0.1 | GCC 7.4.0 | PASS | TCE tests
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 8.0.1 | GCC 7.4.0 | FAIL | TCE tests: all fail
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 10.0.0 | GCC 8.4.0 | PASS | TCE tests
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 11.0.0 | GCC 8.4.0 | PASS | TCE tests
Dec 4      | mbabej  | Arch Linux | AMD Ryzen | 8.0.1 | GCC 8.2.1 | PASS | internal tests only
Dec 4      | mbabej  | Arch Linux | AMD Ryzen | 10.0.0 | GCC 10.2.0 | PASS | internal tests only
Dec 4      | mbabej  | Arch Linux | AMD Ryzen | 11.0.0 | GCC 10.2.0 | PASS | internal tests only
Dec 4      | mbabej  | Ubuntu/16.04 | AMD Ryzen | 6.0.1 | GCC 5.4.0 | PASS | internal+tier1
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 8.0.1 | GCC 7.4.0 | PASS | internal+tier1
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 10.0.1 | GCC 7.5.0 | PASS | internal+tier1
Dec 4      | mbabej  | Ubuntu/18.04 | AMD Ryzen | 11.0.0 | GCC 7.5.0 | PASS | internal+tier1
Dec 4      | mbabej  | Docker/Debian Testing | AMD Ryzen | 9.0.1 | GCC 10.2.0 | PASS | internal tests only
Dec 4      | mbabej  | Docker/Debian Stretch | AMD Ryzen | 6.0.0 | GCC 6.3.0 | PASS | internal tests only
Dec 4      | mbabej  | Docker/Debian Buster | AMD Ryzen | 7.0.1 | GCC 8.3.0 | PASS | internal tests only
Dec 4      | mbabej  | Docker/Fedora 33 | AMD Ryzen | 11.0.1 | GCC 10.2.1 | PASS | internal tests only
Dec 4      | mbabej  | Docker/Arch Linux | AMD Ryzen | 11.0.0 | GCC 10.2.0  | PASS | internal tests only
Dec 4      | mbabej  | Docker/Centos 8 | AMD Ryzen | 9.0.1 | GCC 8.3.1 | PASS | internal tests only
Dec 4      | mbabej  | Docker/Ubuntu 18.04 distro build | AMD Ryzen | 6.0.1 | GCC 7.5.0 | PASS | internal tests only
Dec 9      | isuruf | macOS 11.0     | Apple A12Z Bionic  | 11.0.0       | Clang 11.0.0      | PASS         | internal tests only
Dec 9      | isuruf | macOS 10.13    | Intel Sandybridge  | 11.0.0       | Clang 11.0.0      | PASS         | internal tests only
Dec 9      | isuruf | CentOS7        | Cavium ThunderX    | 11.0.0       | GCC 9.3.0         | PASS         | internal tests only (Drone CI)
Dec 9      | isuruf | macOS 10.15    | Intel Ivybridge    | 11.0.0       | Clang 11.0.0      | PASS         | internal tests only (Azure CI)
Dec 9      | inducer| Debian         | Intel Ivy Bridge    | 11.0.0       | GCC 10.2.0        | PASS         | Science codes used in my group
Dec 10     | isuruf | CentOS7        | Power9             | 11.0.0       | GCC 9.3.0         | PASS         | internal tests only (Travis CI)
Dec 10     | isuruf | CentOS6        | Intel Skylake-SP   | 11.0.0       | GCC 9.3.0         | PASS         | internal tests only (Azure CI)
Dec 10     | isuruf | Debian         | Intel Sandybridge + GeForce GTX TITAN X | 11.0.0       | GCC 9.3.0         | PASS         | internal tests + CUDA tests
Dec 10     | isuruf | RHEL7          | Power9 + Tesla V100 | 11.0.0       | GCC 9.3.0         | PASS         | internal tests + CUDA tests
Dec 10     | jansol | Ubuntu 18.04.5 | AMD Zen+ + GeForce GTX 2080Ti | 10.0.0       | GCC 10.1.0        | PASS | internal tests + piglit + PyOpenCL + conformance suite micro
Dec 11     | pjaaskel | Ubuntu 18.04.5 | Intel(R) Core(TM) i7-7500U CPU | 11.0.0 (official binaries, static lib)  | GCC 7.5.0  | PASS | internal tests

##### Known Issues

[1] https://github.com/pocl/pocl/issues/884

