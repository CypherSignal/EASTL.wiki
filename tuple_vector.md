# tuple_vector<Ts...>

tuple_vector is a new type of STL-compatible container intended to abstract and simplify the handling of a "structure of arrays" layout of data in memory. When done or applied properly, this can improve performance of some algorithms through cache-coherent data accesses or performing sensible SIMD, but keep the structure as a single container and permit a developer to continue to use existing algorithms in STL and the like.

As a foreword, this set of posts - and implementation - will generally lean towards a focus on modern consumer x86 hardware from AMD and Intel from the last 5-6 years and going forward.