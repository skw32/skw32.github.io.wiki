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
> called 'config.mk', which contains the following (you must add the path to the lammps source code here too):

```
# Directories
PREFIX = .
BIN_DIR = $(PREFIX)/bin
LIB_DIR = $(PREFIX)/lib

# Compilers for the executable
#CC_EXE  = mpiicc
CC_EXE  = mpicc
#CXX_EXE = mpiicpc
CXX_EXE = mpicxx
#FC_EXE  = mpiifort
FC_EXE  = mpif90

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
LAMMPS_DIR = ***ADD YOUR PATH TO LAMMPS SRC CODE***
LAMMPS_SYSLIB = -lifcore -L/ccc/products/mkl-17.0.6.256/intel--17.0.6.256__openmpi--2.0.4/default/17.0.6.256/mkl/lib/intel64 -lmkl_rt
# Target to build LAMMPS executables (the executable is lmp_$(LAMMPS_TARGET...))
LAMMPS_TARGET_SERIAL = icc_serial
LAMMPS_TARGET_MPI = intel_cpu_intelmpi

# Extra variables

```

**IMPORTANT**
> You must make some edits to the lammps source code.
> 1. In 'lammps/src/MAKE/OPTIONS/Makefile.intel_cpu_intelmpi' change 'CC =        mpicpc' to 'CC =        mpicc'
> 2. In 'lammps/src/' create a file called 'Makefile.package' which contains the following:

```
# Settings for libraries used by specific LAMMPS packages
# this file is auto-edited when those packages are included/excluded

PKG_INC =   -I../../lib/mlip -DLMP_USER_INTEL ${TBB_CXXFLAGS} ${MKL_CFLAGS} 
PKG_PATH =  -L../../lib/mlip 
PKG_LIB =   -l_mlip_lammps ${CCC_LDFLAGS} -L/opt/intel/ifort-17.0.6.256/system/default/lib/intel64/ -lifcore 
PKG_CPP_DEPENDS = 
PKG_LINK_DEPENDS = 

PKG_SYSINC =  $(mlip_SYSINC) 
PKG_SYSLIB =  $(mlip_SYSLIB) 
PKG_SYSPATH = $(mlip_SYSPATH) 
```



**Use the following instructions to compile:**

```
module load intel/17.0.6.256 mpi/openmpi/2.0.4 tbb
make lammps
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