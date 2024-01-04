1. **Required Libraries for OQP Compilation**

OQP utilizes various external libraries, including BLAS, LAPACK, nlOPT, and libXC. The compilation process specifically requires CMake version 3.25 or higher. Please note that OQP currently only supports the GCC compiler due to its unique features. Ninja is optional for compilation as OQP can be compiled without it.

Required libraries and tools:

- **GCC** > (Version >= 8)
- **SciPy**
- **CMake** (Version >= 3.25)
- **libdlfind**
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
```

4. **Compilation without Ninja and OpenMP Support**

To compile OQP without Ninja and OpenMP support, use the following commands:

```bash
cd modules
cmake -B build -DUSE_LIBINT=OFF -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=. -DENABLE_OPENMP=ON -DLINALG_LIB_INT64=OFF
make -C build install
```

4. If you want to run OQP sequentially without OpenMP, you can use the option `-DENABLE_OPENMP=OFF` in the CMake command.

[Going back to Main](Open Quantum Platform Documentation)