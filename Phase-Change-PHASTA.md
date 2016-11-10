##Obtain PHASTA  
    $ mkdir phasta  
    $ cd phasta  
    $ git clone https://github.com/SCOREC/phasta.git phasta  

##Config (SCOREC)  
Open an editor and put save the following lines CMake input into config.sh: 
  
    #!/bin/bash -e

    cmake \
    -DCMAKE_C_COMPILER=mpicc \
    -DCMAKE_CXX_COMPILER=mpicxx \
    -DCMAKE_Fortran_COMPILER=mpif90 \
    -DCMAKE_BUILD_TYPE=Release \
    -DPHASTA_INCOMPRESSIBLE=OFF \
    -DPHASTA_COMPRESSIBLE=ON \
    -DCASES=/lore/shamse/codes/phaseChangePHASTA/phastaChefTests \
    -DPHASTA_TESTING=ON \
    ..

##Config (drp)  
Also see this: [DRP cluster](https://secure.cci.rpi.edu/wiki/index.php?title=DRP_Cluster)  

load these modules:  

    module load cmake/3.3.2 gcc/6.2.0_1 openmpi/2.0.1_1  

CMake input  

    #!/bin/bash -e   
  
    cmake \  
    -DCMAKE_C_COMPILER=mpicc \  
    -DCMAKE_CXX_COMPILER=mpicxx \  
    -DCMAKE_Fortran_COMPILER=mpif90 \  
    -DCMAKE_Fortran_FLAGS="" \  
    -DCMAKE_BUILD_TYPE=Release \  
    -DPHASTA_INCOMPRESSIBLE=OFF \  
    -DPHASTA_COMPRESSIBLE=ON \  
    ..

##Build  

    $ mkdir build  
    $ cd build  
    $ module load mpich3/latest cmake/latest gcc/4.9.2  
    $ ../config.sh  
    $ make  

The build process will make this executable:  
build/bin/phastaC.exe  

##Setting up a phase change case  

##Running a phase change case  
Example of running a Stefan problem  

    $ mkdir -p test_case/run  
    $ cd test_case/run  
    $ cp -r /lore/shamse/projects/arofsi/phaseChangePHASTA_RegressionTests/staticBubble/chef/8-procs_case .  
    $ cp -r /lore/shamse/projects/arofsi/phaseChangePHASTA_RegressionTests/staticBubble/run/solver.inp .  

Also copy this file from the source code into the run directory:  

    $ cp ${PHASTA_DIR}/phSolver/common/input.config .  

    $ module load mpich3/latest gcc/4.9.2  
    $ ln -s $PHASTA_SRC/build/bin/phastaC.exe  
    $ mpirun -np 8 ./phasta  

##Running on drp  
You will need a script for job submission on drp. Details of job submission using slurm can be found on [ccni wiki](https://secure.cci.rpi.edu/wiki/index.php?title=Slurm). Here is an example:  

    #!/bin/bash
    #SBATCH -J gains
    #SBATCH -p drp
    #SBATCH -n 512
    #SBATCH -N 16
    #SBATCH -t 360
    #SBATCH -o out.%J
    #SBATCH -e err.%J
    #SBATCH --mail-user=username@rpi.edu
    #SBATCH --mail-type=ALL
 
    NPROCS=512
    MPI=openmpi
    GCC=gcc/6.2.0_1
    RUN=mpirun

    module load $GCC $MPI

    ln -snf /usr/lib64/libslurm.so.30 libslurm.so.26
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PWD

    build_dir=PATH_TO_phaseChangePHASTA/build
    exe=$build_dir/bin/phastaC.exe

    mpirun -n $NPROCS $exe

Put your script in a file (e.g. job.sh) and give it execution mode:  

    $ chmod u+x job.sh  

To submit the job you will need to run sbatch command:  

    $ sbatch job.sh

To check the job status:  

    $ squeue  
