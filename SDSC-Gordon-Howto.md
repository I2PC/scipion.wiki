If you do not have GCC 4.7.2 available, [build it](http://www.tranquilinho.com/informatica/linux/compilar-gcc/)

If it is available in, say, ~/gcc, update .bashrc to reflect it:

    (...)
    export PATH=~/gcc/bin:${PATH}
    #scipion/software/lib is important later, in order for some programs to find libraries
    export LD_LIBRARY_PATH=~/gcc/lib64:~/gcc/lib:${PATH}:~/scipion/software/lib

Once gcc 4.7.2 is available, install OpenMPI 1.8.8 from source.

Update also scipion.conf so scipion installer uses the new gcc and OpenMPI:

    (...)
    CC = ~/gcc/bin/gcc
    CXX = ~/gcc/bin/g++
    LINKERFORPROGRAMS =~/gcc/bin/g++
    MPI_LINKERFORPROGRAMS = mpiCC
    MPI_LIB = mpi
    MPI_INCLUDE = ~/gcc/include
    MPI_BINDIR = ~/gcc/bin
    MPI_LIBDIR = ~/gcc/lib
    MPI_CXX = ~gcc/bin/mpiCC
    MPI_CC = ~/gcc/bin/mpicc
