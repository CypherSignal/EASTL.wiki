The following is an unsorted list of high-level 'todo' items that need to be accomplished for tuple_vector to make sure it's ready for some kind of release.

* Complete the interface as a whole. Ideally, it should cover about as many bases as [vector](http://en.cppreference.com/w/cpp/container/vector) does especially with regards to const/non-const variants of functions.
* Definition of a bitfield type a la [vector-bool](http://en.cppreference.com/w/cpp/container/vector_bool)? Or just interpret bool to that directly like the vector specialization, and then if anyone wants bool to be one byte, they can just use an uchar?
* Try to see if compilation times are a problem. May need to try and reduce # of generated functions. If it's a problem, investigate if there's any good wins to address this in the code itself.
* I've done some benchmarks in the past as sanity-tests, but they should probably be archived or stored somewhere just so that there's something to point to.
* Try and see if codegen around ranged-fors, or other iterator management, can be cleaned up some. Without inlining, the codegen is downright pitiful, and ends up doing a lot of evaluations and data hits that result in an overwhelming negative loss.
** Action: sprinkle "inline" tags everywhere - relwithdebuginfo reflects that appropriately. Should be good enough.