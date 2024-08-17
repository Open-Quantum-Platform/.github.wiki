PyOQP is initiated by Prof. Jingbai Li at Hoffmann Institute of Advanced Materials, Shenzhen, China.

## Full input sections and keywords

Here’s a revised version of your manual with improved readability:

---

### General Keywords

| **Keyword** | **Default** | **Description** |
|-------------|-------------|-----------------|
| **charge**  | 0           | Specifies the molecular charge. |
| **basis**   | (none)      | Defines the basis set. |
| **functional** | (none)  | Specifies the exchange-correlation functional. |
| **method**  | hf          | Defines the quantum mechanical method. |
| **runtype** | energy      | Indicates the type of calculation to perform. |
| **system**  | (none)      | Defines the molecular geometry, which can be provided as coordinates or an external XYZ file. |
| **system2** | (none)      | Specifies a second molecular geometry, if needed. |
| **d4**      | False       | Enables or disables DFT-D4 correction. |

### Initial Guess Settings

| **Keyword**      | **Default** | **Description** |
|------------------|-------------|-----------------|
| **type**         | huckel      | Method for generating the initial guess. |
| **file**         | (none)      | Name of the JSON checkpoint file. |
| **file2**        | (none)      | Name of the second JSON checkpoint file. |
| **save_mol**     | False       | Option to save a JSON file after the job is completed. |
| **continue_geom** | False      | Specifies whether to use molecular geometry from a JSON file. |

### Self-Consistent Field (SCF) Options

| **Keyword**        | **Default** | **Description** |
|--------------------|-------------|-----------------|
| **type**           | rhf         | Type of SCF calculation. |
| **maxit**          | 30          | Maximum number of SCF iterations. |
| **maxdiis**        | 7           | Maximum size of the DIIS matrix. |
| **diis_reset_mod** | 10          | Number of iterations before DIIS reset. |
| **diis_reset_conv** | 0.005      | DIIS reset criteria based on error threshold. |
| **diis_method_threshold** | 2.0 | Threshold for switching between DIIS methods. |
| **diis_type**      | cdiis       | Default DIIS method. |
| **vdiis_cdiis_switch** | 0.3     | Threshold for selecting cDIIS. |
| **vdiis_vshift_switch** | 0.003  | Threshold for applying vshift. |
| **vshift_cdiis_switch** | 0.3    | Threshold for cDIIS with vshift. |
| **vshift**         | 0.0         | VSHIFT value. |
| **mom**            | False       | Enables the Maximum Overlap Method (MOM). |
| **mom_switch**     | 0.003       | MOM activation threshold based on DIIS error. |
| **multiplicity**   | 1           | Specifies the multiplicity for SCF. |
| **conv**           | 1.0e-6      | Convergence criteria for DIIS. |
| **incremental**    | True        | Enables incremental Fock build. |
| **init_scf**       | no          | Initial SCF setting. |
| **init_it**        | 0           | Initial iteration count. |
| **save_molden**    | True        | Option to save a Molden file. |

### DFT Grid Settings

| **Keyword**      | **Default** | **Description** |
|------------------|-------------|-----------------|
| **hfscale**      | -1.0        | Exact exchange scale factor. |
| **cam_flag**     | False       | Enables CAM functional. |
| **cam_alpha**    | -1.0        | Alpha parameter for CAM. |
| **cam_beta**     | -1.0        | Beta parameter for CAM. |
| **cam_mu**       | -1.0        | Mu parameter for CAM. |
| **rad_type**     | mhl         | Type of radial grid. |
| **rad_npts**     | 50          | Number of radial grid points. |
| **ang_npts**     | 194         | Number of angular grid points. |
| **partfun**      | ssf         | Partition function type in grid-based DFT. |
| **pruned**       | sg1         | Pruning method. |
| **grid_ao_pruned** | True      | Enables AO-based pruning. |
| **grid_ao_threshold** | 1.0e-15 | Threshold for AO pruning. |
| **grid_ao_sparsity_ratio** | 0.9 | Sparsity ratio for AO pruning. |

### Time-Dependent Hartree-Fock (TDHF) Options

