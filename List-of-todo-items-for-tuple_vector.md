The following is an unsorted list of 'todo' items that need to be accomplished for tuple_vector to make sure it's ready for some kind of release.

* Complete the interface as a whole. Ideally, it should cover about as many bases as [vector](http://en.cppreference.com/w/cpp/container/vector) does
  * Some more cases around rvalues need to be identified
  * Test more varieties of iterators - anywhere an iterator works, a move-iter and reverse-iter should as well.
  * Look to de-duplicate the code, a bit?


* Prepare a slew of benchmarks
  * Especially test functions that modify the container.

