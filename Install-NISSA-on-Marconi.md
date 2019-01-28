For SKL, using my DD build

Add parpack library

```
export LD_LIBRARY_PATH=/marconi/home/userexternal/fsanfili/lib:/marconi/home/userexternal/fsanfili/programs/arpack-ng/install/lib:$LD_LIBRARY_PATH
```

Add some modules, possibly not all of these

```
module load profile/advanced
module load autoload
module load intel/pe-xe-2018--binary 
module load intelmpi/2018--binary 
module load gnu
module load fftw/3.3.7--intelmpi--2018--binary
module load cmake
module load mkl/2017--binary # or 2018?
module load blas/3.8.0--intel--pe-xe-2018--binary
module load gsl/2.5--intel--pe-xe-2018--binary
```

```
mkdir -p programs
cd programs
git clone git@github.com:sunpho84/nissa.git
cd nissa
bash config/bootstrap
mkdir build
cd build
../configure 'CC=icc' 'CXX=icpc' 'CPPFLAGS=-I/marconi/home/userexternal/fsanfili/include/' 'CXXFLAGS=-fma -xCORE-AVX512 -mtune=skylake -O3' '--with-DDalphaAMG=/marconi/home/userexternal/fsanfili/programs/DDalphaAMG_SKL/' '--disable-mpi-io' '--enable-reproducible-run' '--with-eigen=/marconi/home/userexternal/fsanfili/include/eigen3' 'FC=ifort' 'F77=ifort' '--enable-fortran'
make -j 18
```