---
title: 'Sprint 2'
subtitle: 'Sprint 2 Submission for Group F'
author:
- Michael Rehn
- Jonas Norlinder
- Adam Inersjö
- Melker Österberg
- Joel Westerlund
geometry:
- margin=1in
colorlinks: true
documentclass: article
numbersections: true
---

# Latest Code Revision
Code revision after sprint resides in tag [`sprint2-submission`](https://github.com/Melkster/voc/tree/sprint2-submission) (or commit hash [`3be165c`](https://github.com/Melkster/voc/tree/3be165ceec964297f73cc2c39183d510c6a257fe)).

## Code Changes
All commits along with all code changes can be seen here at [https://github.com/Melkster/voc/compare/sprint1-submission...sprint2-submission](https://github.com/Melkster/voc/compare/sprint1-submission...sprint2-submission)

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
in the voc directory.

## Notes of implementation of List methods
### Notes from Pair 2
* `public org.python.Object __imul__(org.python.Object other)` (e.g. my_list *= 5) had exactly same implementation as `__mul__` (e.g. new_list = my_list * 5), i.e., it didn't change the list in place. Though, the assignment operator does overwrite the old list. Can perhaps be made more efficient to edit list in place?
* `public org.python.Object __rmul__(org.python.Object other)` is not implemented
* `public org.python.Object index(org.python.Object item, org.python.Object start, org.python.Object end)`, if an item is not found, it will throw a ValueError. However, this only works when the item not found is an integer, since it formats the error message with "%d" format code. Thus, even if the method "works" with arbitrary types, it will throw an unexpected exception
* `public org.python.Object __iadd__(org.python.Object other)` doesn't update `this.value` for types `org.python.types.Tuple`, `org.python.types.Set`. According to documentation it should `Implement self+=value`. If one uses the returned value we get the excepted result (but is incorrect).

### Notes from Pair 1
We started with testing with *all* types of input. We later on gave up on this and rewrote for bare minimum because of time constraints.

## Runtime measurements
All tests were run on the same hardware:
```
Computer model: HP Spectre x360 (late 2017)
Installed RAM: 16GB 
CPU: Intel(R) Core(TM) i7-8550U CPU @ 1.80GHz   1.99GHz
```

### Python test suite
```
Ran 27 tests in 18.144s

OK
```

### JUnit test suite
```
Time: 0.183
OK (88 tests)
```

## Coverage report
### Python test suite coverage
We were not able to extract the python test suite coverage

### JUnit test suite coverage
Element                             Instruction Cov. Branch Cov.
----------------------------------- ---------------- -----------
insert(Object, Object)              100%             90%        
pop(Object)                         100%             100%       
remove(Object)                      100%             100%       
sort(Object, Object)                100%             100%       
\_\_contains\_\_(Object)            100%             100%       
count(Object)                       100%             100%       
toPositiveIndex(int)                100%             100%       
\_\_bool\_\_()                      100%             100%       
copy()                              100%             n/a        
List()                              100%             n/a        
append(Object)                      100%             n/a        
\_\_hash\_\_()                      100%             n/a        
List(List)                          100%             n/a        
\_\_len\_\_()                       100%             n/a        
\_\_iter\_\_()                      100%             n/a        
\_\_reversed\_\_()                  100%             n/a        
clear()                             100%             n/a        
reverse()                           100%             n/a        
hashCode()                          100%             n/a        
toJava()                            100%             n/a        
isHashable()                        100%             n/a        
\_\_mul\_\_(Object)                 87%              87%        
\_\_eq\_\_(Object)                  86%              50%        
\_\_imul\_\_(Object)                86%              87%        
index(Object, Object, Object)       68%              70%        
\_\_add\_\_(Object)                 61%              50%        
\_\_setitem\_\_(Object, Object)     52%              60%        
extend(Object)                      44%              30%        
List(Object\[\], Map)               41%              41%        
\_\_iadd\_\_(Object)                40%              35%        
\_\_delitem\_\_(Object)             36%              40%        
\_\_getitem\_\_(Object)             8%               9%         
\_\_lt\_\_(Object)                  0%               0%         
\_\_le\_\_(Object)                  0%               0%         
\_\_gt\_\_(Object)                  0%               0%         
\_\_ge\_\_(Object)                  0%               0%         
\_\_repr\_\_()                      0%               0%         
\_\_format\_\_()                    0%               n/a        
\_\_rmul\_\_(Object)                0%               n/a        
\_\_round\_\_(Object)               0%               n/a        
\_\_setattr\_null(String, Object)   0%               n/a        
Total                               43%              42%        
