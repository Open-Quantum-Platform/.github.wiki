This page offers **developer guides**—a comprehensive resource designed to help software developers understand and efficiently use the **Open Quantum Platform (OpenQP)**. The documentation provides:

As illustrated in Fig. below, the Open Quantum Platform (**OpenQP**) is built on several layers of components:

- **Fortran base library**: This layer consists of fundamental primitive routines and third-party libraries that form the foundation for higher-level quantum chemical calculations.
- **Quantum Chemical Fortran library** (referred to as **modules** in this document): These are the applied blocks of quantum chemistry algorithms designed for real-world calculations.
- **Interface**: C API routines that facilitate data exchange and allow third-party software, including Python, to call the corresponding modules.
- **PyOQP**: A reference quantum chemistry program written in Python that utilizes the **module** library (`liboqp.so`).


![OQP_Framework](uploads/b37672fd7275979baffc23d63e25b9dd/OQP_Framework.png)

## Contents

- [Design Principles of OpenQP](Structure%20of%20OpenQP)
- [Quantum Chemistry Modules for Easy Interoperability](Modules%20of%20OpenQP)
- [Simple Data Structure for Easy Interoperability](Data%20of%20OpenQP)
- [Dynamic Memory Allocation/Deallocation by TagArray Across Languagues](Tagarray)
- [Simple Code Examples of Module, TagArray and Tests](Code%20Examples)
- [CMake Options](Cmake%20Options)
- [Directory Structures](Directory%20Structure%20of%20OpenQP)
- [C API Structure](C%20API%20Structure)
- [Running Modules from Python](Running%20Modules%20from%20Python)
- [External Libraries](External%20Libraries)


 [Going back to Main](Home)