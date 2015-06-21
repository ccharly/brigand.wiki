# What's Brigand ?

Brigand is a light-weight, fully fonctional, instant-compile time C++ 11 meta-programming library.

# License

Brigand is copyright Edouard Alligand and Joel Falcou and distributed under the [Boost Software License version 1.0](http://boost.org/LICENSE_1_0.txt).

# Objectives

 * Simple, focused and powerful
 * Support a wide range of compilers and platforms, including the two latest release of Visual Studio
 * Instant-compilation, no more excuse for getting an espresso!

# Primer

It all starts with a list:

```cpp
using my_list = brigand::list<char, int>;
```

Let's append a type to that list:

```cpp
using new_list = brigand::push_back<my_list, bool>;
```

>Note that in meta-programming every operation creates a new, different type. You cannot write something like
>
>```cpp
>using my_list = brigand::push_back<my_list, bool>;
>```

Because the type resulting from the push back is *different* (and incompatible) with the type before the push back.

You can get the size of the list

```cpp
static const std::size_t v = brigand::size<my_list>::value;
```
What is more interesting is that you can apply algorithms on lists:

```cpp
// reverse the list
using reversed = brigand::reverse<my_list>::type;

// transform into a list of pointers
template <typename T> using make_ptr = T *;
using my_ptr_list = brigand::transform<make_ptr, my_list>;
```

And you can transform your list into tuples or variants:

```cpp
brigand::as_tuple<my_list>::type my_tuple;
brigand::as_variant<my_list>::type my_variant;
```

One more thing, brigand also comes up with maps:

```
using my_map = brigand::map<
    brigand::pair<bool, char>, 
    brigand::pair<int, bool>>;

using lookup_result = brigand::at<my_map, bool>;
```

# History

Brigand was born out of the need to replace the venerable, but aging, [Boost.MPL](http://www.boost.org/doc/libs/1_58_0/libs/mpl/doc/) in [quasardb](https://www.quasardb.net).

Because we may not have on all platforms a compiler capable of supporting [Hana](https://github.com/ldionne/hana), and after reading Peter Dimov's [Simple C++ 11 metaprogramming article](http://pdimov.com/cpp2/simple_cxx11_metaprogramming.html) (as well as Eric Niebler's [Tiny Metaprogramming Library](http://ericniebler.com/2014/11/13/tiny-metaprogramming-library/)) I realized the amount of work to write a fully-functionnal MPL was manageable.

Joel told me that, at [Numscale](http://www.numscale.com/), they had exactly the same problem than us and Brigand was born.

Quel canaillou ce brigand.

# Reference

## Adapters

 * as_pair
 * as_tuple
 * as_variant

## Algorithms

 * apply
 * count
 * find
 * fold
 * for_each
 * for_each_args
 * reverse
 * transform

## Functions

 * and
 * complement
 * divides
 * equal_to
 * greater
 * greater_equal
 * identity
 * less
 * less_equal
 * max
 * min
 * minus
 * modulo
 * negate
 * next
 * not
 * not_equal_to
 * or
 * plus
 * prev
 * times
 * xor

## Sequences

 * append
 * at
 * back
 * front
 * last_element
 * list
 * map
 * pair
 * size

## Types
 
 * bool
 * integer
 * no_such_type
