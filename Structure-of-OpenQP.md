The **Open Quantum Platform (OpenQP)** is structured into three distinct layers, as illustrated below. Designed for maximum flexibility, nearly every programming language can interface with OpenQP through C. Key components of quantum calculations, such as the Self-Consistent Field (SCF) process, have been modularized for ease of use. A comprehensive list of OpenQP modules can be found in the [modules of OpenQP](modules%20of%20OpenQP). Most of these modules are written in modern Fortran, which includes its own C API, facilitating broad interoperability.

![interoperability](uploads/be395ea66c02ba8ebccccc30dea8beee/interoperability.png)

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