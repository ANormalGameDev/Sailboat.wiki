```cpp
template <typename ...Ts> std::size_t Tween<Ts...>::length();
```

## # Description
The `Sailboat::Tween::length()` function is used for obtaining the length of the `Tween` object.

## # Returns
The length of its parent `Tween` object as a `std::size_t`.

## # Examples
```cpp
auto tw = Sailboat::from(0).to(100).in(99);
std::cout << tw.length() << "\n"; // Prints the length (99) of the `Tween` object
```
```cpp
auto tw = Sailboat::from('h', 'e', 'l', 'l', 'o').to('w', 'o', 'r', 'l', 'd').in(10, 16, 10, 10, 10).wait(8, 4, 0, 1, 3);
std::cout << tw.length() << "\n"; // Prints the length (20) of the `Tween` object
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::step())