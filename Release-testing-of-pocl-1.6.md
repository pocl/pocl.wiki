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
Dec 9      | isuruf | macOS 11.0     | Apple A12Z Bionic  | 11.0.0       | Clang 11.0.0      | PASS         | internal tests only
Dec 9      | isuruf | macOS 10.13    | Intel Sandybridge  | 11.0.0       | Clang 11.0.0      | PASS         | internal tests only
Dec 9      | isuruf | CentOS7        | Cavium ThunderX    | 11.0.0       | GCC 9.3.0         | PASS         | internal tests only (Drone CI)
Dec 9      | isuruf | macOS 10.15    | Intel Ivybridge    | 11.0.0       | Clang 11.0.0      | PASS         | internal tests only (Azure CI)
Dec 10     | isuruf | CentOS7        | Power9             | 11.0.0       | GCC 9.3.0         | PASS         | internal tests only (Travis CI)
Dec 10     | isuruf | CentOS6        | Intel Skylake-SP   | 11.0.0       | GCC 9.3.0         | PASS         | internal tests only (Azure CI)
Dec 10     | isuruf | Debian         | Intel Sandybridge + GeForce GTX TITAN X | 11.0.0       | GCC 9.3.0         | PASS         | internal tests + CUDA tests
Dec 10     | isuruf | RHEL7          | Power9 + Tesla V100 | 11.0.0       | GCC 9.3.0         | PASS         | internal tests + CUDA tests
Dec 9      | inducer| Debian         | Intel Ivy Bridge    | 11.0.0       | GCC 10.2.0        | PASS         | Science codes used in my group
Dec 10     | jansol | Ubuntu 18.04.5 | AMD Zen+ + GeForce GTX 2080Ti | 10.0.0       | GCC 10.1.0        | PASS | internal tests + piglit + PyOpenCL + conformance suite micro

##### Known Issues


