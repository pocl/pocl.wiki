# Release testing of PoCL 4.0

Current blockers [here](https://github.com/pocl/pocl/milestone/16)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_4_0/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_4_0/doc/sphinx/source/cuda.rst)

Vulkan build instructions [here](https://github.com/pocl/pocl/tree/release_4_0/doc/sphinx/source/vulkan.rst)

Level Zero build instructions [here](https://github.com/pocl/pocl/tree/release_4_0/doc/sphinx/source/level0.rst)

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

**NOTE** some tests from the conformance testsuite may fail. Details on known issues with CTS are [here](https://github.com/pocl/pocl/tree/release_4_0/doc/sphinx/source/conformance.rst). It's also possible to build PoCL with SPIR-V support and run the CTS in "offline" compilation mode - the CTS will compile all kernels to SPIRV and use the SPIRV with PoCL (via clCreateProgramWithIL). See previous link.

There are more testsuites in PoCL's examples directory, however they have various extra requirements. To build the PyOpenCL testsuite, you will need python 3.x + virtualenv + python mako + numpy installed. To build the CLBlast test suite, you will need some other BLAS library installed, such as libopenblas.

Note that only LLVM 16.0 and 15.0 are officially supported by this release (older may work down to 10.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via Github Issues or the pocl-devel mailing list). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 4.0 [release candidate 1](https://github.com/pocl/pocl/releases/tag/v4.0-RC1)

date        | tester  | OS             | target(s)          | LLVM version | pocl built with   | results      | notes
---         | ---     | ---            | ------             | ------------ | ----------------- | ------------ | ------
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 10           | GCC 10.2.1  | PASS[1] | 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 11           | GCC 10.2.1  | PASS[1] | 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 12           | GCC 10.2.1  | PASS[1] | 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 13           | GCC 10.2.1  | PASS[1] | 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 14           | GCC 10.2.1  | PASS[1] | 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 16           | GCC 10.2.1  | PASS[1] |
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_RELOCATION=0 -DENABLE_VALGRIND=1 -DENABLE_EXTRA_VALIDITY_CHECKS=1
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_ASAN / ctest -L runtime
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_TSAN 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_UBSAN=1 -DENABLE_LATEST_CXX_STD=ON
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 16           | GCC 10.2.1  | PASS[1] | -DENABLE_RELOCATION=0 -DENABLE_VALGRIND=1 -DENABLE_EXTRA_VALIDITY_CHECKS=1
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 16           | GCC 10.2.1  | PASS[1] | -DENABLE_ASAN / ctest -L runtime
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 16           | GCC 10.2.1  | PASS[1] | -DENABLE_TSAN 
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 16           | GCC 10.2.1  | PASS[1] | -DENABLE_UBSAN=1 -DENABLE_LATEST_CXX_STD=ON
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_TESTSUITES=chip-spv / ctest -L chip-spv
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_TESTSUITES=conformance -DENABLE_CONFORMANCE=ON / ctest -L conformance_suite_micro_spirv
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 15           | GCC 10.2.1  | PASS[1] | -DENABLE_CONFORMANCE=ON "-DENABLE_TESTSUITES=AMDSDK3.0;piglit;conformance;PyOpenCL;IntelSVM;intel-compute-samples" / ctest -L 'amdsdk_30|piglit|PyOpenCL|conformance_suite_micro_main|IntelSVM|intel-compute-samples'
Jun 5      | mbabej  | Debian 11   | AMD Ryzen (znver1) | 16           | GCC 10.2.1  | PASS[1] | -DENABLE_CONFORMANCE=ON "-DENABLE_TESTSUITES=AMDSDK3.0;piglit;conformance;PyOpenCL;IntelSVM;intel-compute-samples" / ctest -L 'amdsdk_30|piglit|PyOpenCL|conformance_suite_micro_main|IntelSVM|intel-compute-samples'
Jun 5      | mbabej  | Debian 10      | ARM64 / A72        | 15           | GCC 8.3.0    | PASS[1] |
Jun 5      | mbabej  | Ubuntu 22.04   | ARM64 / A72        | 16           | GCC 11.3.0   | PASS[1] |
Jun 5      | mbabej  | Ubuntu 22.04   | LevelZero / Intel Arc A750     | 14           | GCC 11.3.0    | FAIL[2] | tools/scripts/run_level0_tests
Jun 5      | mbabej  | Ubuntu 22.04   | LevelZero / Intel Arc A750     | 15           | GCC 11.3.0    | FAIL[2] | tools/scripts/run_level0_tests
Jun 5      | mbabej  | Ubuntu 22.04   | Vulkan / Intel Arc A750        | CLSPV 2022/09  | GCC 11.3.0    | PASS[1] | -DENABLE_LLVM=0 -DENABLE_ICD=1 -DENABLE_VULKAN=1 -DENABLE_HOST_CPU_DEVICES=0 / tools/scripts/run_vulkan_tests
Jun 5      | mbabej  | Ubuntu 22.04   | TCE                | 15           | GCC 11.3.0    | PASS[1] |  tools/scripts/run_tta_tests
Jun 5      | mbabej  | Ubuntu 22.04   | Nvidia Quadro K620 | 15           | GCC 9.4.0     | PASS[1] | CUDA 11.6, tools/scripts/run_cuda_tests
Jun 5      | mbabej  | Ubuntu 22.04   | Nvidia Quadro K620 | 16           | GCC 9.4.0     | PASS[1] | CUDA 11.6, tools/scripts/run_cuda_tests
Jun 6      | isuruf  | macOS 10.13    | Intel (Sandybridge)| 15           | Clang 15.0.7  | PASS[3] | `ctest -L internal`
Jun 6      | isuruf  | CentOS 7       | IBM 9009-22A (power9)| 15         | GCC 12.1.0    | PASS    | `ctest -L internal`
Jun 6      | isuruf  | CentOS 7       | ARM64 / Neoverse N1 core   | 15           | GCC 12.1.0    | PASS    | `ctest -L internal`
Jun 6      | isuruf  | macOS 11.7     | Intel (Ivybridge)  | 15           | Clang 15.0.7  | PASS[3]    | `ctest -L internal`

##### Notes

[1] Tested with 4.0 RC1 @ commit 3bddf2496519b5. All tests run with `ctest -L internal` unless noted otherwise

[2] Several tests might fail with the LevelZero driver on the Arc A750 (this also depends on the version of LLVM and the LLVM-SPIRV translator): regression/test_llvm_segfault_issue_889_loopvec, kernel/test_copy_signbit_loopvec, kernel/test_isnan_loopvec,
    regression/test_program_from_binary_with_local_1_1_1_loopvec, runtime/clCreateKernel, examples/example0_spirv, examples/example1_spirv,
    oneapi_samples,all_simple_sycl_samples,all_dpcpp_book_samples

[3] 4.0-rc1 with [#1245](https://github.com/pocl/pocl/pull/1245)
