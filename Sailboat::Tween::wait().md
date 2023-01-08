```cpp
template <typename ...Ts>
template <typename I> inline Tween<Ts...>& Tween<Ts...>::wait(I time);

template <typename ...Ts>
template <typename ...Is> Tween<Ts...>& Tween<Ts...>::wait(Is... is);
```

## # Description
The `Sailboat::Tween::wait()` is used for specifying delays for the values of a `Tween` object _i.e._ specifying the number of steps a value should wait before starting to move towards its target. This function should always be called after `Sailboat::Tween::in()` to avoid unexpected behaviors.

**Note:** The value will wait for the number of steps specified as its delay and then reach its target in its specified duration. See examples.

## # Returns
A reference to its parent class.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`time`|`I`|The delay for interpolation of every value being interpolated by the `Tween` object. |
|<div align="center">_or_</div>||
|`is`|`Is...`|Specific delays for interpolation of each value being interpolated by the `Tween` object. Multiple integers (yes, both positive and negative!) can be provided if multiple values were used for initialization, however, the number of values provided should be the same as the number of arguments passed to `Sailboat::from()`. |

## # Examples
```cpp
auto tw = Sailboat::from(45).to(-45).in(100).wait(5);
// The value (45) to reach its target (-45) in 100 steps after waiting for 5 steps.
// So the total number of steps taken to reach the target will be 105.
```
```cpp
auto tw = Sailboat::from(45).to(-45).in(100).wait(-5);
// The value (45) to reach its target (-45) in (100 - 5) or 95 steps after waiting for -5 steps i.e. jumping forward 5 steps.
// So the total number of steps taken to reach the target will be 100.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10).wait(5);
// Every value will take 10 steps to reach their target after waiting for 5 steps.
// So the total number of steps taken to reach the targets will be 15.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10).wait(-5);
// Every value will take (10 - 5) or 5 steps to reach their target after waiting for -5 steps i.e. jumping forward 5 steps
// So the total number of steps taken to reach the targets will be 10.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20).wait(2, 8, 3);
// The first value (0) will wait for 2 steps and then reach its target (100) in the next 10 steps;
// The second value ('a') will wait for 8 steps and then reach its target ('z') in the next 5 steps;
// and the third value (30.0) will wait for 3 steps and then reach its target (-10.0) in the next 20 steps;
//
// The total number of steps taken to reach the targets will be the largest sum of a pair of corresponding
// duration and delay, which is (5 + 8) or 13 in this case.
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20).wait(5, -2, -3);
// The first value (0) will wait for 5 steps and then reach its target (100) in the next 10 steps;

// The second value ('a') will wait for -2 steps i.e. jump forward 2 steps and then reach its target ('z')
// in the next (5 - 2) or 3 steps;

// and the third value (30.0) will wait for -3 steps i.e. jump forward 3 steps and then reach its
// target (-10.0) in the next (20 - 3) or 17 steps;

// The total number of steps taken to reach the targets will be the largest sum of a pair of corresponding
// duration and delay, which is (10 + 5) or 15 in this case.
```

## # Invalid Examples
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20).wait(5, 2);
// Invalid number of delays provided, should have either been 1 or 3
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).in(10, 5, 20).wait(5, 2, 3, 10);
// Invalid number of delays provided, should have either been 1 or 3
```
```cpp
auto tw = Sailboat::from(0, 'a', 30.0).to(100, 'z', -10.0).wait(2, 8, 3).in(10, 5, 20);
// Though technically valid, this results in the 'Tween' object thinking that it is longer than it actually is
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())