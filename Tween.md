```cpp
template <typename ...Ts> class Tween {
    private:
        typedef traits::tw_traits<Ts...> m_traits;

        typename m_traits::value_type m_values;

        std::vector<detail::Point<Ts...>> m_points;
        std::function<void(Ts...)> on_step_cb {NULL};
        std::size_t m_length {0};
        std::size_t m_at {0};
    public:
        ...
};
```

The `Tween` class is the core of Sailboat.

## # to()
```cpp
inline Tween<Ts...>& to(Ts... ts);
```
`to()` is used for adding a point and specifying the next target values. The durations should be specified using the `in()` function to avoid unexpected behaviors, and the target values should be of the same types as the values that the `Tween` object was initialized with.

## # in()
```cpp
template <typename I> inline Tween<Ts...>& in(I time);
template <typename ...Is> Tween<Ts...>& in(Is... is);
```
The `in()` function is used for specifying the durations for interpolation of the values _i.e_ the amount of steps in which the target value should be reached. You can either provide just one duration which will set the durations for every value, or you can provide separate durations for each value.

## # wait()
```cpp
template <typename I> inline Tween<Ts...>& wait(I time);
template <typename ...Is> Tween<Ts...>& wait(Is... is);
```
`wait()` is used for specifying the delays for interpolation of the values. The delay(s) provided can either be positive or negative. If the delay for a value is positive, then the value will not be interpolated for that amount of steps, and if the delay for a value is negative, then the value will jump forward by that amount of steps.

Once again, either just one delay can be provided to use for every value, or separate delays can be provided for each value.

## # via()
```cpp
inline Tween<Ts...>& via(typename m_traits::easing_type&& func);
template <typename F, typename F1, typename ...Fs> inline Tween<Ts...>& via(F&& f, F1&& f1, Fs&&... fs);
```
This function is used for specifying the easing functions for interpolation of the values. The functions passed should be of type `std::function<float(float)>`. Lambdas can also be passed as easing functions (example below).
```cpp
auto tw = Sailboat::from('a', 10).to().in(10).via([](float from, float to, float t){ return t * t * (3 - 2 * t); });
```

`via()` can also be provided either just one easing function to use for every value, or separate functions for each value.

## # step()
```cpp
inline const typename m_traits::value_type step(int by = 1, bool suppress_cb = false);
```
`step()` steps forward by the amount provided to it and returns the new values. The values are also provided as separate arguments if a callback has been specified with `on_step()`. This callback can be suppressed by providing `true` as the `suppress_cb` argument.

## # on_step()
```cpp
inline Tween<Ts...>& on_step(typename m_traits::callback_type&& func);
```
This function is used for specifying a callback which is called every time the `Tween` object steps forward if the `suppress_cb` argument is false. The function or lambda should take an argument for each value with its respective type.