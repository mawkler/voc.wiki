Authored by Pair 2: Jonas Norlinder, Joel Westerlund

# How to add a test for math module
All tests are found in `voc/tests`. Since math is a part of `stdlib` one should create `test_math.py` within `voc/tests/stdlib`.

All tests should to import two things:
 - `import unittest` (if you want to use e.g. `@unittest.expectedFailure`)
- `from ..utils import TranspileTestCase`

Then create your class to be used for tests which should inherit from TranspileTestCase, in our case `class MathModuleTests(TranslpileTestCase).

To add a test, you add a method to your class, e.g. `def test_sqrt(self)`. Within that method you should call `self.assertCodeExecution(PYTHON_CODE_HERE)`. From the documentation on `assertCodeExecution` is: "Run code as native python, and under Java and check the output is identical".