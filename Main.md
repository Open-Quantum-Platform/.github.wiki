# Welcome to Open Quantum Platform Documentation!

Open Quantum Platform (OQP) is fully modulized software<span dir=""> for performing quantum mechanical calculations featuring the innovative MRSF-TDDFT.</span>

Currently, it supports the energy and gradient of:

> * <span dir="">Hartree-Fock Theory</span>
> * <span dir="">Density Functional Theory (DFT)</span>
> * Time-Dependent Density Functional Theory (TDDFT)
> * Spin-Flip (SF)-TDDFT
> * **Mixed-Reference Spin-Flip (MRSF)-TDDFT** [^1] [^2]

## Running

* Test runs can be performed with a simple shell script of **oqp.sh** located in bin directory.

```
  cd examples
  ../bin/oqp.sh any_example_file.inp
```

## References

---

[^1]: Lee, S.; Filatov, M.; Lee, S.; Choi, C. H. Eliminating spin-contamination of spin-flip time dependent density functional theory within linear response formalism by the use of zeroth-order mixed-reference (MR) reduced density matrix. [J. Chem. Phys. 2018, 149, 104101](https://doi.org/10.1063/1.5044202) \[:leftwards_arrow_with_hook:\]

[^2]: Lee, S.; Kim, E. E.; Nakata, H.; Lee, S.; Choi, C. H. Efficient implementations of analytic energy gradient for mixed-reference spin-flip time-dependent density functional theory (MRSF-TDDFT). [J. Chem. Phys. 2019, 150, 184111](https://doi.org/10.1063/1.5086895) \[:leftwards_arrow_with_hook:\]
