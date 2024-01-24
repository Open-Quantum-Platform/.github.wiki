1. **Required Libraries for OQP Compilation**

OQP utilizes various external libraries, including tagarray, BLAS, LAPACK, nlOPT, and libXC. The compilation process specifically requires CMake version 3.25 or higher. Please note that OQP currently only supports the GCC compiler due to its unique features. Ninja is optional for compilation as OQP can be compiled without it.

Required libraries and tools:

- **GCC**  (Version >= 8)
- **scipy**  (Version >= 1.10)
- **numpy**  (Version >= 1.20)
- **cmake** (Version >= 3.25)
- **libdlfind** (Version >= 0.0.3)
- **ninja** (optional)
- Python 3 with `cffi` package installed

2. **Downloading OQP Source Files**

You can download the source files from the OQP repository using the following command:

```bash
git clone ssh://git@qchemlab.knu.ac.kr:21022/open-quantum-package/modules.git
```

3. **Compilation with Ninja and OpenMP Support**

To compile OQP with Ninja and enable OpenMP parallelization, follow these steps:

```bash
cd modules
cmake -B build -G Ninja -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON -DLINALG_LIB_INT64=OFF
ninja -C build install
pip install pyoqp/.
bash pyoqp/patch.sh
```

4. **Compilation without Ninja and OpenMP Support**

To compile OQP without Ninja and OpenMP support, use the following commands:

```bash
cd modules
cmake -B build -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON -DLINALG_LIB_INT64=OFF
make -C build install
pip install pyoqp/.
bash pyoqp/patch.sh
```

**Options**

- If you want to run OQP sequentially without OpenMP, you can use the option `-DENABLE_OPENMP=OFF` in the CMake command.
- -DUSE_LIBINT=ON will replace the default ERI based on Rys Quadrature with libint.

**Environmental Settings**

        export OQP_ROOT=/path/to/oqp
        export OMP_NUM_THREADS=4
        export LD_LIBRARY_PATH=$OQP_ROOT/lib:$LD_LIBRARY_PATH

**Test**

        cd examples
        oqp_test
        cat test_log.txt
 
**More Examples**

        git clone ssh://git@qchemlab.knu.ac.kr:21022/KNU-QChem-Group/oqp-inputs.git

## MacOS Installation including both Intel and Apple Silicon Chip

There are many issues with locating the correct BLAS/LAPACK libraries. So this is what we recommend in the case of gcc version 11.


- Install gcc, gfortran by homebrew
- Install OpenBLAS and LAPACK by homebrew

```
brew install openblas
brew install lapack
cd modules
cmake -B build -G Ninja -DUSE_LIBINT=OFF -DLINALG_LIB_INT64=OFF -DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11 -DCMAKE_Fortran_COMPILER=gfortran-11 -DBLAS_LIBRARIES=/opt/homebrew/opt/openblas/lib/libopenblas.dylib -DLAPACK_LIBRARIES=/opt/homebrew/opt/lapack/lib/liblapack.dylib -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON
ninja -C build install
pip install pyoqp/.
```
* Note that depending on homebrew, the default location of the BLAS/LAPACK library can be /usr/local/opt rather than /opt/homebrew/opt.

- After this, we should copy the compiled library to a certain location as MacOS does not allow export DYLD_LIBRARY_PATH due to System Integrity Protection.

```
sudo ln -s /Users/your_ID/modules/lib/liboqp.dylib /usr/local/lib/.
```


[Going back to Main](Open%20Quantum%20Platform%20Documentation)