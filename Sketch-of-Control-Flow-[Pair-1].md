Authored by Pair 1: Michael Rehn, Adam Inersjö, Melker Österberg

When running the math tests via `python setup.py test -s tests.stdlib.test_math.MathModuleTests` the following process happens to call the `exp` function in `math.java`

![Process of calling our math exp function from a test in voc](http://user.it.uu.se/~mire2439/sketch-voc-process.svg)