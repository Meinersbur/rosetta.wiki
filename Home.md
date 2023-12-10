|         | Serial | Openmp-parallel | Openmp-task | CUDA | OpenMP-Target | SYCL |
|---------|--------|-----------------|-------------|------|---------------|------|
| g++     | >= 9.2 |                 |             |      |               |      |
| clang++ | >= 16  |                 |             |      |               | >=17 |
| nvcc/gcc |        |                |            | nvcc 11.6, gcc 9.2 |               |      |
| nvcc/clang |      |              |          |  |               |      |
| nvc (pgi)  | |                 |             |      |               |      |
| icpx    |        |                 |             |      |               |      |
|         |        |                 |             |      |               |      |

- cmake >= 3.19
- python >= 3.9

GCC
----------
 * 7.5: No support for `#include <filesystem>`
 * module load gcc/8.2.0: 
```
cmake: /soft/compilers/gcc/8.2.0/linux-rhel7-x86_64/lib64/libstdc++.so.6: version `GLIBCXX_3.4.26' not found (required by cmake)
```
cmake requires the libstdc++ from gcc 10.1 which is not found anymore after `module load gcc/8.2.0` (broken module) 

## Run Rosetta in JLSE

- SSH to login.jlse.anl.gov
```
ssh USERNAME@login.jlse.anl.gov
```

- List nodes
```
nodelist
```
- Get interactive node with Nvidia GPU
```
qsub -n 1 -q gpu_a100 -t 01:00:00 -I
```
- Load necessary modules
```
module use /soft/modulefiles
module purge
module load cmake/3.23.2
module load intel/oneapi/release/2023.0.0
module load compiler/latest
module load intel_compute_runtime/release
module load cuda
```
- Create and activate a Python virtual environment (>= Python 3.9)
```
/usr/bin/python3.11 -m venv venv
source venv/bin/activate 
```
- Clone the Git repository
```
git clone https://github.com/Meinersbur/rosetta.git
```
- Install dependencies
```
cd rosetta
pip install -r requirements.txt
```
- Run Rosetta with a specific problem size file
```
python rosetta.py --bench --cmake-def=CMAKE_C_COMPILER=icx --cmake-def=CMAKE_CXX_COMPILER=icpx --problemsizefile large
```


## Intel LLVM SYCL setup in JLSE
- Build LLVM SYCL with support for Nvidia CUDA
https://github.com/intel/llvm/blob/sycl/sycl/doc/GetStartedGuide.md#build-dpc-toolchain-with-support-for-nvidia-cuda
```
module purge
module use /soft/modulefiles/
module load cuda/11.6.2 spack ninja cmake gcc/11.1.0
module list

declare cuda_version="$(module info-loaded cuda)"
declare cuda_version="${cuda_version#cuda/}"
echo $cuda_version
export GCC_ROOT=/soft/compilers/gcc/11.1.0/x86_64-suse-linux

mkdir llvm
cd llvm

git clone --config core.autocrlf=false https://github.com/intel/llvm -b sycl

cd llvm

CUDA_LIB_PATH=/soft/compilers/cuda/cuda-$cuda_version/lib64/stubs CC=`which gcc` CXX=`which g++` python3 $PWD/buildbot/configure.py --cuda --cmake-opt="-DCUDA_TOOLKIT_ROOT_DIR=/soft/compilers/cuda/cuda-$cuda_version/" --cmake-opt="-DSYCL_LIBDEVICE_GCC_TOOLCHAIN=${GCC_ROOT}" --cmake-opt="-DGCC_INSTALL_PREFIX=${GCC_ROOT}"

python3 $PWD/buildbot/compile.py -j16

#to compile and run:
#$DPCPP_HOME/llvm_multistreams/build/bin/clang++ -std=c++17 -O3 -fsycl -fsycl-targets=nvptx64-nvidia-cuda -Xsycl-target-backend -Xsycl-target-backend '--cuda-gpu-arch=sm_80' --cuda-path=/soft/compilers/cuda/cuda-11.0.2/ *.cpp -o a.out
#LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$DPCPP_HOME/llvm/build_cuda/lib ./a.out

export PATH=$PWD/build/bin:$PATH
export LD_LIBRARY_PATH=$PWD/build/lib:$LD_LIBRARY_PATH


##Test command (run a sample SYCL code simple-sycl-app.cpp):
clang++ -std=c++17 -O3 -fsycl -fsycl-targets=nvptx64-nvidia-cuda -Xsycl-target-backend -Xsycl-target-backend -o op_simple-sycl-app simple-sycl-app.cpp
clang++ -fsycl -fsycl-targets=nvptx64-nvidia-cuda -o op_simple-sycl-app simple-sycl-app.cpp
```

## Run Rosetta SYCL benchmarks in JLSE
### Using Intel LLVM SYCL
```
module purge
module use /soft/modulefiles/
module load cuda/11.6.2 spack ninja cmake gcc/11.1.0

export DPCPP_HOME=~/llvm
export PATH=$DPCPP_HOME/llvm/build/bin:$PATH
export LD_LIBRARY_PATH=$DPCPP_HOME/llvm/build/lib:$LD_LIBRARY_PATH

#create a 'release' folder outside 'rosetta' folder
cd release
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++ -S ../rosetta/ -B . -GNinja
ninja 
./verify.py
./bench.py
```
### Using Intel OneAPI SYCL
```
module use /soft/modulefiles
module load intel/oneapi/release/2023.0.0
module load compiler/latest
module load cuda
module load cmake/3.23.2

#create a 'release' folder outside 'rosetta' folder
cd release
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=icx -DCMAKE_CXX_COMPILER=icpx -S ../rosetta/ -B . -GNinja
ninja 
./verify.py
./bench.py
```


## Run HIP Benchmark in JLSE:
### Using ROCm compiler 
- Login and get an interactive node in JLSE:
```shell
ssh USERNAME@login.jlse.anl.gov
nodelist
# Get an AMD GPU
qsub -n 1 -q gpu_amd_mi50 -t 01:00:00 -I
```
- Load modules:
```shell
module use /soft/modulefiles
module purge
module load rocm/5.5.0
module load cmake
module load gcc/12.2.0
export PATH="/soft/compilers/rocm/rocm-5.5.0/llvm/bin:$PATH"
```
- Run HIP benchmarks
```shell
cd rosetta
rm -rf build
python rosetta.py --bench --filter-include-program-substr idioms --filter-include-ppm-exact hip --cmake-def=ROSETTA_PPM_OPENMP_TARGET=OFF
```
- Verify HIP code
```shell
python rosetta.py --verify --filter-include-program-substr idioms --filter-include-ppm-exact hip --cmake-def=ROSETTA_PPM_OPENMP_TARGET=OFF
```