## Inability to specify custom allocator types without modifying/mimicking the original class

One bit of functionality that other eastl containers have is the ability to provide a custom allocator type as part of the template definition. However, due to restrictions in how C++ handles a template parameter list that includes variadic templates, it is not desirable to try and have the allocator type be defined as a template argument to tuple_vector directly, because a default type can not be specified. Declaring a tuple_vector, under nearly all circumstances, should not require specifying the allocator type, and other eastl containers handle this by having the Allocator be an optional template argument, e.g.

    template <typename T, typename Allocator = EASTLAllocatorType>
    class vector : public VectorBase<T, Allocator>

With a variadic template list, the only way to specify Allocator would be to set up tuple_vector's declaration as:

    template <typename Allocator, typename... Ts>
    class tuple_vector

...but, that means that every time tuple_vector is instantiated, it would require the definition of the Allocator to be specified:

    tuple_vector<EASTLAllocatorType, int, float, bool> complexVec;
    complexVec.push_back(3, 2.0f, true);

Instead, at the very least, the TupleVecImpl that tuple_vector wraps will have Allocator as a template parameter, and that will be constrained for tuple_vector. Fixed_tuple_vector will recreate tuple_vector (or, more likely, a lot of common functionality will be elevated up to a common TupleVectorBase) to provide a custom Allocator.

This is also means that fixed_tuple_vector will require all of its arguments to specified upfront as well. That is, the number of elements set in capacity, as well as whether or not to permit overflow, will need to always be specified, and a custom OverflowAllocator will not be specifiable.

## Inability to name elements of the tuple

Of course, naming each property is desirable because of the danger involved in terms of how the container is accessed and maintained over time. The bugs that would come up because someone wants to re-order the types in the container, and missing one or two get's somewhere are all too easy to imagine. This is also a problem endemic to tuple itself, but it is arguably more contained in some ways, especially with less applications of tuple being stored persistently.

The tuple_named branch was created to take a stab at this problem:
https://github.com/CypherSignal/EASTL/blob/tuple_named/include/EASTL/tuple_named.h
https://github.com/CypherSignal/EASTL/blob/tuple_named/test/source/TestTupleNamed.cpp

And tuple_named_vector modifies things further to incorporate this into tuple_vector. There are a couple issues with how the get<>() works because tuple_named was inheriting from tuple, but it still doesn't change the fact that the API for the tuple_named is awkward to declare and utilize:

    tuple_named<
        tuple_named_tag<int, "someInt"_tn>,
        tuple_named_tag<int, "someOtherInt"_tn>,
        tuple_named_tag<int, "anotherInt"_tn>
    >multipleIntsNamed(1,2,3);
    EATEST_VERIFY(get<"someOtherInt"_tn>(multipleIntsNamed) == get<1>(multipleIntsNamed));

..and having to use that string-literal on each get call. It's effectively not that much better than using enumerated values to index into the tuple.

Ideally, in a dream scenario, where the language could be mutated into anything possible, it would be good if the template parameters weren't just types but could be _Variable declarations_, i.e. a pair of "type" and **"name"**, and have that name be used either as the 'index' into get, or have a series of get functions be generated at compile time through some reflection magic. For example:

    tuple_vector<
        int someInt,
        int someOtherInt,
        int anotherInt
    >multipleIntsNamed(1,2,3);
    EATEST_VERIFY(get<someOtherInt>(multipleIntsNamed) == get<1>(multipleIntsNamed)); // option 1
    EATEST_VERIFY(multipleIntsNamed.getsomeOtherInt() == get<1>(multipleIntsNamed)); // option 2

