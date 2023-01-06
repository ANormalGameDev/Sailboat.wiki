```cpp
namespace Sailboat {
    namespace traits {
       ...
    }
}
```

`Sailboat::traits` is a namespace which consists of a variety of struct templates which you can use to obtain some information about a type or a group of types. These structs are generally used for making implementation easier and for making Sailboat's source code more readable by shortening overwhelmingly long type names but you can use it for other purposes.

## first_t
```cpp
template <typename T, typename ...> struct first_t { typedef T type; };
```
The `first_t` trait is used for obtaining the first type out of a group of provided types. The result can then be accessed through the `type` member of the struct.

## homogen
```cpp
template <typename T, typename ...Ts> struct homogen { static constexpr bool value {(std::is_same_v<T, Ts> && ...)}; };
```
The `homogen` trait is be used for checking if a group of types is homogeneous _i.e_ all of the types in the group are the same. The result can be accessed through the static member `value`, and this trait is used for determining if container containing the values should be a `std::array` or a `std::tuple`.

## value_type
```cpp
template <bool homogen, typename ...Ts> struct values_type {};
template <typename ...Ts> struct values_type<true, Ts...> { typedef typename std::array<typename first_t<Ts...>::type, sizeof...(Ts)> type; };
template <typename ...Ts> struct values_type<false, Ts...> { typedef typename std::tuple<Ts...> type; };
```
The `value_type` trait is used for obtaining the type for the value container. It returns `std::array<>` as the type if the values are of the same type, and `std::tuple<>` if the values are of different types.

## tw_traits
```cpp
template <typename ...Ts> struct tw_traits {
      typedef typename values_type<homogen<Ts...>::value, Ts...>::type value_type;
      typedef std::array<u_int16_t, sizeof...(Ts)> dur_arr_type;
      typedef std::array<int16_t, sizeof...(Ts)> del_arr_type;
      typedef std::function<float(float, float, float)> easing_type;
      typedef std::array<std::function<float(float, float, float)>, sizeof...(Ts)> eas_arr_type;
      typedef Tween<Ts...> type;
};
```
The `tw_traits` is a trait which houses multiple types and the results of multiple other traits which are used by a `Tween` object during instantiation using the provided types.