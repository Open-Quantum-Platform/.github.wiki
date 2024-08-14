## The modules
The **modules** are special subroutines that can perform certain tasks of quantum mechanical calculations. And the **modules** can be accessed from Python, C, C++ through C API interface. The following table lists all the **modules** of OpenQP.

| Fortran | Python | Description |
| ------ | ------ | ------ |
| apply_basis | oqp.apply_basis |  It sets up the basis sets for entire calculations. The data of basis sets are located under the basis_sets subdirectory. Each basis sets is its own file with the file extension of .bas. |
| electric_moments | oqp.electric_moments |  It Computes electric moments of any electronic state. |
| guess_hcore | oqp.guess_hcore |  It produces an initial guess on the basis of H core. |
| guess_huckel | oqp.guess_huckel |  It produces an initial guess with Huckel. |
| hf_dft_energy | oqp.hf_dft_energy | It is the main SCF driver for both HF and DFT. |
| hf_dft_gradient | oqp.hf_dft_gradient |  It computes the gradient for both HF and DFT. |
| tdhf_energy | oqp.tdhf_energy |  It is the main driver for the energy of TDDFT. |
| sf_tdhf_energy | oqp.sf_tdhf_energy |  It is the main driver for the energy of SF-TDDFT. |
| mrsf_tdhf_energy | oqp.mrsf_tdhf_energy |  It is the main driver for the energy of MRSF-TDDFT. |
| tdhf_grad | oqp.tdhf_grad |  It computes the gradient of TDDFT. |
| sf_grad | oqp.tdhf_grad |  It computes the gradient of SF-TDDFT. |
| mrsf_grad | oqp.tdhf_grad |  It computes the gradient of MRSF-TDDFT. |
| tdhf_z_vector | oqp.tdhf_z_vector |  It solves Z-Vector for TDDFT. |
| sf_tdhf_z_vector | oqp.tdhf_z_vector |  It solves Z-Vector for SF-TDDFT. |
| mrsf_tdhf_z_vector | oqp.tdhf_z_vector |  It solves Z-Vector for MRSF-TDDFT. |
| population_analysis | oqp.population_analysis |  Mulliken and Lodin Population Analysis |
| resp | oqp.resp | It computes ESP charges fitted by the modified Merz-Kollman method. |


## Polymorphism of modules
The **modules** can be subroutines of external programs written in Python, Fortran, C, C++, etc via the standalone library of liboqp.so.

[Going back to Developer Documentation](Developer's Documentation)