[Home](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki) / [Meta](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/Meta-Library) / [type_list](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/cmoon::meta::type_list) / is_unique
***
```c++
[[nodiscard]] static constexpr bool is_unique() noexcept;
```
***
Returns true if all of `Types...` are not the same, returns false otherwise. Always true if `sizeof...(Types)` is 0.

### Parameters
(none)

### Return value
True if all of `Types...` are not the same, false otherwise.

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
    using tl2 = cmoon::meta::type_list<float, double>;

    static_assert(!tl::is_unique());
    static_assert(tl2::is_unique());
}
```
