Quantum Quantum Platform (aka Oqua) has a single derived data type (information) of various derived data types. This structure allows for organizing various properties and parameters related to a molecular simulation or calculation. The derived **information** type is defined in source/types.F90 as

```
  type, public :: information
    type(molecule) :: mol_prop
    type(energy_results) :: mol_energy
    type(dft_parameters) :: dft
    type(control_parameters) :: control
    type(atomic_structure) :: atoms
    type(functional_t) :: functional
    type(tddft_parameters) :: tddft
    type(container_t) :: dat
    type(basis_set) :: basis
  contains
    generic :: set_atoms => set_atoms_arr, set_atoms_atm
    procedure, pass :: set_atoms_arr => info_set_atoms_arr
    procedure, pass :: set_atoms_atm => info_set_atoms_atm
  end type information
```

Some components of the derived type **information** are passed to C API by the name of **oqp_handle_t**, which is defined in include/oqp.h as 

```
typedef struct oqp_handle_t {
    void *inf;
    xyz_t * xyz;
    double *qn;
    double *mass;
    xyz_t * grad;
    struct molecule *mol_prop;
    struct energy_results *mol_energy;
    struct dft_parameters *dft;
    struct tddft_parameters *tddft;
    struct control_parameters *control;
} oqp_handle_t;
```

Most of the data are small, which can be defined as static memory. However, various important intermediate quantities such as Fock matrix need to be dynamically allocated. In addition, the allocated data should be transparently accessible from any layers of OQP bidirectionally. The allocated data in Python should be accessible from Fortran. And vice versa. 

To achieve this goal, a separate tool, [**tagarray**](Create a tagarray) has been created.


[Going back to Developer Documentation](Developer's Documentation)