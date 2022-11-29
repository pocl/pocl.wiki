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
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 10           | GCC 9.3.0  | PASS[1] | 
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 10           | GCC 9.3.0  | PASS[1] | -DENABLE_ASAN / ctest -L runtime 
Nov 29      | mbabej  | Ubuntu 22.04   | AMD Ryzen (znver1) | 10           | GCC 11.3.0 | PASS[1] | -DENABLE_TSAN 
Nov 29      | mbabej  | Ubuntu 22.04   | AMD Ryzen (znver1) | 10           | GCC 11.3.0 | PASS[1] | -DENABLE_UBSAN=1 -DENABLE_LATEST_CXX_STD=ON
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 10           | GCC 9.3.0  | PASS[1] | -DKERNELLIB_HOST_CPU_VARIANTS=distro -DPOCL_ICD_ABSOLUTE_PATH=OFF -DENABLE_POCL_BUILDING=OFF / install + test + cpack
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 10           | GCC 9.3.0  | PASS[1] | -DENABLE_TESTSUITES=AMDSDK3.0;piglit / ctest -L amdsdk_30\|piglit
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 10           | GCC 9.3.0  | PASS[1] | -DENABLE_TESTSUITES=clFFT;CLBlast;VexCL;CloverLeaf / ctest -L clFFT\|CLBlast\|VexCL\|CloverLeaf
Nov 29      | mbabej  | Debian 10      | ARM64 / A72        | 10           | GCC 8.3.0   | PASS[1] |
Nov 29      | mbabej  | Debian 10      | ARM32 / A53        | 10           | GCC 8.3.0   | PASS[1] |
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0   | PASS[1] | -DENABLE_ASAN / ctest -L runtime
Nov 29      | mbabej  | Ubuntu 22.04   | AMD Ryzen (znver1) | 15           | GCC 11.3.0  | PASS[1] | -DENABLE_TSAN 
Nov 29      | mbabej  | Ubuntu 22.04   | AMD Ryzen (znver1) | 15           | GCC 11.3.0  | PASS[1] | -DENABLE_UBSAN=1 -DENABLE_LATEST_CXX_STD=ON
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DENABLE_TESTSUITES=conformance -DENABLE_CONFORMANCE=ON / ctest -L conformance_suite_micro_spirv
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DKERNELLIB_HOST_CPU_VARIANTS=distro -DPOCL_ICD_ABSOLUTE_PATH=OFF -DENABLE_POCL_BUILDING=OFF / install + test + cpack
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DENABLE_TESTSUITES=AMDSDK3.0;piglit;conformance;PyOpenCL;IntelSVM / ctest -L amdsdk_30\|piglit\|PyOpenCL\|conformance_suite_micro_main\|IntelSVM
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DENABLE_TESTSUITES=clFFT;CLBlast;VexCL;CloverLeaf / ctest -L clFFT\|CLBlast\|VexCL\|CloverLeaf
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DDEVELOPER_MODE=ON -DENABLE_RELOCATION=0 -DENABLE_VALGRIND=1 -DENABLE_EXTRA_VALIDITY_CHECKS=1
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DSTATIC_LLVM=1
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DENABLE_POCL_FLOAT_CONVERSION=ON
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver3) | 15           | GCC 9.4.0  | PASS[1] | -DINTEL_SDE_AVX512
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 15           | GCC 9.4.0  | PASS[1] | -DENABLE_SLEEF=0 -DENABLE_CONFORMANCE=0
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 15           | GCC 9.4.0  | PASS[1] | -DHARDENING_ENABLE=1
Nov 29      | mbabej  | Ubuntu 20.04   | AMD Ryzen (znver1) | 15           | GCC 9.4.0  | PASS[1] | -DDEVELOPER_MODE=ON -DENABLE_RELOCATION=0 -DENABLE_VALGRIND=1 -DENABLE_EXTRA_VALIDITY_CHECKS=1
Nov 29      | mbabej  | Ubuntu 22.04   | AMD Ryzen (znver1) | NA           | GCC 11.3.0 | PASS[1] | -DENABLE_LLVM=0 -DENABLE_ICD=0 -DENABLE_HOST_CPU_DEVICES=0 -DENABLE_PROXY_DEVICE=1 -DENABLE_PROXY_DEVICE_INTEROP=0 / tools/scripts/run_proxy_tests
Nov 29      | mbabej  | Ubuntu 22.04   | AMD Ryzen (znver1) + AMD Vega | NA           | GCC 11.3.0 | PASS[1] |  -DENABLE_LLVM=0 -DENABLE_ICD=1 -DENABLE_VULKAN=1 -DENABLE_HOST_CPU_DEVICES=0 / tools/scripts/run_vulkan_tests
Nov 29      | mbabej  | Debian 10      | ARM64 / A72        | 15           | GCC 8.3.0           | PASS[1] |
Nov 29      | mbabej  | Debian 10      | ARM32 / A53        | 15           | GCC 8.3.0           | PASS[1] |
Nov 29      | mbabej  | Debian 10      | ARM32 / A53        | NA           | GCC 8.3.0           | PASS[1] | -DENABLE_LLVM=0 -DENABLE_ICD=1 -DENABLE_HOST_CPU_DEVICES=0 -DENABLE_ACCEL_DEVICE=1 / no tests build only
Nov 29      | mbabej  | Debian 10      | znver1 / aarch64   | NA           | GCC 8.3.0           | PASS[1] | android cross-compilation / no tests build only
Nov 29      | mbabej  | Ubuntu 20.04   | znver1 / aarch64   | NA           | GCC 9.3.0           | PASS[1] | linux cross-compilation (without LLVM) / no tests build only
Nov 29      | mbabej  | Debian 10      | ARM64 / A72        | NA           | GCC 8.3.0           | PASS[1] | -DENABLE_LLVM=0 -DENABLE_ICD=1 -DENABLE_HOST_CPU_DEVICES=1 / no tests build only
Nov 29      | mbabej  | Debian 10      | ARM64 / A72        | NA           | GCC 8.3.0           | PASS[1] | -DPOCL_DEBUG_MESSAGES:BOOL=OFF -DENABLE_LLVM=0 -DENABLE_ICD=1 -DENABLE_HOST_CPU_DEVICES=1 / no tests build only

[1] Tested wih 3.1 RC1 + PR 1140 @ commit 309b566. All tests run with `ctest -L internal` unless noted otherwise

##### Known Issues

* Shoc tests can be flaky. If they fail, try repeating the ctest command with `--rerun-failed` and only a single thread (-j1).
* Conformance test suite might fail to build in Release mode