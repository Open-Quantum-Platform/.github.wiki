Open Quantum Platform (aka Oqua) is composed of three layers as shown below.

![oqp_3layers](uploads/c3aba66fd5c0127a20c2ce3f0917b5aa/oqp_3layers.png)

### Oqua Base Layer

- Basic external libraries such as BLAS, LAPACK, nlOPT and libXC
- Various fundamental routines such as two-electron integrals
- Set of low-level primitives to build your own **modules**

### Oqua C API Layer

- **Modules** that can be interfaced/accessed from Python or external programs

### Oqua Python Wrapper Layer

- Accessing the **Modules** of OQP C API Layer
- Layer for easy interfacing with external programs

[Going back to Developer Documentation](Developer's%20Documentation)