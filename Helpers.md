```cpp
namespace Sailboat {
    namespace detail {
        ...
    }
}
```

The `Sailboat::detail` namespace contains all of the helper structures, classes, and templates _i.e_ everything that is crucial for the library to function but isn't meant to be directly accessed by the users.

## \# seq
```cpp
template <int ...> struct seq {};
```
`seq` is a template that is used for defining a sequence, which can be used for expanding tuples and arrays through parameter pack expansion.

## \# gen_seq
```cpp
template <int N, int ...S> struct gen_seq : gen_seq <N - 1, N - 1, S...> {};
template <int ...S> struct gen_seq <0, S...> : seq<S...> {};
```
`gen_seq` is the template which is used for generating a sequence of type `seq`.

## \# tup_helper
```cpp
template <std::size_t I, typename Ar, typename ...Fs> struct tup_helper {
    static void resolve(Ar&, Fs...) { return; }
};

template <std::size_t I, typename Ar, typename F, typename ...Fs> struct tup_helper<I, Ar, F, Fs...> {
    static void resolve(Ar& arr, F f, Fs... fs) {
        std::get<I>(arr) = f;
        tup_helper<I + 1, Ar, Fs...>::resolve(arr, fs...);
    }
};
```
`tup_helper` is used for resolving multiple values which have to be added to a tuple _i.e_ it takes the values and sets the values at the corresponding indexes of the provided tuple to those values. An example has been provided below if you weren't able to understand what I wanted to say. The `via` function which is used for specifying easing functions in Sailboat is currently the only function which uses this template.

```cpp
auto tw = Sailboat::from('a', 10, 0.5).to('w', -20, 40).in(10).via(Lerp, SmoothStep, Lerp);
```
In the above line of code, we are going to focus on the `via` function. We can see that separate easing functions have been provided for every value. After they are resolved, `Lerp` will be at index 0 of the `easings` tuple, `SmoothStep` will be at index 1 and so on.

## \# Point
```cpp
template <typename ...Ts> class Point {
    private:
        typedef traits::tw_traits<Ts...> m_traits;
    public:
        typename m_traits::value_type values;
        typename m_traits::del_arr_type delays;
        typename m_traits::dur_arr_type durations;
        typename m_traits::eas_arr_type easings;
        int at {0};

        bool operator > (int i);
        bool operator < (int i);
        Point(Ts... ts);
};
```
The `Point` class is responsible for holding the different values, their delays, the time needed to reach them, etc. at different points on the timeline. A point is created when a `Tween` object is created and every time the `to` function is called.

If you are wondering why points have comparison operators, it is to enable point seeking through `std::lower_bound()`. The comparison operators compare an `int`, which is the step at which you want to seek on the timeline, with the point's position on the timeline.