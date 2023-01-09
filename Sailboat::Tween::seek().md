```cpp
template <typename ...Ts> const typename traits::tw_traits<Ts...>::value_type Tween<Ts...>::seek(std::size_t at);
```

## # Description
The `Sailboat::Tween::seek()` function is used for obtaining the interpolated values at a specific frame in the timeline.

## # Returns
The interpolated values at the given frame, in a `std::array` if the values used for initialization were of the same type, or a `std::tuple` if they weren't.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`at`|`std::size_t`|The frame at which you want to seek.|

## # Examples
```cpp
auto tw = Sailboat::from(0, 2).to(10, 20).in(5);
auto values = tw.seek(4); // Get the interpolated values at the 4th frame
```

## # Invalid Examples
```cpp
auto tw = Sailboat::from(0, 2).to(10, 20).in(5);
auto values = tw.seek(); // Where do you want to seek?
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::step())