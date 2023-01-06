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
        inline Tween<Ts...>& to(Ts... ts);

        template <typename I> inline Tween<Ts...>& in(I time);
        template <typename ...Is> Tween<Ts...>& in(Is... is);

        template <typename I> inline Tween<Ts...>& wait(I time);
        template <typename ...Is> Tween<Ts...>& wait(Is... is);

        inline Tween<Ts...>& via(typename m_traits::easing_type&& func);
        template <typename F, typename F1, typename ...Fs> inline Tween<Ts...>& via(F&& f, F1&& f1, Fs&&... fs);

        inline const typename m_traits::value_type step(int by = 1, bool suppress_cb = false);
        inline Tween<Ts...>& on_step(std::function<void(Ts...)>&& func);

        inline const typename m_traits::value_type seek(std::size_t at);
        inline std::size_t length();
        inline std::size_t at();

        Tween(Ts... ts);

        // Functions for user convenience
        inline Tween<Ts...>& jump(std::size_t by);
        inline Tween<Ts...>& jump_to_end();
        inline Tween<Ts...>& jump_to_start();
};
```

The `Tween` class is the core of Sailboat...