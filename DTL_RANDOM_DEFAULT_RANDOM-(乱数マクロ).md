### バージョン：0.4.14.0以降

```cpp
#ifndef DTL_RANDOM_DEFAULT_RANDOM
#define DTL_RANDOM_DEFAULT_RANDOM ::dtl::random::DefaultRandom
#endif

namespace dtl::shape {
 using DefaultRandom = ::dtl::random::Random<::std::mt19937, ::std::uint_fast32_t, ::std::uniform_int_distribution<>, ::std::bernoulli_distribution>;
}
```