The interface of the tuple_vector should be largely similar to that of [std::vector](http://en.cppreference.com/w/cpp/container/vector). The user should be able to add and insert elements at will, retrieve elements at will, perform simple queries, and also [get iterators from it](https://github.com/CypherSignal/EASTL/wiki/Implementation-of-tuple_vector::iterator).

The most major difference is that its declaration is not of one type, but rather a series of types. This has an effect of necessitating var-args (or a tuple) for every interface that creates new elements into the tuple_vector where a single value was present before, or returning a tuple for accessors.



The implementation underneath is largely similar to tuple. First off, the tuple_vector itself is mostly a wrapper and accessor for a TupleVecImpl underneath. This TupleVecImpl is set up so that there is not just a single parameter pack of typenames, (Ts) but also an integer sequence from 0 to the number of types provided (Indices). The TupleVecImpl then has multiple inheritance to a series of TupleVecLeaf's, with each TupleVecLeaf representing an accessor for one element of the tuple. A parameter pack expansion of Indices and Ts as template arguments to TupleVecLeaf allows for later accesses to the tuple because each TupleVecLeaf can be uniquely identified.

For example, `tuple_vector<int, float, bool>` would wrap a TupleVecImpl defined as `TupleVecImpl<0, 1, 2, int, float, bool>`, which would inherit from `TupleVecLeaf<0, int>`, `TupleVecLeaf<1, float>`, `TupleVecBool<2, bool>`