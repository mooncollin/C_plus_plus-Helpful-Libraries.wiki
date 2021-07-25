[Home](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki) / [Meta](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/Meta-Library) / [type_list](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/cmoon::meta::type_list) / contains
***
```c++
template<typename T>
[[nodiscard]] static constexpr bool contains() noexcept;
```
***
Returns true if `T` is a type within this `type_list`, returns false otherwise.

### Parameters
(none)

### Return value
True if `T` is a type within this `type_list`, false otherwise.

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

    if constexpr (tl::contains<int>())
    {
        return tl::index<int>();
    }
    else
    {
        return -1;
    }
}
```
