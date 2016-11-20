The interface of the tuple_vector should be largely similar to that of [std::vector](http://en.cppreference.com/w/cpp/container/vector). The user should be able to add and insert elements at will, retrieve elements at will, perform simple queries, and also [get iterators from it](https://github.com/CypherSignal/EASTL/wiki/Implementation-of-tuple_vector::iterator).

The most major difference is that its declaration is not of one type, but rather a series of types. This has an effect of necessitating var-args (or a tuple) for every interface that creates new elements into the tuple_vector where a single value was present before, or returning a tuple for accessors.



The implementation underneath is largely similar to tuple. First off, the tuple_vector itself is mostly a wrapper and accessor for a TupleVecImpl underneath. This TupleVecImpl is set up so that there is not just a single parameter pack of typenames, (Ts) but also an integer sequence from 0 to the number of types provided (Indices). The TupleVecImpl then has multiple inheritance to a series of TupleVecLeaf's, with each TupleVecLeaf representing an accessor for one element of the tuple. A parameter pack expansion of Indices and Ts as template arguments to TupleVecLeaf allows for later accesses to the tuple because each TupleVecLeaf can be uniquely identified.

For example, `tuple_vector<int, float, bool, float>` would wrap a `TupleVecImpl<...>` defined as `TupleVecImpl<0, 1, 2, 3, int, float, bool, float>`, which would inherit from `TupleVecLeaf<0, int>`, `TupleVecLeaf<1, float>`, `TupleVecBool<2, bool>`, and `TupleVecLeaf<3, float>`. This means that each leaf knows what type it has, and when we do index'ed get's to the tuple_vector, it is possible to deduce precisely what leaf to get at via the index, e.g. type-cast a `TupleVecImpl` to a `TupleVecLeaf<1, float>`

## Memory Allocation and Management

The structure-of-arrays data format comes in as a part of TupleVecLeaf, in that it stores a pointer to its own array of data, but this pointer is largely managed by the TupleVecImpl. This management is not limited to just allocating and freeing the memory, but also coordinating - with some "TupleRecurser" helpers - the location of the data that each TupleVecLeaf points to.

The TupleRecursers do a compile-time recursion, with one level of recursion for each element, which operates as follows:

1. Determine what the offset into the blob of data should be for the current element in the list based on the capacity, element size, and element alignment.
2. Recurse inwards for each element, accumulating the total size used thus far, until there are no elements left. At this point, the total memory required is known, and the overall alignment is computed based on the maximum alignment computed across all of the types, and then a single memory allocation is made with that information.
3. As the recursion unrolls, the pointer for each TupleVecLeaf is computed using the offset that was determined while recursing inwards, and the TupleVecLeaf's data is moved from its original location to its destination.

In this way, a single allocation is performed for all of the data, and packed as tightly together as possible without rearranging the list of elements as specified. The following is a small example of how this looks in action.

    struct Vec4
    {
        float val[4] __attribute__((aligned(16)));
    };

    struct Marker
    {
        char ch[3];
    };
    tuple_vector<bool, Vec4, Marker, int> tvec;

The following is a table of data for tvec, as well as a legend for the following images.
![Table/legend for tvec](http://i.imgur.com/uduiKXE.png)

The following are images showing what the memory layout of tvec's allocation looks like with the given capacities. The lighter colour areas indicate regions of memory that have been reserved due to the alignment requirements of the next element, and are considered unusable.
![Memory map with capacity of 1](http://i.imgur.com/tgBAiR3.png)
![Memory map with capacity of 3](http://i.imgur.com/GBhraN2.png)
![Memory map with capacity of 5](http://i.imgur.com/VHhHFbQ.png)

And lastly, here is a view to the tvec data in a memory watch window in Visual Studio 2015, with each member filled in with some example data (e.g. the vec4 filled with {1.0f, 1.0f, 1.0f, 1.0f} and the Marker with "ABC"). As you can see by comparing against the diagram above, there are bytes that are just "cd", which is simply what VS has marked as default/unmodified memory.
![VS2015 memory watch window](http://i.imgur.com/g2Tr3y3.png)
