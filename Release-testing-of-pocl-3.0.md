# Release testing of pocl 3.0

Current blockers [here](https://github.com/pocl/pocl/milestone/17)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_3_0/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_3_0/doc/sphinx/source/cuda.rst)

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

**NOTE** some tests (`conformance_compiler, conformance_relationals_shuffle, conformance_math_*`) from the conformance testsuite may fail. Details on known issues in CTS are [here](https://github.com/pocl/pocl/tree/release_3_0/doc/sphinx/source/conformance.rst)

To build the PyOpenCL testsuite, you will need python 3.x + virtualenv + python mako + numpy installed. To build the CLBlast test suite, you will need some other BLAS library installed, such as libopenblas.

Note that only LLVM 14.0 and 13.0 are officially supported by this release (older may down to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via Issues or the pocl-devel mailing list). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 3.0 [release candidate 1](https://github.com/pocl/pocl/releases/tag/v3.0-RC1)

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
May 20      | jansol  | Ubuntu/22.04   | AMD Ryzen (znver1) | 14.0.0       | GCC 11.2.0        | PASS         | internal tests only
May 27      | jansol  | Ubuntu/22.04   | AMD Ryzen (znver1) | 14.0.0       | GCC 11.2.0        | PASS         | tier1
May 30      | jansol  | Ubuntu/22.04   | AMD Ryzen (znver1) | 13.0.1       | GCC 11.2.0        | PASS         | tier1
May 31      | jansol  | Ubuntu/22.04   | AMD Ryzen (znver1) | 12.0.1       | GCC 11.2.0        | PASS         | tier1
May 31      | jansol  | Ubuntu/22.04   | AMD Ryzen (znver1) | 11.1.0       | GCC 11.2.0        | PASS         | tier1
Jun 01      | jansol  | Ubuntu/22.04   | NVIDIA GeForce RTX 2080 Ti | 14.0.0 | GCC 11.2.0      | 3 FAIL       | CUDA 11.5; 'CUDA_ERROR_INVALID_VALUE: invalid argument' from scalarwave, clSetEventCallback, clFinish
Jun 06      | jansol  | macOS/12.4     | Intel Skylake      | 13.0.1       | AppleClang 13.1.6 | 145 FAIL     | internal only; only builds with ENABLE_SLEEF=OFF
Jun 08      | isuruf  | CentOS 7       | Intel Skylake      | 12.0.1       | GCC 10.3.0        | PASS         | internal tests only
Jun 08      | isuruf  | CentOS 7       | aarch64            | 12.0.1       | GCC 10.3.0        | PASS         | internal tests only
Jun 08      | isuruf  | CentOS 7       | POWER9             | 12.0.1       | GCC 10.3.0        | PASS         | internal tests only
Jun 08      | isuruf  | Debian 9       | NVIDIA TITAN V     | 12.0.1       | GCC 11.3.0        | PASS         | CUDA 11.4
Jun 08      | isuruf  | Debian 9       | NVIDIA TITAN V     | 14.0.4       | GCC 11.3.0        | PASS with [#1061](https://github.com/pocl/pocl/pull/1061)| CUDA 11.4
Jun 09      | isuruf  | macOS/10.13    | Intel Sandybridge  | 12.0.1       | Clang 12.0.1      | PASS with [#1062](https://github.com/pocl/pocl/pull/1062) | internal tests only

## 3.0 release candidate 2 (untagged, likely the final release)

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
Jun 10      | pekka  | Ubuntu 18.04 LTS | TCE 1.25 | 14.0.1       | gcc 7.5.0  | PASS run_tta_tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | TCE 1.25 | 13.0.0       | gcc 7.5.0  | PASS run_tta_tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | NV Quadro K620 via Vulkan | no host drivers | gcc 7.5.0  | PASS run_vulkan_tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | NV Quadro K620 via CUDA | LLVM 14.0.1 | gcc 7.5.0  | PASS run_cuda_tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | NV Quadro K620 via CUDA | LLVM 13.0.1 | gcc 7.5.0  | PASS run_cuda_tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 14.0.1       | gcc 7.5.0  | PASS make check_tier1 | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 13.0.1       | gcc 7.5.0  | PASS make check_tier1 | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 11.0.1       | gcc 7.5.0  | PASS internal tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 10.0.0       | gcc 7.5.0  | PASS internal tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 9.0.0       | gcc 7.5.0  | PASS internal tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 8.0.1       | gcc 7.5.0  | PASS internal tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 | 7.1.0       | gcc 7.5.0  | PASS internal tests | build dir run
Jun 10      | pekka  | Ubuntu 18.04 LTS | Intel(R) Xeon(R) CPU E5-2620 v4 via (P)HSA driver | 13.0.1       | gcc 7.5.0  | PASS run_hsa_tests| build dir run

##### Known Issues
* The conformance test suite may not build with some some more recent compilers, see [upstream PR](https://github.com/KhronosGroup/OpenCL-CTS/pull/1430)