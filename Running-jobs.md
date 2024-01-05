## Running Test Runs with the Provided Script

To perform test runs in Open Quantum Platform (OQP), you can use the provided shell script named **oqp.sh**, which is located in the `bin` directory. Follow these steps to run OQP using the script:

1. Navigate to the `examples` directory:

   ```bash
   cd examples
   ```
2. Execute the `oqp.sh` script with your desired input file (replace `any_example_file.inp` with your actual input file):

   ```bash
   ../bin/oqp.sh any_example_file.inp
   ```

This script will run OQP with the specified input file, allowing you to perform test calculations.

## Energy and Gradient Calculations (Shall be significantly updated.)

Set up keyword:
```
gradient=True
```
either in [scf] or [tdhf] section.

And use oqp.sh script.

## Geometry Optimizations (Shall be significantly updated.)

Just use oqp_dl-find.sh script. 

## Submitting to Slurm Queueing System

```
sbatch bin/oqp.sh your_test_file.inp
```

## Using Python Environment (To be Announced)

Details on how to use OQP within a Python environment (if available) will be announced in the future (TBA). Please refer to official OQP documentation or announcements for further information on utilizing OQP with Python.

[Going back to Users' Guides](User%20Documentation)

[Going back to Main](Open%20Quantum%20Platform%20Documentation)