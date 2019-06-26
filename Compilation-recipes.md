# mlip-v2 on summer
**Note:** Need source code for both [lammps](https://github.com/lammps/lammps) and mlip-v2. (Must request access to gitlab for the latter)

```
module load gcc/6.3.0 ompi mkl/18
./configure --blas=mkl --lammps=path_to_lammps
make lammps
make mlp
make test
```

**Example submission script:**
```

```

# mlip-v2 on irene
**Note:** Need source code for both [lammps](https://github.com/lammps/lammps) and mlip-v2. (Must request access to gitlab for the latter)

**IMPORTANT**
> On irene, do not run ./config as in the previous instructions. Instead create a file in the 'make' dir
> called 'config.mk', which contains the following:

```
# Directories
PREFIX = .
BIN_DIR = $(PREFIX)/bin
LIB_DIR = $(PREFIX)/lib

# Compilers for the executable
CC_EXE  = mpicc
#CC_EXE  = mpiicc
CXX_EXE = mpicxx
#CXX_EXE = mpiicpc
FC_EXE  = mpif90
#FC_EXE  = mpiifort

# Compilers for the library
CC_LIB  = icc
CXX_LIB = icpc
FC_LIB  = ifort

# Compile and link flags
CPPFLAGS += -O3 
FFLAGS += -O3 
CXXFLAGS += -DMLIP_MPI
LDFLAGS += -L/ccc/products/mkl-17.0.6.256/intel--17.0.6.256__openmpi--2.0.4/default/17.0.6.256/mkl/lib/intel64 -lmkl_rt -L/ccc/products/ifort-17.0.6.256/system/default/17.0.6.256/lib/intel64/ -lifcore
CPPFLAGS += -I/ccc/products/mkl-17.0.6.256/intel--17.0.6.256__openmpi--2.0.4/default/17.0.6.256/mkl/include
CXXFLAGS += -DMLIP_INTEL_MKL 

# LAMMPS variables
LAMMPS_DIR = /ccc/cont003/home/drt/wallaces/Progs/lammps
LAMMPS_SYSLIB = -lifcore -L/ccc/products/mkl-17.0.6.256/system/default/17.0.6.256/mkl/lib/intel64 -lmkl_rt
# Target to build LAMMPS executables (the executable is lmp_$(LAMMPS_TARGET...))
LAMMPS_TARGET_SERIAL = icc_serial
LAMMPS_TARGET_MPI = intel_cpu_intelmpi

# Extra variables
```
**Use the following instructions to compile (currently not available to compile with lammps):**

```
module purge
module load intel/17.0.6.256 mpi/intelmpi/2017.0.6.256 mkl/17.0.6.256
make mlp
make test
```

**Example submission script:**
```
#!/bin/bash
#MSUB -q skylake
#MSUB -n 48
#MSUB -T 43200
#MSUB -A gen10765
#MSUB -r mlp

module purge
module load intel/17.0.6.256 mpi/intelmpi/2017.0.6.256 mkl/17.0.6.256

cd ${BRIDGE_MSUB_PWD}
ccc_mprun /PATH-TO-SOURCE-CODE/mlip-v2-master/bin/mlp train TrainedA2B2.mtp_ train.cfg > train_output
```