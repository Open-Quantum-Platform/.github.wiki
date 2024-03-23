### What is a module?

A module is a subroutine or function that can be called from any computer language. To achieve it, every module should have its own C API.

### Creating a module written in Fortran

A default module **get_state_overlap** shall be used to explain the overall process of making a module.

1. Creating a subroutine/function in Fortran

```
module nac_mod

!###############################################################################

  implicit none
!###############################################################################

  character(len=*), parameter :: module_name = "nac_mod"

!###############################################################################

  public get_state_overlap

!###############################################################################

contains

  subroutine get_basis_overlap(infos, alog)
    ! output overlap  writes to  mol.data["OQP::basis_overlap"]
    ! xyz_old is taken from mol.data["OQP::xyz_old"]
......

end module nac_mod
```

In this example, a public subroutine called get_basis_overlap is defined with infos and along arguments, which is located in source/oqp.modules subdirectory. The infos contain all the data of computations, which is translated into mol in Python layer. alog contains the filename of the main log file.

2. Defining its C interface in modules.F90

```
   subroutine state_overlap_C(c_handle, log) bind(C, name="get_state_overlap")
     use nac_mod, only: get_state_overlap
     type(Cstring) :: log
     type(oqp_handle_t) :: c_handle
     type(information), pointer :: inf
     inf => oqp_handle_get_info(c_handle)
     call get_state_overlap(inf, log)
   end subroutine state_overlap_c
```

2. Calling from Python

Within a Python script, the subroutine now can be called as simple as
```
oqp.get_state_overlap(mol)
```

[Going back to Howtos](howtos)