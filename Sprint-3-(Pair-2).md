---
title: 'Sprint 3'
subtitle: 'Sprint 3 Submission for Group F, Pair 2'
author:
- Michael Rehn
- Jonas Norlinder
- Adam Inersjö
geometry:
- margin=1in
colorlinks: true
documentclass: article
numbersections: true
---

\newpage

# Workloads implemented

1. Sum all integers in a big list (codename: SumNumbers)
2. Insert many items into the beginning of a list (codename: InsertMany)
3. Remove elements from a list at random indexes (codename: RandomRemovesList)

These workloads can be found implemented in both python and java in the branch `pair2/workloads` under the tag [`pair2-workloads`](https://github.com/Melkster/voc/tree/pair2-workloads) under the folder [`profiling`](https://github.com/Melkster/voc/tree/pair2-workloads/profiling).

All code changes from last sprint up until this can be found [here](https://github.com/Melkster/voc/compare/sprint2-submission...pair2-workloads).

# Conjectured Alternative Implementation

The alternative implementation can be found in the branch `pair2/workloads` under the tag [`pair2-alternative-implementation`](https://github.com/Melkster/voc/tree/pair2-alternative-implementation).

All code changes to implement the alternative implementation can be found [here](https://github.com/Melkster/voc/compare/pair2-workloads...pair2-alternative-implementation).

## SumNumbers

_Current implementation: ArrayList, alternative implementation: LinkedList_

Best running time that can be achieved when traversing the list in a single thread is `O(n)`. This is obtained in the original implementation using the builtin Java `ArrayList`, and is still valid in a new implementation using `LinkedList`. Changing `ArrayList` to `LinkedList` won't affect it's algorithmic complexity (given we use an iterator to traverse the list), however, because the nodes in `LinkedList` are most likely not allocated consecutively in memory, we theorize that we will see a performance decrease compared to an `ArrayList` due to worse spatial locality in memory, i.e. in `ArrayList`, the next item is close in memory and thus the processor can prefetch the data into it's cache, while `LinkedList` nodes are far away from each other in memory which makes cache prefetching more difficult and sometimes even impossible.

The memory usage depends on the way that the `ArrayList` pre-allocates memory, but in theory the active memory usage should go up when using a `LinkedList` since the list elements require more memory compared to using an array in the `ArrayList`.

## InsertMany

_Current implementation: ArrayList, alternative implementation: LinkedList_

When inserting elements in the begining of a `ArrayList` the entire array needs to be shifted. Therefore the time complexity of adding _n_ elements into the list is `O(n^2)`. By changing to a `LinkedList` the algorithmic time complexity of adding _n_ elements is `O(n)`, since the addition of a single element takes constant time. Therefore, one could assume, that the `LinkedList` implementation ought to be faster by a factor of _n_. However, just as bad spatial locality ruined performance in case of the `SumNumbers` workloads, the same applies in this case; if we have a cache miss for every insertion we might loose the performance "gained" from having a better time complexity. We believe, however, that `LinkedList` will still be faster, since even though the alternative implementation has worse spatial locality, it has better temporal locality, i.e. since the first node in the list was just inserted the processor keeps it in cache for a while before evicting it, thus we shouldn't suffer as much from any cache misses.

In regards to memory usage, there will be the same consequences as descibed above.

## RandomRemovesList

_Current implementation: ArrayList, alternative implementation: LinkedList_

The worst-case running time for `ArrayList` is achieved when removing the first element, which will be `O(n)` since we have to shift the entire array. The worst-case running time for `LinkedList` is achieved when removing the element in the middle (since it's double linked), we have to traverse the list and update the pointer; the running time is then `O(n)`. Just as in the cases for `InsertMany` and `SumNumbers` workloads, the `LinkedList` implementation will have considerably worse spatial locality which increases the risk of cache misses. Since we are removing at random position both data structures will have the same temporal locality. Different from `SumNumbers` workload, the `RandomRemove` workload with `LinkedList` implementation would not be saved by temporal locality, and thus perform considerably worse than its `ArrayList` implementation.

In regards to memory usage, there will be the same consequences as descibed in `SumNumbers`.

# Performance measurements

When measuring the performance between the `ArrayList` and `LinkedList` implementation we got the result seen in \autoref{fig:measurements}. The result matches closely to what we conjectured in the previous section, where all workloads but `InsertMany` are slower in the alternative implementation than its original implementation.

![A chart showing the runtime speed of the original implementation, `ArrayList`, and the alternative implementation `LinkedList`, normalized with respect to the original implementation.\label{fig:measurements}](http://user.it.uu.se/~mire2439/measurements-sprint3.pdf)


An interesting note is that we conjectured that both `SumNumbers` and `RandomRemovesList` ought to be slower in the new implementation due to worse spatial locality. However, `RandomRemovesList` seems to have been more negatively affected than `SumNumbers`. The reason for this are most likely that `RandomRemovesList` are have to traverse through the list many times and remove a node for each operation, while `SumNumbers` simply traverses through the list once. This leads to an exponential slow down for `RandomRemovesList` while only a linear one for `SumNumbers`.

# Profiling Hot Spots for Java Workloads

Profiling the Java code did not really tell us any meaningful information since the hotspots resided in the internal java implementation of `ArrayList` or `LinkedList`, which does not show up when profiling. Furthermore, it is difficult to separate the setup of each workload to the actual work of each workload. Despite this, screenshots of all workloads, both before and after, is found in this section.

## SumNumbers 
### Before Alternative Implementation

![](http://user.it.uu.se/~jono4597/mp_course/sprint3/sum_numbers_method_profile.png)

### After Alternative Implementation

![](http://user.it.uu.se/~mire2439/sumnumbers-linkedlist.jpg)

## InsertMany 

### Before Alternative Implementation

![](http://user.it.uu.se/~jono4597/mp_course/sprint3/insert_many_method_profile.png)

### After Alternative Implementation

![](http://user.it.uu.se/~mire2439/insertmany-linkedlist.jpg)

## RandomRemoves

### Before Alternative Implementation

![](http://user.it.uu.se/~jono4597/mp_course/sprint3/random_removes_method_profile.png)

### After Alternative Implementation

![](http://user.it.uu.se/~mire2439/randomremoveslist-linkedlist.jpg)