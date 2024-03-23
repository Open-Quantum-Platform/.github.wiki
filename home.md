Welcome to Open Quantum Platform Documentation! This is the Wiki page for Open Quantum Platform.

## What is OQP?

Open Quantum Platform (OQP) is a fully modularized software designed for conducting quantum mechanical calculations, offering innovative capabilities such as Mixed-Reference Spin-Flip (MRSF)-TDDFT. OQP currently provides support for calculating both the energy and gradient of the following quantum theories:

- Hartree-Fock Theory
- Density Functional Theory (DFT)
- Time-Dependent Density Functional Theory (TDDFT)
- Spin-Flip (SF)-TDDFT
- Mixed-Reference Spin-Flip (MRSF)-TDDFT [^1] [^2]
- Highly Versatile pyOQP Python Wrapper

### Additional Features
- ERI for supporting upto i angular momentum
- Default ERI(Electron Repulsion Integral) by Rys Quadrature and optional libint support 
- libXC for supporting nearly most of exchange-correlation functionals
- Arbitrary basis set support system with  simple files
- High performance multi-threading parallelism by OpenMP
- Optimal utilization of BLAS and LAPACK

These modules allow researchers and scientists to perform a wide range of quantum mechanical calculations using OQP's versatile capabilities.

## Why OQP?

The Open Quantum Platform (OQP) has been initiated with the aim of promoting the modularization of scientific software. This modularity serves several crucial purposes, including:

- Enhancing interoperability between different software components.
- Facilitating collaborative efforts among researchers and developers.
- Lowering the steep learning curve for new users and contributors.
- Reducing the overhead associated with software maintenance.
- Enabling adaptation to future heterogeneous hardware architectures.
- Above all, **eliminating the need for redundant code development**.

This forward-looking approach represents a significant step toward streamlining and advancing computational methods in various scientific domains.

## Contents

- [Installation](Installation)
- [Users' Guides](User%20Documentation)
- [External Software](External Software)
- [Developers' Guides](Developer's%20Documentation)
- [Administrators' Guides](Administration%20Documentation)
- [Quantum Chemistry in Action](Quantum%20Chemistry%20Documentation)
- [Understanding MRSF-TDDFT](Understanding%20MRSF-TDDFT)
- [Background of OQP](Background of OQP)

## References

[^1]: Lee, S.; Filatov, M.; Lee, S.; Choi, C. H. Eliminating spin-contamination of spin-flip time dependent density functional theory within linear response formalism by the use of zeroth-order mixed-reference (MR) reduced density matrix. [J. Chem. Phys. 2018, 149, 104101](https://doi.org/10.1063/1.5044202) \[:leftwards_arrow_with_hook:\]

[^2]: Lee, S.; Kim, E. E.; Nakata, H.; Lee, S.; Choi, C. H. Efficient implementations of analytic energy gradient for mixed-reference spin-flip time-dependent density functional theory (MRSF-TDDFT). [J. Chem. Phys. 2019, 150, 184111](https://doi.org/10.1063/1.5086895) \[:leftwards_arrow_with_hook:\]