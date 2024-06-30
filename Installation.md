1. **Required Libraries for OQP Compilation**

OQP utilizes various external libraries, including tagarray, BLAS, LAPACK, nlOPT, libXC, SciPy, NumPy, libDLfind and cffi. They are supposed to be downloaded and installed automatically during compile & installation steps. Therefore, network connection is necessary during the process. However, the compilation process specifically requires CMake version 3.25 or higher, which needs to be installed before the process. The right variants of BLAS/LAPACK should be also pre-installed to ensure the adoption of your preferred libraries. Please note that OQP currently only supports the GCC compiler due to its unique features. Ninja is optional for compilation as OQP can be compiled without it.

Specific installations of [MacOS](MacOS), [UBuntu](UBuntu) and [CentOS](CentOS) are also provided.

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
        oqua_test
        cat test_log.txt
 
**[Real Site Installation Examples](Site_examples)**


[Going back to Main](Home)