| **Keyword**        | **Default** | **Description** |
|--------------------|-------------|-----------------|
| **type**           | rpa         | Type of TDHF calculation. |
| **maxit**          | 50          | Maximum number of Davidson iterations. |
| **maxit_zv**       | 50          | Maximum number of Z-vector iterations. |
| **multiplicity**   | 1           | Spin multiplicity. |
| **conv**           | 1.0e-6      | Convergence criteria for Davidson. |
| **nstate**         | 1           | Number of states to compute. |
| **zvconv**         | 1.0e-6      | Convergence criteria for Z-vector. |
| **nvdav**          | 50          | Number of Davidson vectors. |
| **tlf**            | 2           | TLF method. |
| **hfscale**        | -1.0        | Exact exchange scale factor. |
| **cam_flag**       | False       | Enables CAM functional. |
| **cam_alpha**      | -1.0        | Alpha parameter for CAM. |
| **cam_beta**       | -1.0        | Beta parameter for CAM. |
| **cam_mu**         | -1.0        | Mu parameter for CAM. |
| **spc_coco**       | 1.0         | Spin-pair coupling parameter for closed and open virtual MOs (MRSF). |
| **spc_ovov**       | -1.0        | Spin-pair coupling parameter for open virtual MOs (MRSF). |
| **spc_coov**       | -1.0        | Spin-pair coupling parameter for closed and open virtual MOs (MRSF). |
| **conf_threshold** | 5.0e-2      | Threshold for printing important configurations. |

### Properties Calculation

| **Keyword**      | **Default** | **Description** |
|------------------|-------------|-----------------|
| **scf_prop**     | el_mom,mulliken | Properties to calculate for the reference SCF. |
| **td_prop**      | False       | Properties related to response theory. |
| **grad**         | 0           | Specifies the state for gradient calculation. |
| **nac**          | (none)      | States between which NAC is computed. |
| **soc**          | (none)      | States between which SOC is computed (TBA). |
| **export**       | False       | Export option. |
| **title**        | (none)      | Title for the output. |
| **back_door**    | False       | Enables backdoor settings. |

### Optimization Options

| **Keyword**        | **Default** | **Description** |
|--------------------|-------------|-----------------|
| **lib**            | scipy       | Optimization engine. |
| **optimizer**      | bfgs        | Optimization algorithm. |
| **step_size**      | 0.1         | Step size for optimization. |
| **step_tol**       | 1e-2        | Tolerance for step size. |
| **maxit**          | 30          | Maximum number of optimization iterations. |
| **mep_maxit**      | 10          | Maximum iterations for MEP optimization. |
| **rmsd_grad**      | 1e-4        | RMSD criteria for gradients. |
| **rmsd_step**      | 1e-3        | RMSD criteria for step size. |
| **max_grad**       | 3e-4        | Maximum gradient criteria. |
| **max_step**       | 2e-3        | Maximum step size criteria. |
| **istate**         | 0           | First state for optimization. |
| **jstate**         | 1           | Second state for optimization. |
| **energy_shift**   | 1e-6        | Energy shift criteria. |
| **energy_gap**     | 1e-5        | Energy gap criteria. |
| **meci_search**    | penalty     | Method for MECI searching. |
| **pen_sigma**      | 1.0         | Sigma value for penalty method. |
| **pen_alpha**      | 0.0         | Alpha value for penalty method. |
| **pen_incre**      | 1.0         | Increment for penalty method. |
| **gap_weight**     | 1.0         | Weight for energy gap in optimization. |
| **init_scf**       | False       | Initial SCF option. |

### DLFIND Options

| **Keyword**        | **Default**

[input] 
| Keyword | Default | Description | 
|---------|---------|-------------| 
|charge| 0|Molecular Charge|
|basis=||Basis Set|
|functional||Exchange-Correlation Functional|
|method|hf|Quantum Mechanical Method|
|runtype|energy|Calculation Type| 
|system||Molecular Geometry: It can be either a coordinate or external xyz file.|
|system2||Molecular Geometry 2| 
|d4|False|DFT-D4 Correction|

[guess] 
| Keyword | Default | Description | 
|---------|---------|-------------| 
|type|huckel|Initial Guess Method| 
|file||Json File Name of Checkpoint File| 
|file2||Second Json File Name of Checkpoint File| 
|save_mol|False|Saving a Json File After Job Done|
|continue_geom|False|Use Molecular Geometry from Json File| 

