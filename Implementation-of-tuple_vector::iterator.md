The iterator for tuple_vector satisfies all of the requirements for the [RandomAccessIterator](http://en.cppreference.com/w/cpp/named_req/RandomAccessIterator) in the STL spec. Note that [ContiguousIterator](http://en.cppreference.com/w/cpp/named_req/ContiguousIterator) is not satisfied.

In terms of the other iterator traits, given `tuple_vector<Ts...>`, the iterator has the following definitions:

* `value_type`: `tuple<Ts...>`
* `reference`: `tuple<Ts&...>`
* `pointer`: `tuple<Ts*...>`

In terms of the internals of it, and how the data is set up, there were three main experiments/designs implemented and tested.

1) Store a tuple of pointers, `tuple<Ts*...>`, which are all harmoniously added to and subtracted from as the iterator moves, and used directly when dereferencing the iterator.

2) Store an index which is added to and subtracted from, and a reference back to the source `tuple_vector<Ts...>` that the iterator was created for, which is referred to when dereferencing the iterator.

3) Store an index and an array of pointers copied from the source `tuple_vector<Ts...>` which is referred to when dereferencing the iterator.

For storing the tuple of pointers, this was quickly found to be inefficient even when using an iterator on a simple range-based for loop because the compiler, with full optimizations and inlining, was not able to ascertain that certain members of the tuple were not actually being effectively used, and still carrying them around as a result. For example, given the following:

    tuple_vector<int, float, bool> complexVec;

    // ...fill complexVec with values...

    unsigned int numBool = 0;
    for (auto iter : complexVec)
        if (get<bool>(iter))
            ++numBool;

...it was observed that the iterator utilized by the for loop would be managing three pointers for the iterator, and increment each one of them on each iteration of the loop, despite the fact that only the `bool*` would be actually utilized. As well, in some more elaborate situations such as running iterator-based functions from algorithm.h, in addition to the above problems of having to manipulate each member of the iterators on each modification, some other problems came into play where the compiler would have to do a lot of extraneous loads to and from the stack. 

Attempt 2 instead focused on simplifying the manipulation of the iterator, by reducing the data down to two members: an index, and a reference to the `tuple_vector`. Manipulation of the iterator became much faster - it was just adding or subtracting from a single integer, after all - and even though dereferencing of the iterator went from simply dereferencing each element of the tuple of ptrs into a tuple of references, like so...

`return tuple<Ts&...>(*get<Indices>(mTuple)...);`

...to accessing each member of the associated tuple_vector's data array and offsetting them individually...

`return tuple<Ts&...>(mTupleVec->get<Indices>()[mIndex]...);`

The compiler was still able to reduce the code-gen to something approximately as simple as if it was dealing with an individual vector directly. At least, in most circumstances.

It seems that in most circumstances, the compiler was able to simplify the code because it had context of `mTupleVec` itself was changing - or not as the case may or may not have been. However, even in cases like running some simple algorithms - especially ones that did swaps or copies that required dereferencing and utilizing the full contents of the iterator - the code-gen suffered, and many extra data hops were required to re-resolve `mTupleVec`'s data pointers.

So, the third attempt, and is what is currently implemented, was a medium between the first two: have the iterator store and track an index into the `tuple_vector`, and store an immutable copy of all of the source `tuple_vector`'s data pointers at creation time. This maintains the simplicity of manipulation of the iterator by only changing a single index, but also eliminates the data-hop/re-referencing to the tuple_vector. That is, dereferencing the iterator now looks more like:

`return tuple<Ts&...>((mpData[Indices])[mIndex]...);`

This way, the compiler does not have to double-check if the data pointers in the tuple_vector have changed behind its back, because they're stored as const values on the iterator structure, which itself is often stored and utilized as a local variable anyway. 

Naturally, this solution results in compiled code that tends to be very similar to manually managing a series of vectors with a common index.