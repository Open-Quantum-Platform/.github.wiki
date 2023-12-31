The input file of OQP utilizes the Python ini-style config. (https://docs.python.org/3/library/configparser.html) Input is divided into several groups:

- \[input\] Group: Description of the molecular system and Quantum Chemical method

| KEYWORD | Description |
| ------ | ------ |
| **system** | Atomic Numbers and XYZ coordinate |
| **charge** | Charge of the system (default: 0) |
| **multiplicity** | Spin multiplicity for SCF (default=1) |
| **basis** | Basis Sets. Any basis sets in basis_sets sub-folder can be used. |
| **method** | Quantum theory (default=HF) Available methods are HF and TDHF|
| **functional**| The exchange-correlation (XC) functional for DFT. Virtually most of XC functionals of libXC can be used. |
| **runtype** | energy (default) or gradient |

- \[guess\] Group: Initial guess

| KEYWORD | Description |
| ------ | ------ |
| **system** | Atomic Numbers and XYZ coordinate |
| **charge** | Charge of the system (default: 0) |

- \[scf\] Group: Options of Self-Consistent Field methods of HF and DFT

| KEYWORD | Description |
| ------ | ------ |
| **system** | Atomic Numbers and XYZ coordinate |
| **charge** | Charge of the system (default: 0) |```
type=rohf
```

- \[tdhf\] Group: Options of linear response theories such as TDDFT, SF-TDDFT and MRSF-TDDFT

| KEYWORD | Description |
| ------ | ------ |
| **system** | Atomic Numbers and XYZ coordinate |
| **charge** | Charge of the system (default: 0) |```
type=mrsf
nstate=5
```

- \[dftgrid\] Group: Options of Numerical Grids

| KEYWORD | Description |
| ------ | ------ |
| **system** | Atomic Numbers and XYZ coordinate |
| **charge** | Charge of the system (default: 0) |```
type=mrsf
nstate=5
```