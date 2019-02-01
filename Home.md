
Welcome to the Modified-Radix-Sort-For-LinkedList wiki!

***

Prerequisite: Radix Sort

The radixsort is a non-comparative integer sorting algorithm that sorts data with integer keys by grouping keys by the individual digits which share the same significant position and value.

The time complexity for radixsort is `O((n + b) * log_b(maxx))` , where 
`n` = no. of elements 
`b` = the base (or radix) representing numbers 
`maxx` = the maximum value of elements in the dataset/list/array

For best performance, get the minima of this function.
 
    T = (n + b) * log_b(maxx)
      = [log(maxx) / log(b)] * (n + b)
  
For getting the point of minima, derivate wrt `b` taking `n` and `maxx` as constant,

    dT/db = log(maxx) * {[b*log(b) - n - b] / [b * (log(b))^2]}

    At critical point, dT/db = 0
    => b * (log(b)) - n - b = 0
    => b * (log(b) - 1) = n

So the algorithm will take least time for radix = `b`.