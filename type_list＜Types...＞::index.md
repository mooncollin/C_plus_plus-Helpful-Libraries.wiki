[Home](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki) / [Meta](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/Meta-Library) / [type_list](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/cmoon::meta::type_list) / index
***
```c++
template<typename T>
[[nodiscard]] static constexpr index_type index() noexcept;
```
***
Returns the index of type `T`. Any program calling `index()` with a type `T` that is not in the `type_list` is ill-formed.

### Parameters
(none)

### Return value
The index of type `T` from the `type_list`.

### Complexity
Constant.

### Exception Safety
This function never throws exceptions

### Example
```c++
import cmoon.meta;

int main()
{
    using tl = cmoon::meta::type_list<int, float, char, int>;

    static_assert(tl::index<char>() == 2);
}
```