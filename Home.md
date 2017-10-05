
Welcome to the Modified-Radix-Sort-For-LinkedList wiki!

***

Prerequisite: Radix Sort

The radixsort is a non-comparative integer sorting algorithm that sorts data with integer keys by grouping keys by the individual digits which share the same significant position and value.

    The time complexity for radixsort is O((n + b) * log_b(maxx)) , where 
    n = no. of elements 
    b = the base (or radix) representing numbers 
    maxx = the maximum value of elements in the dataset/list/array

For best performance, we have
 
    T = (n + b) * log_b(maxx)
      = [log(maxx) / log(b)] * (n + b)
  
Derivating wrt b taking n and maxx as constant,

    `dT/db = log(maxx) * {[b*log(b) - n - b] / [b * (log(b))^2]}`

    At critical point, dT/db = 0
    => b * (log(b)) - n - b = 0
    => b * (log(b) - 1) = n

Which is the point of minima.

So the algorithm will take least time for radix = b (which is the root of above equation).

So I modified the radix sort algorithm for arrays to work for linked lists. And it sorted the list several time faster than the mergesort which is used by default for sorting linked lists.
But the only requirement of this algorithm is that value according to which it sorts the list should be integral.

For sorting lists that contain negative numbers as well, divide the list into two parts, one containing negative elements and the other containing positive elements. In the negative list, add maxx value to all the elements to make them positive. Then sort the two lists separately and then subtract maxx value from the negative list and join the tail of negative list to the head of positive. 
