### What is tagarray?

A tagarray is array of any type with a tag such that it can be accessed from any Language with the tag. It is especially useful when one needs to pass data between different computer languages. The source code is located in external/libtagarray subdirectory.

### Creating a tagarray in Python and passed to Fortran

Note that the oqp.Fortran_example should be provided by the process described in [Creating a new module of Fortran](Create a module of Fortran).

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

### Creating a tagarray in Fortran and passed to Python

A default module **get_state_overlap** shall be used to explain the overall process of making a module. Note that the oqp.Fortran_example should be provided by the process described in [Creating a new module of Fortran](Create a module of Fortran).

1. A Fortran code that creates a "Fortran_matrix".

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
    character(len=*), parameter :: tags_alloc(*) = (/ character(len=80) :: &
        "OQP::Fortran_matrix" /)

    real(kind=dp), contiguous, pointer :: Fortran_matrix(:,:)


! Define the size of an array in Fortran level
    call infos%dat%remove_records(tags_alloc)
    call infos%dat%reserve_data("OQP::Fortran_matrix", ta_type_real64, &
          2*3, (/ 2, 3 /), comment="An example of alloc data in Fortran")
! Allocate memory for the array in Fortran level
    call data_has_tags(infos%dat, tags_alloc, module_name, subroutine_name, with_abort)
    call tagarray_get_data(infos%dat, "OQP::Fortran_matrix", Fortran_matrix)
    if (ok/=0) call show_message('Cannot allocate memory', with_abort)
! Assign data for the array in Fortran level
    chc_matrix_f = reshape([0.1d0, 0.2d0, 0.3d0, 0.4d0, 0.5d0, 0.6d0], [2, 3])
    write(iw, fmt="(/16X,43('=')/16X,a/16X,43('='))") &
        'This is an example of tagarray defined in Fortran'
   .....
```

2. Creating a tagarray of Python_matrix in a Python script using numpy format with the tag of OQP::Python_matrix. The oqp.example is a Fortran subroutine.

```
    mol.data["OQP::Python_matrix"] = np.reshape([1, 2.0, 3, 4.0, 5, 6], (2,3)) 
    oqp.Fortran_example(mol)
```


[Going back to Howtos](howtos)