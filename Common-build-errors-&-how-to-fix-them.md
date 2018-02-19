## This page should help you should you encounter a build issue

### Endless list of CUDA related errors 
**Conditions**
* CUDA set to True (in _scipion.conf_)
* Multiple CUDA versions are installed

**Example**
* /usr/local/cuda/include/crt/common_functions.h:64:0: warning: "\_\_CUDACC_VER__" redefined #define \_\_CUDACC_VER__ "\_\_CUDACC_VER__ is no longer supported. Use \_\_CUDACC_VER_MAJOR__, \_\_CUDACC_VER_MINOR__, and \_\_CUDACC_VER_BUILD__ instead." ^ <command-line>:0:0: note: this is the location of the previous definition
* /usr/local/cuda/include/device_atomic_functions.h(107): warning: missing return statement at end of non-void function "atomicAdd"

**Cause**

Version conflict while linking

**Fix**

make sure that all paths to \*CUDA\* and \*NVCC\* in _scipion.conf_ are absolute


***
