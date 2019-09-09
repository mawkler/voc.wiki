# How to add a test for a python module

Assume we want to implement the `math` python module to the voc transpiler. Before we write any code, it is a good idea to write a test for the function in the module that we want to implement.

The tests for python modules resides in `voc/tests`. Since `math` is a python module in `stdlib`, we want to add a test inside the `voc/tests/stdlib` folder.

The `math` module is currently not implemented, and thus has no tests or an existing test file. Let's add one by creating the file `voc/tests/stdlib/test_math.py` with the following contents

```python
import unittest

from ..utils import TranspileTestCase


class MathModuleTests(TranspileTestCase):

```

By importing `unittest` we gain access to the [python unit testing framework](https://docs.python.org/3/library/unittest.html). We also import `TranspileTestCase` from `voc`s own utils library. This is a class that we later "inherit" in our own class `MathModuleTests`.

In this class, we can now add unit tests for specific functions. E.g. to test the `sqrt` function we write

```python
class MathModuleTests(TranspileTestCase):
    def test_sqrt(self):
        self.assertCodeExecution("""
            import math
            print(math.sqrt(1))
            """)
```

`assertCodeExecution` is a function inherited from `TranspileTestCase` which runs the given code "as native python, and under Java and check the output is identical".

You can now simply run the test case according to the [offical voc documentation](https://voc.readthedocs.io/en/latest/how-to/development-env.html), i.e., using the command: `python setup.py test -s tests.stdlib.test_math.MathModuleTests`.