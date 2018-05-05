## Inability to specify custom allocator types without modifying/mimicking the original class

One bit of functionality that other eastl containers have is the ability to provide a custom allocator type as part of the template definition. However, due to restrictions in how C++ handles a template parameter list that includes variadic templates, it is not desirable to try and have the allocator type be defined as a template argument to tuple_vector directly, because a default type can not be specified. Declaring a tuple_vector, under nearly all circumstances, should not require specifying the allocator type, and other eastl containers handle this by having the Allocator be an optional template argument, e.g.

`template <typename T, typename Allocator = EASTLAllocatorType>`
`class vector : public VectorBase<T, Allocator>`

With a variadic template list, the only way to specify Allocator would be to set up tuple_vector's declaration as:

`template <typename Allocator, typename... Ts> `
`class tuple_vector `

...but, that means that every time tuple_vector is instantiated, it would require the definition of the Allocator to be specified:

`tuple_vector<EASTLAllocatorType, int, float, bool> complexVec; `
`complexVec.push_back(3, 2.0f, true); `

Instead, at the very least, the TupleVecImpl that tuple_vector wraps will have Allocator as a template parameter, and that will be constrained for tuple_vector. Fixed_tuple_vector will recreate tuple_vector (or, more likely, a lot of common functionality will be elevated up to a common TupleVectorBase) to provide a custom Allocator.

This is also means that fixed_tuple_vector will require all of its arguments to specified upfront as well. That is, the number of elements set in capacity, as well as whether or not to permit overflow, will need to always be specified, and a custom OverflowAllocator will not be specifiable.