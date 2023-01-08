```cpp
template <typename ...Ts> Tween<Ts...>& Tween<Ts...>::via(typename m_traits::easing_type&& func);

template <typename ...Ts>
template <typename F, typename F1, typename ...Fs> inline Tween<Ts...>& Tween<Ts...>::via(F&& f, F1&& f1, Fs&&... fs);
```

## # Description
The `Sailboat::Tween::via()` function is used for specifying easing functions for interpolation of the values of the `Tween` object.

## # Returns
A reference to its parent class.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`func`|`std::function<float(float)>&&`|The easing function for interpolation of every value being interpolated by the `Tween` object. |
|<div align="center">_or_</div>||
|<p>`f`</p><p>`f1`</p>`fs`|<p>`F&&`</p><p>`F1&&`</p>`Fs&&...`|Specific easing functions for interpolation of each value being interpolated by the `Tween` object. Multiple functions can be provided if multiple values were used for initialization, as long as the number of functions provided is the same as the number of arguments passed to `Sailboat::from()`. |

## # Examples
```cpp
auto tw = Sailboat::from(45).to(-45).in(100).via(Sailboat::Easing::SmoothStep);
// The value (45) will be interpolated to its target (-45) via the 'SmoothStep' function
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10).via(Sailboat::Easing::SmoothStep);
// Every value will be interpolated to its target via the 'SmoothStep' function
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10).via([](float t){ return t * t * (3 - 2 * t); });
// Every value will be interpolated to its target via the provided lambda which is an implementation of the
// SmoothStep function
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10).via(Sailboat::Easing::SmoothStep, Sailboat::Easing::Lerp,
                                                                      Sailboat::Easing::Lerp);
// The first value (0) will be interpolated to its target (100) via the 'SmoothStep' function;
// The second value ('a') will be interpolated to its target ('z') via the 'Lerp' function;
// and the third value (30.0) will be interpolated to its target (-10.0) via the 'Lerp' function.
```

## # Invalid Examples
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20).via(Sailboat::Easing::Lerp, Sailboat::Easing::SmoothStep);
// Invalid number of functions provided, should have either been 1 or 3
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20).via(Sailboat::Easing::Lerp, Sailboat::Easing::SmoothStep,
                                                                             Sailboat::Easing::Lerp, Sailboat::Easing::Lerp);
// Invalid number of functions provided, should have either been 1 or 3
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())