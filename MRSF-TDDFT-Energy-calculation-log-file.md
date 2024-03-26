
##






The OQP log file starts with the started time of the job and a quick introduction to main developers and the how may CPU cores chosen for the job. 

```
  2    PyOQP started at 2024-03-25 14:08:07
  3
  4
  5           ***********************************************************
  6           *                                                         *
  7           *                  Open Quantum Platform                  *
  8           *                                                         *
  9           ***********************************************************
 10           *                                                         *
 11           *   OQP was initiated by Prof. Cheol Ho Choi on 2012.     *
 12           *                                                         *
 13           *   After that, it has been mostly developed by           *
 14           *   Dr. Vladimir Mironov,                                 *
 15           *   Dr. Hiroya Nakata,                                    *
 16           *   Mr. Igor Gerasimov,                                   *
 17           *   and Dr. Konstantin Komarov.                           *
 18           *                                                         *
 19           *   On 2024, Prof. Jingbai Li at Hoffmann Institute of    *
 20           *   Advanced Materials has started to develop pyOQP.      *
 21           *                                                         *
 22           ***********************************************************
 23
 24                      Job starts at Mon Mar 25 14:08:07 2024
 25                        on the host of chc2.knu.ac.kr
 26                        with   88 CPU cores.
```

After that OQP will read  every single section in your job's input file and sets things up. 

```
 28                     ++++++++++++++++++++++++++++++++++++++++
 29                       MODULE: apply_basis
 30                       Setting up basis set information
 31                     ++++++++++++++++++++++++++++++++++++++++
 32
 33      Basis Sets options
 34      ------------------
 35      Basis Set File: /bighome/ali/modules/share/basis_sets/6-31gs.bas
 36      Number of Shells  =      10     Number of Primitives  =      23
 37      Number of Basis Set functions  =      19
 38      Maximum Angluar Momentum =       3
 39
 40
 41                     ++++++++++++++++++++++++++++++++++++++++
 42                        MODULE: HSandT
 43                        Computing H, S and T Matrices
 44                     ++++++++++++++++++++++++++++++++++++++++
 45
 46                      ================================
 47                      Cartesian Coordinate in Angstrom
 48                      ================================
 49         ATOM     ZNUC           X              Y              Z
 50       --------------------------------------------------------------
 51           1      8.0     0.000000000     0.000000000    -0.041061554
 52           2      1.0    -0.533194329     0.533194329    -0.614469223
 53           3      1.0     0.533194329    -0.533194329    -0.614469223
 54
 55  ...... End Of One Electron Integrals ......
 56
 57
 58                     ++++++++++++++++++++++++++++++++++++++++
 59                        MODULE: Guess_Huckel
 60                        Initial guess using Huckel theory
 61                     ++++++++++++++++++++++++++++++++++++++++
 62
 63  ...... End of initial orbital guess ......
 64
 65    Step  CPU time in seconds =        0.0      wall time in seconds =       0.0
 66    Total CPU time in seconds =        0.0      wall time in seconds =       0.0
 67
 68    ==============================================
 69       PyQOP: Orbital Guess
 70    ==============================================
 71
 72    PyOQP guess type:                   huckel
 73    PyOQP guess file:                   compute orbitals
 74    PyOQP guess alpha:                  computed
 75    PyOQP guess beta:                   computed
 76
 77
 78    ==============================================
 79    PyOQP: Entering Electronic Energy Calculation
 80    ==============================================
 81
 82    PyOQP natom:                        3
 83    PyOQP charge:                       0
 84    PyOQP basis:                        6-31gs
 85
 86
 87    ==============================================
 88    PyOQP: Normal SCF steps
 89    ==============================================
 90
 91    PyOQP method:                       tdhf
 92    PyOQP hf/functional:                bhhlyp
 93    PyOQP scf type:                     rohf
 94    PyOQP scf maxit:                    30
 95    PyOQP scf multiplicity:             3
 96    PyOQP scf convergence:              1e-06
 97    PyOQP scf incremental:              True
 98
 99
100                     ++++++++++++++++++++++++++++++++++++++++
101                        MODULE: HF_DFT_Energy
102                        Computing HF/DFT SCF Energy
103                     ++++++++++++++++++++++++++++++++++++++++
104
105      Standard Grid 1 (SG1)
106      ---------------------
107      XC functional: BHHLYP
108      THRESH=    0.00E+00
109
110  The LibXC 5.1.7 version is used!
``` 

