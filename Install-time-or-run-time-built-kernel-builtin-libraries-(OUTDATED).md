# NOTE: this page is outdated

This problem has been (partially) resolved. Runtime CPU+library detection is implemented in pocl's buildsystem and sources, at least for x86-64. On other architectures, Clang/LLVM is incapable of properly identifying CPUs and their properties, thus pocl cannot do runtime detection.

# The Problem

Currently, the target-options are detected at pocl configure time. The specific target options are passed to Clang, LLVM optimizer, and the final code generation phases (llc) to optimally exploit the instruction-set (extensions) of the target at hand. This leads to at least the following problems:

1. Binary packages of pocl need to be targeted to the minimal set of supported CPU features for the architecture in the distribution. This leads to not using all the instruction-set features, leading to worse performance, and with OpenCL/pocl the performance is _the_ thing.
1. When upgrading the host CPU (targeted by a CPU device driver like pthread) to one with incompatible instruction-set features, pocl needs to be reconfigured, rebuilt and reinstalled from the sources.
1. When supporting non-CPU accelerator devices like GPUs we would need to ship a prebuilt builtin library for each supported GPU variation.
1. When running pocl in a cluster where pocl itself is mounted from a centralized location, but the nodes might have varying CPUs, the single bitcode library is either invalid on inoptimal. 

# Possible Solution 1: Bitcode Library Caches

Do not detect the target options at configure time and build the builtin library at build time, but at the pocl installation time, or at pocl (kernel compilation) run time. This way pocl can use the best target options when compiling kernels for the devices at hand, and retain the binary portability of the installed (and distributed) pocl library itself.

This would mean that the kernel builtin libraries need to be installed as sources, as data. Then pocl can cache and reuse bitcode versions of the library after compiling them to a new target. The cache entry (say in ~/.pocl/builtins/x86_64-intel-core-i7/) can be generated at the pocl package installation time. E.g. "dpkg-reconfigure" could regenerate it after detecting the best parameters. The entry could be a directory of which name string consists of the architecture and the various affecting LLVM parameters.

The currently selected target settings for each device driver could be stored in a configuration file (e.g. ~/.pocl/device_config) and have entries like:

pthread.arch:x86_64
pthread.target_flags:inter-core-i7
xxxgpu.target_flags:a644

These would be used to both select the correct version of the built-in library and switches to pass to Clang/LLVM/llc.

## Implementation Notes

There could be a set of search paths, both system-wide, and local, which are searched for bitcode libraries. This avoids compiling the bitcode libs for each user in multiuser systems. The user home dir search path should take precedence over the system-wide ones to enable user overriding.

A first step towards this could be to create a separate C/C++ module/binary used to build a kernel bitcode source code to a bitcode. The current build system could use it instead of the makefiles/cmake to create the current bitcode libs. This same binary could then be used by dpkg-reconfigure etc. to build new versions of the library. Another program is needed to detect the best options for the target. This should be separated from the builder binary so it can be manually overridden to enable cross-compiles.

Next, pocl could install versions of the bitcode libs to the system-wide search path for the install-time detected device parameters. The kernel builder should be adapted to look for the bitcode library from the predefined set of search paths. First one should be the build directory (if POCL\_BUILDING is used) to enable development/testing without installing pocl.

# Possible Solution 2: Always Compile Builtins from the Sources

The additional overhead of always building the built-ins from the sources might not be big. This assumes that we can select only the sources required (like the current bitcode linker does) instead of compiling everything always with each kernel. Currently the _kernel.h parsing takes quite a lot of time already and we have the kernel cache, so this might be the easiest and most robust solution.

## Implementation Notes

Also in this case the built-in sources are installed as data. Then in pocl we need an index which points out which source files need to included for each builtin function. First we can build the kernel to a bitcode so it's easier to figure out the functions needed, next build the built-ins and link them together at the bitcode level.

In this option we should ensure that the files from the source path are used first in case POCL_BUILDING=1 is used to enable the development+testing cycle without installation.

The target parameters still need to be detected at runtime for the devices requiring it, so the logic has to be moved to C/C++ code to avoid calling external scripts.

# Conclusion

Currently the solution 2 seems the first thing to try as it does not require the additional bitcode caching mechanism.
 
