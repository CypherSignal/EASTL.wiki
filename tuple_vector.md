# tuple_vector<Ts...>

tuple_vector is a new type of STL-compatible container intended to abstract and simplify the handling of a "structure of arrays" layout of data in memory. When done or applied properly, this can improve performance of some algorithms through cache-coherent data accesses or performing sensible SIMD, but keep the structure as a single container and permit a developer to continue to use existing algorithms in STL and the like.

## Motivation

As a foreword, this post - and implementation - will generally lean towards a focus on modern consumer x86 hardware from the last 5-6 years and going forward.

Typically, when focusing on an area of code that needs to have overall execution time reduced, there are several core approaches that may be taken:

1. Reduce the algorithmic complexity, which can typically yield 10-100x improvements in execution time e.g. removing memory allocations in a deep inner loop, or reducing the big-O that an algorithm uses 
2. Reduce the number of data accesses from memory, or otherwise spend less time waiting for data to move from one cache level to another, which can typically yield 2-10x improvements in execution time.
3. Transforming scalar code to SIMD, allowing the CPU to process more data per cycle on average, which can typically yield 2-5x improvements in execution time.
4. Other sorts of micro-optimizations like removing branches and the like, which can typically yield 1-2x improvements in execution time.

The main focus of tuple_vector is on #2, which is one major focus of "data-oriented-design" paradigms in programming. There is a lot of material on the matter, but [this presentation given by Mike Acton at CppCon 2014](https://www.youtube.com/watch?v=rX0ItVEVjHc) is a good introduction to a lot of the concepts and motivation behind it.