[scf]
| Keyword | Default | Description | 
|---------|---------|-------------| 
|type|rhf|SCF Type|
|maxit|30|Maximum Iteration|
|maxdiis|7|Maximum DIIS Matrix Size|
|diis_reset_mod|10|DIIS Reset for Every MOD Iteration.|
|diis_reset_conv|0.005|DIIS Reset will be performed if DIIS Error is not below this criteria.|
|diis_method_threshold|2.0|Switching threshold between DIIS methods|
|diis_type|cdiis|Default DIIS method|
|vdiis_cdiis_switch|0.3|The threshold for selecting cDIIS |
|vdiis_vshift_switch|0.003|The threshold for setting vshift|
|vshift_cdiis_switch|0.3|The threshold for selecting cDIIS for vshift|
|vshift|0.0|VSHIFT value|
|mom|False|Maximum Overlap Method|
|mom_switch|0.003|MOM turnon switch if DIIS error is below it.|
|multiplicity|1|Multiplicity of SCF|
|conv|1.0e-6|DIIS convergency criteria|
|incremental|True|Incremental Fock Build|
|init_scf|no||
|init_it|0||
|save_molden|True|Molden File Saving Option|
 
[dftgrid]
| Keyword | Default | Description | 
|---------|---------|-------------| 
|hfscale|-1.0|Exact Exchange Scale| 
|cam_flag|False|CAM Functional|
|cam_alpha|-1.0|Alpha of CAM| 
|cam_beta|-1.0|Beta of CAM| 
|cam_mu-1.0|Mu of CAM| 
|rad_type|mhl|Radial Grid Type| 
|rad_npts|50|Radial Grid points| 
|ang_npts|194|Angular Grid Points| 
|partfun |ssf|partition function type in grid-based DFT| 
|pruned|sg1|Pruning Method|
|grid_ao_pruned|True|AO based Pruning| 
|grid_ao_threshold|1.0e-15|AO Pruning Threshold|
|grid_ao_sparsity_ratio|0.9|Sparsity Ratio of AO Pruning| 

[tdhf] 
| Keyword | Default | Description | 
|---------|---------|-------------| 
|type|rpa|Types of TDHF| 
|maxit|50|Maximum Iteration of Davidson| 
|maxit_zv|50|Maximum Iteration of Z-Vector| 
|multiplicity|1|Spin Multiplicity| 
|conv|1.0e-6|Convergency Critetia of Davidson| 
|nstate|1|Number of States to be computed.| 
|zvconv|1.0e-6|Sonvergency Criteria of Z-Vector| 
|nvdav|50|| 
|tlf|2|TLF Method| 
|hfscale|-1.0|Exact Exchange Scale| 
|cam_flag|False|CAM Functional|
|cam_alpha|-1.0|Alpha of CAM| 
|cam_beta|-1.0|Beta of CAM| 
|cam_mu-1.0|Mu of CAM| 
|spc_coco|1.0|Spin-pair coupling parameter MRSF (C=closed, O=open, V=virtual MOs)|
|spc_ovov|-1.0|Spin-pair coupling parameter MRSF (C=closed, O=open, V=virtual MOs)| 
|spc_coov|-1.0|Spin-pair coupling parameter MRSF (C=closed, O=open, V=virtual MOs)| 
|conf_threshold|5.0e-2|Printout Criteria of Important Configuration| 

[properties]
| Keyword | Default | Description | 
|---------|---------|-------------| 
|scf_prop|el_mom,mulliken|Properties of Reference SCF| 
|td_prop|False|Properties of Response Theory | 
|grad|0|The state that Gradient is computed.| 
|nac|''|The states between the NAC is computed.| 
|soc|''|The states between the SOC is computed. (TBA)| 
|export|False|| 
|title|''|| 
|back_door|False|| 

[optimize] 
| Keyword | Default | Description | 
|---------|---------|-------------| 
|lib|scipy|Optimization Engine| 
|optimizer|bfgs|Optimizer| 
|step_size|0.1|Step Size| 
|step_tol|1e-2|Step Tolerence| 
|maxit|30|Maximum Iteration of Optimization| 
|mep_maxit|10|Maximum iteration of MEP optimization| 
|rmsd_grad|1e-4|Criteria of Gradient RMSD| 
|rmsd_step|1e-3|Criteria of Gradient STEP| 
|max_grad|3e-4|Criteria of Maximum Gradient| 
|max_step|2e-3|Criteria of Gradient Step| 
|istate|0|First State| 
|jstate|1|Second State| 
|energy_shift|1e-6|| 
|energy_gap|1e-5|| 
|meci_search|penalty|MECI Searching Method| 
|pen_sigma|1.0|| 
|pen_alpha|0.0|| 
|pen_incre|1.0|| 
|gap_weight|1.0|| 
|init_scf|False|| 

