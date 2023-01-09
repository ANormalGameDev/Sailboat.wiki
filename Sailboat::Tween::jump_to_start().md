```cpp
template <typename ...Ts> Tween<Ts...>& Tween<Ts...>::jump_to_start();
```

## # Description
The `Sailboat::Tween::jump_to_start()` function is used for jumping to the first frame of the `Tween` object. It does not return the new values obtained after the jump, so if you want to get them, you can use the `Sailboat::Tween::step()` function with '-[at](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::at())' as the amount to step by and `suppress_cb` set to `true`.

## # Returns
A reference to its parent class.

## # Examples
```cpp
auto tw = Sailboat::from(0).to(100).in(99);
tw.jump(50);
tw.jump_to_start(); // Jump to the first frame
tw.step(); // Step forward by 1
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::step())
- [Sailboat::Tween::jump()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::jump())
- [Sailboat::Tween::jump_to_end()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::jump_to_end())