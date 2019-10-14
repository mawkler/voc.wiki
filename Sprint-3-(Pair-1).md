---
title: 'Sprint 3'
subtitle: 'Sprint 3 Submission for Group F, Pair 1'
author:
- Melker Österberg
- Joel Westerlund
geometry:
- margin=1in
colorlinks: true
documentclass: article
numbersections: true
---

\newpage

# Pair
Joel+Melker

# Workloads implemented 

1. Concatenate many big lists
2. Sort a large list
3. Many random reads in a big list

These workloads can be found implemented in both python and java in the branch `pair1/workloads` under the tag [`pair1-workloads`](https://github.com/Melkster/voc/tree/pair1-workloads) under the folder [`profiling`](https://github.com/Melkster/voc/tree/pair1-workloads/profiling).

All code changes from last sprint up until this can be found [here](https://github.com/Melkster/voc/compare/sprint2-submission...pair1-workloads).

# Conjectured Alternative Implementation

In our new implementation we will change the internal representation of List from Java's ArrayList to LinkedList. Java's ArrayList uses an internal data structure consisting of an array.

## Concatenate many big lists

To concatenate ArrayLists one would need to allocate new memory every time the array's previously allocated memory gets used up, and then copy every element of the list to the larger list. On the contrary, when concatenating a LinkedList less work is needed because one only needs to change the reference of the last pointer in the first list to the address of the head of the second list. In a LinkedList all data can reside where it was originally allocated, and doesn't need to be moved.

Therefore, our theory is that list concatenation using LinkedList will be significantly faster.

## Sort a large list

If the elements in the list to be sorted are very large LinkedList would probably be faster than ArrayList because of the argument made previously, i.e. because re-assigning pointers is faster than moving large chunks of data in the memory. However, if the elements are relatively small an ArrayList would probably be faster.

One could guess that most sorting algorithms would have to traverse the list to make comparisons when sorting. Using ArrayList the elements would be stored consecutively in memory favoring the way data is passed from main memory into the cache. When sorting a LinkedList however, the data is scatted all over memory which in this case would make traversing the list slower.

Because our test code are sorting integers (which are relatively small) we believe that the ArrayList will be faster than LinkedList.

## Read randomly from a list

Every time an item is read from the list its address must be located. In the case of an ArrayList, this can be computed in constant time. However, when using a linked list one has to iterate through all preceding items in the list to find the correct address. Therefore we conjecture that the LinkedList is slower than the ArrayList.

# Performance measurements

Our conjectures regarding sorting and reading randomly from a list were correct. However, we were wrong about list concatenation. Upon further investigation we realized that the implementation of list concatenation in LinkedList does not make use of the underlying data structure the way we thought (see #23). Because of this, each item is added individually to a new list just like in an ArrayList, and therefore list concatenation in LinkedList is slower than in ArrayList.

## Concatenate many big lists

- **Runtime with ArrayList:** 0.050s
- **Runtime with LinkedList:** 0.319s

![Concatenate many big lists](http://user.it.uu.se/~jowe3751/mp/sprint3/measurements/concat.png)

## Sort a large list

- **Runtime with ArrayList:** 0.959s
- **Runtime with LinkedList:** 1.141s

![Sort a large list](http://user.it.uu.se/~jowe3751/mp/sprint3/measurements/sort.png)

## Read randomly from list

- **Runtime with ArrayList:** 0.058s
- **Runtime with LinkedList:** 1.170s

![Read randomly from list](http://user.it.uu.se/~jowe3751/mp/sprint3/measurements/random.png)

# Profiling hot spots for java workloads

The times measured above is only for execution of the specific section of the code doing the actual workload in question, time for setup is not included. When profiling we where not able to separate the setup of the tests from the actual parts of interest, hence the profiling information might be somewhat misleading. We where unable to extract relevant information from code execution inside the implementation of 'ArrayList' or 'LinkedList'. Below is the profiling information we could get by performing measurements before and after the change of implementation.

## Concatenate  
### Before Alternative Implementation

![](http://user.it.uu.se/~meos6185/maintenance_sprint3/ConcatenateList (old implementation).png)

### After Alternative Implementation

![](http://user.it.uu.se/~meos6185/maintenance_sprint3/ConcatenateList (new implementation).png)

## Random Reads

### Before Alternative Implementation

![](http://user.it.uu.se/~meos6185/maintenance_sprint3/RandomReadsList (old implementation).png)

### After Alternative Implementation

![](http://user.it.uu.se/~meos6185/maintenance_sprint3/RandomReadsList (new implementation).png)

## Sort

### Before Alternative Implementation

![](http://user.it.uu.se/~meos6185/maintenance_sprint3/SortLargeList (old implementation).png)

### After Alternative Implementation

![](http://user.it.uu.se/~meos6185/maintenance_sprint3/SortLargeList (new implementation).png)
