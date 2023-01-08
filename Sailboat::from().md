```cpp
template <typename ...Ts> static inline typename traits::tw_traits<Ts...>::type from(Ts... ts) {
    return typename traits::tw_traits<Ts...>::type(ts...);
}
```
## # Returns
A new object of type `Tween` initialized with the provided initial values.

## # Parameters
|Name|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`ts`|`Ts...`|Initial values of the `Tween` object. Multiple values of any type can be provided.|