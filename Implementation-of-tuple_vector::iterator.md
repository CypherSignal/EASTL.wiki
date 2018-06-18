To start off, the iterator for tuple_vector satisfies all of the requirements for the [RandomAccessIterator](http://en.cppreference.com/w/cpp/concept/RandomAccessIterator) in the STL spec. (aside: at time of writing, I'm not sure if it will satisfy the requirements for [ContiguousIterator](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3884.pdf)but it may as a happy accident)

As well, in terms of the other iterator traits, given `tuple_vector<Ts...>`, its iterator has the following definitions:

* `value_type`: `tuple<Ts...>`
* `reference`: `tuple<Ts&...>`
* `pointer`: `tuple<Ts*...>`

In terms of the internals of it, and how the data is set up, there were three main experiments/designs implemented and tested.

1) Store a tuple of pointers, `tuple<Ts*...>`, which are all harmoniously added to and subtracted from as the iterator moves, and used directly when dereferencing the iterator.

2) Store an index which is added to and subtracted from, and a reference back to the source `tuple_vector<Ts...>` that the iterator was created for, which is referred to when dereferencing the iterator.

3) Store an index and an array of pointers copied from the source `tuple_vector<Ts...>` which is referred to when dereferencing the iterator.

For storing the tuple of pointers, this was found to be inefficient even when using an iterator on a simple range-based for loop because the compiler, with full optimizations and inlining, was not able to ascertain that certain members of the tuple were not actually being effectively used, and still carrying them around as a result. For example, given the following:

`tuple_vector<int, float, bool> complexVec;
// fill complexVec with values
unsigned int numBool = 0;
for (auto iter : complexVec)
    if (get<bool>(iter))
         ++numBool;
`
...it was observed that the iterator utilized by the for loop would be managing three pointers for the iterator, and increment each one of them on each iteration of the loop, despite the fact that only the bool* would be actually utilized. As well, in some more elaborate situations such as running iterator-based functions from algorithm.h, in addition to the above problems of having to manipulate each member of the iterators on each modification, some other problems came into play where the compiler would have to do a lot of extraneous loads to and from the stack. 

Attempt 2 instead focused on simplifying the manipulation of the iterator, by reducing the data down to two members: an index, and a reference to the tuple_vector. Manipulation of the iterator became much faster - it was just adding or subtracting from a single integer, after all - and even though dereferencing of the iterator went from...

// todo code

This fixed almost all of the issues, resulting in faster manipulation of the iterator, and in many circumstances the compiler was able to do a decent job of the dereferencing of the iterator.

// todo write up why 3) won.

// todo remove this
However, this does not mean that the storage for the iterator itself is defined to be `tuple<Ts*...>`. This was experimented with, but instead the storage is just the current index for the iterator, as well as a pointer to the original tuple_vector. With this, dereferencing the iterator involves creating the `tuple<Ts&...>` on-demand, by doing a little bit of pointer-arithmetic for each element. In some tests, it was noted that - after compiler optimizations against both clang and MSVC - this tended to faster than storing a tuple of pointers. This was largely because the tuple of pointers would involve a lot of redundant tracking and incrementing of each pointer in, e.g., a simple range-based for loop, and the compiler was unable to recognize pointers that were being unused. On the other hand, when derefencing an iterator and immediately doing a `get` on one of the values in the returned `tuple<Ts&...>`, (e.g. `get<2>(*iter)`) the compiler is able to consistently recognize that the other members of the `tuple<Ts&...>` are not needed, and does not compute them.