# Welcome to Open Quantum Platform Documentation!

Open Quantum Platform (OQP) is fully modulized software<span dir=""> for performing quantum mechanical calculations featuring the innovative MRSF-TDDFT.</span>

Currently, it supports the energy and gradient of:

> * <span dir="">Hartree-Fock Theory</span>
> * <span dir="">Density Functional Theory (DFT)</span>
> * Time-Dependent Density Functional Theory (TDDFT)
> * Spin-Flip (SF)-TDDFT
> * **Mixed-Reference Spin-Flip (MRSF)-TDDFT** [^1] [^2]

## Installation

* Requirements

  ```
    SciPy
    cmake >= 3.25
    ninja
  ```
* Download the source files

  ```
    git clone ssh://git@qchemlab.knu.ac.kr:21022/open-quantum-package/modules.git
  ```
* Compile with and without ninja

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

## Running test files

```
  cd examples
  ../bin/oqp.sh any_example_file.inp
```

## Citing OQP

The following paper should be cited in publications utilizing the OQP program package:

- Energy of MRSF-TDDFT [<sup>1</sup>](#fn-1)
- Gradient of MRSF-TDDFT [<sup>2</sup>](#fn-2)

## Bug reports and feature requests

- cheolho.choi@gmail.com

## Legal Notice

The **Open Quantum Platform (OQP)** shall be made available under an open-source license for academic and non-commercial purposes. In order to ensure sustainable financing for the continued development of OQP, a dual licensing model has been adopted. Accordingly, entities intending to utilize OQP for commercial purposes must obtain a commercial license, the proceeds of which directly contribute to the ongoing development of OQP.

> **Open Quantum Platform (OQP)** is distributed under a dual licensing model. This means you can choose from one of two licenses when deciding how to use OQP:
>
> **Open Source License**: OQP is freely available under the terms of the GNU Lesser General Public License v3 (**LGPLv3**). This means that if you use OQP under this license, you can use, modify, and distribute it freely. However, any derivative work you create and distribute must also be open source under the same license terms.
>
> **Commercial License**: If you wish to use OQP in a proprietary product or service and do not want to release your derived work under the same open-source terms, you must obtain a commercial license from Open Quantum, Inc. The commercial license offers more flexibility in terms of redistribution and integration into closed-source products. Additionally, it may come with professional support, warranty, or other benefits.
>
> If you are unsure which license is appropriate for your use case or need more information about our commercial licensing options, please contact cheolho.choi@gmail.com.

## References

---

[^1]: Lee, S.; Filatov, M.; Lee, S.; Choi, C. H. Eliminating spin-contamination of spin-flip time dependent density functional theory within linear response formalism by the use of zeroth-order mixed-reference (MR) reduced density matrix. [J. Chem. Phys. 2018, 149, 104101](https://doi.org/10.1063/1.5044202) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-1-2) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-1-2)

[^2]: Lee, S.; Kim, E. E.; Nakata, H.; Lee, S.; Choi, C. H. Efficient implementations of analytic energy gradient for mixed-reference spin-flip time-dependent density functional theory (MRSF-TDDFT). [J. Chem. Phys. 2019, 150, 184111](https://doi.org/10.1063/1.5086895) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-2-2)
