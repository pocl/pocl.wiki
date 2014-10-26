# The Problem

Currently, the target-options are detected at pocl configure time. The specific target options are passed to Clang, LLVM optimizer, and the final code generation phases (llc) to optimally exploit the instruction-set (extensions) of the target at hand. This leads to at least the following problems:

1. Binary packages of pocl need to be targeted to the minimal set of supported CPU features for the architecture in the distribution. This leads to not using all the instruction-set features, leading to worse performance, and with OpenCL/pocl the performance is _the_ thing.
1. When upgrading the host CPU (targeted by a CPU device driver like pthread) to one with incompatible instruction-set features, pocl needs to be reconfigured, rebuilt and reinstalled from the sources.
1. When supporting non-CPU accelerator devices like GPUs we would need to ship a prebuilt builtin library for each supported GPU variation.

# Possible Solution

Do not detect the target options at configure time and build the builtin library at build time, but at the pocl installation time. This way pocl can use the best target options when compiling kernels for the devices at hand, and retain the binary portability of the installed (and distributed) pocl library itself.

This would mean that the kernel builtin libraries need to be installed as sources, as data. Then pocl can cache and reuse bitcode versions of the library after compiling them to a new target. The cache entry (say in ~/.pocl/builtins/x86_64-intel-core-i7/) can be generated at the pocl package installation time. E.g. "dpkg-reconfigure" could regenerate it after detecting the best parameters. The entry could be a directory of which name string consists of the architecture and the various affecting LLVM parameters.

The currently selected target settings for each device driver could be stored in a configuration file (e.g. ~/.pocl/device_config) and have entries like:

pthread.arch:x86_64
pthread.target_flags:inter-core-i7
xxxgpu.target_flags:a644

These would be used to both select the correct version of the built-in library and switches to pass to Clang/LLVM/llc.

# Implementation Notes

There could be a set of search paths, both system-wide, and local, which are searched for bitcode libraries. This avoids compiling the bitcode libs for each user in multiuser systems. The user home dir search path should take precedence over the system-wide ones to enable user overriding.

A first step towards this could be to create a separate C/C++ module/binary used to build a kernel bitcode source code to a bitcode. The current build system could use it instead of the makefiles/cmake to create the current bitcode libs. This same binary could then be used by dpkg-reconfigure etc. to build new versions of the library. Another program is needed to detect the best options for the target. This should be separated from the builder binary so it can be manually overridden to enable cross-compiles.

Next, pocl could install versions of the bitcode libs to the system-wide search path for the install-time detected device parameters. The kernel builder should be adapted to look for the bitcode library from the predefined set of search paths. First one should be the build directory (if POCL\_BUILDING is used) to enable development/testing without installing pocl.
