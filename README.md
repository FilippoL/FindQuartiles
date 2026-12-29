# FindQuartiles

While learning to find the quartiles of a data set and draw its box plot, I thought: why not write a program that does it for me? Is that not what being a programmer is about?

This small Python program takes a numeric data set and prints its sorted values, median and first and third quartiles (it does not draw the plot). Written in December 2018.

Example
=======

Original Dataset:

10, 15, 20, 51, 541, 1541, 541, 65, 36552, 1541, 3, 15, 41, 6541, 521, 541, 521,
5, 215, 1, 1541, 521, 541

The output will be:

The list has 23 elements.

The sorted list is : [1.0, 3.0, 5.0, 10.0, 15.0, 15.0, 20.0, 41.0, 51.0, 65.0,
215.0, 521.0, 521.0, 521.0, 541.0, 541.0, 541.0, 541.0, 1541.0, 1541.0, 1541.0,
6541.0, 36552.0]

The median is : 521.0

Lower half is : [1.0, 3.0, 5.0, 10.0, 15.0, 15.0, 20.0, 41.0, 51.0, 65.0, 215.0]

Upper half is : [521.0, 521.0, 541.0, 541.0, 541.0, 541.0, 1541.0, 1541.0,
1541.0, 6541.0, 36552.0]

The first quartile is : 15.0

The third quartile is : 541.0

Run
===

Python 3, no dependencies.

```
python program.py
```

Type one number per line and `quit` to finish. Only whole non-negative numbers are accepted.