[dlfind] 

| Keyword | Default | Description | 
|---------|---------|-------------| 
|printl|2|DLFIND Print Option Level| 
|icoord|3|Geometry System during Optimization|
|opt|3|Optimization Method| 
|ims|0|| 

[hess]
| Keyword | Default | Description | 
|---------|---------|-------------| 
|type|numerical|Hessian Calculation Method| 
|state|0|State|
|dx|0.01|Numerical Difference| 
|nproc|1|| 
|read|False|| 
|restart|False|| 
|temperature|298.15|| 
|clean|False|| 

[nac]
| Keyword | Default | Description | 
|---------|---------|-------------| 
|type|numerical|NAC Calculation Method| 
|dt|1|Delta Time| 
|dx|0.0001|Delta Length| 
|bp|False|| 
|nproc|1|| 
|restart|False|| 
|clean|False|| 
|states|1 2|States Between NAC is computed.| 
|alignreorder|MO and X Roroder Option|

## Details for keywords \\\*\\\*

### \[input\]

input section handle the basic information of molecular system

- charge // set the total charge

  ```
  default is 0
  ```
- basis // set the basis set

  ```
  check options in opq/share/basis_sets
  no default value
  ```
- functional // set the functional

  DTCAM-TUNE for tuning and optimizing the functionals. For more details, visit the [DTCAM- Functionals](DTCAM-Functionals) page. (Special functionals like DTCAM-VEE, DTCAM-AEE, DTCAM-XI, DTCAM-XIV, DTCAM-VAEE are available).

  ```
  check options in libxc list
  default is empty, which will do Hartree-Fork.
  
  ```
- method // choose the type of HF/DFT calculation

  ```
  hf         time-independent calculations, HF, DFT (default)
  tdhf       timd-dependent calculation, TDDFT, MRSF-TDDFT
  ```
- runtype // choose the type of oqp calculation

  ```
  energy     single-point energy (default)
  grad       single-point energy and gradients
  hess       frequency calculation 
  nac        non-adiabatic coupling
  nacme      computes NAC along the distortion dt 
  soc        spin-orbit coupling (not available yet)
  optimize   local minimum geometry optimization
  meci       minimum energy conical intersection optimization
  mep        minimum energy path calculation
  ts         transition state optimization
  neb        nudge elastic band calculation (not available yet)
  ```
- system // specify molecular structure or xyz file

  ```
  system=filename.xyz  open a xyz file
  
  or input coordinate in the next line as the following
  system=
       O  -0.0000000000   0.0000000000  -0.0410615540
       H  -0.5331943294   0.5331943294  -0.6144692230
       H   0.5331943294  -0.5331943294  -0.6144692230
  ```
- d4 // apply DFTD4 dispersion correction

  ```
      False      do not compute DFTD4 corrections according to functional (default)
      True       compute DFTD4 corrections for energy and gradients. some functional might not be supported
  ```

### \[guess\]

guess section handle the guess orbitals

- type // choose the type of guess orbital

  ```
  huckel     huckel guess (default)
  hcore      hcore guess
  model      read orbital from molden
  json       load data from json
  ```
- file // set the guess orbital or data file

  ```
  filename   name or absolute path to molden or json file
  ```
- save_mol // save complete data to a json file

  ```
  True       save complete calculation data to json file
  False      do not save data (default)
  ```
- continue_geom // choose structure for calculations

  ```
  True       use the structure saved in the json file
  False      use the input structure (default)
  ```

### \[scf\]

scf section handle the time-independent calculations

- type // choose the type of wavefunction

  ```
  rhf        restricted Hartree-Fork/Kohn-Sham (default)
  uhf        unrestricted Hartree-Fork/Kohn-Sham
  rohf       restricted Hartree-Fork/Kohn-Sham
  ```
- maxit // set the maximum number of SCF iterations

  ```
  30 (default)
  ```
- maxdiis // set the maximum number of dimensions of DIIS Converger

  ```
  7 (default)
  ```
