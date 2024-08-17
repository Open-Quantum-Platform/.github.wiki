The **Open Quantum Platform (OpenQP)** features a single derived data type, `information`, which is composed of various other derived data types. This structure is designed to organize and manage the various properties and parameters associated with molecular simulations or quantum calculations. The derived `information` type is defined in `source/types.F90` as follows:

```fortran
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

### C API Integration

Certain components of the derived `information` type are accessible through the C API under the name **`oqp_handle_t`**, which is defined in `include/oqp.h` as follows:

```c
typedef struct oqp_handle_t {
    void *inf;
    xyz_t *xyz;
    double *qn;
    double *mass;
    xyz_t *grad;
    struct molecule *mol_prop;
    struct energy_results *mol_energy;
    struct dft_parameters *dft;
    struct tddft_parameters *tddft;
    struct control_parameters *control;
} oqp_handle_t;
```

### Memory Management and Data Access

While most of the data involved are relatively small and can be defined using static memory, certain critical intermediate quantities—such as the Fock matrix—require dynamic memory allocation. Moreover, it is essential that this dynamically allocated data be transparently accessible across all layers of OpenQP, ensuring bidirectional access between Python and Fortran environments.

### Interoperability Solution: Tagarray

To facilitate seamless data access and interoperability between Python and Fortran, a separate tool named [**tagarray**](tagarray) has been developed. This tool allows for the efficient handling and exchange of dynamically allocated data between different layers and languages within OpenQP.



[Going back to Developer Documentation](Developer's Documentation)