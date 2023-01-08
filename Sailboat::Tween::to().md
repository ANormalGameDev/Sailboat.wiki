```cpp
template <typename ...Ts> Tween<Ts...>& Tween<Ts...>::to(Ts... ts);
```
## # Description
The `Sailboat::Tween::to()` function is used for specifying the next target values for a `Tween` object.

## # Returns
A reference to its parent class.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`ts`|`Ts...`|Initial values of the `Tween` object. Multiple values of any type can be provided, however, the number and types of arguments passed should be the same as the number and types of arguments used for initializing the `Tween` object.|

## # Examples
```cpp
auto tw = Sailboat::from(45).to(-45).in(100);
// 45 will be interpolated to -45
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10);
// 0 will be interpolated to 100;
// 'a' will be interpolated to 'z';
// and 30.0 will be interpolated to -10.0.
```

## # Invalid Examples
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z').in(10);
// The number of arguments passed are not equal to the number of arguments used for initialization i.e. the number
// of arguments passed to 'to()' is not equal to the number of arguments passed to 'from()'.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 20.0, 'z').in(10);
// Corresponding arguments are not of same type.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 20.0, 10).in(10);
// Corresponding arguments are not of same type.
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())