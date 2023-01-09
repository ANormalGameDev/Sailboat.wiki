```cpp
template <typename ...Ts> inline Tween<Ts...>& Tween<Ts...>::on_step(typename m_traits::callback_type&& func);
```

## # Description
The `Sailboat::Tween::on_step()` function is used for specifying a callback which is called every time `Sailboat::Tween::step()` is called with `suppress_cb` set to `false`. Both functions and lambdas are supported.

## # Returns
A reference to its parent class.

## # Parameters
|<div align="center">Name</div>|<div align="center">Type</div>|<div align="center">Description</div>|
|:---|:---|:---|
|`func`|`std::function<void(Ts...)>&&`|The function to be used as callback. It should have a parameter for every value being interpolated with the correct types in the correct order.|

## # Examples
```cpp
void cb(int i) { std::cout << i << "\n"; }

int main() {
    auto tw = Sailboat::from(0).to(100).in(10).on_step(cb);
    tw.step(); // 'cb' will be called with the results as the arguments after stepping
}
```
```cpp
int main() {
    // Exactly what the previous example did, but with a lambda
    auto tw = Sailboat::from(0).to(100).in(10).on_step([](int i){ std::cout << i << "\n"; });
    tw.step(); // 'cb' will be called with the results as the arguments after stepping
}
```
```cpp
// Notice the order of parameters here and the order of the types of arguments used for initialization of 'tw'
void cb(int i, int i1, double d, char c) { /* Something with the results or nothing at all */ }

int main() {
    auto tw = Sailboat::from(0, 10, -4.0, 'a').to(100, 40, 10.0, 'z').in(10).on_step(cb);
    tw.step(); // 'cb' will be called with the results as the arguments after stepping
}
```

## # Invalid Examples
```cpp
void cb() { std::cout << i << "\n"; }

int main() {
    // Function type should have been 'std::function<void(int)>' but is 'std::function<void()>' instead.
    auto tw = Sailboat::from(0).to(100).in(10).on_step(cb);
    tw.step();
}
```
```cpp
int main() {
    // Function type should have been 'std::function<void(int)>' but is 'std::function<void()>' instead.
    auto tw = Sailboat::from(0).to(100).in(10).on_step([](){ std::cout << i << "\n"; });
    tw.step();
}
```
```cpp
void cb(int i, double d, int i1, char c) { /* Something with the results or nothing at all */ }

int main() {
    // Function type should have been 'std::function<void(int, int, double, char)>' but is 'std::function<void(int, double, int, char)>' instead.
    auto tw = Sailboat::from(0, 10, -4.0, 'a').to(100, 40, 10.0, 'z').in(10).on_step(cb);
    tw.step();
}
```

## # Related Functions
- [Sailboat::from()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::from())
- [Sailboat::Tween::to()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::to())
- [Sailboat::Tween::in()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::in())
- [Sailboat::Tween::step()](https://github.com/ANormalGameDev/Sailboat/wiki/Sailboat::Tween::step())