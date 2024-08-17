## Below is an Example Python script of a given input file.

```python
#!/usr/bin/env python3
'''OQP mini-app'''

import os
import argparse
from signal import signal, SIGINT, SIG_DFL
import oqp
from oqp.utils import testing
from oqp.molecule import Molecule
from oqp.library import *

def setup_command_line_args():
    '''Set up command line options for the OQP mini-app'''

    parser = argparse.ArgumentParser()

    parser.add_argument("input", type=argparse.FileType('r'), help="input file name")

    parser.add_argument("--validate", action="store_true", help="Run validation tests")

    parser.add_argument(
        "--create_tests",
        action="store_true",
        help="Create validation tests' values; Please, copy these values to your input",
    )

    return parser.parse_args()

if __name__ == "__main__":

    args = setup_command_line_args()

    _, tail_path = os.path.split(args.input.name)
    project_name = tail_path.replace(".inp", "")
    log = project_name + ".log"

    if os.path.exists(log):
        os.remove(log)

    signal(SIGINT, SIG_DFL)

    oqp.set_log(log)

    mol = Molecule().from_file(args.input.name)

    oqp.library.set_basis(mol)

    oqp.library.ints_1e(mol)

    oqp.library.guess(mol)

    method = mol.config["input"]["method"]
    if method == 'hf':
        cfg = mol.config["scf"]
        oqp.library.hfdft(mol,
                          gradient=cfg["gradient"],
                          properties=cfg["properties"],
                          )
    elif method == 'tdhf':
        cfg = mol.config["tdhf"]
        oqp.library.tdhf(mol,
                         td=cfg["type"],
                         gradient=cfg["gradient"])
    else:
        raise ValueError(f"Unknown calculation method `{method}`")


    if args.validate:
        ref = mol.config["tests"]
        if len(ref) == 0:
            print('WARNING! No tests found in the input file. Skipping results validation.')
        else:
            testing.validate_tests(ref, mol)

    if args.create_tests:
        testing.create_tests(mol, dir(mol.mol_energy))
```

[Going back to Developer Documentation](Developer's Documentation)