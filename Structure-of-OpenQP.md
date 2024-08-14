Open Quantum Platform (aka OpenQP) is composed of three layers as shown below. Nearly every computer language can be interfaced through C. Important units of quantum calculations such as SCF (Self-Consistent Field) process have been modulized. A list of modules of OpenQP is provided in [modules of OQP](modules%20of%20OQP). The modules are mostly written in the modern format of Fortran, which comes with its own C API. 

![interoperability](uploads/be395ea66c02ba8ebccccc30dea8beee/interoperability.png)

### OpenQP Base Layer

- Basic external libraries such as BLAS, LAPACK, nlOPT and libXC
- Various fundamental routines such as two-electron integrals
- Set of low-level primitives to build your own **modules**

### OpenQP C API Layer

- [**Modules**](Modules%20of%20OQP) that can be interfaced/accessed from Python or external programs

### OpenQP Python Wrapper Layer ([pyOQP](Input%20File%20System%20with%20pyOQP))

- Accessing the [**Modules**](Modules%20of%20OQP) of OpenQP C API Layer
- Layer for easy interfacing with external programs

[Going back to Developer Documentation](Developer's%20Documentation)