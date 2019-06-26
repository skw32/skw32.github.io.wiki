# mlip-v2 on summer
**Note:** Need source code for both [lammps](https://github.com/lammps/lammps) and mlip-v2. (Must request access to gitlab for the latter)

```
module load gcc/6.3.0 ompi mkl/18
./configure --blas=mkl --lammps=path_to_lammps
make lammps
make mlp
make test
```

Example submission script:
```

```

# mlip-v2 on irene
**Note:** Need source code for both [lammps](https://github.com/lammps/lammps) and mlip-v2. (Must request access to gitlab for the latter)

```
module purge
module load intel/17.0.6.256 mpi/intelmpi/2017.0.6.256 mkl/17.0.6.25
./configure --blas=mkl --lammps=path_to_lammps
```

**IMPORTANT**
> On irene, it is necessary to edit to file 'make/configmk' before running the commands below.
> The '' flag must be set to:
> 

```
make lammps
make mlp
make test
```

Example submission script:
```
#!/bin/bash
#MSUB -q skylake
#MSUB -n 48
#MSUB -T 43200
#MSUB -A gen10765
#MSUB -r mlp

module purge
module load intel/17.0.6.256 mpi/intelmpi/2017.0.6.256 mkl/17.0.6.25

cd ${BRIDGE_MSUB_PWD}
ccc_mprun /PATH-TO-SOURCE-CODE/mlip-v2-master/bin/mlp train TrainedA2B2.mtp_ train.cfg > train_output
```