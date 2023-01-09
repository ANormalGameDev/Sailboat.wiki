```cpp
template <typename ...Ts> const typename traits::tw_traits<Ts...>::value_type Tween<Ts...>::step(int by = 1, bool suppress_cb = false);
```

## # Description
The `Sailboat::Tween::step()` function is used for stepping by a specific amount. It steps backwards if the provided value is negative, and forwards if the provided value is positive.

## # Returns
The new values obtained after stepping, in a `std::array` if the values used for initialization were of the same type, or a `std::tuple` if they weren't.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`by`|`int`|The amount that the `Tween` object should step by.|
|`suppress_cb`|`bool`|A boolean for suppressing the callback specified with `Sailboat::Tween::on_step()`.|

## # Examples
```cpp
auto tw = Sailboat::from(0, 2).to(10, 20).in(5);
tw.step(); // Step forward by 1
```
```cpp
auto tw = Sailboat::from(0, 2).to(10, 20).in(5).jump_to_end();
for (int i : tw.step(-1)) { std::cout << i << "\n"; }  // Step backward by 1 and print the results
```
```cpp
auto tw = Sailboat::from(0, 2).to(10, 20).in(5);
tw.step(2, true);  // Step forward by 2 and suppress the on_step callback.
                   // Fun fact: This is actually the implementation of the 'Sailboat::Tween::jump()' function.
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::on_step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::on_step())
- [Sailboat::Tween::jump()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::jump())