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

##### Notes


##### Known Issues

