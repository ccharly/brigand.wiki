# Synopsis

```cpp
template <typename L>
struct as_pair;
```

# Description

Transforms a sequence of two elements into a std::pair.

# Header

```cpp
#include <brigand/adapted/as_pair.hpp>
```

# Parameters

* L - A sequence of exactly two elements

# Example

```cpp
#include <utility>

#include <brigand/adapted/as_pair.hpp>
#include <brigand/sequences/list.hpp>

using the_list = brigand::list<int, char>;
// any sequence of two elements is accepted by as_pair
using the_pair = brigand::as_pair<the_list>;

static_assert(std::is_same<pair, std::pair<int, char>>::value, "identical types");
```

# See also

[[as_tuple]], [[as_variant]], [[list]]