## environment

```
module load mpi/mvapich2-2.0a-gcc44/2 cmake/3.9.1
```

## config

```
cmake .. \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_Fortran_COMPILER=mpif90 \
-DCMAKE_Fortran_FLAGS="" \
-DCMAKE_BUILD_TYPE=Release \
-DPHASTA_INCOMPRESSIBLE=OFF \
-DPHASTA_COMPRESSIBLE=ON \
..
```

## make

```
make -j8
```

## run
For `mvapich2`, it has to use `srun` to run the executable. For more details, see this page:
[Modules](https://secure.cci.rpi.edu/wiki/index.php?title=Modules)
```
#!/bin/sh
#SBATCH -J phasta
#SBATCH -o phasta.%j.log
#SBATCH -e phasta.%j.error
#SBATCH -n 16
#SBATCH -t 12:00:00
#SBATCH -p rsa
#SBATCH -N 4
#SBATCH --mail-user=username@rpi.edu
#SBATCH --mail-type=ALL

ln -snf /usr/lib64/libslurm.so.30 $HOME/libslurm.so.26
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME

module load mpi/mvapich2-2.0a-gcc44/2 cmake/3.9.1

NPROCS=16
EXE=/path/to/rsa_build/bin/phastaC.exe
cp solver.inp solver.$SLURM_JOB_ID.inp

srun --mpi=none -n $NPROCS $EXE

#cp $NPROCS-procs_case/histor.dat histor.$SLURM_JOB_ID
```