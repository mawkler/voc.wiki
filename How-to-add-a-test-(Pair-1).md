Authored by Pair 1: Michael Rehn, Adam Inersjö, Melker Österberg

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

To test that the function has the correct Python behavior when it comes to invalid inputs and other exceptional situations, the `@expectedFailure` decorator can be used to notify the testing framework that the executed code should fail. 

```python
from unittest import expectedFailure

class MathModuleTests(TranspileTestCase):
    @expectedFailure
    def test_sqrt_failure(self):
        self.assertCodeExecution("""
            import math
            print(math.sqrt("not a number"))
            """)
```

By inherit from `NotImplementedToExpectedFailure` it is possible to create a test suite that include tests for all functions of a module even though these functions haven't been implemented yet. This can be useful by allowing the developers to see clearly which methods have not been implemented yet without failing the test suite. The `NotImplementedToExpectedFailure` class allows the `@expectedFailure` decorator to catch functions that haven't been implemented yet.
```python
from unittest import expectedFailure
from ..utils import TranspileTestCase, NotImplementedToExpectedFailure

class MathModuleTests(NotImplementedToExpectedFailure, TranspileTestCase):
    @expectedFailure
    def test_pow(self):
        self.assertCodeExecution("""
            import math
            print(math.pow(2.0, 3.0)) # <-- math.pow not implemented
            """)
```