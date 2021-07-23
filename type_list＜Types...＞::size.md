[Home](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki) / [Meta](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/Meta-Library) / [type_list](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/cmoon::meta::type_list) / size
***
```c++
[[nodiscard]] static constexpr index_type size() noexcept;
```
***
Returns the number of types.

### Parameters
(none)

### Return value
The number of types in the list.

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

    static_assert(tl::size() == 4);
}
```
