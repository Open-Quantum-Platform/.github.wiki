### What is tagarray?

A tagarray is array of any type with a tag such that it can be accessed from any Language with the tag. It is especially useful when one needs to pass data between different computer languages. The source code is located in external/libtagarray subdirectory.

### Creating a tagarray in Python and passed to Fortran

A default module **get_state_overlap** shall be used to explain the overall process of making a module. Note that the oqp.Fortran_example should be defined by the process described in [Creating a new module of Fortran](Create a module of Fortran).

1. Creating a tagarray of Python_matrix in a Python script using numpy format with the tag of OQP::Python_matrix. The oqp.example is a Fortran subroutine.

```
    mol.data["OQP::Python_matrix"] = np.reshape([1, 2.0, 3, 4.0, 5, 6], (2,3)) 
    oqp.Fortran_example(mol)
```

2. A Fortran code that utilizes the "Python_matrix" defined in the Python script.

```
module example_mod
  implicit none
  character(len=*), parameter :: module_name = "example_mod"
  public Fortran_example
contains
  subroutine Fortran_example(infos, alog)   .....
    use oqp_tagarray_driver, only: data_has_tags, tagarray_get_data, ta_type_real64
   .....
    character(len=*), parameter :: subroutine_name = "Fortran_example"
  ! Tagarray
    character(len=*), parameter :: tags_general(*) = (/ character(len=80) :: &
        "OQP::Python_matrix" /)
    real(kind=dp), contiguous, pointer :: Python_matrix(:,:)

  ! Load data that was previously allocated from the Python script.
    call data_has_tags(infos%dat, tags_general, module_name, subroutine_name, with_abort)
    call tagarray_get_data(infos%dat, "OQP::Python_matrix", Python_matrix)

    do i = 1, ubound(Python_matrix, 1)
      write(*,*) i, (Python_matrix(i,j),j = 1,ubound(Python_matrix, 2))
    end do
   .....
```


[Going back to Howtos](howtos)