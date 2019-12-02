## 1. Train a potential using a data set

### Input files:
- (8,16,20,...)g.mtp: an untrained potential of chosen basis set size
- .cfg file for the structures in the training data
- submission script

### Example submission script for irene for this task:
```
#!/bin/bash
#MSUB -q skylake
#MSUB -n 48
#MSUB -T 43200
#MSUB -A gen10765
#MSUB -r C12oh2tdvolCon

#MSUB -m work

module purge
module load lammps tbb
module load intel/17.0.6.256 mpi/openmpi/2.0.4 tbb

# mlp train potential.mtp train_set.cfg [options]:
#  trains potential.mtp on the training set from train_set.cfg

ccc_mprun -n 48 mlp train 08g.mtp train_all_670.cfg > training.out
``` 

### Untrained potentials
Select an untrained potential to start with from those distributed with the MTP package, e.g. 16g.mtp, 20g.mtp or 24g.mtp. A higher number implies a larger basis set, this is something that should be tested to see which potential produces the best predictive performance. Potentials with larger basis sets are slower to train, but can improve performance. Note for small data sets, large basis sets may also result in over fitting.

### cfg file
There is a utility to produce this file automatically for a data set using a feature from mtp, an example submission script (and 3 options) for doing this task are:
```
#!/bin/bash
#MSUB -q skylake
#MSUB -n 48
#MSUB -T 43200
#MSUB -A gen10765
#MSUB -r mlp_prep
#MSUB -m work

module purge
module load lammps tbb

# Directories storing all OUTCARs of structures you wish to add to your cfg file
for dir in /ccc/work/cont003/gen10765/wallaces/Projects/Co_xMn_{3-x}O_4/cleanedSets_ABC/labelled/*/con*/OUTCAR 

do
    # Option 1: Add all structures doing relaxation
    mlp convert-cfg --input-format=vasp-outcar $dir $outDir/tmp.cfg
    # Option 2: Add only last structure
    #mlp convert-cfg --last --input-format=vasp-outcar $dir $outDir/tmp.cfg
    # Option 3: Add only first structure
    #mlp convert-cfg --fist --input-format=vasp-outcar $dir $outDir/tmp.cfg

    cat $outDir/tmp.cfg >> $outDir/CoMn3O4_alloy.cfg    

done
```
However, if you wish to modify the generation of the cfg file in anyway, a customisable jupyter notebook for this task can be found [here](https://github.com/skw32/skw32.github.io/blob/master/generateShapeevCFG_splitTestTrain.ipynb).


***

## 2. Calculate energies, forces, stresses (EFS) of a test set

> **Caution!**
> If you want the order of structures in your output to match your input .cfg files, you should not run in parallel

### Input files:
- Trained potential from step1 (usually named Trained.mtp_)
- .cfg file for the structures in the test set
- submission script
- mlip.ini

## Example mlip.ini:
```
mlip						mtpr			# <string>	MLIP type: "MTP" or "void"
	mlip:load-from			Trained.mtp_	# <string> 	Filename with MTP. If not specified driver operates directly with Ab-Initio model (without additional routines)
calculate-efs			TRUE			# <bool> 	Enables/disables EFS calculation by MTP (disabled learning may be usefull in pure learning/selection regime for best performance)
write-cfgs				out/testSet_EFSbyMTP.cfg	# <string>	File for writing all processed configurations. No confuguration recording if not specified
log				stdout			# <string>	Where to write MLIP log. No logging if not specified; if "stdout" and "stderr" corresponds to standard output streams; otherwise log will be outputed to file with that name
```

### Example submission script for irene for this task:
```
#!/bin/bash
#MSUB -q skylake
#MSUB -n 48
#MSUB -T 43200
#MSUB -A gen10765
#MSUB -r C12oh2tdVolCon

#MSUB -m work

module purge
module load lammps tbb
module load intel/17.0.6.256 mpi/openmpi/2.0.4 tbb


mkdir ./out
# Body:
# This calculates energy, forces and stresses (EFS) with fitted.mtp
# for all configurations from the database trainset.cfg, 
# and saves configurations with this data to out/testSet_EFSbyMTP.cfg
mlp run mlip.ini --filename=test_C12oh2td_115.cfg --log=stdout

``` 

***

## 3. Check errors (RMSE, etc.) for predictions on a test set
### Input files:
- Trained potential from step1 (usually named Trained.mtp_)
- .cfg file for the structures in the test set
- submission script
- mlip.ini?

### Example submission script for irene for this task:
```
``` 


***

## 4. Active selection of structures from a data set (to calculate and add to a training set)
### Input files:
- Trained potential from step1 (usually named Trained.mtp_)
- .cfg file for the structures in the data set
- submission script
- mlip.ini?

### Example submission script for irene for this task:
```
``` 

