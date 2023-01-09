```cpp
template <typename ...Ts> std::size_t Tween<Ts...>::at();
```

## # Description
The `Sailboat::Tween::at()` function is used for obtaining the current step of the `Tween` object.

## # Returns
The step where its parent `Tween` object is at as a `std::size_t`.

## # Examples
```cpp
auto tw = Sailboat::from(0).to(100).in(99);
tw.step(25);
tw.step(-2)
std::cout << tw.at() << "\n"; // Prints the current position (23) of the `Tween` object
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::step())