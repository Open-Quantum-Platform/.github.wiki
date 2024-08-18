To harness the strengths of different programming languages, the core routines of the Open Quantum Platform (**OpenQP**) are encapsulated in a Python library, **liboqp.so**, using **ISO_C_BINDING** and **CFFI**. In this framework (see Fig. 1), high-performance languages like Fortran, C, and C++ are used to build the underlying library, while Python provides an accessible execution environment for these optimized routines. This approach combines the flexibility and user-friendliness of Python with the efficiency and speed of compiled languages.


![scheme-2](uploads/284fe2f822a774f7fadd7e9c7a0c9a55/scheme-2.png)

### OpenQP Base Layer

- **Core Libraries**: Includes essential external libraries such as BLAS, LAPACK, nlOPT, and libXC.
- **Fundamental Routines**: Provides basic routines, such as two-electron integrals.
- **Low-Level Primitives**: Offers a set of primitives for building custom **modules**.

### OpenQP C API Layer

- **Modules**: [Modules](Modules%20of%20OpenQP) that can be interfaced or accessed from Python or other external programs.

### OpenQP Python Wrapper Layer ([pyOQP](Input%20File%20System%20with%20pyOQP))

- **Module Access**: Provides access to the [**Modules**](Modules%20of%20OpenQP) in the OpenQP C API Layer.
- **External Program Interface**: Offers an easy-to-use layer for interfacing with external programs.


[Going back to Developer Documentation](Developer's%20Documentation)