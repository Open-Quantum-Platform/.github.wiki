1. **Required Libraries for OpenQP Compilation**

OpenQP uses several external libraries, including tagarray, BLAS, LAPACK, nlOPT, libXC, SciPy, NumPy, libDLfind, and cffi. These libraries are automatically downloaded and installed during the compilation and installation process, requiring a network connection. 

However, the compilation specifically requires CMake version 3.25 or higher, which must be installed beforehand. Additionally, the appropriate variants of BLAS/LAPACK should be pre-installed to ensure the use of your preferred libraries. 

Please note that OpenQP currently supports only the GCC compiler due to its unique features. While Ninja is optional, OpenQP can be compiled without it.

Specific installations of [MacOS](MacOS), [UBuntu](UBuntu) and [CentOS](CentOS) are also provided with **[Real Site Installation Examples](Site_examples)**.

Required libraries and tools:

- **GCC**  (Version >= 8)
- **scipy**  (Version >= 1.10)
- **numpy**  (Version >= 1.20)
- **cmake** (Version >= 3.25)
- **libdlfind** (Version >= 0.0.3)
- **cffi**
- **ninja** (optional)
- Python 3 with `cffi` package installed

2. **Downloading OQP Source Files**

You can download the source files from the OQP repository using the following command:

```bash
git clone ssh://git@qchemlab.knu.ac.kr:21022/open-quantum-package/modules.git
```

3. **Compilation with Ninja and OpenMP Support**

To compile OpenQP with Ninja and enable OpenMP parallelization, follow these steps:

```bash
cd modules
cmake -B build -G Ninja -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON -DLINALG_LIB_INT64=OFF
ninja -C build install
pip install pyoqp/.
bash pyoqp/patch.sh
```

4. **Compilation without Ninja and OpenMP Support**

To compile OpenQP without Ninja and OpenMP support, use the following commands:

```bash
cd modules
cmake -B build -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON -DLINALG_LIB_INT64=OFF
make -C build install
pip install pyoqp/.
bash pyoqp/patch.sh
```

**Options**

- If you want to run OpenQP sequentially without OpenMP, you can use the option `-DENABLE_OPENMP=OFF` in the CMake command.
- -DUSE_LIBINT=ON will replace the default ERI based on Rys Quadrature with libint.

**Environmental Settings**

        export OQP_ROOT=/path/to/openqp
        export OMP_NUM_THREADS=4
        export LD_LIBRARY_PATH=$OPENQP_ROOT/lib:$LD_LIBRARY_PATH

**Test**

        openqp --run-tests other: Run tests from the 'other' folder in examples
        openqp --run-tests all: Run all tests from all folders in examples
        openqp --run-tests path_to_folder: Run tests from a specific folder



[Going back to Main](Home)