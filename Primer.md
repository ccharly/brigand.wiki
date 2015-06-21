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
