## The modules of OQP
The **modules** are special subroutines that can perform certain tasks of quantum mechanical calculations. And the **modules** can be accessed from Python, C, C++ through C API interface. The following table lists all the **modules** of OQP.

| Fortran | Python | Description |
| ------ | ------ | ------ |
| apply_basis | oqp.apply_basis |  Setting Up Basis Sets |
| electric_moments | oqp.electric_moments |  Computing Electric Moments  |
| guess_hcore | oqp.guess_hcore |  Initial Guess with H core |
| guess_huckel | oqp.guess_huckel |  Initial Guess with Huckel |
| hf_dft_energy | oqp.hf_dft\_energy |  SCF for both HF and DFT |
| hf_dft_gradient | oqp.hf_dft\_gradient |  Gradient for both HF and DFT |
| tdhf_energy | oqp.tdhf_energy |  Energy of TDDFT |
| tdhf_grad | oqp.tdhf_grad |  Gradient of TDDFT |
| tdhf_z_vector | oqp.tdhf_z_vector |  Solving Z-Vector for TDDFT |
| sf_tdhf_energy | oqp.sf_tdhf_energy |  Energy of SF-TDDFT |
| sf_grad | oqp.sf_grad |  Gradient of SF-TDDFT |
| sf_tdhf_z\_vector | oqp.sf_tdhf_z_vector |  Solving Z-Vector for SF-TDDFT |
| mrsf_tdhf_energy | oqp.mrsf_tdhf_energy |  Energy of MRSF-TDDFT |
| mrsf_grad | oqp.mrsf_grad |  Gradient of MRSF-TDDFT |
| mrsf_tdhf_z_vector | oqp.mrsf_tdhf_z_vector |  Solving Z-Vector for MRSF-TDDFT |
| population_analysis | oqp.population_analysis |  Mulliken Population Analysis |
| resp | oqp.resp | Computing RESP Potentials |

[Going back to Developer Documentation](Developer Documentation)