After OQP read all of the sections in your input file, it will start the SCF procedure. but before that you have to pay attention that when you use the LibXC, you have to cite this papers:
```
112  THE FOLLOWING PAPERS SHOULD BE CITED WHEN USING LIBXC INTERFACE:
113  S. Lehtola, C. Steigemann, M. J. Oliveira, and M. A. Marques, SoftwareX 7, 1 (2018)
114  DOI: 10.1016/j.softx.2017.11.002
115  and
116  Igor S. Gerasimov, Federico Zahariev, Sarom S. Leang, Anton Tesliuk, Mark S. Gordon, Michael G. Medvedev,
117  Introducing LibXC into GAMESS (US),
118  Mendeleev Commun., 2021, 31, 302–305
119  DOI: 10.1016/j.mencom.2021.05.008
120
121  The information about selected functionals:
122 The BHandHLYP exchange-correlation functional will be used with a coefficient   1.00000000E+00.
123 The functional has been described in the following articles:
124 [1] A. D. Becke, J. Chem. Phys. 98, 1372 (1993); DOI: 10.1063/1.464304
125 [2] Defined through Gaussian implementation;
```

The next part is this


```
127 The global hybrid part:                  5.00000000E-01
128  
129      DFT Threshold         = 0.179E-07
130  Radial quadrature:   96 points
131  Smallest Gaussian primitive exponent=        0.1612777588 of type -S-
132  on atom number   2 has radial normalization=  1.000000
133   Largest Gaussian primitive exponent=     5484.6716600000 of type -S-
134  on atom number   1 has radial normalization=  1.000000
135    Step  CPU time in seconds =        4.5      wall time in seconds =       0.1
136    Total CPU time in seconds =        4.5      wall time in seconds =       0.1
137 

```
**Global Hybrid Part: 0.50000000**: This refers to the mixing parameter in hybrid Density Functional Theory (DFT) calculations. Hybrid functionals are a class of approximations used in DFT to include a portion of exact exchange from Hartree-Fock theory with the rest from DFT exchange-correlation functionals. A value of 0.5 means that 50% of the exchange is coming from the exact Hartree-Fock method, and the rest is from DFT. This is typical of hybrid functionals like BHHLYP.


**DFT Threshold = 0.179E-07**: This threshold indicates the convergence criterion for the self-consistent field (SCF) procedure in DFT calculations. A smaller threshold means more accurate results but requires more computational time. The value 0.179E-07 suggests that the calculations are stopped when changes in the electron density between iterations fall below this value.


**Radial quadrature: 96 points**: In DFT, integrals over electron density are evaluated numerically. Radial quadrature points refer to the number of points used in the numerical integration over the radial coordinate. Here, 96 points indicate the level of discretization and directly impact the accuracy and computational cost of the calculation.


_**Gaussian Primitive Exponents**_

- _Smallest/Largest Gaussian primitive exponent_: Gaussian primitives are functions used in the basis set for molecular orbital calculations. The exponents determine how spread out or contracted these functions are.
- _The smallest exponent (0.1612777588) _corresponds to a widely spread out function, indicating involvement in describing long-range interactions or diffuse electrons (such as in anions or excited states).
- _The largest exponent (5484.6716600000)_ corresponds to a very contracted function, useful for describing core electrons or regions very close to nuclei.
- _Type -S-_ indicates these are s-type orbitals (spherical symmetry).
- _Radial normalization = 1.000000_ for both smallest and largest exponents ensures that the functions are properly normalized for accurate calculations.









[Back](MRSF TDDFT Examples)