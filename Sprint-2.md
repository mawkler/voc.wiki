# Datetime tests
We have implemented `datetime.date` and `datetime.timedelta`. To run their tests simply run
```sh
ant java && python setup.py test -s tests.stdlib.test_datetime.DatetimeModuleTests
```

# List tests
We have added JUnit tests for the data type `List`. To run the tests, simply run
```sh
make test
```
in the voc directory

# Notes of implementation of List methods (Pair 2)
* `public org.python.Object __imul__(org.python.Object other)` (e.g. my_list *= 5) had exactly same implementation as `__mul__` (e.g. new_list = my_list * 5), i.e., it didn't change the list in place. Though, the assignment operator does overwrite the old list. Can perhaps be made more efficient to edit list in place?
* `public org.python.Object __rmul__(org.python.Object other)` is not implemented
* `public org.python.Object index(org.python.Object item, org.python.Object start, org.python.Object end)`, if an item is not found, it will throw a ValueError. However, this only works when the item not found is an integer, since it formats the error message with "%d" format code. Thus, even if the method "works" with arbitrary types, it will throw an unexpected exception
* `public org.python.Object __iadd__(org.python.Object other)` doesn't update `this.value` for types `org.python.types.Tuple`, `org.python.types.Set`. According to documentation it should `Implement self+=value`. If one uses the returned value we get the excepted result (but is incorrect).

# Runtime measurements

# Coverage report
