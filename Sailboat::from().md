```cpp
template <typename ...Ts> static inline typename traits::tw_traits<Ts...>::type from(Ts... ts) {
    return typename traits::tw_traits<Ts...>::type(ts...);
}
```
## # Description
The `Sailboat::from()` function is used for initializing a new `Tween` object with the provided values as its initial values.

## # Returns
A new object of type `Tween` initialized with the provided initial values.

## # Parameters
|Name|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`ts`|`Ts...`|Initial values of the `Tween` object. Multiple values of any type can be provided.|

## # Examples
```cpp
auto tw = Sailboat::from(0, 'a').to(100, 'z').in(10);
```