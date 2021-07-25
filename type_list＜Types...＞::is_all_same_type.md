[Home](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki) / [Meta](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/Meta-Library) / [type_list](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/cmoon::meta::type_list) / is_all_same_type
***
```c++
[[nodiscard]] static constexpr bool is_all_same_type() noexcept;
```
***
Returns true if all `Types...` are the same type, returns false otherwise.

### Parameters
(none)

### Return value
True if all `Types...` are the same type, false otherwise.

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
    using tl2 = cmoon::meta::type_list<int, int, int>;

    static_assert(!tl::is_all_same_type());
    static_assert(tl2::is_all_same_type());
}
```
