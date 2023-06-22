cmake >= 3.19
python 3.9


|         | Serial | Openmp-parallel | Openmp-task | CUDA | OpenMP-Target | SYCL |
|---------|--------|-----------------|-------------|------|---------------|------|
| g++     | >= 9.2 |                 |             |      |               |      |
| clang++ | >= 16  |                 |             |      |               |      |
| nvcc/gcc |        |                |            | nvcc 11.6, gcc 9.2 |               |      |
| nvcc/clang |      |              |          |  |               |      |
| nvc (pgi)  | |                 |             |      |               |      |
| icpx    |        |                 |             |      |               |      |
|         |        |                 |             |      |               |      |

GCC
----------
 * 7.5: No support for `#include <filesystem>`
 * module load gcc/8.2.0: 
```
cmake: /soft/compilers/gcc/8.2.0/linux-rhel7-x86_64/lib64/libstdc++.so.6: version `GLIBCXX_3.4.26' not found (required by cmake)
```
cmake requires the libstdc++ from gcc 10.1 which is not found anymore after `module load gcc/8.2.0` (broken module) 
