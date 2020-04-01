# Release testing of pocl 1.5

Current blockers [here](https://github.com/pocl/pocl/milestones/1.5)

Detailed build instructions (with interesting build options) [are here](https://github.com/pocl/pocl/tree/release_1_5/doc/sphinx/source/install.rst)

CUDA build instructions [here](https://github.com/pocl/pocl/tree/release_1_5/doc/sphinx/source/cuda.rst)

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

Note that only LLVM 9.0 and 10.0 are officially supported by this release (older may work up to 6.0, but any bugs found will be low-priority).

Please add your results to the test log below, or notice pocl developers (via pocl-devel mailing list, or #pocl IRC channel). Only after "enough" success reports in a row with no known regressions, we will publish the release.

## 1.5 release candidate 1

Get the sources [here](https://github.com/pocl/pocl/releases/tag/v1.5-RC1)

date       | tester | OS           | target(s)          | LLVM version | pocl built with   | results      | notes
---        | ---    | ---          | ------             | ------------ | ----------------- | ------------ | ------
Mar 27      | franz  | Ubuntu 18.04 | Ryzen 5 | 10.0.0 | GCC 7.5.0 | PASS | internal + PyOpenCL + piglit + conformance
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM32 | Cavium ThunderX | 9.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM64 | Cavium ThunderX | 6.0.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Drone.io/Ubuntu 18.04/ARM32 | Cavium ThunderX | 6.0.0 | GCC 7.5.0 | PASS | internal tests only
Mar 27      | franz  | Travis.ci/Mac OS X | Intel IvyBridge | 6.0 | Apple LLVM version 9.1.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID C2 | 6.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID C2 | 7.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID C2 | 8.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID C2 | 9.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID C2 | 10.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID XU3 | 6.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID XU3 | 7.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID XU3 | 8.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID XU3 | 9.0 | GCC 8.3.0 | PASS | internal tests only
Mar 30      | franz  | Debian 10 | ODROID XU3 | 10.0 | GCC 8.3.0 | PASS | internal tests only
Mar 31      | franz  | Arch Linux | Intel Haswell | 6.0.1 | GCC 8.2.1 | PASS | internal tests only
Mar 31      | franz  | Arch Linux | Intel Haswell | 9.0.1 | GCC 9.2.0 | PASS | internal tests only
Mar 31      | franz  | Arch Linux | Intel Haswell | 10.0.0 | GCC 9.2.1 | PASS | internal tests only
Mar 31      | franz  | Ubuntu/16.04 | Intel Haswell | 6.0.1 | GCC 5.4.0 | PASS | internal+tier1+conformance
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 7.1.0 | GCC 7.4.0 | PASS | internal+tier1+conformance
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 8.0.1 | GCC 7.4.0 | PASS | internal+tier1+conformance
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 9.0.1 | GCC 7.4.0 | PASS | internal+tier1+conformance
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 10.0.0 | GCC 7.5.0 | PASS | internal+tier1+conformance
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 6.0.1 | GCC 7.4.0 | PASS | TCE tests
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 7.1.0 | GCC 7.4.0 | FAIL | 4 TCE tests fail (possibly miscompiled TCE) see [1]
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 8.0.1 | GCC 7.4.0 | PASS | TCE tests
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 9.0.1 | GCC 7.4.0 | PASS | TCE tests
Mar 31      | franz  | Ubuntu/18.04 | Intel Haswell | 10.0.0 | GCC 7.5.0 | PASS | TCE tests
Mar 31      | franz  | Docker/Ubuntu 19.10 | Intel Haswell | 9.0.0 | GCC 9.2.1 | PASS | internal tests only
Mar 31      | franz  | Docker/Ubuntu 16.04 64bit | Intel Haswell | 8.0.1 | GCC 5.4.0 | PASS | internal tests only
Mar 31      | franz  | Docker/Ubuntu 16.04 32bit | Intel Haswell | 8.0.1 | GCC 5.4.0 | FAIL | internal tests only, see [2]
Mar 31      | franz  | Docker/Centos 8 | Intel Haswell | 8.0.1 | GCC 8.3.1 | PASS | internal tests only
Mar 31      | franz  | Docker/Fedora 31 | Intel Haswell | 9.0.1 | GCC 9.2.1 | PASS | internal tests only
Mar 31      | franz  | Docker/Debian Testing | Intel Haswell | 9.0.1 | GCC 9.3.0 | PASS | internal tests only
Mar 31      | franz  | Docker/Debian Stretch | Intel Haswell | 6.0.0 | GCC 6.3.0 | PASS | internal tests only
Mar 31      | franz  | Docker/Debian Buster | Intel Haswell | 7.0.1 | GCC 8.3.0 | PASS | internal tests only
Mar 31      | franz  | Docker/Arch Linux | Intel Haswell | 9.0.1 | GCC 9.3.0 | PASS | internal tests only
April 1     | @pjaaskel | KUbuntu 18.04 LTS |  Intel(R) Core(TM) i7-7500U | 10.0 | GCC 7.5.0 | PASS | internal tests + Glow/inception_v1
April 1     | Jianbin | Kylin Linux 3.14.57-aarch64 |  Phytium 2000+/64 | 10.0 | GCC 8.2.0 | PASS | internal tests only

##### Known Issues

[1] TCE + LLVM 7.0: The following tests FAILED:
```
	126 - tcele/multi_AS_copy (Failed)
	127 - examples/example0 (Child aborted)
	129 - examples/example1_dot_product (Child aborted)
	131 - examples/example2 (Child aborted)
	133 - examples/example2a (Child aborted)
```

[2] Ubuntu 16.04 / 32b: The following tests FAILED:
```
	 19 - kernel/test_ilogb (Failed)
	 20 - kernel/test_ldexp (Failed)
	 34 - kernel/test_printf (Failed)
	 85 - regression/struct_kernel_arguments (Failed)
```

