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