- diis_reset_mod // the number of every diis_reset_mod iteration before checking DIIS reset

  ```
  10 (default)
  ```
- diis_reset_conv // the threshold for DIIS reset

  ```
  0.005 (default)
  ```
- multiplicity // set the multiplicity of the reference state

  ```
  1 (default)
  ```
- conv // set energy convergence

  ```
  1.0e-6 (default)
  ```
- incremental // use incremental Fork method

  ```
  True       use the incremental method (default)
  False      do not use the incremental method
  ```
- init_scf // do initial SCF iteration to help convergence

  ```
  rhf        do initial RHF type HF calculation, regardless the functional
  uhf        do initial UHF type HF calculation, regardless the functional
  rohf       do initial ROHF type HF calculation, regardless the functional
  rks        do initial RKS type DFT calculation according to the functional
  uks        do initial UKS type DFT calculation according to the functional
  roks       do initial ROKS type DFT calculation according to the functional
  no         do not do initial SCF iteration (default)
  ```
- init_it // set the maximum number of initial SCF iteration

  ```
  0 (default)
  ```
- save_molden // save orbitals

  ```
  True       save orbitals to a molden file
  False      do not save orbitals
  ```

### \[dftgrid\]

dftgrid section handle the accuracy of the DFT calculations

- rad_type // choose the radial point sampling methods for electronic integrals

  ```
  mhl (default)
  ```
- rad_npts // set the number of radial point for electronic integrals

  ```
  50 (default)
  ```
- ang_npts // set the number of angular point for electronic integrals

  ```
  194 (default)
  ```
- partfun // choose the partition function for electronic integrals

  ```
  ssf (default)
  ```
- pruned // choose orbital prune method for electronic integrals

  ```
  empty      no prune
  sg1        SG-1 prune (default)
  ao         prune atomic orbital
  ```

### \[tdhf\]

tdhf section handle the time-dependent calculations

- type // choose the type of time-dependent wavefunction

  ```
  rpa        use random phase approximation (default)
  tda        use Tam-Dancoff  approximation
  sf         use spin-flip
  mrsf       use mixed-reference spin-flip
  ```
- maxit // set the maximum number CI iterations

  ```
  50 (default)
  ```
- multiplicity // set the multiplicity of the response state

  ```
  1 (default)
  ```
- conv // set the energy convergence for the response state

  ```
  1.0e-6 (default)
  ```
- nstate // set the number of response state

  ```
  1 (default)
  ```
- zvconv // set the convergence of Z-vector calculation

  ```
  1.0e-10 (default)
  ```
- nvdav // set the dimension of the Davidson subspace

  ```
  50 (default)
  ```

### \[properties\]

properties section handle the property calculation

- scf_prop // compute reference state properties

  ```
  el_mom     electronic momentum
  mulliken   mulliken charges
  
  scf_prop=el_mom,Mulliken will compute both (default)
  ```
- td_prop // compute response state properties

  ```
  True       compute the electronic properties for response state (not available yet)
  False      do not compute the electronic properties for response state
  ```
- grad // compute the gradient for given states

  ```
  0           the reference state (default)
  1,2,3       the first, second and third response states
  
  currently, time-dependent calculations ([input]method=tdhf) do not compute
  the gradients for reference state (grad=0)
  ```
- nac // compute non-adiabatic coupling for two given states

  ```
  not available yet
  ```
- soc // compute the spin-orbit coupling for two given states

  ```
  not available yet
  ```
- export // save the computed data to text files

  ```
  True        save the energies, gradients
  False       do not save data
  ```

### \[optimize\]

optimize section handle the geometry optimization

- lib // choose the optimization library

  ```
  scipy       use scipy.optimize library (default)
  dlfind      use DL-FIND library
  ```
- optimizer // choose the scipy optimizer

  ```
  bfgs        use BFGS method (default)
  cg          use conjugated gradient
  l-bfgs-b    use L-BFGS-b method
  newton-cg   use Netown conjugated gradient
  ```
- step_size // set the radius of the constraining hypersphere from the starting structure

  ```
  0.1         the largest distance between the mass-weighted coordinates (default)
  ```
- step_tol // set the threshold for the radius on a hypersphere from the starting structure

  ```
  1e-2        the smallest distance between the mass-weighted coordinates (default)
  ```
- maxit // the maximum number of geometry optimization iterations

  ```
  30 (defult)
  ```
