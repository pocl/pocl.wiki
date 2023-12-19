# Release testing of PoCL 5.0

Current blockers [here](https://github.com/pocl/pocl/milestone/19)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_5_0/doc/sphinx/source/install.rst)

Backend-specific build instructions:

  * [CUDA](https://github.com/pocl/pocl/tree/release_5_0/doc/sphinx/source/cuda.rst)
  * [Vulkan](https://github.com/pocl/pocl/tree/release_5_0/doc/sphinx/source/vulkan.rst)
  * [Level Zero](https://github.com/pocl/pocl/tree/release_5_0/doc/sphinx/source/level0.rst)
  * [Remote](https://github.com/pocl/pocl/tree/release_5_0/doc/sphinx/source/remote.rst)

Short build (CPU drivers only) & install & test guide:

  * `mkdir build; cd build; cmake <OPTIONS> <pocl-source-dir> -DCMAKE_INSTALL_PREFIX=/YOUR/INST/PREFIX`
  * `make -j<jobs>;`
  * `ctest -j<jobs> -L internal` to run the build tree pocl tests in parallel
  * `make install`
  * test your favourite OpenCL app against the installed libpocl.so

to test with the OpenCL-CTS conformance testsuite:

  * `mkdir build; cd build; cmake -DENABLE_TESTSUITES=conformance -DENABLE_CONFORMANCE=ON <OPTIONS> <pocl-source-dir> -DCMAKE_INSTALL_PREFIX=/YOUR/INSTALL/PREFIX`
  * `make -j<jobs>`
  * `make -j<jobs> prepare_examples`
  * `ctest -j<jobs> -L 'conformance_suite_micro_main'` to run the tests in parallel

**NOTE** some tests from the conformance testsuite may fail. Details on known issues with CTS are [here](https://github.com/pocl/pocl/tree/release_5_0/doc/sphinx/source/conformance.rst). It's also possible to build PoCL with SPIR-V support and run the CTS in "offline" compilation mode - the CTS will compile all kernels to SPIRV and use the SPIRV with PoCL (via clCreateProgramWithIL). See previous link.

Note that only LLVM 17.0 and 16.0 are officially supported by this release (older may work down to 10.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via Github Issues or the pocl-devel mailing list). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 5.0 [release candidate 2](https://github.com/pocl/pocl/releases/tag/v5.0-RC2)

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
19.12.2023  | pjaaskel | Ubuntu 22.04  | cpu: Intel Core i7-1185G7 | 17.0.0rc   | gcc 11.4          | make check OK, install OK (example1) |
19.12.2023  | pjaaskel | Ubuntu 22.04  | remote: Intel TigerLake-LP GT2 | n/a | gcc 11.4       | install and remote execution OK (example1) |
19.12.2023  | pjaaskel | Ubuntu 22.04  | level0: Intel TigerLake-LP GT2 | 15.0.7 | gcc 11.4    | make check with kernel/test_hadd_loopvec and spirv/printf crashing, install OK (example1) |

## 5.0 [release candidate 1](https://github.com/pocl/pocl/releases/tag/v5.0-RC1)

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
11.12.2023  | mbabej  | Arch Linux     | Intel 12900        | 16.0.6       | GCC 13.2          | PASS         |
11.12.2023  | mbabej  | Arch Linux     | Intel 12900        | 16.0.6       | GCC 13.2          | PASS         | distro build
11.12.2023  | mbabej  | Debian 11      | Intel 12900        | 13.0.1       | GCC 10.2.1        | PASS         |
11.12.2023  | mbabej  | Debian 12      | Intel 12900        | 14.0.6       | GCC 12.2          | PASS         |
11.12.2023  | mbabej  | Debian Testing | Intel 12900        | 16.0.6       | GCC 13.2          | PASS         |
11.12.2023  | mbabej  | Ubuntu 20.04   | Intel 12900        | 12.0         | GCC 9.4           | PASS         |
11.12.2023  | mbabej  | Ubuntu 22.04   | Intel 12900        | 13.0.1       | GCC 11.4          | PASS         |
11.12.2023  | mbabej  | Fedora         | Intel 12900        | 17.0.6       | GCC 13.2.1        | FAIL         | Clang's driver incorrectly detects the resource path (returns /usr/lib64/clang/17, correct is /usr/lib/clang/17)
