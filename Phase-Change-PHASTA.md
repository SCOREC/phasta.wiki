##Obtain PHASTA  
    $ mkdir phasta  
    $ cd phasta  
    $ git clone https://github.com/SCOREC/phasta.git phasta  

##Build on SCOREC account  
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

Then:  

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

    $ mkdir -p stefan-case/run  
    $ cd stefan-case/run  
    $ cp -r /lore/shamse/projects/arofsi/phastaTestCases/stefanProblem/setup/runChef/1-procs_case .  
    $ cp -r /lore/shamse/projects/arofsi/phastaTestCases/stefanProblem/setup/runChef/solver.inp .  

Also copy this file from the source code into the run directory:  

    $ cp $PHASTA_SRC/phSolver/common/input.config .  

    $ module load mpich3  
    $ ln -s $PHASTA_SRC/build/bin/phastaC.exe  
    $ mpirun -np 1 ./phasta  