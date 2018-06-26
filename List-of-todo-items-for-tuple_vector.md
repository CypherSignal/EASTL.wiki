The following is an unsorted list of 'todo' items that need to be accomplished for tuple_vector to make sure it's ready for some kind of release.

* Complete the interface as a whole. Ideally, it should cover about as many bases as [vector](http://en.cppreference.com/w/cpp/container/vector) does
  * Some more cases around rvalues need to be identified
  * Test more varieties of iterators - anywhere an iterator works, a move-iter and reverse-iter should as well.
  * Look to de-duplicate the code, a bit?


* Try to see if compilation times are a problem. May need to try and reduce # of generated functions. If it's a problem, investigate if there's any good wins to address this in the code itself.

* Prepare a slew of benchmarks
  * Especially test functions that modify the container.

* Better error-checking:
  * Clarify assumptions around iterators sharing data ptrs
  * Many accesses do not have their bounds checked
  * Add a validate function for testing purposes

* Sprinkle noexcept everywhere appropriate
