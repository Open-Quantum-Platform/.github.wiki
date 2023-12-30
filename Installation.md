## Installation

* Requirements OQP utilizes various external libraries of BLAS, LAPACK, nlOPT, libXC, etc with the specific cmake version for compilation. OQP currently only supports gcc as it adopts unique features of gcc. Ninja is not required as it can compile without it.

  ```
    gcc
    SciPy
    cmake >= 3.25
  ```
* Download the source files from its repository.

  ```
    git clone ssh://git@qchemlab.knu.ac.kr:21022/open-quantum-package/modules.git
  ```
* Compile with and without ninja. OQP is currently parallelized with the help of OpenMP.

  ```
    **With ninja and OpenMP**
    cd modules
    cmake -B build -G Ninja -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON
    ninja -C build install
  
    **Without ninja and OpenMP**
    cd modules
    cmake -B build -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON
    make -C build install
  
    **-DENABLE_OPENMP=OFF for sequential run**
  ```
