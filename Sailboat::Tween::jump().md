```cpp
template <typename ...Ts> Tween<Ts...>& Tween<Ts...>::jump(std::size_t by);
```

## # Description
The `Sailboat::Tween::jump()` function is used for stepping by a specific amount without triggering the callback specified by `Sailboat::Tween::on_step()`. It does not return the new values obtained after the jump, so if you want to get them, you can use the `Sailboat::Tween::step()` function with `suppress_cb` set to `true`.

## # Returns
A reference to its parent class.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`by`|`int`|The amount that the `Tween` object should jump by.|

## # Examples
```cpp
auto tw = Sailboat::from(0).to(100).in(99);
tw.jump(50); // Jump forward by 50 steps
tw.step(); // Step forward by 1
```

## # Invalid Examples
```cpp
auto tw = Sailboat::from(0).to(100).in(99);
tw.jump(); // Jump by how much exactly?
tw.step();
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::step())
- [Sailboat::Tween::jump_to_end()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::jump_to_end())
- [Sailboat::Tween::jump_to_start()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::jump_to_start())
