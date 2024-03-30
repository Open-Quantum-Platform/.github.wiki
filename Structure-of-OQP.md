Open Quantum Platform (aka Oqua) is composed of three layers as shown below. Nearly every computer language can be interfaced through C. Important units of quantum calculations such as SCF (Self-Consistent Field) process have been modulized. A list of modules is provided in [modules of OQP](modules of OQP).

![interoperability](uploads/be395ea66c02ba8ebccccc30dea8beee/interoperability.png)

### Oqua Base Layer

- Basic external libraries such as BLAS, LAPACK, nlOPT and libXC
- Various fundamental routines such as two-electron integrals
- Set of low-level primitives to build your own **modules**

### Oqua C API Layer

- [**Modules**](Modules%20of%20OQP) that can be interfaced/accessed from Python or external programs

### Oqua Python Wrapper Layer ([pyOQP](Input File System with pyOQP))

- Accessing the [**Modules**](Modules%20of%20OQP) of OQP C API Layer
- Layer for easy interfacing with external programs

[Going back to Developer Documentation](Developer's%20Documentation)