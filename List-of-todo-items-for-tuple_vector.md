The following is an unsorted list of 'todo' items that need to be accomplished for tuple_vector to make sure it's ready for some kind of release.

* Complete the interface as a whole. Ideally, it should cover about as many bases as [vector](http://en.cppreference.com/w/cpp/container/vector) does
  * Some more cases around rvalues need to be identified (and/or switch usages of unique_ptr to instead be some other MoveOnly type)
  * More testcases around juggling different allocator instances