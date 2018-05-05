The following is an unsorted list of high-level 'todo' items that need to be accomplished for tuple_vector to make sure it's ready for some kind of release.

* Complete the interface as a whole. Ideally, it should cover about as many bases as [vector](http://en.cppreference.com/w/cpp/container/vector) does especially with regards to const/non-const variants of functions. It would be worth deferring this until, at least, the allocator and/or named-gets are addressed or written off.
* fixed_tuple_vector impl that swaps out the default allocator type for an optional overflow
*  Make the "get" on tuple_vector not a member function - do it like tuple, where it's an external friend
* Definition of a bitfield type a la [vector-bool](http://en.cppreference.com/w/cpp/container/vector_bool)? Or just interpret bool to that directly like the vector specialization, and then if anyone wants bool to be one byte, they can just use an uchar?
* Allow some way to define capacities/sizes (And/or iterator movement) to be a multiple of 4 or 16 to better facilitate SIMD programming? It may be doable to make a simd_tuple_vector variant where the simd width is an extra template parameter without having to make a full clone.
* Allow some way to specify a custom stride for the total data layout of the memory? Probably not necessary because in that circumstance, perhaps a vector-of-tuple_vectors would be doable.
* Try to see if compilation times are a problem. Templates are a bit infamous for bloating this up, and this has it in spades. If it's a problem, investigate if there's any good wins to address this in the code itself.
* I've done some benchmarks in the past as sanity-tests, but they should probably be archived or stored somewhere just so that there's something to point to.