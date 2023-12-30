# Welcome to Open Quantum Platform Documentation!

Open Quantum Platform (OQP) is fully modulized software<span dir=""> for performing quantum mechanical calculations featuring the innovative MRSF-TDDFT.</span>

Currently, it supports the energy and gradient of:

> * <span dir="">Hartree-Fock Theory</span>
> * <span dir="">Density Functional Theory (DFT)</span>
> * Time-Dependent Density Functional Theory (TDDFT)
> * Spin-Flip (SF)-TDDFT
> * **Mixed-Reference Spin-Flip (MRSF)-TDDFT** [^1] [^2]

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

## Running test files can be done with a simple shell script of **oqp.sh** located in in bin directory.

```
  cd examples
  ../bin/oqp.sh any_example_file.inp
```

## References

---

[^1]: Lee, S.; Filatov, M.; Lee, S.; Choi, C. H. Eliminating spin-contamination of spin-flip time dependent density functional theory within linear response formalism by the use of zeroth-order mixed-reference (MR) reduced density matrix. [J. Chem. Phys. 2018, 149, 104101](https://doi.org/10.1063/1.5044202) [:leftwards_arrow_with_hook:](#fnref-1-1)

[^2]: Lee, S.; Kim, E. E.; Nakata, H.; Lee, S.; Choi, C. H. Efficient implementations of analytic energy gradient for mixed-reference spin-flip time-dependent density functional theory (MRSF-TDDFT). [J. Chem. Phys. 2019, 150, 184111](https://doi.org/10.1063/1.5086895) [:leftwards_arrow_with_hook:](#fnref-2-2)
