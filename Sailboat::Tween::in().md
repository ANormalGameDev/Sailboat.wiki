```cpp
template <typename ...Ts>
template <typename I> inline Tween<Ts...>& Tween<Ts...>::in(I time);

template <typename ...Ts>
template <typename ...Is> Tween<Ts...>& Tween<Ts...>::in(Is... is)
```

## # Description
The `Sailboat::Tween::in()` function is used for specifying the amount of steps it should take to reach the next step for a `Tween` object.

## # Returns
A reference to its parent class.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`time`|`I`|The duration for interpolation of every value being interpolated by the `Tween` object. |
|<div align="center">_or_</div>||
|`is`|`Is...`|Specific durations for interpolation of each value being interpolated by the `Tween` object. Multiple positive integers can be provided if multiple values were used for initialization, however, the number of values provided should be the same as the number of arguments passed to `Sailboat::from()`. |

## # Examples
```cpp
auto tw = Sailboat::from(45).to(-45).in(100);
// The value (45) will reach its target (-45) in 100 steps.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10);
// Every value will take 10 steps to reach their target.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20);
// The first value (0) will take 10 steps to reach its target (10);
// The second value ('a') will take 5 steps to reach its target ('z');
// and the third value (30.0) will take 20 steps to reach its target (-10.0).
```

## # Invalid Examples
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 20);
// Invalid number of durations provided, should have either been 1 or 3
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 20, 30, 40);
// Invalid number of durations provided, should have either been 1 or 3
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())