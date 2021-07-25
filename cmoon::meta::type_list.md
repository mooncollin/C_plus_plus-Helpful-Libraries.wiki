[Home](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki) / [Meta](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/Meta-Library) / type_list

<sub>Defined in module [<cmoon.meta.type_list>](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/blob/master/src/cmoon/meta/type_list.ixx)</sub>

***

```c++
template<typename... Types>
struct type_list;
```

## Template Parameters
**Types...** - The types that are a part of this list

## Member types
| Member type | Definition |
| ----------- | ---------- |
| index_type  | std::size_t |
| type        | Templated typedef indicating the Nth type of this `type_list` |
| append      | Templated typedef that is the result of appending the given types to this `type_list` |
| concatenate | Templated typedef that is the result of appending the given `type_list`s to this `type_list` |
| filter      | Templated typedef that is a `type_list` where a type from `Types...` pass a given predicate |
| transform   | Templated typedef that is the result of transforming `Types...` with the given function |
| sub_list    | Templated typedef that is a sub list of this `type_list` |
| complete_type | Templated typedef of a templated type that is completed by passing `Types...` and optional extra types |

### Member type definitions
**type**
```c++
template<typename... Types>
template<index_type N>
using type_list<Types...>::type<N> = /* see below */;
```

The alias denotes a type that is the Nth type from the `type_list`'s `Types...` parameter pack, starting at 0.

**append**
```c++
template<typename... Types>
template<typename... Types2>
using type_list<Types...>::append<Types2...> = type_list<Types..., Types2...>;
```

**concatenate**
```c++
template<typename... Types>
template<typename... TypeLists>
using type_list<Types...>::concatenate<TypesLists...> = /* see below */;
```

The concatenate alias denotes a `type_list` that contains all the types of this `type_list` and all types from each `TypesLists...` pack. These types are in the order in which they appear in the pack. Empty `type_list`s (`type_list<>`) do not add any types.

Calling concatenate with types that are not specializations of `type_list` is ill-formed.

**filter**
```c++
template<typename... Types>
template<template<typename> class Predicate>
using type_list<Types...>::filter<Predicate> = /* see below */;
```

The filter alias denotes a `type_list` containing types from `Types...` in which `Predicate<Types>::value` is true.

**transform**
```c++
template<typename... Types>
template<template<typename> class Function>
using type_list<Types...>::transform<Function> = type_list<typename Function<Types>::type...>;
```

**sub_list**
```c++
template<typename... Types>
template<index_type Offset, index_type Count = -1>
using type_list<Types...>::sub_list<Offset, Count> = /* see below */;
```

The sub_list alias denotes a `type_list` containing `Count` types from `Types...` that start at the given `Offset` in the parameter pack.

Calling sub_list with an `Offset` that is larger than or equal to `sizeof...(Types)` is ill-formed.

**complete_type**
```c++
template<typename... Types>
template<template<typename...> typename T, typename... ExtraArgs>
using type_list<Types...>::complete_type<T, ExtraArgs...> = T<Types..., ExtraArgs...>;
```

## Member Functions
| Name | Definition |
| ---- | ---------- |
| [size](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/type_list%EF%BC%9CTypes...%EF%BC%9E::size) | Returns the number of types |
| [index](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/type_list%EF%BC%9CTypes...%EF%BC%9E::index) | Returns the index of a given type |
| [contains](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/type_list%EF%BC%9CTypes...%EF%BC%9E::contains) | Checks if a given type is present |
| [is_unique](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/type_list%EF%BC%9CTypes...%EF%BC%9E::is_unique) | Checks if all types are unique |
| [is_all_same_type](https://github.com/mooncollin/C_plus_plus-Helpful-Libraries/wiki/type_list%EF%BC%9CTypes...%EF%BC%9E::is_all_same_type) | Checks if all types are the same |
| all_of | Checks if all types return true from the given predicate |
| any_of | Checks if any types return true from the given predicate |
| none_of | Checks if no types return true from the given predicate |
| for_each | Calls the given function with each type |