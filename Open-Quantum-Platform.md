# Welcome to Open Quantum Platform Documentation!

#### Open Quantum Platform (OQP) is fully modulized software<span dir=""> for performing quantum mechanical calculations featuring the innovative MRSF-TDDFT.</span>

Currently, it supports the energy and gradient of:

> * <span dir="">Hartree-Fock Theory</span>
> * <span dir="">Density Functional Theory (DFT)</span>
> * Time-Dependent Density Functional Theory (TDDFT)
> * Spin-Flip (SF)-TDDFT
> * **Mixed-Reference Spin-Flip (MRSF)-TDDFT** [^1]

The unique features are:

> * Low-level C/C++/Fortran with high-level Python interface for easy extendability
> * OpenMP for parallel execution
> * LibXC Integration for multiple exchange-functional support
> * Tight integration with BLAS, LAPACK and nlOPT for high performance

#### References

---

[^1]: (a) Lee, S.; Filatov, M.; Lee, S.; Choi, C. H. Eliminating spin-contamination of spin-flip time dependent density functional theory within linear response formalism by the use of zeroth-order mixed-reference (MR) reduced density matrix. [J. Chem. Phys. 2018, 149, 104101](https://doi.org/10.1063/1.5044202), (b) Lee, S.; Kim, E. E.; Nakata, H.; Lee, S.; Choi, C. H. Efficient implementations of analytic energy gradient for mixed-reference spin-flip time-dependent density functional theory (MRSF-TDDFT). [J. Chem. Phys. 2019, 150, 184111](https://doi.org/10.1063/1.5086895)