- mep_maxit // the maximum number of mep steps

  ```
  10 (default)
  ```
- rmsd_grad // convergence threshold for rmsd of gradients

  ```
  1e-4 (default)
  ```
- rmsd_step // convergence threshold for rmsd of structure changes

  ```
  1e-3 (default)
  ```
- max_grad // convergence threshold for max of gradients

  ```
  3e-4 (default)
  ```
- max_step // convergence threshold for max of structure changes

  ```
  2e-3 (default)
  ```
- istate // choose the state for single state optimization

  ```
  1 (default)
  ```
- jstate // choose the second state for conical intersection optimization

  ```
  2 (default)
  ```
- energy_shift // convergence threshold for electronic energy changes

  ```
  1e-6 (default)
  ```
- energy_gap // convergence threshold for the energy gap changes

  ```
  1e-5 (default)
  ```
- meci-search // choose the algorithm for conical intersection optimization

  ```
  penalty    use the modified penalty method (default)
  ubp        use the update branching plane method
  hybrid     use the penalty function then switch to ubp after energy gap is lower than the threshold
  ```
- pen_sigma // set the sigma in the penalty function

  ```
  1.0 (defaut)
  ```
- pen_alpha // set the alpha in the penalty function

  ```
  0.0 (default)
  ```
- pen_incre // set the incremental factor in the penalty function

  ```
  1.0 (default)
  ```
- init_scf // do initial SCF iteration during geometry optimization

  ```
  True       do initial SCF iterations in every optimization step
  False      do not do initial SCF iterations after the first optimization step
  ```

### \[dlfind\]

dlfind section handle the DL-FIND library for geometry optimization

- printl // set the DL-FIND printing level

  ```
  2 (default)
  ```
- icoord // choose the coordinate

  ```
  0          Cartesian
  1          hybrid delocalized internal coordinates, primitive internal coordinate scheme
  2          hybrid delocalized internal coordinates, total connection scheme
  3          delocalized internal coordinates, primitive internal coordinate scheme (default)
  4          delocalized internal coordinates, total connection scheme
  10–14      Lagrange–Newton conical intersection search, with 2nd digit referring to above options
  ```
- iopt // choose the optimization job

  ```
  0          steepest descent
  1          Polak-Ribiere conjugate gradient w/ automatic restart
  2          Polak-Ribiere conjugate gradient w/ restart every 10 steps
  3          L-BGFS (default)
  9          P-RFO, for transition state searches, require [input]runtype=ts
  ```
- ims // set the multistate gradient calculations

  ```
  0          single-state calculation (default)
  1          conical intersection optimization with penalty function algorithm, require [input]runtype=meci
  2          conical intersection optimization with gradient projection algorithm, require [input]runtype=meci
  3          conical intersection optimization with Lagrange–Newton algorithm, require [input]runtype=meci
  ```

### \[hess\]

hess section handle hessian and frequence calculations

- type // set the type of hessian

  ```
  numerical   compute hessian numerically by evaluating the gradient with a small displacement(default)
  ```
- state // set the state for frequency calculation

  ```
  0 (default)
  ```
- dx // set a small displacement for numerical hessian

  ```
  0.01 (default) move each coordinate forward and backward with the displacement. The unit is in Bohr
  ```
- nproc // set the number of subprocess for numerical hessian

  ```
  1 (default)  the total number of running CPU is nproc * OMP_NUM_THREADS       
  ```
- read // read computed hessian data

  ```
  False        read the .hess.json file to retrieve the computed frequency data
  ```
- restart // restart hessian calculation

  ```
  False        read the stretch data in _num_hess folder to continue the calculation
  ```

### \[nac\]

nac section handles Non-Adiabatic coupling calculations

```
- dt          set the distortion time in a.u. (1 au = 0.02418884254 fs) for runtype=NACME 
             (If dt=1, the NACME value is just state overlap difference, which can be divided
             either by time or geometric distortion)
             computes all combinations of states of nstate of [tdhf]
             runtype=NACME requires a previous point as a json file provided by FILE2 keyword
```

```
- dx // set the distortion for runtype=NAC (Bohr)
```

```
- states // Specifies the combination of states for each NAC calculation.
```

[Going back to Users' Guides](User%20Documentation)

[Going back to Main](Open%20Quantum%20Platform%20Documentation)