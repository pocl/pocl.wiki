# The Problem

Currently, the target-options are detected at pocl configure time. The specific target options are passed to Clang, LLVM optimizer, and the final code generation phases (llc) to optimally exploit the instruction-set (extensions) of the target at hand. This leads to at least the following problems:

1. Binary packages of pocl need to be targeted to the minimal set of supported CPU features for the architecture in the distribution. This leads to not using all the instruction-set features, leading to worse performance, and with OpenCL/pocl the performance is _the_ thing.
1. When upgrading the processor to one with incompatible CPU features, pocl needs to be reconfigured, rebuilt and reinstalled from the sources.
1. When supporting non-CPU accelerators like GPUs we would need to ship a prebuilt builtin library for each supported GPU variation.

# Possible Solution

Do not detect the target options at configure time and build the builtin library at build time, but at the pocl installation time. This way pocl can use the best target options when compiling kernels for the devices (at this moment a CPU device like pthread, but later also other devices like additional GPUs) at hand, and retain the binary portability of pocl library itself.

This would mean that the kernel builtin libraries need to be installed as sources, as data. Then pocl can cache and reuse bitcode versions of the library after compiling them to a new target. The cache entry (say in ~/.pocl/builtins/intel-core-i7/) can be generated at the pocl package installation time. E.g. "dpkg -reconfigure" could regenerate one after detecting the best parameters. The entry could be a directory of which name string consists of the architecture and the various affecting LLVM parameters.

The currently selected target settings for each device could be stored in a configuration file (e.g. ~/.pocl/device_config) and have entries like:

pthread.target:inter-core-i7
xxxgpu.target:isa644

Which would both select the correct version of the built-in library and switches to pass to Clang/LLVM/llc.
