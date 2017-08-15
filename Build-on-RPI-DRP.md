## Set up Git 

Modify the ~/.bashrc and ~/.bash_profile scripts to include the following two lines, 

    export http_proxy=http://proxy:8888
    export https_proxy=$http_proxy

Log out and then back into DRP to get git to work

## Obtain Phasta

Navigate to the scratch directory corresponding to your project and do the following, 

    cd ~/scratch
    git clone https://github.com/SCOREC/phasta.git phasta

## Build Phasta - openmpi

    cd ~/scratch/phasta 
    mkdir build
    cd build
    module load cmake/3.3.2 gcc/6.2.0_1 openmpi/2.0.1_1

Now copy paste the following CMake input lines into the terminal 

    cmake .. \  
    -DCMAKE_C_COMPILER=mpicc \  
    -DCMAKE_CXX_COMPILER=mpicxx \  
    -DCMAKE_Fortran_COMPILER=mpif90 \  
    -DCMAKE_Fortran_FLAGS="" \  
    -DCMAKE_BUILD_TYPE=Release \  
    -DPHASTA_INCOMPRESSIBLE=OFF \  
    -DPHASTA_COMPRESSIBLE=ON \  
    ..

Then do, 
    
    make



