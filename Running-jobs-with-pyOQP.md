## Running Test Runs with the Provided Script

pyOQP is initiated by Prof. Jingbai Li at Hoffmann Institute of Advanced Materials, Shenzhen, China, which is a new Python interface of liboqp.so core OQP library.

1. run oqp with command

      oqp_runner input

2. run oqp with Python script

      $OQP_ROOT/bin/oqp_runner.py input

3. import in Python

      ```
      from oqp.oqp import QOP
      calc = OQP(project=project_name,
                 input_file=input_name,
                 log=log_name)
      calc.run()
      ```

[Going back to Users' Guides](User%20Documentation)

[Going back to Main](Open%20Quantum%20Platform%20Documentation)