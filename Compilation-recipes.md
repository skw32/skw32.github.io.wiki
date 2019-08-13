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

**You need to have a local copy of the lammps source code and make the following modifications:**

```

```

Use the following but add the path to your mlip-v2 source code and modified lammps source code:

```
module purge
module load lammps tbb
./configure --compiler=intel --blas=mkl --lammps=ADD-YOUR-PATH-TO-MODIFIED-LAMMPS --prefix=ADD-YOUR-PATH-TO-mlip-v2-src
```

**You must next make the following changes inside the file `make/config.mk`:**
```
mpiicc => mpicc
mpicpc => mpicxx
mpiifort => mpifort
LDFLAGS += -L/opt/intel/ifort-17.0.6.256/system/default/lib/intel64/ -lifcore -L/${MKL_LIBDIR} -lmkl_rt
```

You're now ready to compile with:
```
make mlp
make lammps-shlib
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

module load intel/17.0.6.256 mpi/openmpi/2.0.4 tbb

cd ${BRIDGE_MSUB_PWD}
ccc_mprun /PATH-TO-SOURCE-CODE/mlip-v2-master/bin/mlp train TrainedA2B2.mtp_ train.cfg > train_output
```